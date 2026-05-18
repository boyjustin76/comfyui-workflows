# ComfyUI Workflows — JungChan LEE

ComfyUI workflows I build, mod, and use in production. Sourced from community repos (Reddit, aistudynow.com), modified to my own use cases, and stress-tested on FLUX.2 Klein 9B, Z-Image, and Higgsfield Soul.

Portfolio: [jungchan-lee.pages.dev](https://jungchan-lee.pages.dev)
Contact: boyjustin76@gmail.com

---

## Face_Swap_Inpainting_3.json — 22-node identity-replacement preset

A face-replacement workflow for inpainting a chosen identity onto reference photographs (editorial shots, social-media frames) so the result reads as native to the original photograph — not a face-swap collage.

### Node stack

| Stage | Nodes | Role |
|---|---|---|
| **Identity locking** | `InstantIDModelLoader` · `InstantIDFaceAnalysis` · `ApplyInstantID` | Encode and lock the target identity from a single reference image |
| **Depth-aware conditioning** | `Zoe-DepthMapPreprocessor` · `DepthAnythingV2Preprocessor` · `ControlNetLoader` ×2 · `ControlNetApplyAdvanced` | Two parallel depth branches keep the inpainted face anchored to the original scene's geometry |
| **Mask-region replacement** | `LoadImage` ×2 · `VAEEncode` · `SetLatentNoiseMask` · `ImageCompositeMasked` | Surgical replacement of only the face region; rest of the image is preserved at the latent level |
| **Generation** | `CheckpointLoaderSimple` · `CLIPTextEncode` ×2 · `KSampler` · `VAEDecode` | Standard generation core with positive + negative prompts |
| **QA** | `Image Comparer (rgthree)` · `PreviewImage` ×2 | Side-by-side comparison against the reference frame |

Total: **22 nodes**.

### Sampler ablation

Ran the workflow with identical seed `5635466572` across 7 samplers. Notes from my logbook:

| Sampler | Verdict |
|---|---|
| `dpmpp_2m` | OK |
| `euler_ancestral` | **Drop** — eye / hair occlusion unnatural |
| `euler` | OK |
| **`dpm_adaptive`** | **Best** — follows the reference exactly, almost no AI-tell |
| `dpm_2` | OK |
| `dpm_2_ancestral` | **Drop** — same occlusion issue as `euler_ancestral` |
| `ddpm` | OK |

`dpm_adaptive` is the selected sampler for this workflow.

### Sample outputs

- [`Face Swap_Sample_1.png`](./Face%20Swap_Sample_1.png)
- [`Face Swap_Sample_2.png`](./Face%20Swap_Sample_2.png)

### How to run

1. Drop `Face_Swap_Inpainting_3.json` into ComfyUI's load-workflow.
2. Two `LoadImage` nodes need: (a) the target reference identity (single high-quality portrait), (b) the destination scene photograph.
3. Adjust mask region as needed; the `SetLatentNoiseMask` controls which region is regenerated.
4. Sampler defaults to `dpm_adaptive`; do not change unless you have a reason.

---

## Backstop — personal R&D project

This workflow is one piece of a larger personal R&D project called **AZIT**: a FLUX.2 Klein 9B + LoRA pipeline benchmarked against Higgsfield Soul 2.0 on identical reference selfies and prompts.

Headline result: **ArcFace cosine 0.6050 (AZIT LoRA) vs 0.5090 (Higgsfield Soul 2.0) — +18.9% identity preservation** on a controlled head-to-head.

The orchestration is built on 9 Python scripts (~100 KB total: data preprocessing, validation, ComfyUI API dispatch, batch training, per-step ArcFace measurement, benchmark comparison, 3-round CFG/Steps/Shift parameter sweep, sweep analysis, real-time overfitting monitor). All written under my direction by Claude Code; I do not author production code by hand.

Full AZIT writeup, additional workflows, and audio production work: [jungchan-lee.pages.dev](https://jungchan-lee.pages.dev).

---

## License

MIT. Workflows are free to use, mod, and ship.
