# ✨ AGSoft Kandinsky Image SR Upscale

**English** | [Русский](README_RU.md)

![release](https://img.shields.io/github/v/release/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale?label=release)
![downloads](https://img.shields.io/github/downloads/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/total)
![platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue)
![GPU](https://img.shields.io/badge/GPU-NVIDIA%20CUDA-76B900)
![license](https://img.shields.io/badge/license-MIT-green)

**Standalone native Windows application for AI image upscaling, restoration and editing powered by
[Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) (one-step diffusion
super-resolution) and the 16-channel Flux VAE. No Python, no PyTorch, no ComfyUI, no CUDA Toolkit —
download, extract, run. Runs on 8 GB GPUs.**

## What's new in v1.3.0

**Interface**
- **Resizable panels.** Drag the dividers between the canvas and the side panels; double-click a
  divider to reset it. Widths are remembered.
- **Interface scale 100–200 %** for high-resolution screens (applied when you release the slider).
- **Canvas-only mode:** `Tab` or the *Full* checkbox hides every panel.
- **Zoom follows the cursor**, with a live readout in the canvas corner (`Fit · %`, `100 %`, `%`).
- **Recent files:** right-click the preview for the last 10 images; left-click the preview to open
  another one.

**Queue**
- The queue is now a **docked panel below the canvas** with a draggable height, remembered between
  sessions. `Ctrl+Q` or the toolbar checkbox shows / hides it.
- **Dropping files no longer starts processing.** Rows appear as *pending*; you start them with
  **RUN UPSCALE** (`Ctrl+Enter`) or **Resume queue**. The run button shows how many are waiting.
- **A single dropped file opens in the preview**, so you can re-run it with different settings as many
  times as you like. **To queue** sends the currently open photo to the queue instead.
- **Drag rows to reorder**, **Retry failed**, per-file settings snapshot, per-folder output.

**Editing**
- **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`) and **Copy / Paste settings** (`Ctrl+Shift+C` / `Ctrl+Shift+V`).
- **Export / Import** the whole look as an `.aglook` file; **name your three user slots**.
- A **Reset** button in every section; **RGB histogram** with per-channel clipping readout.

**Fixes & polish**
- *Save* after a queue run overwrites the file of **that** run, not an older single run.
- Preview, pre-resize and file name stay in sync after queue items; queue items no longer overwrite
  the settings you see in the UI.
- Curves are stored in the PNG record (ver 2). The "already upscaled" check reads only PNG chunk
  headers, so large files are skipped instantly instead of being read in full.
- Non-ASCII paths (Cyrillic, Chinese) no longer break log lines.
- Settings are written once when you release the mouse, not on every frame; the histogram is cached.
- New UI strings are merged into **every** language in `languages.ini` automatically — you no longer
  need to delete it when upgrading.

## Screenshots

![Main window — canvas, docked queue, editing panel](docs/main_window.png)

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
  also works with BF16. **Q8 disk cache**: quantize once, then load in ~1–2 s instead of 12–16 s.
- Both formats: `bf16` (9.06 GB) and `int8_convrot` (5.14 GB).
- 16-channel Flux VAE with tiled encode/decode and chunked attention. **VAE Tile**: Auto / 1024 / 768 / 512 / 256.
- Model content validation; wrong files rejected with a warning.

**Upscaling**
- Scale modes: `2x`, `4x`, `2x+2x` (two 2x passes, 4x total), `4x->2x` (4x pass downscaled to a clean
  oversampled 2x). Seamless 2D Hann-window tiling, adjustable overlap; output aligned to 16.
- **STOP / continue**: cancel at a tile boundary; finished tiles stay in RAM and the run resumes.
- Pre-run estimate: `N tiles · ~X s · ~Y GB`. Taskbar progress; the PC won't sleep during a run.

**Editing panel (`Ctrl+E`, result only, instant on CPU)**
- Tone: Exposure EV, Contrast, Gamma.
- Curves: RGB + R/G/B, up to 8 points, monotone PCHIP spline (click add, drag move, RMB delete).
- Color: Temperature, Tint, Saturation, Vibrance.
- OkLab: Lightness, Contrast, Chroma, Hue shift (no hue drift on lightness/contrast).
- Channels: Lift / Gamma / Gain for Master + R/G/B (primary corrector, Resolve-style).
- Detail: Clarity, Dehaze, Sharpen (Unsharp / Edge-aware).
- Match to source: Color Fix (none / wavelet / adain), Fidelity.
- LUT: any 3D `.cube` (2–256) with strength.
- Geometry: rotate 0/90/180/270, flip H/V — lossless.
- Presets: Neutral, Warm photo, Cool, Punch, Soft, Dehaze + **3 named user slots**.
- **Undo / Redo**, **Copy / Paste settings**, **Export / Import `.aglook`**, per-section **Reset**.
- Luma or **RGB histogram** with clipped-% readout. "Apply to batch" toggle.
- *Reset all* also clears sharpen / fidelity / color fix / curves.

**Queue & reproducibility**
- **Docked queue panel** under the canvas, resizable, `Ctrl+Q` to toggle. Per-file status
  (pending / running / done / failed / skipped), output size and time.
- Drop files or folders — they are queued as *pending*, **nothing runs until you press RUN**.
  Add more while a run is in progress; drag rows to reorder; retry failed; remove selected;
  clear finished / clear all.
- **Parameters inside PNG**: a `tEXt` record stores all settings (incl. curves), model names and a
  source fingerprint. Opening such a PNG restores its settings; the queue skips already-done files.
- **EXIF / XMP** copied from the source into PNG / JPEG results; EXIF orientation honoured on load.
- Batch: per-file settings snapshot and per-folder output (results never mix); seed increments per file.

**Interface**
- Resizable side panels, interface scale 100–200 %, canvas-only mode (`Tab`).
- Before / After viewer: drag divider, click toggles Fit / 100 % at the cursor, wheel zoom
  (0.1–16×) to the cursor, pan (RMB/MMB), hold **B** for the original, live zoom readout.
- Recent files on right-click over the preview; click the preview to open another image.
- UI languages EN / RU / 中文 + custom via `languages.ini`.

**Workflow**
- **Drag & Drop:** one file → preview (re-run it as often as you like); several files or folders →
  queue as pending. **To queue** adds the open photo to the queue.
- **Save** overwrites the last run's file; **Save As** (`Ctrl+Shift+S`) always asks; `*` = unsaved edits.
- Output settings: program `output/`, next to original, or a custom folder; PNG / JPEG / WebP;
  quality 1–100; PNG compression 0–9; suffix; never-overwrite (`_2, _3…`). PNG/WebP keep transparency.
- Input: PNG, JPEG, WebP, TIFF, BMP, GIF, HEIC/AVIF and camera RAW through Windows codecs (WIC),
  plus a built-in WebP decoder and stb fallback.
- Clipboard: `Ctrl+C` copies the result, `Ctrl+V` pastes an image.
- **Download models** button (Hugging Face → `models/`, resume `.part`, auto-select); **Free VRAM**;
  **Open Log**. If the app folder is read-only, data goes to `%APPDATA%\AGSoftUpscaler`.
- Live INFO footer: sizes, mode, `t`, tiles, time, peak VRAM, weights mode, VAE tile.
- Settings persist in `agsoft_upscaler.ini`.

## Hotkeys

`Ctrl+O` open · `Ctrl+Shift+O` add folder to queue · `Ctrl+S` save · `Ctrl+Shift+S` save as ·
`Ctrl+Enter` run (queue if anything is pending) · `Esc` stop · `Ctrl+C` copy result · `Ctrl+V` paste image ·
`Ctrl+Shift+C` copy settings · `Ctrl+Shift+V` paste settings · `Ctrl+Z` undo · `Ctrl+Y` / `Ctrl+Shift+Z` redo ·
`Ctrl+E` editing panel · `Ctrl+Q` queue panel · `Tab` hide panels · `B` (hold) before.

## Installation

### 1. Application
Download `AGSoftUpscaler_v1.3.0_win64.zip` from the
[Releases page](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
and extract it to any folder. No installer, no CUDA Toolkit, no VC++ Redistributable.

**What's in the archive** (~694 MB unpacked; the CUDA cuBLAS libraries are the bulk):

| File | Size | Purpose |
|---|---|---|
| `AGSoftUpscaler.exe` | 185 MB | the application (engine + UI statically linked) |
| `cublasLt64_13.dll` | 458 MB | NVIDIA cuBLASLt (CUDA 13 runtime) |
| `cublas64_13.dll` | 49 MB | NVIDIA cuBLAS (CUDA 13 runtime) |
| `msvcp140.dll`, `vcomp140.dll`, `vcruntime140.dll`, `vcruntime140_1.dll` | ~1 MB | MSVC runtime |
| `LICENSE`, `README.md`, `README_RU.md` | — | license & docs |

`models/`, `output/`, `cache/`, `agsoft_upscaler.ini` and `languages.ini` are created next to the exe
on first use (or in `%APPDATA%\AGSoftUpscaler` if the folder is read-only).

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
(`OK: Kandinsky SR [INT8_CONVROT, 1357 tensors]` or `[BF16, 757 tensors]`,
`OK: FLUX/SD VAE [FP32, 244 tensors]`) and `Weights in VRAM: Q8_0 / INT8 (~5 GB)`.

## Usage

1. Drop a photo (or `Ctrl+O`) — it opens in the preview. Adjust Pre-Resize if needed.
2. Choose Scale / settings, or keep defaults. Press **RUN UPSCALE** (`Ctrl+Enter`).
3. Compare (divider / click / `B`). Fine-tune in the editing panel (`Ctrl+E`) — instant, no re-run.
   Not happy with the result? Change Creativity or Seed and run the same photo again.
4. **Save** (`Ctrl+S`) or let Auto-save write it.
5. For folders: drop them (or *Batch Folder...*) — rows appear in the queue panel as *pending*;
   press **RUN UPSCALE** or **Resume queue** to start. Reorder rows by dragging.
6. Re-open a saved PNG to restore its exact settings; the queue skips already-processed files.

## Before / After

Examples by [PedroMarinhoDev/Kandinsky-SR-ComfyUI](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) (MIT),
same model, bf16, creativity 4; source enlarged with bicubic.

![freckles](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/freckles.webp)
![perfume](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/perfume.webp)

**Performance** (RTX 5080 16 GB, 4x, Q8_0 weights, creativity 4, overlap 0.25).
Time is the upscale pass itself; a queue item adds ~1.5–2 s for decoding and PNG writing.

| Input → Output | VAE tile | Tiles | Time | Peak VRAM |
|---|---|---|---|---|
| 280×432 → 1120×1728 | 256 | 4 | 5.7 s | 6.8 GB |
| 512×512 → 2048×2048 | 256 | 9 | 12.3 s | 6.8 GB |
| 752×752 → 3008×3008 | 256 | 16 | 22.5 s | 6.9 GB |
| 752×752 → 3008×3008 | 1024 | 16 | 22.0 s | 14.7 GB |
| 680×1024 → 2720×4096 | 1024 | 20 | 28.9 s | 15.5 GB |
| 832×1024 → 3328×4096 | 1024 | 20 | 28.1 s | 15.4 GB |
| 1000×720 → 4000×2880 | 1024 | 20 | 28.0 s | 15.4 GB |
| 1016×1024 → 4064×4096 | 1024 | 25 | 34.4 s | 15.5 GB |

Model load from the Q8 disk cache ≈ 1–2 s. VAE tile 1024 gives the best fine detail but peaks near
15.5 GB on 4K outputs; 256 runs at almost the same speed at half the memory (fits 8 GB cards);
512/768 are slower due to overlap.

## System Requirements

- **OS:** Windows 10 / 11 (x64)
- **GPU:** NVIDIA RTX 20 / 30 / 40 / 50 or GTX 16xx (CUDA sm_75/86/89/120). **GTX 10xx and older not supported.** AMD/Intel not supported.
- **Driver:** NVIDIA **R580 or newer** — the bundled CUDA 13 runtime needs the R580+ driver branch
  ([CUDA compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/)).
- **VRAM:** 8 GB with INT8/Q8 weights + VAE 256 (measured peak ~6.8 GB). 16 GB for F16 weights or
  VAE 1024 (4K outputs peak ~15.5 GB).
- **CPU:** AVX2 (Intel Haswell 2013+ / AMD Excavator+). AVX-512 not required.
- **RAM:** 16 GB+ recommended.
- Tested on **RTX 5080 16 GB + Ryzen 9 9900X3D + 64 GB DDR5**.

## Troubleshooting

- **Low VRAM:** the app warns and continues (the driver may spill to RAM — slower). Use INT8 + VAE 256
  or a smaller Pre-Resize. It only refuses if CUDA itself cannot start.
- **`CUDA backend init failed` / `Cannot start (see log)`:** update the NVIDIA driver (R580+).
- **Wrong file:** `WARNING: Not a Kandinsky SR model / Not a valid VAE`.
- **Diagnostics:** *Open Log* → send `agsoft_log.txt` (previous session `agsoft_log_prev.txt`). Crashes
  are captured with code, address, module and stack.
- **Reset:** delete `agsoft_upscaler.ini`.
- **Clear Q8 cache:** Output settings → *Clear Q8 disk cache*.

## Upgrading from v1.2.0

Settings are preserved — just replace `AGSoftUpscaler.exe` and the two README files.
**You do not need to delete `languages.ini` any more:** missing keys are merged into every language
automatically, and your own edits are kept. New `[UI]` keys (panel widths, interface scale, queue
height and visibility, slot names, recent files) are created on first exit.

## Adding a Custom Language

On first launch the app creates `languages.ini`. Copy the `[en]` section, rename it (e.g. `[de]`),
set `_name=Deutsch`, translate the values; it appears in the top-right dropdown next launch.
Any key you leave out falls back to the built-in English string.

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
