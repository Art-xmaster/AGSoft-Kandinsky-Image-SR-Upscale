# ✨ AGSoft Kandinsky Image SR Upscale

**English** | [Русский](README_RU.md)

[![Release](https://img.shields.io/github/v/release/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale?label=release)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/total)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue)
![GPU](https://img.shields.io/badge/GPU-NVIDIA%20CUDA-76B900)
![License](https://img.shields.io/badge/license-MIT-green)

**Standalone native Windows application for AI image upscaling and restoration powered by
[Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) — a one-step
diffusion super-resolution model — and the 16-channel Flux VAE.
No Python, no PyTorch, no ComfyUI, no CUDA Toolkit — download, extract, run.**

![Main window](docs/main_window.png)

## What is this?

AGSoft Kandinsky Image SR Upscale wraps the Kandinsky ImageSR 2.0 neural network into a fast native
C++17 engine (DirectX 11 + Dear ImGui + GGML CUDA). All inference runs directly on your NVIDIA GPU
with FlashAttention and FP16 Tensor Cores. The app is fully self-contained: all required DLLs
(including CUDA runtime and VC++ runtime) are bundled — only an up-to-date NVIDIA driver is needed.

Use it to:
- enlarge and restore old, small or compressed photos with realistic detail;
- upscale AI-generated images (Stable Diffusion, Flux, Kandinsky);
- prepare images for print and large displays;
- batch-process entire folders of images.

## Key Features

**Engine**
- Pure C++17 + GGML CUDA: FlashAttention (`ggml_flash_attn_ext`), FP16 Tensor Cores, one-step
  diffusion — a single neural pass per tile.
- Both weight formats: `bf16` (9.06 GB) and `int8_convrot` (5.14 GB) with multi-threaded Radix-4
  Regular Hadamard dequantization. INT8 saves download size and disk space; both formats execute
  in FP16 and use the same VRAM.
- 16-channel Flux VAE (`ae.sft`), content validation on load (wrong files are rejected with a warning).

**Upscaling**
- Scale modes: `2x`, `4x`, `2x+2x` (two 2x passes, 4x total), `4x->2x` (a 4x neural pass followed by
  a high-quality downscale to 2x — oversampling for a cleaner, artifact-free 2x result).
- Seamless tiled rendering: tiles up to 1024×1024, 2D Hann-window blending, adjustable overlap —
  very high output resolutions without VRAM overflow. Output sides are aligned to a multiple of 16.

**Control over the result**
- Pre-resize before the network: 6 modes, fit methods, conditions, multiple-of-N alignment (Mitchell filter).
- Creativity (0–8), Seed, Denoise, Fidelity blending, Wavelet / AdaIN color matching, unsharp-mask Sharpen.

**Workflow**
- Interactive Before / After viewer: wipe comparison (LMB), wheel zoom (0.1–16×), pan (RMB / MMB), Drag & Drop.
- Batch folder processing: live `Selected / Done / Left` counter, seed auto-increments per file,
  results saved to `output/<folder_name>/` with original filenames.
- Optional auto-save of single results to `output/imageYYYYMMDDHHMMSS.png`.
- Live INFO line: input → output size, mode, `t`, tile count, time, VRAM usage.
- All paths, settings and window geometry persist in `agsoft_upscaler.ini`.
- UI languages: English, Русский, 中文 (简体) — add your own via `languages.ini`.

## UI Reference

### Toolbar
| Button | Action |
|---|---|
| Open Image... | Load a single image (PNG, JPG, WEBP; BMP via drag & drop) |
| Batch Folder... | Pick a folder for batch upscaling (PNG, JPG, JPEG, WEBP, BMP) |
| Save Image... | Save the current result (always written as PNG) |
| Select SR Model... | Pick the Kandinsky SR `.safetensors` (bf16 or int8_convrot) |
| Select VAE... | Pick the Flux VAE (`ae.sft` / `ae.safetensors`) |
| Reset View | Reset zoom, pan and wipe position |
| Language dropdown | Switch the UI language |

### Image Resize (Pre-Upscale)
| Field | Options | Default | Meaning |
|---|---|---|---|
| Resize Mode | none, target_width, target_height, target_both, longest_side, shortest_side | target_both | Which sides to fit; longest/shortest side uses the Target Width value |
| Target Width / Height | pixels | 1024 / 1024 | Target size before the neural network |
| Fit Mode | proportional, stretch, crop | proportional | Used with target_both: keep ratio / stretch / center-crop |
| Condition | always, only_if_larger, only_if_smaller | only_if_larger | When to apply the resize |
| Divisible By | none, 8, 16, 32, 64 | 16 | Align sides to a multiple of N (e.g. 750×750 → 752×752) |

### Kandinsky Image SR Upscale
| Parameter | Range | Default | Meaning |
|---|---|---|---|
| Scale | 2x / 4x / 2x+2x / 4x->2x | 4x | 2x+2x: two 2x passes (4x total, 2nd pass uses seed+1). 4x->2x: 4x pass, then downscale to 2x (oversampled quality) |
| Creativity | 0–8, step 0.25 | 4.00 | Generative detail strength; maps to the diffusion step `t` (2x: 0.07–0.30, 4x: 0.17–0.38). Lower preserves fine text and original details; higher adds more micro-details. Fractional values blend two predictions |
| Seed | integer | 42 | Same seed + settings = reproducible result. Batch: seed + file index |
| Denoise | 0–1, step 0.05 | 0.20 | Denoising and texture refinement strength (0 = off, 0.20 recommended) |
| Fidelity | 0–1, step 0.05 | 0.00 | Blend with the original: 0 = 100% neural output, 1 = original image |
| Color Fix | none / wavelet / adain | none | Match colors to the source: wavelet keeps SR details and takes colors from the original; adain transfers per-channel mean/std |
| Sharpen | 0–2, step 0.05 | 0.20 | Unsharp-mask sharpening on top of the neural output |
| Overlap | 0.05–0.75, step 0.05 | 0.25 | Tile overlap (0.25 = 25%). Higher = fewer seams, more tiles, slower |
| Auto-save to output/ | on/off | off | Save each finished single upscale automatically |

### Viewer
**LMB** — Before/After wipe · **Wheel** — zoom (0.1–16×) · **RMB / MMB** — pan.

## Installation

### 1. Application
Download `AGSoftUpscaler_v1.0.0_win64.zip` from the
[Releases page](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
and extract it to any folder. No installer, no CUDA Toolkit, no VC++ Redistributable — everything is bundled.

### 2. Models
| File | Size | Purpose |
|---|---|---|
| [kandinsky_image_sr_2.0_bf16.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 9.06 GB | SR model, original BF16 weights |
| [kandinsky_image_sr_2.0_int8_convrot.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 5.14 GB | SR model, INT8 ConvRot — smaller download, quality close to BF16, same VRAM |
| [ae.sft](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/vae) | 335 MB | 16-channel Flux VAE — required |

You need **one** SR model (either format) **plus** the VAE.

### 3. Where to put the models
- **Option A — clean setup:** create a `Models` folder next to `AGSoftUpscaler.exe` and place the files there.
- **Option B — already use ComfyUI:** no need to copy or duplicate anything. On first launch simply
  select the files you already have in your ComfyUI `models/diffusion_models/...` and `models/vae/`
  folders — the application remembers their paths automatically.

### 4. First launch
Run `AGSoftUpscaler.exe`, click **Select SR Model...** and **Select VAE...**. Green status lines confirm
loading: `OK: Kandinsky SR [BF16, 757 tensors]` and `OK: FLUX/SD VAE [FP32, 244 tensors]`.
A wrong file is rejected with a `WARNING`.

## Usage

### Single image
1. Drag & drop a photo onto the window (or click **Open Image...**).
2. Adjust Pre-Resize if needed — defaults are fine for most images.
3. Choose the Scale and settings, or keep the defaults.
4. Press **RUN UPSCALE**. The INFO line shows sizes, `t`, tiles, time and VRAM, e.g.
   `752x752 -> 3008x3008 | 4x | t=0.244 | tiles=16 | 31.2s | VRAM 10.7GB`.
5. Compare: wipe with LMB, zoom with the wheel, pan with RMB.
6. Click **Save Image...**, or enable **Auto-save to output/** beforehand.

### Batch folder
1. Click **Batch Folder...** and pick a folder with images (PNG, JPG, JPEG, WEBP, BMP).
2. Set the parameters — they apply to every file; the seed increments automatically per file.
3. Press **RUN UPSCALE** and watch the live `Selected / Done / Left` counter.
4. Results are saved as PNG to `output/<folder_name>/` next to the exe, keeping original filenames.

> Saving is always lossless PNG — even if you type `.jpg` in the save dialog.

## Before / After

Examples produced with the same Kandinsky ImageSR 2.0 model (bf16, creativity 4), courtesy of
[PedroMarinhoDev/Kandinsky-SR-ComfyUI](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) (MIT).
In each comparison the source is enlarged with bicubic to the output size.

![Face and skin details, x4](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/freckles.webp)
<sub>896×1200 → 3584×4800 (x4): eyelashes and skin texture.</sub>

![Fine label text, x4](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/perfume.webp)
<sub>1024×768 → 4096×3072 (x4): small print on the label stays readable.</sub>

![Fabric texture, x4](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/knit.webp)
<sub>1080×1480 → 4320×5920 (x4): knit stitches reconstructed.</sub>

**App performance** (RTX 5080 16 GB, BF16, 4x, creativity 4, overlap 0.25):

| Input | Output | Tiles | Time | VRAM |
|---|---|---|---|---|
| 384×280 | 1536×1120 | 4 | 7.2 s | 10.7 GB |
| 752×752 | 3008×3008 | 16 | 31.2 s | 10.7 GB |

## System Requirements
- **OS:** Windows 10 / 11 (x64)
- **GPU:** NVIDIA with CUDA support, **12 GB+ VRAM recommended** (a 4x BF16 run uses ~10.7 GB;
  INT8 ConvRot uses the same VRAM). Tested on **GeForce RTX 5080 16 GB**
- **RAM:** 16 GB+ recommended (tested with 64 GB DDR5)
- **Drivers:** up-to-date NVIDIA Game Ready / Studio driver
- AMD / Intel GPUs are not supported

## Troubleshooting
- **`VRAM allocation failed (OOM)`:** close other GPU-heavy applications; use a smaller Pre-Resize
  target. Note: switching to int8_convrot reduces disk size, not VRAM.
- **`WARNING: Not a Kandinsky SR model / Not a valid VAE`:** you selected the wrong file — SR needs
  the Kandinsky `.safetensors`, VAE needs `ae.sft`.
- **Reset settings:** close the app and delete `agsoft_upscaler.ini`. To reset languages, delete
  `languages.ini` (recreated on next launch).
- **Diagnostics:** errors are logged to `crash.log` next to the exe.

## Adding a Custom Language
On first launch the app creates `languages.ini` next to the executable. Open it in any UTF-8 editor,
copy the `[en]` section, rename it (e.g. `[de]`), set `_name=Deutsch` and translate the values.
The new language appears in the top-right dropdown on the next launch.

## License
The application binaries and documentation are released under the **MIT License** (see `LICENSE`).
The source code is not published; this repository hosts documentation, screenshots and ready-to-run builds.
Model weights are downloaded separately: Kandinsky ImageSR 2.0 — MIT (© kandinskylab),
Flux VAE from FLUX.1-schnell — Apache-2.0 (© Black Forest Labs). Third-party notices are in `LICENSE`.

## Acknowledgments

## 💖 Support the Project

The application is **completely free**. If it saved you time or helped your projects,
you can support future updates:

- ☕ [Send a Tip (USD / Global Cards)](https://app.lava.top/products/2efe8e50-986b-4e56-8cde-7cd244e12a5a/c66fa672-a206-433d-83b9-04632e91b699?currency=USD)
- 💖 [Monthly Subscription (Lava.top)](https://app.lava.top/agsoft)
- ✈️ [Telegram Channel](https://t.me/prompt_by_art)

---
Special thanks to the [Kandinsky Lab](https://huggingface.co/kandinskylab) team for
[Kandinsky ImageSR 2.0](https://github.com/kandinskylab/kandinsky-image-sr), to the developers of
GGML, stable-diffusion.cpp and Dear ImGui, and to
[PedroMarinhoDev](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) for the comparison examples.

## Author
**Art-xmaster** — [GitHub](https://github.com/Art-xmaster) ·
[comfyui-AGSoft](https://github.com/Art-xmaster/comfyui-AGSoft) ·
Telegram: [SD_Prompt_by_Art](https://t.me/prompt_by_art)