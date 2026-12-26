# Real-Time Image Synthesis Using Variational Autoencoder (VAE)

A lightweight **PyTorch Variational Autoencoder (VAE)** trained on **CIFAR-10** with a post-generation image enhancement stage, achieving **near real-time (~1–2 ms)** synthetic image generation while balancing visual quality and compute efficiency.

- **Course:** Generative AI (Team C-12, Academic Year 2025–2026)
- **Faculty Guide:** Prof. Satish Chikkamath
- **Institution:** School of ECE, KLE Technological University, Hubballi
- **Documents:** [Final Report (PDF)](./docs/GenAI_VAE_Final_Report.pdf) · [Final Report (DOCX)](./docs/GenAI_VAE_Final_Report.docx) · [Review 1](./docs/GenAI_VAE_Review1.pdf) · [Review 2](./docs/GenAI_VAE_Review2.pdf)

---

## System Workflow
```text
CIFAR-10 Input → Preprocessing → Encoder Network → Latent Space (μ, σ², dim=128)
    → Reparameterization Sampling (z = μ + σ ⊙ ε) → Decoder Network
    → Lightweight Image Enhancement → Enhanced Synthetic Output
```

## Dataset & Training Configuration
| Parameter | Value |
| --- | --- |
| Dataset | CIFAR-10 (60,000 RGB images, 10 classes, `32 × 32`) |
| Train / Test Split | 50,000 training / 10,000 testing |
| Latent Dimension | `128` |
| Epochs | `30` |
| Batch Size | `128` |
| Optimizer | Adam (`lr = 0.001`) |
| Loss Function | Reconstruction Loss + KL Divergence |
| Framework & Hardware | PyTorch on Google Colab (Tesla T4 GPU) |

![CIFAR-10 Dataset Classes](./images/fig_05.jpg)

## Performance Evaluation
| Metric | Value |
| --- | --- |
| **PSNR** | **24.05 dB** |
| **SSIM** | **0.808** |
| **Average Generation Time** | **~1–2 ms** |

## Visual Results
| Training Loss Curve (30 Epochs) | Original vs. VAE Reconstructions |
| --- | --- |
| ![VAE Training Loss](./images/fig_01.jpg) | ![Original vs Reconstructed CIFAR-10](./images/fig_06.jpg) |

| Pure VAE vs. Enhanced VAE Samples (with Inference Time) | Detailed Sample (`1.08 ms` vs `1.24 ms`) |
| --- | --- |
| ![Enhanced VAE Comparison Grid](./images/fig_02.jpg) | ![Pure vs Enhanced VAE Single Sample](./images/fig_08.jpg) |

## Future Scope
- Higher-resolution synthesis datasets
- Advanced VAE variants ($\beta$-VAE, NVAE) for disentangled and hierarchical latent spaces
- Hybrid VAE-GAN and diffusion-based refinement for sharper outputs

## Repository Structure
```text
├── docs/
│   ├── GenAI_VAE_Final_Report.pdf
│   ├── GenAI_VAE_Final_Report.docx
│   ├── GenAI_VAE_Review1.pdf
│   └── GenAI_VAE_Review2.pdf
├── images/
│   └── ... (CIFAR-10 grid, loss curve, reconstructions & enhancement comparisons)
└── README.md
```

## Team Members (Team C-12)
| Name | USN |
| --- | --- |
| R Prerana | 01FE23BEC157 |
| Gouri V Kunchanur | 01FE23BEC128 |
| Pavankumar | 01FE23BEC156 |
