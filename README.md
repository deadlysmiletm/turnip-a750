# turnip-a750

Mesa Turnip Vulkan driver built for Snapdragon 8 Gen 3 (Adreno 750), packaged for AdrenoTools.

**Build:** Actions → Build Turnip (Adreno 750) → Run workflow. Grab the zip from Releases.

**Install:** import the zip in your emulator's GPU driver manager (Eden/Citron, Winlator, GameNative, etc).

## What the patches change

Every `patches/*.patch` is applied on top of Mesa by the workflow (turn `patches` off for a stock build).

| Patch | What it does | Runtime switch |
|---|---|---|
| 0001 | No UBWC compression on MSAA images (works around GPU hangs seen in Switch emulation). Costs memory bandwidth, so more heat, in games that use MSAA. | `TU_A750_MSAA_UBWC=1` keeps UBWC on MSAA (upstream behavior) |
| 0002 | Skips the RB 0x8e00-0x8e0f registers that downstream KGSL owns on A7XX (they fault with a CP AHB error on every submit). Because RB_CCU_CNTL is in that block, `TU_DEBUG=noconcurrentresolves` and `noconcurrentunresolves` have no effect on KGSL; the driver now logs a warning if you set them. | none |
| 0004 | Fixes GPU memory leaks (and a bad write) on KGSL allocation error paths. Only matters when an allocation fails. | none |
| 0005 | `vkWaitSemaphores` waiting for *any* of several timeline semaphores no longer keeps a CPU core at 100%: it polls for 50 µs, then sleeps between polls (10 µs, doubling up to 200 µs). | none |
| 0006 | Backport of Mesa MR !42153: resets the early preamble of every shader stage at the start of each render pass, working around an A7XX hardware bug that made skipped draws run stale preambles (GPU page faults). | none |
| 0007 | Backport of Mesa MR !43714: SYSMEM render passes with no resolves (most DXVK/vkd3d passes) no longer end with a cache flush, a full cache invalidate and a GPU stall. | none |
| 0008 | Backport of Mesa MR !47371: LRZ (early depth rejection) stays on with sparse render-target setups such as RT0 + RT2. | none |
| 0009 | Backport of Mesa MR !47417: correctness fix, disables LRZ writes when a later subpass drops color attachments (multi-subpass passes only). | none |
| 0010 | Backport of Mesa MR !47740: pipelines share the shaders' constant state instead of copying it (~8.5 KB less per pipeline; avoids running out of memory mappings in games that create 100k+ pipelines). | none |
| 0011 | CPU fast paths: rebinding identical vertex buffers or pushing identical push constants no longer rebuilds GPU state, and storage buffer descriptor writes skip a redundant clear. | `TU_A750_NO_FASTPATH=1` turns off the vertex buffer and push constant checks |

The backports (0006-0010) are not merged upstream yet. They target current Mesa main; 0006 and 0010 don't apply to Mesa older than mid-December 2026. To leave any patch out, list its file name in the workflow's `skip_patches` input.

## Checking that environment variables reach the driver

Add these two variables to the container, start the game, quit, then open the file:

```
TU_DEBUG=startup
MESA_LOG_FILE=/storage/emulated/0/Download/turnip.log
```

The log lists the driver options that differ from their defaults as `drirc: name=value` lines (for DXVK games you should see `drirc: tu_autotune_algorithm=prefer_sysmem`), and a `TU_AUTOTUNE: Algorithm: ...` line with the algorithm actually used, after `TU_AUTOTUNE_ALGO` is applied. If the file never appears, the variables (or that path) don't reach the process that loads the driver; try a path inside the container instead. Remove both variables afterwards: `startup` only adds logging, but there's no reason to keep it.

## Rebuilding an older Mesa

`mesa_ref` takes a branch, a tag or a commit hash. For example `bb98606` rebuilds the Mesa base of the r16 release, which helps compare a patch change without also changing Mesa. With that ref, set `skip_patches` to `0006-early-preamble-workaround.patch 0010-share-shader-const-state.patch`.
