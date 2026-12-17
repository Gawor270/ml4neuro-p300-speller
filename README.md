# P300 speller for people with ALS

ML4Neuro (Prof. Crimi), group project 9 ([brief](https://github.com/alecrimi/ML4Neuro/blob/main/Projects2026.pdf), pages 18–19).

Decode the P300 from EEG of 8 people with ALS and turn it back into the letters they were spelling. Judge the result as a communication tool (characters right, bits per minute), not only as a classifier.

## Status

- [x] Load the data and rebuild the spelling trials (labels of all 8 subjects decode to the right words)
- [x] First P300 plot: target vs non-target at Cz
- [ ] Preprocessing, including whether artifact rejection helps
- [ ] Baselines: LDA, logistic regression, SVM
- [ ] Deep learning: compact CNN or EEGNet
- [ ] Spelling: from flash scores to characters
- [ ] Evaluation: character accuracy and ITR vs number of repetitions

## Quick start

```sh
uv sync          # Python 3.12 env in .venv
mise run data    # ~170 MB into data/raw, checksums verified (without mise: see NOTES.md)
mise run lab     # JupyterLab, start with notebooks/01_load_data.ipynb
```

## Data

BNCI 2014-008, from [Riccio et al. 2013](https://doi.org/10.3389/fnhum.2013.00732). License CC BY-NC-ND 4.0: don't publish the data or derived datasets.

Dataset facts, loading gotchas, evaluation design and references: [NOTES.md](NOTES.md).
