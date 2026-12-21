# ✨ AGSoft Kandinsky Image SR Upscale

**English** | [Русский](README_RU.md)

[![Release](https://img.shields.io/github/v/release/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale?label=release)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/total)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue)
![GPU](https://img.shields.io/badge/GPU-NVIDIA%20CUDA-76B900)
![License](https://img.shields.io/badge/license-MIT-green)

**Standalone native Windows application for AI image upscaling, restoration and editing powered by
[Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) (one-step diffusion
super-resolution) and the 16-channel Flux VAE. No Python, no PyTorch, no ComfyUI, no CUDA Toolkit —
download, extract, run. Runs on 8 GB GPUs.**

![Main window](docs/main_window.png?v=120)

## What is this?

AGSoft Kandinsky Image SR Upscale wraps the Kandinsky ImageSR 2.0 neural network into a fast native
C++17 engine (DirectX 11 + Dear ImGui + GGML CUDA), plus a full CPU photo-editing panel and a batch
queue. All inference runs on your NVIDIA GPU with FlashAttention and FP16 Tensor Cores; editing is
instant on the CPU. The app is fully self-contained — all DLLs are bundled; only an up-to-date NVIDIA
driver is needed.

Use it to:
- enlarge and restore old, small or compressed photos with realistic detail;
- upscale AI-generated images (Stable Diffusion, Flux, Kandinsky);
- color-grade and finish results like in a photo editor (curves, OkLab, LUT, Lift/Gamma/Gain);
- batch-process whole folders with a live queue;
- keep full reproducibility: every PNG stores the exact settings used.

## Key Features

**Engine**
- Pure C++17 + GGML CUDA: FlashAttention (`ggml_flash_attn_ext`), FP16 Tensor Cores, one-step diffusion.
- INT8 weights stored as **Q8_0 in VRAM** (~half the memory of F16). Auto-enabled for `int8_convrot`,
  also works with BF16. **Q8 disk cache**: quantize once, then load in ~1 s instead of 12–16 s.
- Both formats: `bf16` (9.06 GB) and `int8_convrot` (5.14 GB).
- 16-channel Flux VAE with tiled encode/decode and chunked attention. **VAE Tile**: Auto / 1024 / 768 / 512 / 256.
- Model content validation; wrong files rejected with a warning.

**Upscaling**
- Scale modes: `2x`, `4x`, `2x+2x` (two 2x passes, 4x total), `4x->2x` (4x pass downscaled to a clean
  oversampled 2x). Seamless 2D Hann-window tiling, adjustable overlap; output aligned to 16.
- **STOP / continue**: cancel at a tile boundary; finished tiles stay in RAM and the run resumes.
- Pre-run estimate: `N tiles · ~X s · ~Y GB`. Taskbar progress; the PC won't sleep during a run.

**Editing panel (Ctrl+E, result only, instant on CPU)**
- Tone: Exposure EV, Contrast, Gamma.
- Curves: RGB + R/G/B, up to 8 points, monotone PCHIP spline (click add, drag move, RMB delete).
- Color: Temperature, Tint, Saturation, Vibrance.
- OkLab: Lightness, Contrast, Chroma, Hue shift (no hue drift on lightness/contrast).
- Channels: Lift / Gamma / Gain for Master + R/G/B (primary corrector, Resolve-style).
- Detail: Clarity, Dehaze, Sharpen (Unsharp / Edge-aware).
- Match to source: Color Fix (none / wavelet / adain), Fidelity.
- LUT: any 3D `.cube` (2–256) with strength.
- Geometry: rotate 0/90/180/270, flip H/V — lossless.
- Presets: Neutral, Warm photo, Cool, Punch, Soft, Dehaze + 3 user slots. Histogram + clipped % readout.
- "Apply to batch" toggle. Reset all also clears sharpen / fidelity / color fix / curves.

**Queue & reproducibility**
- Queue (Ctrl+Q): per-file status (pending / running / done / failed / skipped), output size and time;
  add files/folders during a run; remove selected / clear finished / clear all.
- **Parameters inside PNG**: a `tEXt` record stores all settings (incl. curves), model names and a
  source fingerprint. Opening such a PNG restores its settings; the queue skips already-done files.
- **EXIF / XMP** copied from the source into PNG / JPEG results.
- Batch: per-file settings snapshot and per-folder output (results never mix); seed increments per file.

**Workflow**
- Before / After viewer: drag divider, click toggles Fit / 100%, wheel zoom (0.1–16×), pan (RMB/MMB),
  hold **B** for the original. Drag & Drop: file loads, several files / a folder start the queue.
- **Save** overwrites the last run's file; **Save As** (Ctrl+Shift+S) always asks; `*` = unsaved edits.
- Output settings: program `output/`, next to original, or a custom folder; PNG / JPEG / WebP;
  quality 1–100; PNG compression 0–9; suffix; never-overwrite (`_2, _3…`). PNG/WebP keep transparency.
- Clipboard: Ctrl+C copies the result, Ctrl+V pastes an image.
- **Download models** button (Hugging Face → `models/`, resume `.part`, auto-select); **Free VRAM**;
  **Open Log**. If the app folder is read-only, data goes to `%APPDATA%\AGSoftUpscaler`.
- Live INFO footer: sizes, mode, `t`, tiles, time, peak VRAM, weights mode, VAE tile.
- Settings persist in `agsoft_upscaler.ini`; UI languages EN / RU / 中文 + custom via `languages.ini`.

## Hotkeys
Ctrl+O open · Ctrl+Shift+O folder · Ctrl+S save · Ctrl+Shift+S save as · Ctrl+Enter run · Esc stop ·
Ctrl+C copy · Ctrl+V paste · Ctrl+E editing panel · Ctrl+Q queue · B (hold) before.

## Installation

### 1. Application
Download `AGSoftUpscaler_v1.2.0_win64.zip` from the
[Releases page](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
and extract it to any folder. No installer, no CUDA Toolkit, no VC++ Redistributable.

### 2. Models
| File | Size | Purpose |
|---|---|---|
| [kandinsky_image_sr_2.0_int8_convrot.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 5.14 GB | SR model, INT8 — recommended |
| [kandinsky_image_sr_2.0_bf16.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 9.06 GB | SR model, BF16 — max quality |
| [ae.sft](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/vae) | 335 MB | 16-channel Flux VAE — required |

You need **one** SR model **plus** the VAE.

### 3. Where to put the models
- **Download models...** button (easiest): pick INT8 or BF16 + VAE; files download into
  `models\diffusion_models\` and `models\vae\` next to the exe and are auto-selected.
- **Manual**: place files into those folders — found on startup.
- **ComfyUI users**: select your existing ComfyUI model files; paths are remembered.

### 4. First launch
Run `AGSoftUpscaler.exe`, select both models. Green status confirms loading
(`OK: Kandinsky SR [INT8_CONVROT, 1357 tensors]`, `OK: FLUX/SD VAE [FP32, 244 tensors]`) and
`Weights in VRAM: Q8_0 / INT8 (~5 GB)`.

## Usage
1. Drop a photo (or Ctrl+O). Adjust Pre-Resize if needed.
2. Choose Scale / settings, or keep defaults. Press **RUN UPSCALE** (Ctrl+Enter).
3. Compare (divider / click / B). Fine-tune in the editing panel (Ctrl+E) — instant, no re-run.
4. **Save** (Ctrl+S) or let Auto-save write it. For folders use the queue (Ctrl+Q).
5. Re-open a saved PNG to restore its exact settings; the queue skips already-processed files.

## Before / After

Examples by [PedroMarinhoDev/Kandinsky-SR-ComfyUI](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) (MIT),
same model, bf16, creativity 4; source enlarged with bicubic.

![x4 face](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/freckles.webp)
![x4 label text](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/perfume.webp)

**Performance** (RTX 5080 16 GB, 4x, INT8, creativity 4, overlap 0.25):

| Input → Output | Tiles | Time | Peak VRAM |
|---|---|---|---|
| 280×432 → 1120×1728 (VAE 256) | 4 | 5.7 s | 6.8 GB |
| 512×512 → 2048×2048 (VAE 256) | 9 | 12.3 s | 6.8 GB |
| 752×752 → 3008×3008 (VAE 256) | 16 | 22.5 s | 6.9 GB |
| 752×752 → 3008×3008 (VAE 1024) | 16 | 22.0 s | 14.7 GB |

Model load from Q8 disk cache ≈ 1 s. VAE tile 1024 = best fine detail; 256 ≈ same speed at half the
memory (fits 8 GB cards); 512/768 are slower due to overlap.

## System Requirements
- **OS:** Windows 10 / 11 (x64)
- **GPU:** NVIDIA RTX 20 / 30 / 40 / 50 or GTX 16xx (CUDA sm_75/86/89/120). **GTX 10xx and older not supported.** AMD/Intel not supported.
- **VRAM:** 8 GB min (INT8 + VAE 256, ~6.8 GB peak); 16 GB for BF16 or VAE 1024.
- **CPU:** AVX2 (Intel Haswell 2013+ / AMD Excavator+). AVX-512 not required.
- **RAM:** 16 GB+ recommended. **Drivers:** up-to-date NVIDIA.
- Tested on **RTX 5080 16 GB + Ryzen 9 9900X3D + 64 GB DDR5**.

## Troubleshooting
- **Low VRAM:** the app warns and continues (driver may spill to RAM — slower). Use INT8 + VAE 256 or a
  smaller Pre-Resize. It only refuses if CUDA itself cannot start.
- **Wrong file:** `WARNING: Not a Kandinsky SR model / Not a valid VAE`.
- **Diagnostics:** Open Log → send `agsoft_log.txt` (previous session `agsoft_log_prev.txt`). Crashes
  are captured with code, address, module and stack.
- **Reset:** delete `agsoft_upscaler.ini`; delete `languages.ini` to refresh UI strings.
- **Clear Q8 cache:** Output settings → Clear Q8 disk cache.

## Upgrading from v1.1.0
Settings are preserved. Delete an old `languages.ini` once so all new strings load. New `[Edit]` /
`[EditSlot1–3]` sections and `png_level` are created automatically.

## Adding a Custom Language
On first launch the app creates `languages.ini`. Copy the `[en]` section, rename it (e.g. `[de]`),
set `_name=Deutsch`, translate the values; it appears in the top-right dropdown next launch.

## 💖 Support the Project

The application is **completely free**. If it saved you time or helped your projects,
you can support future updates:

- ☕ [Send a Tip (USD / Global Cards)](https://app.lava.top/products/2efe8e50-986b-4e56-8cde-7cd244e12a5a/c66fa672-a206-433d-83b9-04632e91b699?currency=USD)
- 💖 [Monthly Subscription (Lava.top)](https://app.lava.top/agsoft)
- ✈️ [Telegram Channel](https://t.me/prompt_by_art)

## License
Binaries and documentation: **MIT** (see `LICENSE`). Source code is not published. Weights downloaded
separately: Kandinsky ImageSR 2.0 — MIT (© kandinskylab); Flux VAE (FLUX.1-schnell) — Apache-2.0
(© Black Forest Labs); libwebp — BSD. Third-party notices in `LICENSE`.

## Acknowledgments
[Kandinsky Lab](https://huggingface.co/kandinskylab) for
[Kandinsky ImageSR 2.0](https://github.com/kandinskylab/kandinsky-image-sr); developers of GGML,
stable-diffusion.cpp, Dear ImGui and libwebp;
[PedroMarinhoDev](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) for comparison examples.

## Author
**Art-xmaster** — [GitHub](https://github.com/Art-xmaster) ·
[comfyui-AGSoft](https://github.com/Art-xmaster/comfyui-AGSoft) ·
Telegram: [SD_Prompt_by_Art](https://t.me/prompt_by_art)