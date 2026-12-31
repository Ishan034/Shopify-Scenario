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

`Shopify.ipynb` runs `Qwen/Qwen2.5-1.5B-Instruct` with vLLM on Colab's free T4 GPU, using `float16`.

**Context length:** the notebook counts the tokens in all 20 prompts with the Qwen tokenizer, then sets
`MAX_MODEL_LEN` to the longest prompt + 256 reply tokens + 64 spare. With the sample stock that is
309 + 256 + 64 = 629. The KV cache then needs at most about 17 MiB per shopper, or 344 MiB for 20 at once.

## Stock lookup

Before the model answers, the notebook looks up the product's stock and sizes. It matches on shop and SKU together,
because different shops reuse the same SKU. Each reply then has two parts:

1. **Stock sentence, written by code**, so it always matches the data. In an earlier run the model was given the stock
   but still said a sold-out size was available.
2. **One follow-up sentence from the model** for the rest of the question. A keyword check looks for claims the model
   can't support, such as a delivery promise or "it will fit", and replaces those sentences with a safe one. A
   follow-up that only repeats stock is dropped. The check can miss unusual wording, so review replies before relying
   on them.

**The default stock numbers are made up.** The notebook generates them as sample data. To use real stock, upload
`/content/products.csv` in Colab with the columns `shop_domain`, `product_sku`, `size` and `stock`.

The run sends 20 questions from `Shopper_Question_Replay.csv` in one batch: 10 stock questions and the first 10 rows
of the file. It asks you to upload the file, which is not stored in this repo.

## Results

- `results/shopper_run_20_stock.csv` is written by the current notebook. It has `question`, `sku`, `size`,
  `stock_info` (the stock sentence), `stock_source` (`sample` or `real`), `reply` (what the shopper sees),
  `model_text` (the model's own sentence), `check` (whether that sentence was kept, dropped or replaced) and
  `seconds`.
- `results/shopper_run_20.csv` is the first run, before the stock lookup, on the first 20 rows.

`seconds` runs from when the question was queued to its last token. The questions run together, so these times overlap
and do not add up to the batch time.

To save to GitHub, create a fine-grained token for this repo only, with **Contents: Read and write**, and add it to
Colab's Secrets panel as `GITHUB_TOKEN`. Without it, the notebook downloads the file instead.
