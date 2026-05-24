# AGENTS.md

Fork of lsfg-vk. Adding **Adaptive Frame Generation (AFG)**: target fixed
output FPS via fractional multiplier per real frame instead of fixed integer
multiplier. LSFG model stays. Stretch: swap to rife-ncnn-vulkan later.

## Key files
- `lsfg-vk-layer/src/entrypoint.cpp::myvkQueuePresentKHR` — timestamp capture
  hooks here.
- `lsfg-vk-layer/src/swapchain.cpp::Swapchain::present` — current
  multiplier/present loop. Replace with: produce images → hand to presenter
  thread.
- `lsfg-vk-common/.../config.hpp` — `Pacing` enum (only `None` today),
  `GameConf` needs `target_fps`.
- `lsfg-vk-backend/src/shaderchains/generate.cpp` — takes `t` per pass;
  confirm it's a runtime uniform for fractional t-values.

## Plan
Passthrough log-only layer (standalone) → timestamp capture → EMA →
scheduler → presenter thread → config/UI → real-game test. RIFE only after
that.

## Human is learning Vulkan
Explain concepts before code. Ask them to predict calls first. Flag
Vulkan-idiomatic vs lsfg-vk-specific vs design choice.
