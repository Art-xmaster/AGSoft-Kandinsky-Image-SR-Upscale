# ✨ AGSoft Kandinsky Image SR Upscale

**English** | [Русский](README_RU.md)

[![Release](https://img.shields.io/github/v/release/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale?label=release)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/total)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue)
![GPU](https://img.shields.io/badge/GPU-NVIDIA%20CUDA-76B900)
![License](https://img.shields.io/badge/license-MIT-green)

**Standalone native Windows application for AI image upscaling and restoration powered by
[Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) (one-step diffusion
super-resolution) and the 16-channel Flux VAE. No Python, no PyTorch, no ComfyUI, no CUDA Toolkit —
download, extract, run. Now runs on 8 GB GPUs.**

![Main window](docs/main_window.png)

## What is this?

AGSoft Kandinsky Image SR Upscale wraps the Kandinsky ImageSR 2.0 neural network into a fast native
C++17 engine (DirectX 11 + Dear ImGui + GGML CUDA). All inference runs on your NVIDIA GPU with
FlashAttention and FP16 Tensor Cores. The app is fully self-contained — all DLLs (CUDA runtime,
VC++ runtime, libwebp) are bundled; only an up-to-date NVIDIA driver is needed.

Use it to:
- enlarge and restore old, small or compressed photos with realistic detail;
- upscale AI-generated images (Stable Diffusion, Flux, Kandinsky);
- prepare images for print and large displays;
- batch-process entire folders of images.

## Key Features

**Engine**
- Pure C++17 + GGML CUDA: FlashAttention (`ggml_flash_attn_ext`), FP16 Tensor Cores, one-step diffusion.
- **INT8 weights stored as Q8_0 in VRAM** (~half the memory of F16, ~30% faster). The checkbox
  auto-enables for `int8_convrot` files and also works with BF16 (quantizes on load).
- Both formats: `bf16` (9.06 GB) and `int8_convrot` (5.14 GB, multi-threaded Radix-4 Hadamard dequant).
- 16-channel Flux VAE with **tiled encode/decode** and chunked mid-attention (no ~1 GB matrix).
- Model content validation on load; wrong files rejected with a warning.

**Upscaling**
- Scale modes: `2x`, `4x`, `2x+2x` (two 2x passes, 4x total), `4x->2x` (4x pass downscaled to a clean
  oversampled 2x).
- Seamless tiled rendering: tiles up to 1024×1024, 2D Hann-window blending, adjustable overlap.
  Output sides aligned to a multiple of 16.
- **VAE Tile**: Auto / 1024 / 768 / 512 / 256 — trade fine detail for VRAM.

**Control over the result**
- Pre-resize: 6 modes, fit methods, conditions, multiple-of-N alignment (Mitchell filter).
- Creativity (0–8), Seed, **Variation (seed)**, Fidelity, Wavelet/AdaIN Color Fix, Sharpen with
  **Unsharp / Edge-aware** methods, Overlap.
- Fidelity / Color Fix / Sharpen are recomputed on the CPU instantly — no neural re-run.

**Workflow**
- Before / After viewer: drag the divider to compare, **click to toggle Fit / 100%**, wheel zoom
  (0.1–16×), pan (RMB/MMB), hold **B** to see the original.
- **Hotkeys**: Ctrl+O open, Ctrl+Shift+O batch, Ctrl+S save, Ctrl+Enter run, Esc stop,
  Ctrl+C copy result to clipboard, Ctrl+V paste image.
- Drag & Drop: a file loads it; several files or a folder start a batch.
- **STOP / continue**: cancel at a tile boundary; finished tiles stay in RAM and the button shows
  `continue N` to resume with the same image and settings.
- Batch folders: live `Selected / Done / Left` counter, seed auto-increments per file.
- **Output settings**: save to program `output/`, next to the original, or a custom folder;
  PNG / JPEG / WebP, quality 1–100, filename suffix, never-overwrite (`_2, _3…`).
- **Download models** button: fetch weights from Hugging Face into `models/` next to the exe,
  with progress, cancel and resume; the finished file is auto-selected.
- **Free VRAM** button unloads models without closing the app; changing a model frees memory at once.
- **Open Log** button; detailed `agsoft_log.txt` with crash capture.
- Live INFO line: sizes, mode, `t`, tiles, time, **peak VRAM**, weights mode, VAE tile.
- Settings and window geometry persist in `agsoft_upscaler.ini`.
- UI languages: English, Русский, 中文 (简体) — add your own via `languages.ini`.

## UI Reference

### Toolbar
| Button | Hotkey | Action |
|---|---|---|
| Open Image... | Ctrl+O | Load a single image |
| Batch Folder... | Ctrl+Shift+O | Pick a folder for batch upscaling |
| Save Image... | Ctrl+S | Save the current result (PNG / JPEG / WebP by extension) |
| Select SR Model... | — | Pick the Kandinsky SR `.safetensors` |
| Select VAE... | — | Pick the Flux VAE (`ae.sft` / `ae.safetensors`) |
| Reset View | — | Reset zoom, pan and divider |
| Open Log | — | Open `agsoft_log.txt` |
| Free VRAM | — | Unload models from video memory |
| Language dropdown | — | Switch the UI language |

### Image Resize (Pre-Upscale)
| Field | Options | Default | Meaning |
|---|---|---|---|
| Resize Mode | none, target_width, target_height, target_both, longest_side, shortest_side | target_both | Which sides to fit; longest/shortest uses Target Width |
| Target Width / Height | pixels | 1024 / 1024 | Target size before the network |
| Fit Mode | proportional, stretch, crop | proportional | Used with target_both |
| Condition | always, only_if_larger, only_if_smaller | only_if_larger | When to apply the resize |
| Divisible By | none, 8, 16, 32, 64 | 8 | Align sides to a multiple of N |

### Kandinsky Image SR Upscale
| Parameter | Range | Default | Meaning |
|---|---|---|---|
| Scale | 2x / 4x / 2x+2x / 4x->2x | 4x | 2x+2x: two 2x passes (4x total, 2nd uses seed+1). 4x->2x: 4x pass then downscale to 2x |
| Creativity | 0–8, step 0.25 | 4.00 | Generative detail strength → diffusion step `t` (2x: 0.07–0.30, 4x: 0.17–0.38). Lower preserves fine text; higher adds micro-detail |
| Seed | integer | 42 | Reproducible result; batch uses seed + file index |
| Variation (seed) | 0–1, step 0.05 | 0.00 | Seed-driven noise mixed into the latent. **Not a denoiser**: 0 = deterministic, higher = different texture variants |
| Fidelity | 0–1, step 0.05 | 0.00 | Blend with the original: 0 = 100% neural, 1 = original |
| Color Fix | none / wavelet / adain | none | Match colors to the source |
| Sharpen | 0–2, step 0.05 | 0.00 | Post-process sharpening strength |
| Sharpen method | Unsharp / Edge-aware | Unsharp | Unsharp: classic (may halo edges). Edge-aware: bilateral base, sharpens texture without halos |
| Overlap | 0.05–0.75, step 0.05 | 0.25 | Tile overlap; higher = fewer seams, more tiles |
| VAE Tile | Auto / 1024 / 768 / 512 / 256 | 256 | Larger = better fine detail, more VRAM. Auto picks 1024 if it fits, else 256 |
| INT8 weights (Low VRAM) | on/off | on | Keep DiT weights as Q8_0 in VRAM (~half memory) |
| Auto-save | on/off | on | Save each finished result using Output settings |

### Output settings
| Field | Options | Default |
|---|---|---|
| Save to | Program output/ folder · Next to the original · Custom folder | Program output/ |
| Format | PNG / JPEG / WebP | PNG |
| Quality (JPEG/WebP) | 1–100 | 92 |
| Suffix (modes 1–2) | text | `_upscaled` |
| Never overwrite | on/off (`_2, _3…`) | on |

Mode 0 keeps the old behaviour: single runs get a timestamp name, batch keeps original names in
`output/<folder>/`. JPEG has no transparency (alpha composited on white); PNG and WebP keep it.

### Viewer & hotkeys
Drag divider — compare · Click — Fit/100% · Wheel — zoom · RMB/MMB — pan · **B** (hold) — before ·
Ctrl+C — copy result · Ctrl+V — paste image · Esc — STOP.

## Installation

### 1. Application
Download `AGSoftUpscaler_v1.1.0_win64.zip` from the
[Releases page](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
and extract it to any folder. No installer, no CUDA Toolkit, no VC++ Redistributable.

### 2. Models
| File | Size | Purpose |
|---|---|---|
| [kandinsky_image_sr_2.0_bf16.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 9.06 GB | SR model, original BF16 weights |
| [kandinsky_image_sr_2.0_int8_convrot.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 5.14 GB | SR model, INT8 ConvRot — recommended, smaller download |
| [ae.sft](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/vae) | 335 MB | 16-channel Flux VAE — required |

You need **one** SR model (either format) **plus** the VAE.

### 3. Where to put the models — three options
- **Download models button** (easiest): in the app, click **Download models...**, pick INT8 or BF16
  and the VAE. Files download into `models\diffusion_models\` and `models\vae\` next to the exe,
  with progress, cancel and resume (`.part`). The finished file is selected automatically.
- **Manual folder**: place the files into `models\diffusion_models\` and `models\vae\` next to the
  exe — the app finds them on startup.
- **ComfyUI users**: no copying needed — select your existing ComfyUI model files on first launch;
  paths are remembered.

### 4. First launch
Run `AGSoftUpscaler.exe`, select both models. Green status lines confirm loading, e.g.
`OK: Kandinsky SR [INT8_CONVROT, 1357 tensors]`, `OK: FLUX/SD VAE [FP32, 244 tensors]`, and the line
`Weights in VRAM: Q8_0 / INT8 (~5 GB)`. A wrong file is rejected with a `WARNING`.

## Usage

### Single image
1. Drag & drop a photo (or Ctrl+O). Adjust Pre-Resize if needed.
2. Choose Scale and settings, or keep the defaults.
3. Press **RUN UPSCALE** (Ctrl+Enter). The INFO line shows sizes, `t`, tiles, time and peak VRAM, e.g.
   `1024x1024 -> 4096x4096 | 4x | t=0.244 | tiles=25 | 51.0s | VRAM peak 6.8GB | w=INT8 | vae=256px`.
4. Compare: drag the divider, click for 100%, hold B for the original.
5. Save with Ctrl+S, or let Auto-save write it using Output settings.
6. Press **STOP** (Esc) to cancel; finished tiles are kept and the button becomes `continue N`.

### Batch folder
1. Drop a folder onto the window, or Ctrl+Shift+O, or **Batch Folder...**.
2. Set parameters — they apply to every file; the seed increments per file.
3. Press RUN UPSCALE; watch `Selected / Done / Left`. STOP cancels the batch.
4. Results are saved according to Output settings (by default `output/<folder>/`, original names).

## Before / After

Examples produced with the same Kandinsky ImageSR 2.0 model (bf16, creativity 4), courtesy of
[PedroMarinhoDev/Kandinsky-SR-ComfyUI](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) (MIT).
In each comparison the source is enlarged with bicubic to the output size.

![Face and skin, x4](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/freckles.webp)
<sub>896×1200 → 3584×4800 (x4): eyelashes and skin texture.</sub>

![Fine label text, x4](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/perfume.webp)
<sub>1024×768 → 4096×3072 (x4): small print stays readable.</sub>

![Fabric texture, x4](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/knit.webp)
<sub>1080×1480 → 4320×5920 (x4): knit stitches reconstructed.</sub>

**Performance** (RTX 5080 16 GB, 752×752 → 3008×3008, 4x, 16 tiles, creativity 4, overlap 0.25):

| Mode | Time | Peak VRAM |
|---|---|---|
| v1.0.0 (F16 weights) | 31.2 s | 15.9 GB |
| INT8 + VAE tile 1024 | 22.0 s | 14.7 GB |
| INT8 + VAE tile 256 (default) | 22.0 s | 6.8 GB |
| INT8 + VAE tile 512 | 30.6 s | 8.3 GB |
| INT8 + VAE tile 768 | 33.0 s | 11.0 GB |

Tile 1024 gives the best fine detail; tile 256 is almost as fast at half the memory (slightly weaker
micro-detail) and fits 8 GB cards. 512/768 are slower than both due to overlap.

## System Requirements
- **OS:** Windows 10 / 11 (x64)
- **GPU:** NVIDIA RTX 20 / 30 / 40 / 50 series or GTX 16xx (CUDA sm_75/86/89/120).
  **GTX 10xx and older are not supported.** AMD / Intel GPUs are not supported.
- **VRAM:** 8 GB minimum with INT8 weights + VAE tile 256 (default, ~6.8 GB peak);
  16 GB recommended for BF16 weights or VAE tile 1024 (max quality).
- **CPU:** AVX2-capable (Intel Haswell 2013+ / AMD Excavator+). AVX-512 not required.
- **RAM:** 16 GB+ recommended (tested with 64 GB DDR5)
- **Drivers:** up-to-date NVIDIA Game Ready / Studio driver
- Tested on **RTX 5080 16 GB + Ryzen 9 9900X3D + 64 GB DDR5**

## Troubleshooting
- **Low VRAM:** the app warns and continues (the driver may spill to system RAM — slower). Use INT8
  weights and VAE tile 256, or lower the Pre-Resize target. It only refuses to start if CUDA itself
  cannot initialize.
- **`WARNING: Not a Kandinsky SR model / Not a valid VAE`:** wrong file selected.
- **Diagnostics:** click **Open Log** and send `agsoft_log.txt` (previous session: `agsoft_log_prev.txt`).
  Crashes are captured with exception code, address, module and stack.
- **Reset settings:** close the app and delete `agsoft_upscaler.ini`. To refresh UI strings, delete
  `languages.ini` (recreated on next launch).

## Upgrading from v1.0.0
- Your `agsoft_upscaler.ini` is kept. The old `denoise` key is now shown as **Variation (seed)**;
  its value is preserved. New defaults (INT8 on, VAE tile 256, variation 0.00, sharpen 0.00,
  divisible 8, auto-save on) apply to a fresh install; existing values are not overwritten.
- If you keep an old `languages.ini`, delete it once so all new strings are regenerated.
- The new `[Output]` section defaults to: program `output/`, PNG, quality 92, suffix `_upscaled`,
  never-overwrite on.

## Adding a Custom Language
On first launch the app creates `languages.ini` next to the executable. Open it in any UTF-8 editor,
copy the `[en]` section, rename it (e.g. `[de]`), set `_name=Deutsch` and translate the values.
The new language appears in the top-right dropdown on the next launch.

## 💖 Support the Project

The application is **completely free**. If it saved you time or helped your projects,
you can support future updates:

- ☕ [Send a Tip (USD / Global Cards)](https://app.lava.top/products/2efe8e50-986b-4e56-8cde-7cd244e12a5a/c66fa672-a206-433d-83b9-04632e91b699?currency=USD)
- 💖 [Monthly Subscription (Lava.top)](https://app.lava.top/agsoft)
- ✈️ [Telegram Channel](https://t.me/prompt_by_art)

## License
The application binaries and documentation are released under the **MIT License** (see `LICENSE`).
The source code is not published; this repository hosts documentation, screenshots and ready-to-run builds.
Model weights are downloaded separately: Kandinsky ImageSR 2.0 — MIT (© kandinskylab),
Flux VAE from FLUX.1-schnell — Apache-2.0 (© Black Forest Labs). libwebp — BSD. Third-party notices in `LICENSE`.

## Acknowledgments
Special thanks to the [Kandinsky Lab](https://huggingface.co/kandinskylab) team for
[Kandinsky ImageSR 2.0](https://github.com/kandinskylab/kandinsky-image-sr), to the developers of
GGML, stable-diffusion.cpp, Dear ImGui and libwebp, and to
[PedroMarinhoDev](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) for the comparison examples.

## Author
**Art-xmaster** — [GitHub](https://github.com/Art-xmaster) ·
[comfyui-AGSoft](https://github.com/Art-xmaster/comfyui-AGSoft) ·
Telegram: [SD_Prompt_by_Art](https://t.me/prompt_by_art)