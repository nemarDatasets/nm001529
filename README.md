[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001529-blue)](https://doi.org/10.82901/nemar.nm001529)

# Selective Visual Attention Decoding Dataset KU Leuven

## Overview

BIDS-EEG (`BIDS 1.10.0`, `DatasetType: raw`, BrainVision IEEE `float32`) conversion of the `19`-participant **Selective Visual Attention Decoding Dataset KU Leuven** (`doi:10.5281/zenodo.15665101`, `https://zenodo.org/records/15665101`, `CC-BY-4.0`), accompanying Yao et al. (2025, *IEEE Journal of Biomedical and Health Informatics*, `https://doi.org/10.1109/JBHI.2025.3580261`; `https://arxiv.org/abs/2409.12562`).

## Acquisition and BIDS task label key

- **Hardware and channels (`2048.0 Hz`):** Recorded from `19` healthy young adults (`sub-01`–`sub-19`) using a **BioSemi ActiveTwo** system (`BioSemi B.V., Amsterdam`, `CMS/DRL` active common-mode reference, `50 Hz` line frequency) at `2048.0 Hz` across `68` channels (`64` extended 10-20 `EEG` channels + `4` electrooculogram `EOG` channels, `units = µV`), deposited unchanged at `2048.0 Hz` across `532` continuous BrainVision runs (`28` runs per participant, `21.2701` hours total).
- **Task label key (`28` runs per participant = `14` single-object + `14` superimposed pair runs):**
  - **`task-single<NN>` (`14` runs/participant, `266` runs total, `120.0 s` each):** `0`–`120 s` single-object presentation of stimulus video clip `<NN>` (`01`–`09`, `12`–`16` in `stimuli/stimuli.tsv`; `onset = 0`, `duration = 120`, `trial_type = single`, `stim_onset_s = 0`).
  - **`task-pair<a>x<b>att<c>` (`14` runs/participant, `266` runs total, `~39.17 min`/participant):** Superimposed dual-video segment combining video `<a>` and video `<b>` from **`122 s` of the source clips to video end** (after the `0`–`120 s` single-object lead-in and `2-s` fade-in excluded in the upstream `Superimposed-Object Data` EEGLAB `.set`/`.fdt` files), while the participant selectively attended target video `<c>` (`onset = 0`, `duration = RecordingDuration`, `trial_type = superimposed`, `stim_onset_s = 122`).
- **Repository scope and omitted upstream files:** All `532` upstream EEGLAB `.set`/`.fdt` EEG trials across all `19` participants are converted here. Auxiliary `30 Hz` eye-gaze NumPy arrays (`*_gaze.npy`), `exp_video_creation.pdf`, `download_video.py`, and external third-party copyrighted YouTube video clips are not deposited in this BIDS-EEG repository; clip provenance, timing offsets, and URLs are documented in `stimuli/stimuli.tsv` and at `https://zenodo.org/records/15665101`.

## Citation

- **Upstream dataset (`SourceDatasets`):** `https://doi.org/10.5281/zenodo.15665101` (`https://zenodo.org/records/15665101`)
- **Associated publication:** `https://doi.org/10.1109/JBHI.2025.3580261` (`https://arxiv.org/abs/2409.12562`)

## Licence and ethics status (2026-12-06)

- **Licence recorded for this deposit:** `CC-BY-4.0` (Creative Commons Attribution 4.0 International, matching Zenodo `10.5281/zenodo.15665101`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"The study is approved by the KU Leuven Social and Societal Ethics Committee, and all participants provided written informed consent before the experiment."` (verbatim from Yao et al., `arXiv:2409.12562` Sec. II-B).
