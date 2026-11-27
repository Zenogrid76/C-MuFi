# C-MuFi: Conflict-Aware and Evidence-Calibrated Multimodal Financial Reasoning

C-MuFi is a research implementation investigating financial reasoning across textual, numerical, and visual evidence, with experiments on modality fusion, evidence conflicts, and confidence calibration.

## Notebook

`CMuFi.ipynb` contains the original experiment code and recorded notebook outputs. The notebook is organized into five code cells:

| Cell | Purpose |
| --- | --- |
| 1 | FinChart-Bench training and hold-out evaluation, including modality ablations |
| 2 | Generate publication figures from previously saved predictions and metrics |
| 3 | FinTMMBench-based controlled conflict pilot with three seeds |
| 4 | External FinQA-based controlled evidence-conflict evaluation with three seeds |
| 5 | CPU-only experiments using TF-IDF and truncated SVD features, four ablations and three seeds |

## Data sources

- [FinChart-Bench](https://github.com/Tizzzzy/FinChart-Bench)
- [Fin-Fact](https://huggingface.co/datasets/amanrangapur/Fin-Fact)
- [FinTMMBench](https://github.com/lijunfeng99/FinTMMBench)
- [FinQA](https://github.com/czyssrs/FinQA)

Data remain subject to their original terms and licenses.

## Running the notebook

1. Open `CMuFi.ipynb` in Google Colab.
2. Select a GPU runtime for neural feature extraction and training where needed. The final experiment is CPU-only.
3. Mount Google Drive when prompted. The notebook uses `/content/drive/MyDrive/CMuFi_overnight_v1` for experiment artifacts.
4. If authentication is required, configure `HF_TOKEN` as a Colab secret or environment variable. Never commit credentials.
5. Run the experiment cells as needed. The second cell generates figures from saved artifacts and requires those artifacts to exist. Some later cells can reuse earlier downloaded sources.

The notebook installs or checks dependencies within the experiment cells. Model identifiers used include `ProsusAI/finbert` and `openai/clip-vit-base-patch32`.

## Evaluation and limitations

The experiments report accuracy, macro-F1, calibration metrics and, where applicable, selective prediction metrics and multi-seed summaries. Controlled or silver-standard evidence conflicts are not equivalent to naturally occurring, human-verified financial contradictions. Human-reviewed natural conflict evaluation remains pending in the notebook's recorded results.

Saved Google Drive checkpoints, datasets, prediction files and figure archives are not included in this repository package. The recorded notebook outputs are preserved, but a fresh end-to-end execution has not been independently verified for this release.
