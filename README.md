# Reproducing LLM-Generated Passphrase Security and Evaluating Topic-Based Prompting

#### Overview
This project is a reproduction of selected computational findings from [Li et al. (2025)](https://aclanthology.org/2025.findings-naacl.290/) and evaluates the effects of topic-based prompting on passphrase security, topic adherence and acceptance rates. 

## Setup

1. **Open the Notebook**

Open the `.ipynb` file in Google Colab compatible   environment.

2. **Enable GPU**

A CUDA-compatible GPU is required. Recommendation:       L4 GPU with 24 GB of memory 

3. **Install Necessary Python Libraries**

Execute the first cell to install all the necessary libraries. 
Make sure PyTorch is also available.

4. **Load the Model**

Run the setup cells to download the authors'
original code from the authors and load Mistral-7B-Instruct- v0.2.

## Running the Experiments

In Section 2 of the notebook, configure the following:

```python
RUN_MODE = 'smoke'
USE_DRIVE = True
```

- `smoke` generates two samples per experimental condition.
- `full` generates 128 samples per experimental condition.
- `USE_DRIVE` saves the results to Google Drive.
  Set to `False` to use local runtime storage.

Run the notebook cells in order. After preliminary testing is completed, change RUN_MODE to full
and rerun the configuration and subsequent cells.

## Experimental Settings

| Experiment | Temperature | Top-p | Top-q |
|---|---|---|---|
| Direct and Few-shot Prompting | 1.4 | 0.95 | 0 |
| Top-q Sampling | 1.0 | 0.95 | 0, 0.05, 0.20, 0.35 |
| Topic-based Extension | 1.2 | 0.95 | 0.20 |

The extension evaluates four topics: general,
food, travel, and nature.

## Output Files

 `Passphrase_Project_Results` folder stores the results.

- `raw/` — Individual experimental results.
- `summary.csv` — Summarized evaluation results.
- `all_passphrases_evaluated.csv` — Generated passphrases and their evaluation.
- `manual_review_template.csv` — Template for manual evaluation.

Run Section 8 - to evaluate the results and 
Run Section 9 - to download the results as a ZIP file.
