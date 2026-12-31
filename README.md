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
