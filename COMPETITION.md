# Halo competition workspace

White Circle’s online post-training competition runs December 1–10, 2026. Submissions close **December 10 at 3:59 p.m. in Creston (22:59 UTC)**. [Competition overview](https://whitecircle.com/halo/competition) · [Participant guide](https://whitecircle.notion.site/Halo-Competition-Participant-Guide-426c3dbe979081339184c8e3efef870d)

| What we need | Official reference |
| --- | --- |
| Track requirements and judging | [Post-training rubric](https://whitecircle.notion.site/Post-training-426c3dbe9790812fb3bdc4af48a98549) · [Competition terms](https://whitecircle.com/halo/competition/terms) |
| Private working repo, public fork, GitHub App, and final submission | [Setup and submission instructions](https://whitecircle.notion.site/How-to-submit-426c3dbe979081f7af37c3387c946dd8) · [Halo competition branch](https://github.com/whitecircle/halo/tree/competition) |
| Training GPUs and partner credits | [Compute options](https://whitecircle.notion.site/Compute-426c3dbe97908164a6e6f1211cb61786) · [Credit amounts and claims](https://whitecircle.notion.site/Credits-426c3dbe9790812b8c90e68c7f968853) |
| Running Halo | [Training docs](https://whitecircle.com/halo/docs) · [Hugging Face Jobs](https://whitecircle.com/halo/docs/huggingface-jobs) · [Modal](https://whitecircle.com/halo/docs/modal) |

As of December 1, OpenAI and OpenRouter credits are claimed, and Modal is pending. Hugging Face and NVIDIA also offer training GPUs. [Hugging Face credits](https://whitecircle.notion.site/HuggingFace-426c3dbe979081f3ab02f5dd8e1048cc) · [NVIDIA Brev credits](https://whitecircle.notion.site/NVIDIA-429c3dbe97908012acd8edf4a509909f)

## Proposed experiment

Can Timestral reconstruct a dropped speech packet from the audio immediately before it? Keep EnCodec’s encoder and decoder fixed and post-train Timestral with Halo to predict missing audio frames. On speakers held out of training, compare the result with the original checkpoint and a baseline that repeats the last frame. Run the same test at 5M and 209M. [Timestral checkpoints and code](https://github.com/mistralai/timestral) · [209M model card](https://huggingface.co/mistralai/Timestral-209M) · [EnCodec](https://github.com/facebookresearch/encodec)

In a local zero-shot check, 209M and 5M scored 2.54 and 1.13 dB signal-to-noise ratio on 20 ms waveform gaps (60 clips). On 40 ms gaps measured against the true decoded codec frames (six clips), 5M scored 1.29 dB, repeating the last frame scored 0.66 dB, and 209M scored 0.58 dB. [Test recordings](https://github.com/Jakobovski/free-spoken-digit-dataset)

Track fit is open. The `ft-mistral` guide lists Mistral, refers back to an optimization table naming Mistral Small 4, and includes language tests. The question for `#support-mistral` is whether Timestral qualifies and how judges would assess its general forecasting ability. [Post-training rules](https://whitecircle.notion.site/Post-training-426c3dbe9790812fb3bdc4af48a98549) · [Optimization model list](https://whitecircle.notion.site/Optimization-426c3dbe9790812b871cfa762a2b283e) · [Adding a model to Halo](https://github.com/whitecircle/halo/blob/competition/agent-docs/models/adding-a-model.md)
