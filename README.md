# WiT: Waypoint Diffusion Transformers for Alleviating Trajectory Conflict in Pixel-Space Image Generation

Official repository for the project page and future code release of:

> **WiT: Waypoint Diffusion Transformers for Alleviating Trajectory Conflict in Pixel-Space Image Generation**

 a Pixel space diffusion model.

## Project page

GitHub Pages:

- https://hainuo-wang.github.io/WiT/
- arXiv: https://arxiv.org/abs/2603.15132

## Repository status

This repository is currently serving as the official public landing page for WiT.
The training and inference code will be released in this same repository after
the paper is formally published.

## Main Result

### ImageNet 256x256

| Method | Params | Epochs | IS | FID-50K |
| --- | --- | --- | --- | --- |
| JiT-B/16 | 131M | 200 | - | 4.37 |
| WiT-B/16 | 131M + 21M | 200 | 270.7 | 3.34 |
| JiT-B/16 | 131M | 600 | 275.1 | 3.66 |
| WiT-B/16 | 131M + 21M | 600 | 280.2 | 3.03 |
| JiT-L/16 | 459M | 200 | - | 2.79 |
| LF-DiT-L/16 | 465M | 200 | - | 2.48 |
| WiT-L/16 | 459M + 21M | 200 | 276.6 | 2.28 |
| JiT-L/16 | 459M | 600 | 298.5 | 2.36 |
| WiT-L/16 | 459M + 21M | 600 | 293.3 | 2.02 |
| WiT-XL/16 | 676M + 21M | 200 | 288.9 | 2.16 |
| WiT-XL/16 | 676M + 21M | 600 | 301.0 | 1.89 |
| JiT-H/16 | 953M | 600 | 303.4 | 1.86 |
| JiT-G/16 | 2B | 600 | 292.6 | 1.82 |
| WiT-H/16 | 953M + 21M | 600 | 302.3 | 1.79 |

### ImageNet 512x512

| Method | 200 Epochs | 600 Epochs |
| --- | --- | --- |
| JiT-B/32 | 4.64 | 4.02 |
| WiT-B/32 | 3.89 | 3.38 |

## Summary

WiT mitigates trajectory conflict in pixel-space flow matching by:

- projecting pretrained vision features into low-dimensional semantic waypoints,
- predicting those waypoints from the current noisy pixel state,
- injecting them into the pixel diffusion transformer with Just-Pixel AdaLN.

On ImageNet, WiT reports:

- `1.79` FID and `302.3` IS for WiT-H/16 at 600 epochs on ImageNet 256x256,
- `2.28` and `2.02` FID for WiT-L/16 at 200 and 600 epochs, respectively,
- `3.89` and `3.38` FID for WiT-B/32 at 200 and 600 epochs on ImageNet 512x512.

## Acknowledgments

We thank [Qiming Hu](https://github.com/mingcv) for insightful discussions and feedback. This work was
partially supported by computational resources from TPU Research Cloud (TRC).

## Citation

```bibtex
@article{wang2026wit,
  title={WiT: Waypoint Diffusion Transformers for Alleviating Trajectory Conflict in Pixel-Space Image Generation},
  author={Wang, Hainuo and Li, Mingjia and Guo, Xiaojie},
  journal={arXiv preprint arXiv:2603.15132},
  year={2026}
}
```
