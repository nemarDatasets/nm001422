[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001422-blue)](https://doi.org/10.82901/nemar.nm001422)

# Data from: Observation-related activity in the human motor cortex increases with effector anthropomorphicity

## What this dataset is

This BIDS `ieeg` derivative dataset contains intracortical single-unit firing-rate recordings (`20 ms` bins / `50 Hz`) from two participants (`sub-T11`, `sub-T17`) enrolled in the BrainGate2 pilot clinical trial (NCT00912041) during Jittered Dots, Naive Jittered Dots, and Virtual Effector observation/attempted-movement tasks, released on Dryad alongside Gusman et al. (2026, *PNAS*, doi:10.1073/pnas.2537457123).

## Source and license

- **Upstream source**: https://datadryad.org/dataset/doi:10.5061/dryad.37pvmcw08 (`doi:10.5061/dryad.37pvmcw08`, version `2`)
- **License**: `CC0-1.0`
- **Companion publication**: Gusman, J., Beckman, Z., Singer-Clark, T., et al. (2026). *Observation-related activity in the human motor cortex increases with effector anthropomorphicity*. PNAS, doi:10.1073/pnas.2537457123 (preprint: doi:10.64898/2026.04.24.720491).

## Converted vs. omitted upstream files

- **Converted**: All 7 `.mat` files (`sAs_JDTask_T11.mat`, `sAs_NaiveJDTask_T11.mat`, `sAs_VETask_T11.mat`, `sAs_JDTask_T17_6d.mat`, `sAs_JDTask_T17_6v.mat`, `sAs_VETask_T17_6d.mat`, `sAs_VETask_T17_6v.mat`) converted into 11 `50 Hz` `IEEE_FLOAT_32` BrainVision `ieeg` recordings across 9 sessions (`7` for `sub-T11`, `2` dual-area sessions `acq-area6d` + `acq-area6v` for `sub-T17`, totaling **15.5352 hours**) with trial presentation/go/hold events and ARS ratings in `*_events.tsv`.
- **Omitted**: The original `.mat` containers and nested `spikeTrains` raw timestamp structures were omitted after exporting the 50 Hz firing-rate time series and trial events.

## Contents

- **Participants**: `2` (`sub-T11`, `sub-T17`; `age` and `sex` set to `n/a` in `participants.tsv`).
- **Sessions & recordings**: `9` sessions, `11` BrainVision recordings totaling **15.5352 hours** at `50 Hz`.

## Ethics

> This research was conducted under an Investigational Device Exemption granted by the US Food and Drug Administration (IDE #G090003; CAUTION: Investigational device. Limited by Federal law to investigational use) and with approval from the Institutional Review Boards of Massachusetts General Hospital (#2009P000505), the Providence VA Medical Center, and Brown University.

Source: Gusman et al. (2026) Dryad release README (https://datadryad.org/dataset/doi:10.5061/dryad.37pvmcw08).
