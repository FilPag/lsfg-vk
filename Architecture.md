# Architecture

Four CMake subprojects. Layer and backend run in **the same process** but
each opens **its own `VkDevice`** on the same physical GPU. They share
images via Linux DMA-BUF FDs and sync via an external timeline semaphore.

*Why two devices?* The layer's device is the one the app created (we don't
control its extensions, queues, features). The backend wants a clean device
with the extensions LSFG needs. Decoupling = backend doesn't have to adapt
to whatever the app asked for.

## `lsfg-vk-common/` — shared lib
- `vulkan/vulkan.hpp` — `Vulkan` class wraps an instance+device pair and
  caches dispatch tables (function pointers fetched via
  `vkGetInstanceProcAddr`/`vkGetDeviceProcAddr`).
  - *Why dispatch tables?* In a layer you can't just call `vkFoo` — that
    would re-enter your own layer. You must call the **next** layer's
    function pointer.
- `vulkan/image|buffer|command_buffer|fence|semaphore|timeline_semaphore|descriptor_pool|descriptor_set|sampler|shader` — RAII wrappers.
  - *Why RAII over raw handles?* Vulkan resources have explicit
    create/destroy + lifetime ordering rules; RAII makes leaks and
    use-after-free into compile-time problems.
- `vulkan/timeline_semaphore` — separate from binary `semaphore` because
  timelines are monotonically increasing 64-bit counters, not 0/1 flags.
  Used to order work across queues / devices / host without N binary
  semaphores per dependency.
- `configuration/config.hpp` — `GameConf` (per-profile: multiplier,
  flow_scale, performance_mode, pacing), `Pacing` enum (only `None` today),
  `WatchedConfig` (reloads when TOML mtime changes — lets you tweak settings
  while a game is running).
- `configuration/detection` — picks the active profile by matching the
  process exe name against `active_in`.
- `helpers/errors` — `ls::error` (logic), `ls::vulkan_error` (carries
  `VkResult`).
- `helpers/pointers` — `lazy<T>` (deferred construction), `owned_ptr<T>`
  (unique_ptr with custom deleter), `R<T>` (non-null reference wrapper for
  containers, since `std::reference_wrapper` is clunky).

## `lsfg-vk-backend/` — LSFG model runner
- Stateless from the layer's perspective: feed it source images via
  imported FDs, it writes interpolated frames into dest images.
- `src/lsfgvk.cpp` — public API.
  - `Instance` — one per GPU. Owns the backend's `VkDevice`, shader
    registry, RenderDoc hook (debug builds).
  - `Context` — one per swapchain config (resolution / HDR / multiplier).
    `openContext(srcFds, dstFds, syncFd, ...)` imports the layer's
    external memory + semaphore. `scheduleFrames()` records the inference
    cmdbufs and submits them, advancing the timeline.
- `src/shaderchains/` — the inference graph as a sequence of compute
  passes. Each `*.cpp` is one pass with its descriptor layout + pipeline.
  - `mipmaps` — downsample source frame.
  - `alpha0/1` ×7, `beta0/1` — pre-pass: feature pyramid built once per
    real frame (shared by all generated frames in this group).
  - `gamma0/1` ×7, `delta0/1` ×4, `generate` — main pass: run **per
    generated frame**. `generate` takes the fractional time `t ∈ (0,1)`
    between the two real frames.
  - *Why split pre-pass vs main pass?* Pre-pass output is `t`-independent.
    For multiplier=4 you build the pyramid once, run main pass 3 times with
    different t.
  - *Relevance to AFG:* `generate` already accepts arbitrary `t`. AFG just
    picks non-uniform t's per group instead of `{1/N, 2/N, …}`. Confirm at
    code level when we get there.
- `src/helpers/managed_shader` — bundles descriptor set layout + pipeline
  + push-constant range so a pass doesn't have to manage them by hand.
- `src/extraction/` (not in tour yet) — parses `Lossless.dll` at runtime
  to pull out DXBC, transpiles to SPIR-V. Avoids redistributing
  proprietary shaders.

## `lsfg-vk-layer/` — the Vulkan implicit layer
- `VkLayer_LSFGVK_frame_generation.json.in` — **layer manifest**. JSON
  installed under `~/.local/share/vulkan/implicit_layer.d/` (or
  `/usr/share/...`). The Vulkan loader reads it at app start, sees the .so
  path + entrypoint name, and inserts our layer into the dispatch chain.
  - *Implicit vs explicit:* implicit = active by default unless app/env
    disables it. Explicit = only loaded if requested. Frame-gen wants
    implicit so it works on unmodified games.
- `src/entrypoint.cpp` — the loader-facing surface.
  - `vkNegotiateLoaderLayerInterfaceVersion` — first call from loader.
    Returns version + our `GetInstanceProcAddr` / `GetDeviceProcAddr`.
  - `myvkGetInstanceProcAddr` / `myvkGetDeviceProcAddr` — the function
    pointer lookup. We return our own hook for intercepted names, else
    forward down the chain.
  - `myvkCreateInstance` / `myvkCreateDevice` — **layer chaining**. Walk
    the `pNext` chain to find `VK_LAYER_LINK_INFO`, capture the next
    layer's `GetInstanceProcAddr`, advance the link, then call the next
    layer's `vkCreateInstance/Device`. Standard layer dance — every layer
    does this.
  - `myvkCreateSwapchainKHR` — records swapchain images/format/extent,
    builds our `Swapchain` ctx.
  - `myvkQueuePresentKHR` — **the present hook**. Today: loops swapchains,
    calls `Swapchain::present` on each. *This is where AFG timestamp
    capture lands.*
- `src/instance.{cpp,hpp}` — `Root` class. Owns the backend instance, the
  watched config, and a map of swapchain → `Swapchain` ctx. Has
  `modify*CreateInfo` hooks that mutate the app's create-infos
  pre-creation (e.g. add image usage flags so we can blit).
- `src/swapchain.{cpp,hpp}` — `Swapchain` class, per-app-swapchain.
  - Allocates `sourceImages` (2, ping-pong for the two real frames LSFG
    needs) and `destinationImages` (multiplier-1, one per generated frame).
    All external — exports DMA-BUF FDs and a sync semaphore FD to the
    backend.
  - `present()` is **the multiplier loop and where pacing currently
    lives**:
    1. Blit app's swapchain image → backend `sourceImage`.
    2. `backend.scheduleFrames(ctx)` records inference work.
    3. For each generated frame: `AcquireNextImageKHR`, blit
       `destinationImages[i]` → acquired swapchain image, `QueuePresentKHR`.
    4. After the loop: present the original app image.
  - *Why blit into a separate source image instead of feeding the
    swapchain image to LSFG directly?* Swapchain images can have format
    quirks and weird layouts; backend wants a known image it owns. Also
    the backend is on its own device.
  - `context_ModifySwapchainCreateInfo` — bumps `minImageCount` by
    `multiplier` (need extra images so we can acquire/present generated
    frames without starving the app) and forces `FIFO` (pacing relies on
    vsync today).

## `lsfg-vk-cli/`, `lsfg-vk-ui/` — tools, not hot path
- CLI: `validate` the TOML, `benchmark` the inference standalone.
- UI: Qt6 GUI for editing profiles.

## End-to-end data flow per app present
- App calls `vkQueuePresentKHR`.
- Loader dispatches to our `myvkQueuePresentKHR`.
- `Swapchain::present` blits app image → source DMA-BUF, signals timeline.
- Backend (on its own device) waits the timeline, runs the shader graph,
  writes dest DMA-BUFs, signals the timeline forward.
- Layer waits, then for each generated frame: acquire, blit, present.
- Layer presents the original frame last. Loop.

## Where AFG plugs in
- **Capture** in `entrypoint.cpp::myvkQueuePresentKHR`: monotonic
  timestamp into a per-swapchain ring buffer.
- **Decide** in a new `pacer.{cpp,hpp}`: EMA of base interval → choose
  `n_insert` and `t_values[]` for this group.
- **Present** in a new `presenter.{cpp,hpp}` thread: owns
  `vkQueuePresentKHR`, sleeps to absolute deadlines, drains a queue of
  (image, deadline) tuples.
- **Config** in `config.hpp`: add `target_fps`, expand `Pacing` enum.
