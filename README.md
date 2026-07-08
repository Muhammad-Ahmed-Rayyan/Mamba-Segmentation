<div align="center">

# 🐍 Mamba-Segmentation

*Experiments in Mamba-Based Architectures for Pediatric Hippocampus Segmentation from Low-Field MRI*

![last commit](https://img.shields.io/github/last-commit/Muhammad-Ahmed-Rayyan/Mamba-Segmentation)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![language count](https://img.shields.io/github/languages/count/Muhammad-Ahmed-Rayyan/Mamba-Segmentation)
![status](https://img.shields.io/badge/status-exploratory-yellow)

<br>

Built with the tools and technologies:

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Mamba](https://img.shields.io/badge/Mamba--SSM-blueviolet?style=for-the-badge&logo=openverse&logoColor=white)
![NIfTI](https://img.shields.io/badge/NIfTI%20MRI%20Images-8ac926?style=for-the-badge)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

</div>

## Overview

This repo documents early experiments attempting to apply **Mamba-based (state-space model) architectures** to **hippocampus segmentation** from the same **low-field pediatric brain MRI** dataset used in my [nnUNet-Low-Field-MRI-Segmentation](https://github.com/Muhammad-Ahmed-Rayyan/nnUNet-Low-Field-MRI-Segmentation) project (MICCAI LISA 2024 Challenge data).

Two different Mamba-based segmentation architectures were explored:
- **[SegMamba](https://github.com/ge-xing/SegMamba)** — a 3D Mamba-based segmentation network.
- **[VM-UNet](https://github.com/JCruan519/VM-UNet)** — a Mamba-based U-Net variant.

> ⚠️ **Status: Exploratory / Not Yet Working**
> Both notebooks document environment setup and dependency debugging for getting these architectures running on Google Colab. Neither run reached a successful training pass — both failed at the CUDA kernel / selective-scan compilation stage. There are currently **no trained models, predictions, or evaluation metrics** in this repo. This is being shared as an honest record of the work attempted so far, with the intent to revisit and fix the environment issues in the future.

---

## 📁 Repo Contents

| Notebook | Architecture / Repo Used | What It Covers |
|----------|---------------------------|-----------------|
| `SegMamba_Attempt.ipynb` | [SegMamba](https://github.com/ge-xing/SegMamba) (`ge-xing/SegMamba`) | Drive mount, PyTorch/CUDA setup, cloning SegMamba, compiling `causal-conv1d`, preprocessing script, YAML model config, LISA train/val split generation, training attempt |
| `VM-UNet_Attempt.ipynb` | [VM-UNet](https://github.com/JCruan519/VM-UNet) (`JCruan519/VM-UNet`) | Drive mount, dependency install, cloning VM-UNet, writing custom `train.py` / `dataset.py` / config files, Mamba kernel install attempt, training attempt |

*(Filenames above reflect the architecture each notebook actually uses — adjust this table if you rename the files differently.)*

---

## 🧾 Dataset Details

Same source dataset as the nnUNet project:
- Name: LISA
- Description: Low-field hippocampus segmentation
- Source/Reference: MICCAI LISA 2024
- Modality: MRI
- Classes:
  - 0 → background
  - 1 → hippocampus

---

## ⚠️ Issues Encountered

Both notebooks hit blockers in the CUDA/Mamba kernel setup step, which prevented training from completing:

**SegMamba attempt:**
- `causal-conv1d` compiled via `setup.py install`, but importing `selective_scan_cuda` afterward failed with:
  ```
  ImportError: libc10.so: cannot open shared object file: No such file or directory
  ```
- This points to a PyTorch/CUDA library mismatch between the compiled extension and the installed PyTorch build.

**VM-UNet attempt:**
- Initial `pip install -e .` failed because the cloned repo has no `setup.py` / `pyproject.toml` at the root.
- After writing custom `train.py`, `dataset.py`, and config files, training crashed with:
  ```
  NameError: name 'selective_scan_fn' is not defined
  ```
- A PyTorch downgrade + runtime restart was attempted mid-notebook to fix the Mamba kernel install, but no successful training run was captured afterward.

---

## 🔑 Key Takeaway

Getting Mamba-based (state-space model) architectures running in Colab is significantly more fragile than nnU-Net's CNN-based pipeline — it depends on tightly-matched versions of PyTorch, CUDA, and hand-compiled selective-scan kernels (`causal-conv1d`, `mamba-ssm`). Both attempts here stalled at that dependency layer rather than at the modeling or data side.

---

## 🔗 Useful Resources

- 📘 [SegMamba GitHub](https://github.com/ge-xing/SegMamba)
- 📘 [VM-UNet GitHub](https://github.com/JCruan519/VM-UNet)
- 📘 [Mamba (state-space model) GitHub](https://github.com/state-spaces/mamba)
- 📗 [Related project: nnUNet-Low-Field-MRI-Segmentation](https://github.com/Muhammad-Ahmed-Rayyan/nnUNet-Low-Field-MRI-Segmentation) (working CNN-based baseline on the same dataset)

---

## 📜 Acknowledgements

- The **MICCAI LISA 2024 Team** for releasing this important pediatric dataset
- The authors of [**SegMamba**](https://github.com/ge-xing/SegMamba) and [**VM-UNet**](https://github.com/JCruan519/VM-UNet) for their open-source architectures
- The developers of [**Mamba**](https://github.com/state-spaces/mamba) for the underlying state-space model implementation

---

<div align="center">

🚧 This repo is a work in progress — training issues are still being resolved. Contributions, suggestions, or fixes for the Mamba kernel setup are welcome!

</div>