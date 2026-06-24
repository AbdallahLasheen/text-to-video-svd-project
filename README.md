<div align="center">
  
# 🏛️ Ancient Egypt Cinematic Synthesis
### *Visualizing History through Stable Video Diffusion (SVD)*

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Diffusers-yellow)](https://huggingface.co/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

</div>

---

## 📖 Project Overview

This repository hosts an advanced AI-driven text-to-video generation pipeline utilizing **Stable Video Diffusion (SVD)**. The primary objective is to synthetically reconstruct and visualize the architectural grandeur of the Ancient Egyptian Civilization. By leveraging state-of-the-art generative AI, this project transforms textual and visual conditioning into high-fidelity, coherent, and historically-themed cinematic sequences.

### ✨ Key Features
- **Advanced Image-to-Video Synthesis:** Seamlessly animates static conditioning images (e.g., The Nile, Sphinx, Temples).
- **Custom Noise Scheduling:** Optimized sampling processes for enhanced temporal consistency and video quality.
- **Cinematic Compilation:** Combines multiple generated segments into a fluid 30-second final sequence complete with narration and audio.
- **Performance Evaluation:** Includes comprehensive metric analysis for visual fidelity and prompt adherence.

---

## 📂 Repository Structure

The project is modularly structured to separate the core logic from generated assets:

```text
📦 Selected Project
 ┣ 📜 svd-ancientegypt-final-fixed (2).ipynb   # Core inference & generation notebook
 ┣ 📜 .gitignore                               # Git ignore rules (excludes large binaries)
 ┣ 📜 README.md                                # Project documentation
 ┗ 📂 Outputs                                  # Generated multimedia assets
   ┣ 📂 baseline                               # Initial unoptimized generations
   ┣ 📂 enhanced_A                             # Experiments with hyperparameter tuning
   ┣ 📂 enhanced_B                             # Advanced experimental outputs
   ┣ 📂 Combined                               # Merged video segments
   ┣ 📂 audio                                  # Audio narration segments (.mp3)
   ┗ 📂 Final                                  # Final compiled cinematic video (.mp4) & metrics
```

---

## 🛠️ Methodology & Technology Stack

The pipeline is built upon the Hugging Face `diffusers` library, utilizing the powerful `stable-video-diffusion-img2vid-xt` model to generate multiple frames from a single conditioning image.

* **Core Framework:** PyTorch, Diffusers, Transformers
* **Generative Model:** `stabilityai/stable-video-diffusion-img2vid-xt`
* **Data Processing:** OpenCV, PIL, MoviePy (for cinematic compilation)

---

## 🎥 Visual Results

The project successfully generated a complete 30-second historical documentary snippet. Below is the final rendered cinematic video:

<div align="center">
  <video width="100%" autoplay loop muted controls>
    <source src="https://raw.githubusercontent.com/AbdallahLasheen/text-to-video-svd-project/main/Outputs/Final/Ancient_Egypt_30s_Full.mp4" type="video/mp4">
  </video>
</div>

### Generation Stages:
1. **Conditioning:** High-resolution base images were prepared (e.g., `conditioning_sphinx.png`).
2. **Diffusion Generation:** The SVD model generated 25 frames per sequence with optimized motion buckets.
3. **Post-Processing:** Frames were interpolated and compiled, followed by the integration of AI-generated audio narration.

*(All final videos and evaluation metrics, such as `improvement_bars.png` and `comprehensive_metrics.png`, can be found in the `Outputs/Final/` directory.)*

---

## 🚀 How to Run

1. Clone the repository.
2. Ensure you have a CUDA-capable GPU (VRAM >= 16GB recommended for SVD).
3. Install the required dependencies:
   ```bash
   pip install torch torchvision torchaudio
   pip install diffusers transformers accelerate
   pip install imageio[ffmpeg] moviepy opencv-python
   ```
4. Open and run `svd-ancientegypt-final-fixed (2).ipynb` in Jupyter Notebook or Google Colab.

---
<div align="center">
  <i>Developed for the Advanced Topics in AI Course</i>
</div>
