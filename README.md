[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001593-blue)](https://doi.org/10.82901/nemar.nm001593)

# Spatiotemporal dynamics of odor representations in the human brain revealed by EEG decoding

This raw EEG dataset contains all 220 BioSemi BDF recordings from the EEG session of Kato et al. (2022). Each of the 22 participants contributed 10 runs of an odor presentation task with pleasantness ratings.

## Source

Kato et al., Zenodo, version 1, [10.5281/zenodo.6387085](https://doi.org/10.5281/zenodo.6387085). The data are distributed under CC-BY-4.0 (see LICENSE). The associated article is [Kato et al., PNAS (2022)](https://doi.org/10.1073/pnas.2114966119).

## Participants and runs

The study enrolled 26 participants and retained 22 for analysis. All 22 are represented here. The authors' Figure 1 script lists the full subject codes. Each code groups ten BDF filenames in the archive's RawData folder. The conversion assigns one numeric BIDS label per distinct full code and preserves the two-digit run suffix as run-01 through run-10. The subject code includes a prefix, so the trailing subject number alone cannot distinguish participants. Earlier releases incorrectly counted each file as a different participant.

The label task-odor denotes the EEG experiment in which participants smelled ten odors and rated pleasantness. The paper describes five sessions over four days. Only the EEG session is included here. The four other sessions measured sensory judgments.

## Scope and acquisition

The BDF files retain the acquired signals at 2048 Hz. The patient, recording, date and time fields carry standardized anonymous values. Scan times are n/a. The authors' offline mastoid referencing, filtering, artifact correction and resampling procedures are separate from these raw recordings.

The BioSemi ActiveTwo system uses common mode sense (CMS) and driven right leg (DRL) feedback. The 64 scalp electrodes follow the international 10–20 system. Each channels table groups the scalp electrodes and eight external inputs (EXG1–EXG8) as 72 EEG channels. The paper describes two mastoid and two eye electrodes. The authors' PREP script uses channels 69 and 70 for offline mastoid referencing. We retain the external input labels without assigning undocumented locations.

All recordings have a Status trigger channel. There are 170 recordings with 73 channels and 50 with 81 channels. The latter include eight additional analog inputs (Ana1–Ana8) marked MISC.

## Events and other source files

The Status channel retains the triggers. The authors' main_processing script selects codes 2, 3, 6, 7, 9, 10, 16, 17, 21 and 22 with an offset of 65280. The events tables contain 6596 recorded pulses across 220 runs. Onset and duration describe the electrical pulse. Odor delivery latency and stimulus duration cannot be inferred from pulse width. Subtract 65280 from the recorded 16-bit value to recover the odor number, as in the authors’ remove_trials script. Missing triggers have not been reconstructed. The 220 accompanying trial text files in the source archive contain trial numbers, odor numbers, pleasantness ratings and reaction times. They remain at Zenodo along with the perceptual data, processed data, analysis results, scripts and supporting documents.

The derivatives/neuralreport directory contains a light quality control report for this BIDS organization.

## Ethics

Kato et al. (2022), Materials and Methods

> Written informed consent was obtained from the subjects before conducting the experiments. The study was approved by the ethics committee of the University of Tokyo and in accordance with the Declaration of Helsinki.
