# WiT: Waypoint Diffusion Transformers for Alleviating Trajectory Conflict in Pixel-Space Image Generation

Official project page and future code release for **WiT**, a pixel-space Flow Matching framework with dynamic semantic routing.

## Project page

- [Project page](https://hainuo-wang.github.io/WiT/)
- [arXiv](https://arxiv.org/abs/2603.15132)

The static site is served from `docs/` with no build step. Training and inference code will be released in this repository after the paper is formally published.

## The story

Nearby noisy pixel states can correspond to different target structures even under the same class condition. A shared finite-capacity generator must resolve these locally mixed transport requirements, whose learning signals can interfere. WiT calls this optimization difficulty **trajectory conflict**.

WiT introduces explicit semantic routing while keeping the evolving generative state entirely in pixel space:

1. Project frozen DINOv3-S/16 patch features into compact 64D semantic waypoints using PCA.
2. Use a 21M-parameter Waypoints Predictor to infer a waypoint from the current noisy pixels, timestep, and class condition.
3. Condition clean-pixel prediction through spatially varying **Just-Pixel AdaLN**, recomputing the waypoint as the pixel state evolves.

Semantic and pixel prediction are separated architecturally; inference does not run two independent generative flows or decode a latent image representation.

## Main results

Class-conditional ImageNet 256×256 (paper, Table 2):

| Method | Params | Generator epochs | IS ↑ | FID-50K ↓ |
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

ImageNet 512×512 (paper, Table 3):

| Method | FID ↓, 200 generator epochs | FID ↓, 600 generator epochs |
| --- | --- | --- |
| JiT-B/32 | 4.64 | 4.02 |
| WiT-B/32 | 3.89 | 3.38 |

**Evaluation context:** WiT and the direct JiT baselines use a 50-step Heun solver. Epochs refer to Pixel Space Generator training. WiT additionally uses a Waypoints Predictor pretrained for 600 epochs; its EMA weights are frozen and reused across experiments. Parameter counts list the pixel generator plus the 21M predictor. These comparisons do not imply equal total training cost. A dash denotes an unreported value.

## Mechanism evidence

- **Toy manifold recovery:** nRMSE reductions of 7.0%, 11.5%, 9.3%, 21.7%, 15.9%, and 14.1% versus the JiT toy baseline at observation dimensions 4, 8, 16, 32, 64, and 128. Irrelevant random routing does not deliver comparable, consistently positive gains (Fig. 6).
- **Local semantic organization:** within-class NLCV drops by 23.8%, 32.0%, and 35.6% at timesteps 0.16, 0.31, and 0.51 when neighborhoods use predicted waypoints rather than noisy pixel representations (Table 7).
- **State-matched gradient interference:** relative mitigation of 14.3% for the high-minus-low gradient-cosine effect and 21.5% for the negative-gradient-mass effect, with pairs matched by condition, timestep, and noisy-state distance (Table 8).

The homepage also includes the representation-guidance, encoder, PCA-dimension, and injection ablations from Tables 4–6. Results support a representation and optimization benefit; they do not claim that all geometric path intersections disappear.

## Content source

Homepage text, table values, captions, and figure assets were synchronized with the supplied `IJCV__WiT-10.pdf` and its `IJCV__WiT(1)/template.tex` source. Figure and table numbers on the page refer to that manuscript. The existing project, repository, and arXiv URLs are retained. No journal acceptance or publication status is inferred from the manuscript filename.

## Local preview

Serve `docs/` with any static HTTP server, for example:

```sh
python -m http.server 8000 --directory docs
```

## Acknowledgments

We thank [Qiming Hu](https://github.com/mingcv) for insightful discussions and feedback. This work was partially supported by computational resources from TPU Research Cloud (TRC).

## Citation

```bibtex
@article{wang2026wit,
  title={WiT: Waypoint Diffusion Transformers for Alleviating Trajectory Conflict in Pixel-Space Image Generation},
  author={Wang, Hainuo and Li, Mingjia and Guo, Xiaojie},
  journal={arXiv preprint arXiv:2603.15132},
  year={2026}
}
```
