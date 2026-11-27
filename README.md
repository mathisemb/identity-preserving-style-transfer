# Identity-preserving style transfer with diffusion models

Code written in June and July 2023 during an internship at Phresque, a computer vision start-up.

The goal is to redraw an image in another style while keeping faces recognizable, using ControlNet and DDIM inversion.

The details are in `notes.pdf`.

## Notebooks

| Notebook | Content |
|---|---|
| `1_phresque_img2img` | The final solution. |
| `2_phresque_img2img_tests` | Tests over the 3 parameters `diw`, `cge` and `fps`. |
| `3_ddim_vs_unipc_tests` | Comparison of the DDIM and UniPC schedulers as a function of `num_inference_step`. |
| `4_posecn_ddiminv_bodychanger` | Early idea for changing only the body. |
| `5_insight_face` | Mask extraction with InsightFace. |
| `6_ddim_inversion_img2img` | img2img with DDIM inversion. |
| `7_ddpm_inversion_img2img` | img2img with DDPM inversion, without interesting results. |
| `8_face_loss` | Attempt at a face loss. |

Notebooks 5 to 8 are drafts.

At the end of the internship, the direction that seemed most promising to me was ControlNets, which come up both for editing images of people and for temporal consistency in real-time generation.
