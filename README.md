<div align="center">

# Synthetic Memorization

**Do diffusion models and GANs memorize the medical images they are trained on?**

[![Paper](https://img.shields.io/badge/Paper-Mach.%20Learn.%3A%20Sci.%20Technol.-c0392b)](https://doi.org/10.1088/2632-2153/ad9a3a)
[![arXiv](https://img.shields.io/badge/arXiv-2305.07644-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2305.07644)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f)](LICENSE)

[Overview](#overview) · [Results](#results) · [Repository structure](#repository-structure) · [Getting started](#getting-started) · [Citation](#citation)

</div>

## Overview

Synthetic images could make it easier to share medical data, but only if they are not copies of the training images. Common metrics such as Fréchet inception distance (FID) and inception score do not show whether a model is simply reproducing its training data.

This repository contains code for our paper [*Beware of diffusion models for synthesizing medical images - a comparison with GANs in terms of memorizing brain MRI and chest x-ray images*](https://doi.org/10.1088/2632-2153/ad9a3a) (Machine Learning: Science and Technology, 2025). We train StyleGAN and a diffusion model on BraTS 2020, BraTS 2021 and a chest x-ray pneumonia dataset, then measure the correlation between the synthetic images and all training images.

**Main findings**

- Diffusion models are **more likely to memorize training images** than StyleGAN, especially for small datasets and when using 2D slices from 3D volumes.
- Researchers should be careful when using diffusion models, and to some extent GANs, if the goal is to share the synthetic images.

## Results

Mean highest correlation between 1000 synthetic images and all training images. Higher values suggest more memorization.

| Training data | Diffusion model | StyleGAN |
| --- | :---: | :---: |
| BraTS 2020 | **0.985** | 0.930 |
| BraTS 2021 | **0.957** | 0.919 |
| Chest x-ray, 5216 images | **0.853** | 0.844 |
| Chest x-ray, 1300 images | **0.879** | 0.838 |

<sub>Values from Table 2 of the <a href="https://arxiv.org/abs/2305.07644">arXiv version</a>, rounded to three decimals.</sub>

The figure compares synthetic slices with training slices. The scatter plots show pixel intensities in the two images, and the last two columns show the neighboring slices.

<p align="center">
  <img src="Sample_Coorelation_Brats.png" width="800" alt="Grid of brain MR slices. Columns: training slice, synthetic slice, scatter plot of pixel intensities, previous slice and next slice. Rows: StyleGAN on BraTS 2020 and 2021, then diffusion model on BraTS 2020 and 2021.">
</p>

## Repository structure

| Path | Contents |
| --- | --- |
| [`diffusion`](diffusion) | Diffusion model training and sampling, based on [guided-diffusion](https://github.com/openai/guided-diffusion) |
| [`styleGAN`](styleGAN) | StyleGAN training and sampling, based on [NVlabs/stylegan3](https://github.com/NVlabs/stylegan3) |
| [`coorelation.py`](coorelation.py) | Finds the most correlated real image for each synthetic image |
| [`inception_score.py`](inception_score.py) | Calculates the inception score for the images in two folders combined |

## Getting started

```bash
git clone https://github.com/muhamadusman/Synthetic_Memorization.git
```

1. **Train a model and generate images** by following the README in [`diffusion`](diffusion) or [`styleGAN`](styleGAN). These folders hold only the files we changed, so you also need the upstream repository.
2. **Check for memorization.** In `coorelation.py`, set `folder1` to the synthetic images and `folder2` to the real images, then run:

   ```bash
   pip install numpy scipy imageio
   python coorelation.py
   ```

   Each row added to `output.csv` holds a synthetic image, its most correlated real image and their correlation.
3. **Calculate the inception score (optional).** Set `folder1` and `folder2` in `inception_score.py`, then run it. It requires TensorFlow.

> [!NOTE]
> Several scripts contain placeholder or hard-coded paths that you need to change for your system. Images being compared must have the same dimensions.

## Citation

If you use this code in your research, please cite our paper:

```bibtex
@article{usmanakbar2025beware,
  title     = {Beware of diffusion models for synthesizing medical images - a comparison with {GANs} in terms of memorizing brain {MRI} and chest x-ray images},
  author    = {Usman Akbar, Muhammad and Wang, Wuhao and Eklund, Anders},
  journal   = {Machine Learning: Science and Technology},
  volume    = {6},
  number    = {1},
  pages     = {015022},
  year      = {2025},
  publisher = {IOP Publishing},
  doi       = {10.1088/2632-2153/ad9a3a}
}
```

## Related work

[Assist](https://github.com/muhamadusman/Assist): code for our comparison of GANs and diffusion models for brain tumor segmentation with synthetic MR images.

## Acknowledgements

This research was supported by the ITEA/VINNOVA project ASSIST (Automation, Surgery Support and Intuitive 3D visualization to optimize workflow in IGT SysTems, 2021-01954), LiU Cancer and the Åke Wiberg foundation.

StyleGAN training and diffusion model sampling were performed on the supercomputing resource Berzelius (752 Nvidia A100 GPUs), provided by the National Supercomputer Centre at Linköping University, Sweden, and donated by the Knut and Alice Wallenberg Foundation.

## License

Released under the [MIT License](LICENSE). The upstream projects this code builds on have their own licenses.
