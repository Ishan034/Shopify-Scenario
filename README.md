# Shopify-Scenario

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ishan034/Shopify-Scenario/blob/main/Shopify.ipynb)

GitHub is the source of truth: Claude Code edits the repo, and Colab runs it on a GPU.

1. **Claude to Colab:** Claude pushes changes. Merge them to `main`, then open the notebook with the badge above.
   For unmerged work, open the notebook from that branch and set `BRANCH` in the first cell.
2. **Colab to Claude:** in Colab, choose **File > Save a copy in GitHub**, then pick this repo, the branch, and
   the path `Shopify.ipynb`. Ask Claude to pull before it continues.

Edit the notebook in one place at a time, because notebook merge conflicts are hard to fix.

This repo is public. Keep API keys in Colab's **Secrets** panel, never in a cell. The notebook is set to leave out
cell outputs when it is saved.

## Model setup

`Shopify.ipynb` runs `Qwen/Qwen2.5-1.5B-Instruct` with vLLM on Colab's free T4 GPU, using `float16` and
`max_model_len=1024`. The short context caps the KV cache at about 28 MiB per shopper, so 20 at once need at most
about 560 MiB.

The notebook sends 20 questions from `Shopper_Question_Replay.csv` in one batch. It asks you to upload the file,
which is not stored in this repo.

The last cell saves the run to `results/shopper_run_20.csv`, with one row per product SKU: `question`, `sku`,
`reply` and `seconds`. `seconds` runs from when the question was queued to its last token. The questions run
together, so these times overlap and do not add up to the batch time.

To save to GitHub, create a fine-grained token for this repo only, with **Contents: Read and write**, and add it to
Colab's Secrets panel as `GITHUB_TOKEN`. Without it, the notebook downloads the file instead.
