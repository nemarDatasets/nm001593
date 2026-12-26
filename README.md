# Spatiotemporal dynamics of odor representations in the human brain revealed by EEG decoding

This BIDS dataset converts the Zenodo deposit `10.5281/zenodo.6387085` (version 1, CC-BY-4.0), which reproduces the results of Kato et al. (2022), *PNAS*, `10.1073/pnas.2114966119`.

## Contents

- **220** BIDS subject folders (`sub-001` to `sub-220`), each with **one** BioSemi `.bdf` EEG recording (`task-rest`).
- Per-recording channel counts: **73** channels (72 EEG + 1 `Status` trigger channel) in 170 recordings (e.g., `sub-051`), and **81** channels (72 EEG + 8 BioSemi analog auxiliary channels `Ana1`-`Ana8` + 1 `Status` trigger channel) in 50 recordings (e.g., `sub-001`). All recordings are sampled at **2048 Hz**.
- Task label note: filenames retain the `task-rest` label from the initial conversion; the underlying experiment is the odor presentation and EEG decoding paradigm reported in Kato et al. (2022), *PNAS* (`10.1073/pnas.2114966119`).
- The paper reports 22 subjects retained for analysis, from 26 enrolled. The 220 `sub-*` folders correspond to individual BDF recording files flattened to sequential subject IDs (`sub-001`–`sub-220`) during initial BIDS conversion; the upstream Zenodo deposit does not include a folder-to-participant mapping table, so this README does not assert one.
- The paper describes five sessions over four days; the upstream Zenodo deposit provides 220 individual BDF files without a folder-to-session/participant mapping table, so this README does not assert how many sessions are included in the 220 flattened `sub-001`–`sub-220` folders.

## Paradigm and Electrode Layout

- **Paradigm (Kato et al., 2022, *PNAS*, `10.1073/pnas.2114966119`)**: Participants underwent an olfactory presentation and EEG decoding experiment across five sessions over four days (odor stimuli, trial structure/timing, and task instructions are described in the published article; the upstream Zenodo deposit `10.5281/zenodo.6387085` v1 does not include a separate stimulus-list or trial-timing table).
- **Electrode layout (from `*_channels.tsv`)**: BioSemi ActiveTwo 64-channel 10-20 scalp EEG montage (`Fp1`, `AF7`, `AF3`, `F1`, `F3`, `F5`, `F7`, `FT7`, `FC5`, `FC3`, `FC1`, `C1`, `C3`, `C5`, `T7`, `TP7`, `CP5`, `CP3`, `CP1`, `P1`, `P3`, `P5`, `P7`, `P9`, `PO7`, `PO3`, `O1`, `Iz`, `Oz`, `POz`, `Pz`, `CPz`, `Fpz`, `Fp2`, `AF8`, `AF4`, `AFz`, `Fz`, `F2`, `F4`, `F6`, `F8`, `FT8`, `FC6`, `FC4`, `FC2`, `FCz`, `Cz`, `C2`, `C4`, `C6`, `T8`, `TP8`, `CP6`, `CP4`, `CP2`, `P2`, `P4`, `P6`, `P8`, `P10`, `PO8`, `PO4`, `O2`), plus 8 external channels (`EXG1`-`EXG8`), 1 `Status` (`TRIG`) channel, and—in the 50 81-channel recordings—8 BioSemi analog auxiliary channels (`Ana1`-`Ana8`).

## Events

There are no `*_events.tsv` files. Event triggers are stored in the BioSemi `Status` (`TRIG`) channel inside each `.bdf` recording (`*_channels.tsv` lists this channel with type `TRIG` in all 220 recordings). Inspection of `sub-001/eeg/sub-001_task-rest_eeg.bdf` (first 200 s) shows a baseline of `65280` (`0xFF00`) with low-byte trigger pulses (`code & 0xFF`) `2, 3, 6, 7, 9, 10, 16, 17, 21, 22` (2–4 samples wide). The upstream Zenodo record (`10.5281/zenodo.6387085`, v1) does not provide an odor-to-trigger-code lookup table.

## Directory layout

```
dataset_description.json
participants.tsv
participants.json
README.md
CHANGES
LICENSE
.bidsignore
.gitignore
sub-001/ ... sub-220/
    sub-XXX_scans.tsv
    eeg/
        sub-XXX_task-rest_eeg.bdf
        sub-XXX_task-rest_eeg.json
        sub-XXX_task-rest_channels.tsv
```

`acq_time` in every `*_scans.tsv` is `n/a`.

## Source & License

- Source: Zenodo `10.5281/zenodo.6387085`, `https://doi.org/10.5281/zenodo.6387085` (version 1, `CC-BY-4.0`).
- Publication: Kato et al. (2022), *PNAS*, `10.1073/pnas.2114966119`.
- License: `CC-BY-4.0` (see `LICENSE`).

## Ethics

The study was approved by the ethics committee of the University of Tokyo and in accordance with the Declaration of Helsinki. Written informed consent was obtained from the subjects before conducting the experiments (Kato et al., 2022, PNAS, doi:10.1073/pnas.2114966119).

## References

Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

## Privacy

All 220 `.bdf` 256-byte headers have been scrubbed in place to anonymized BIDS sentinels (`X X X X`, `Startdate X X X X`, `01.01.85`, `00.00.00`). No signal samples or annotations were altered.
