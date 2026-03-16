<div align="center">

# A Simple yet Effective Data Scaling Strategy for Semi-Supervised Medical Image Segmentation

**🏆 CVPR 2026**

[![Paper](https://img.shields.io/badge/Paper-ArXiv-b31b1b.svg)](#)
[![Code License](https://img.shields.io/badge/License-MIT-blue.svg)](#)
[![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/YOUR_REPO?style=social)](#)

</div>

> **Abstract:** *Semi-supervised medical image segmentation (SSMIS) aims to enhance segmentation performance by leveraging both limited labeled data and abundant unlabeled data, thereby reducing the reliance on costly manual annotations. Recent consistency-based approaches, particularly those involving image-level copy-paste augmentation, often suffer from anatomically implausible artifacts near pasted boundaries, which compromise the integrity of anatomical structures. To address this limitation, we propose a concise yet effective approach that relies solely on Data Scaling to preserve the anatomical integrity of segmentation structures while improving segmentation performance. Our Data Scaling strategy includes two parallel operations: Multi-Scale Random Scaling (MSRS) for labeled data and Difficulty-Driven Adaptive Scaling (DDAS) for unlabeled data. Specifically, MSRS expands the spatial diversity of labeled training samples through randomized multi-scale local and global scaling, effectively capturing local and global features. DDAS leverages prediction disagreement between dual networks to estimate pixel-level segmentation difficulty, adaptively scaling challenging regions to boost model learning effectiveness on unlabeled data. Experiments show that our method achieves state-of-the-art performance on 2D and 3D medical datasets.*

## 📢 News
- **[Mar 2026]** Our paper has been accepted by **CVPR 2026**! 🎉
- **[Coming Soon]** The complete PyTorch implementation will be released here. Stay tuned!

## ⏳ Code Release Schedule (TODO)
We are currently organizing the code and will release it step by step:
- [ ] Release dataset preprocessing scripts (BTCV, BUSI, etc.).
- [ ] Release the core implementation of the DCA framework.
- [ ] Provide training and evaluation scripts.
- [ ] Upload pre-trained weights.

## 📌 Citation
If you find our work or this repository useful, please consider citing our paper:

```bibtex
@inproceedings{liu2026simple,
  title={A Simple yet Effective Data Scaling Strategy for Semi-Supervised Medical Image Segmentation},
  author={Liu, Yajun},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2026}
}
