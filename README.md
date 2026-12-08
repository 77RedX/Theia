# Theia Video Enhancer

**Theia** is a desktop app that makes videos smoother by raising their frame rate with AI. It uses deep-learning **Video Frame Interpolation (VFI)** to create new frames between the existing ones: 24 → 48 FPS, 30 → 60 FPS or 60 → 120 FPS. Everything runs locally, so no video ever leaves your machine.

---

## Features

- **AI frame interpolation**: doubles the frame rate by predicting an intermediate frame between each pair of consecutive frames
- **Three quality presets**: Fast, Balanced and Pro, each backed by its own model
- **Before/after comparison**: shows the original and the enhanced video side by side
- **Scene-cut detection**: doesn't interpolate across hard cuts, which prevents "morphing" artifacts between unrelated shots
- **Static overlay protection**: detects static elements such as subtitles, watermarks and HUDs, and restores them after inference so text stays sharp
- **Audio preserved**: extracts the original audio track and merges it back into the output
- **MP4 and MKV export**
- **GPU acceleration** through ONNX Runtime (TensorRT → CUDA → DirectML), with automatic fallback to CPU
- **Fully local**: no cloud, no uploads

---

## How it works

```
Input video
   │
   ▼
Video reader ──► Frame extractor ──► consecutive frame pairs (A, B)
                                            │
                       Scene-cut detector ──┤  (hard cut → skip interpolation)
                                            ▼
                               ONNX inference engine
       resize (Fast/Balanced only) → RGB → normalize → model → middle frame
                                            │
                     Static overlay restoration (optional)
                                            ▼
Video writer (A, A½, B, B½ …) ──► Audio merge (FFmpeg) ──► Output MP4/MKV
```

**Frame pairs are the unit of processing.** The engine reads the video, feeds each pair of consecutive frames to the selected model, and writes the original frames with the predicted frames in between. The Fast and Balanced models work at a fixed 448×256 input size. For those, the inference engine resizes frames on the way in and scales predictions back to the video's own resolution on the way out. The Pro model accepts dynamic resolutions, so in Pro mode frames are interpolated at their native resolution with no downscaling. Either way, the rest of the pipeline never has to know about model limits.

### Models

| Preset | Model | Architecture |
|---|---|---|
| **Fast** | BasicFlowInterp | Lightweight CNN encoder–decoder that predicts two optical flows and a blending mask, then warps and blends the input frames |
| **Balanced** | PlusFlowInterp | Feature pyramid → multi-scale optical flow → feature warping → residual U-Net refinement |
| **Pro** | ProFlowInterp | Multi-scale flow + ResNet-SE encoder, flow-guided deformable alignment, dual-scale Transformer bottleneck and hierarchical SE decoder; runs at native resolution (see [Pro mode](#pro-mode)) |

Each model ships as a self-contained package in `models/<name>/`:
- `model.onnx`: the exported computation graph
- `model_info.json`: the input/output contract (size, color space, normalization)
- `README.md`: deployment notes

The **model registry** finds and validates these packages automatically. To add a new model, drop in a new folder. No pipeline code needs to change.

### Pro mode

Pro mode (`preset="pro"`) is the maximum-quality setting. It runs **ProFlowInterp** (`ProModel`), the most advanced architecture in the project. Fast and Balanced mostly warp and blend the input frames. Pro adds deformable feature alignment and Transformer-based reasoning on top of optical flow, so it handles large motion, occlusions and fine texture better.

**Architecture:**

1. **ResNet-SE encoder**: residual blocks with Squeeze-and-Excitation channel attention extract features from both frames at 1×, ½, ¼ and ⅛ scale.
2. **Multi-scale optical flow**: estimates bidirectional flow and a blending mask at each scale, from coarse to fine, then warps both input frames toward the middle time step.
3. **Flow-guided deformable alignment**: at every scale, features are warped by the flow and then refined with a deformable convolution (9 learned sampling points per position with attention weights). This corrects areas where optical flow alone is wrong, such as occlusions and motion boundaries. It's written entirely with `grid_sample`, so it exports cleanly to ONNX with no custom operators.
4. **Dual-scale Transformer bottleneck**:
   - cross-attention fuses the two frames' ⅛-scale features
   - global self-attention (6 layers) at ⅛ scale captures scene-wide motion context
   - the result is upsampled, fused with ¼-scale features, and refined with local window self-attention (8×8 windows, 2 layers)
5. **Hierarchical SE decoder**: upsamples back to full resolution using the aligned skip features from both frames. It predicts an RGB residual and a correction to the blending mask.
6. **Final blend**: the warped frames are blended with the refined mask, the residual detail is added, and the output is clamped to [0, 1].

**Training:**
- Pro has its own training script (`pro_train.py`) and loss function (`ProLoss`).
- The loss has three parts: a full-resolution **Charbonnier** reconstruction loss, a **VGG-16 perceptual loss** (weight 0.05) for sharper texture, and **deep supervision** at ½ and ¼ scale (weights 0.3 and 0.15).
- Optimizer and schedule: Adam, learning rate 1e-4, halved at epochs 20 and 27, 30 epochs in total, batch size 12.
- Mixed precision (AMP) with gradient clipping (max norm 1.0), which keeps the Transformer and deformable layers stable.
- Training resumes automatically from the latest checkpoint, and the best checkpoint is chosen by validation PSNR.

**Deployment:**
- Exported to ONNX (opset 17) with two inputs (`img1`, `img3`) and dynamic batch and spatial axes.
- Shipped in `models/pro/`.
- Because the graph accepts any resolution, the engine skips the resize step (`"resize": false` in `model_info.json`) and runs the model on frames at their original size.

**Trade-off:** Pro is the slowest and most memory-hungry preset. A GPU is strongly recommended, especially for 1080p input.

---

## Training & evaluation

### Dataset
The models are trained on **Vimeo-90K (triplet)**. Each sample is three consecutive frames: the model sees frames 1 and 3 and learns to predict frame 2.

| Split | Sequences |
|---|---|
| Train | 46,181 |
| Validation | 5,132 |
| Test (official, untouched) | 3,782 |

The data pipeline:
- **Preprocessing**: every frame is resized to 448×256 once, up front, so the dataloader doesn't do it on the fly.
- **Reproducible split**: a 90/10 train/validation split of the official training list with a fixed seed (42). The official test list is kept separate and never augmented.
- **Moving-text augmentation**: frame interpolation models tend to flicker on text. To counter this, 30% of training sequences (13,927) get synthetic text overlays that move in a straight line across the three frames, so the middle frame stays a correct ground truth.

### Training setup
The models are trained in PyTorch with the Adam optimizer (learning rate 1e-4) and mixed-precision (AMP) training. The current training scripts use Charbonnier reconstruction losses with multi-scale supervision and a multi-step learning-rate schedule. Pro also adds a perceptual loss (see [Pro mode](#pro-mode)). Validation PSNR/SSIM is tracked each epoch. Experiments are logged to **Weights & Biases**: [wandb.ai/theia-vfi/theia-vfi](https://wandb.ai/theia-vfi/theia-vfi).

### Results: Vimeo-90K official test set (3,782 sequences, 448×256)

| Model | PSNR (dB) ↑ | SSIM ↑ |
|---|---|---|
| BasicFlowInterp (Fast) | 30.03 | 0.881 |
| PlusFlowInterp (Balanced) | **35.04** | **0.963** |

Going from the basic model to the Plus architecture gains **+5.01 dB PSNR** and **+0.082 SSIM**.

---

## Getting started

### Requirements
- **Windows 10/11** (DirectML GPU acceleration is Windows-only)
- **Python 3.10+**
- **FFmpeg** on your system `PATH` (needed for audio)
- **Git LFS**: the `.onnx` model files are stored with Git LFS

### Installation
```powershell
git lfs install
git clone https://github.com/77RedX/Theia.git
cd Theia
pip install -r requirements.txt
```

If the `.onnx` files under `models/` are only a few hundred bytes, they're LFS pointer files rather than real models. Run `git lfs pull` to download them.

### Run the app
```powershell
python main.py
```

1. Choose a video on the **Home** screen.
2. In **Settings**, pick the target frame rate (24→48, 30→60, 60→120), a preset (Fast / Balanced / Pro) and the output format (MP4 / MKV).
3. Start processing and follow progress on the **Processing** screen.
4. Check the result on the **Comparison** screen and export it.

### Use the engine from Python
The whole video engine is exposed through one function:

```python
from video_engine import enhance_video, TheiaConfig

config = TheiaConfig(
    preset="balanced",              # "fast" | "balanced" | "pro"
    output_format="mp4",            # "mp4" | "mkv"
    keep_audio=True,
    detect_scene_cuts=True,
    protect_static_overlays=True,
)

enhance_video("input.mp4", "output.mp4", config)
```

Run this from the repo root with `src/` on your Python path.

### Run the tests
```powershell
pytest tests/ -v
```

---

## Project structure

```
Theia/
├── main.py                 # App entry point
├── app.py                  # Main window
├── controllers/            # Links the UI to the video engine
├── screens/                # Home, Processing, Comparison, Settings
├── widgets/  styles/       # UI components and theme
├── workers/                # Background thread for processing
├── src/video_engine/       # Core engine
│   ├── api.py              # enhance_video() — public entry point
│   ├── config.py           # TheiaConfig (immutable settings)
│   ├── processing_pipeline.py
│   ├── video_reader.py / frame_extractor.py / video_writer.py
│   ├── scene_detection.py
│   ├── overlay_restoration.py
│   ├── audio_manager.py    # FFmpeg audio extract/merge
│   ├── model_registry.py   # Discovers models/ packages
│   └── inference/          # ONNX engine, preprocessing
├── models/                 # basic/, plus/, pro/ (ONNX + model_info.json)
├── tests/                  # pytest suite
└── docs/                   # Design notes, reports and journal
```

---

## Packaging

The app can be bundled into a standalone `Theia.exe` with **PyInstaller**. An **Inno Setup** script then builds a single-file Windows installer that installs the app, its models, and Start Menu and Desktop shortcuts.

---

## Limitations & roadmap

- Each pass doubles the frame rate (2×). Higher multipliers aren't supported yet.
- The Fast and Balanced models run at a fixed 448×256 internally, so fine detail in 1080p+ video is limited by that size.
- The benchmark scores are from standard Vimeo-90K content. Measuring text-flicker performance on text-heavy video is still to do.
- Systematic CPU/GPU speed and memory benchmarks across low-, mid- and high-end hardware are in progress.
- Pro model quality metrics are still to be published.

---

## Tech stack

Python · PyTorch · ONNX / ONNX Runtime (DirectML, CUDA, TensorRT) · OpenCV · NumPy · PyQt6 · FFmpeg · Weights & Biases · pytest · PyInstaller · Inno Setup