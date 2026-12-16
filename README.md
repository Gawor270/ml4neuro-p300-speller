# P300 speller for people with ALS

ML4Neuro (Prof. Crimi), group project 9: *EEG-Based Assistive Communication for People with ALS. P300 Speller: From EEG Signals to Text Communication.*

Decode the P300 from EEG of 8 people with ALS (BNCI 2014-008) and turn it back into the letters they were spelling. Judge the result as a communication tool (characters right, bits per minute), not only as a classifier.

Full brief: pages 18–19 of [`Projects2026.pdf`](https://github.com/alecrimi/ML4Neuro/blob/main/Projects2026.pdf).

## Quick start

```sh
uv sync                     # Python 3.12 env in .venv
mise run data               # or: see "Data" below; ~170 MB into data/raw, checksums verified
mise run lab                # JupyterLab on notebooks/
```

`notebooks/01_load_data.ipynb` loads a subject into a flash table and checks the labels.

## Tasks (from the brief)

1. **Data**: target / non-target epochs, rebuild the spelling trials.
2. **Preprocessing**: filtering, baseline correction, epochs. Does artifact rejection help?
3. **Baselines**: LDA, logistic regression, SVM (target vs non-target).
4. **Deep learning**: compact CNN or EEGNet, compared with 3.
5. **Spelling**: combine target probabilities over repetitions, pick the most likely character in the 6×6 matrix.
6. **Evaluation**: balanced accuracy, sensitivity, specificity, ROC-AUC, character accuracy, simulated ITR, all as a function of the number of repetitions.
7. **Discussion**: limits of copy-spelling, 8 participants, offline vs real-time.

Demo: pick a predefined message, "spell" it from the recorded EEG, show it next to the intended text.

## Data: BNCI 2014-008

Facts checked against the [dataset description](https://lampx.tugraz.at/~bci/database/008-2014/description.pdf), the Riccio et al. paper and the `.mat` files themselves.

- 8 participants with ALS (A01–A08), ALSFRS-R 13–41, one session each, naive to BCI.
- 8 channels: Fz, Cz, Pz, Oz, P3, P4, PO7, PO8. 256 Hz. Reference right earlobe. Stored data band-passed 0.1–30 Hz.
- 6×6 matrix `A–Z, 1–9, _`. Flash 125 ms, SOA 250 ms. 10 repetitions × 12 flashes (6 rows + 6 columns) = 120 flashes = 30 s per character, then an 8 s pause.
- 7 runs × 5 characters = 35 characters per subject. Same words for everyone: `2BACI 5ROSE ZUPPA GATTO MENTE VIOLA REBUS` (Italian: "2 kisses", "5 roses", soup, cat, mind, violet, rebus).
- Runs 1–3 (15 characters) were calibration without feedback; runs 4–7 (20 characters) were online with feedback.
- Per subject: 4200 flashes, 700 target, 3500 non-target (1:5).
- File layout (`scipy.io.loadmat(..., squeeze_me=True, struct_as_record=False)["data"]`): `X` (samples × 8), `y` per sample (0 none, 1 non-target, 2 target), `y_stim` per sample (0 none, 1–12 flashed row/column), `trial` (35 start samples), plus `age`, `gender`, `ALSfrs`, `onsetALS`.
- Without mise: `for s in 1 2 3 4 5 6 7 8; do curl -fsSL -o data/raw/A0$s.mat https://lampx.tugraz.at/~bci/database/008-2014/A0$s.mat; done`
- License CC BY-NC-ND 4.0: cite Riccio et al. 2013, don't publish the data or derived datasets. `data/raw/*.mat` is git-ignored.

### Data gotchas (all verified on the 8 files)

- **`y_stim` 1–6 are rows, 7–12 are columns.** `classes_stim` in the file says so; Figure 2 of the description PDF draws it the other way round. Only rows-first decodes the labels to the words above.
- **`trial` markers start 1 sample (4 ms) after the first flash.** Grouping flashes with `onset >= trial[t]` moves each trial's first flash into the previous trial (you then see "stray" targets). Cut the 4200 flashes into consecutive blocks of 120 instead; every block of 12 is then a full set of 6 rows + 6 columns.
- **MOABB (`BNCI2014_008`, v1.7.2) keeps only Target/NonTarget events**, not which row or column flashed. Fine for tasks 3–4, useless for task 5. Load the `.mat` files directly.
- **All subjects saw the same flash order** (A01 and A02 identical). Keep in mind for any cross-subject experiment.
- **Epochs overlap.** An 800 ms epoch spans 4 flashes, so a non-target right after a target carries part of its P300.

## Evaluation design

- **Split like the original study**: train on runs 1–3 (15 characters), test on runs 4–7 (20 characters). Never split flashes of the same character between train and test.
- **Or leave-one-word-out** (7 folds), as Riccio et al. did for their offline accuracy.
- **Repetitions**: for k = 1..10, score each row and column by summing (or averaging) its k scores; the letter is the best row × best column. Plot character accuracy vs k.
- **ITR (Wolpaw)**: `B = log2 N + P·log2 P + (1−P)·log2((1−P)/(N−1))` bits per selection, N = 36, P = character accuracy; `ITR = B · 60 / T` bits/min with `T = 3k s` of flashing (+ 8 s pause if you count it). Upper bound at k = 10, P = 1: 5.17 bits → 8.2 bits/min with the pause, 10.3 without.

## Numbers to compare with (Riccio et al. 2013)

- Classifier: SWLDA on 0–800 ms after the flash, averaged in bins of 12 samples (17 × 8 = 136 features), 60 features kept.
- Offline target/non-target "binary accuracy": 87.4 % on average (84.5–92.3 %), leave-one-word-out.
- Online character accuracy with 10 repetitions: 97.5 % on average (90–100 %).
- Their preprocessing for ERP analysis: 0.1–10 Hz 4th-order Butterworth, 50 Hz notch, ±70 µV rejection, 200 ms baseline.

## References

Local PDF copies go in `docs/` (git-ignored, third-party files).

- Riccio et al., *Attention and P300-based BCI performance in people with ALS*, Front. Hum. Neurosci. 7:732 (2013), [doi:10.3389/fnhum.2013.00732](https://doi.org/10.3389/fnhum.2013.00732). Dataset paper.
- Lawhern et al., *EEGNet*, J. Neural Eng. 15 056013 (2018), [doi:10.1088/1741-2552/aace8c](https://doi.org/10.1088/1741-2552/aace8c), free on [arXiv:1611.08024](https://arxiv.org/abs/1611.08024). Its P300 experiments are the template for task 4.
- [Dataset description](https://lampx.tugraz.at/~bci/database/008-2014/description.pdf). Source: [BNCI Horizon 2020](http://bnci-horizon-2020.eu/database/data-sets) (008-2014); mirrors: [NEMAR nm000169](https://nemar.org/dataset/nm000169) (BIDS), [MOABB docs](https://moabb.neurotechx.com/docs/generated/moabb.datasets.BNCI2014_008.html).
- Optional, larger P300 data from people with ALS: [BigP3BCI](https://physionet.org/content/bigp3bci/1.0.0/) (used by projects 10, 11, 13).
- The brief also lists three intracortical datasets (Dryad). They are Utah-array recordings, not EEG, and none is a P300 task; useful only as background for the discussion:
  - [handwriting BCI](https://datadryad.org/dataset/doi:10.5061/dryad.wh70rxwmv) (Willett et al., Nature 2021), 1.4 GB
  - [recording stability](https://datadryad.org/dataset/doi:10.5061/dryad.n2z34tn5s) (Pun et al., 2024), cursor control, 0.4 GB
  - [bimanual typing](https://datadryad.org/dataset/doi:10.5061/dryad.cz8w9gjjk) (Jude et al.), one participant with ALS, 38 GB
