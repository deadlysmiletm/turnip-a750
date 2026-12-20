# turnip-a750

Mesa Turnip Vulkan driver built for Snapdragon 8 Gen 3 (Adreno 750), packaged for AdrenoTools.

**Build:** Actions → Build Turnip (Adreno 750) → Run workflow. Grab the zip from Releases.

**Install:** import the zip in your emulator's GPU driver manager (Eden/Citron, Winlator, GameNative, etc).

## Heat and battery (DXVK / VKD3D)

Since March 2026 upstream turnip renders every DXVK and VKD3D-Proton render pass in sysmem (straight to DRAM). That is faster in heavy PC games but moves much more data per frame, so the phone runs hotter at the same FPS. Two ways to get the older, cooler behavior (tiled GMEM where it saves bandwidth):

- **No rebuild:** set `TU_AUTOTUNE_ALGO=bandwidth` in the container's environment variables. `TU_AUTOTUNE_ALGO=prefer_gmem` goes further (coolest, may cost FPS); unset it to go back to upstream.
- **Build option:** run the workflow with `dxvk_gmem` on. The release gets a `-gmem` suffix. The env var still overrides it.
