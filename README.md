# Eyes4AI · Ideogram 4.6 Dev

Try the downloadable image model from the Eyes4AI review. These files include setup code and example workflows, not model weights.

| Where | Start here |
| --- | --- |
| Google Colab + the actual ComfyUI editor | [Open in Colab](https://colab.research.google.com/github/bewizsky/eyes4ai-ideogram-4-6-dev/blob/main/Eyes4AI_Ideogram_4_6_ComfyUI_Colab_Launcher.ipynb) or [download the notebook](Eyes4AI_Ideogram_4_6_ComfyUI_Colab_Launcher.ipynb). Use the private Colab port proxy in the last step. |
| Kaggle | [Download the notebook](Eyes4AI_Ideogram_4_6_Dev_Kaggle.ipynb), then select **File → Import Notebook** in a [new Kaggle notebook](https://www.kaggle.com/code/new). Enable GPU and Internet. This is the benchmark/test notebook; it does not expose a public ComfyUI editor. |
| Existing ComfyUI install | [Generate JSON](Eyes4AI_Ideogram_4_6_Generate.json) · [Edit JSON](Eyes4AI_Ideogram_4_6_Edit.json) · [Demo input](reference_poster.png). Use the official Comfy weights and matching filenames in the workflow. |

1. Sign into Hugging Face and accept the [gated Comfy weights terms](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy).
2. Add a [Hugging Face read token](https://huggingface.co/settings/tokens) as **HF_TOKEN** using the notebook platform’s Secrets UI, not a code cell.
3. Start with the light INT8 configuration and a 512 × 512 generation. The INT8 weights used in the review alone were about 19.28 GB; ComfyUI, caches, and files require extra space. Check free disk and the assigned GPU before downloading. Don't assume a stock 20 GB disk fits.
4. On Colab, run the launcher cells, then open the actual editor in the last cell. Queue the generate example first. Drop an image into the edit workflow to compare how the model handles changes.

## What was tested

In the review’s separate Colab L4 run at 512 × 512, 12 steps and the same prompt/seed, the INT8 image-and-text configuration took **18.04 s cold / 6.02 s warm**; the BF16 image + INT8 text configuration took **86.12 s cold / 8.02 s warm**. These are measured render times from that session, not first-time install/download times or guarantees. The published notebook paths were statically checked, but the full Kaggle T4 run and fresh Colab editor session were not end-to-end verified. **We did not verify 4 GB VRAM.**

[Official model card](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) · [Official examples](https://ideogram.ai/models/4.6-dev/#community-generations) · [Official Comfy templates](https://github.com/Comfy-Org/workflow_templates) · [Rapidata benchmark](https://www.benchmark.ai/multi-step-image-edit)

Rapidata's result shown in the video scores hosted models for face preservation across successive edits. It is not a Dev-model benchmark or a speed comparison. Model weights remain under Ideogram’s non-commercial license. See [third-party notices](THIRD_PARTY_NOTICES.txt) for template attribution.
