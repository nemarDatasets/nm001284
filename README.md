[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001284-blue)](https://doi.org/10.82901/nemar.nm001284)

# Replication Data for: Cue-based modulation of pain stimulus expectation: do ongoing oscillations reflect changes in pain perception? A Registered Report

This NEMAR copy contains the raw 64-channel scalp EEG subset (39 participants, one continuous BioSemi BDF recording per participant, 52.01 h) converted from Version 3.0 (released 2024-03-26, 113 files) of the Harvard Dataverse record https://doi.org/10.7910/DVN/40ZRQR (https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/40ZRQR&version=3.0). The title above is the published title of that source record; participant code S29's Letswave-only EEG, processed EEG tables, ratings, MATLAB session/experiment files and R/Letswave scripts are not included here and remain in the source release.

## What this dataset is

Raw scalp EEG (BioSemi, 64 channels, BDF) from 39 healthy adults in a registered-report study of whether ongoing brain oscillations follow cue-induced changes in pain perception. Participants received 50 s trials of sustained periodic (0.2 Hz) thermonociceptive stimulation at low, medium or high intensity, each preceded by a visual cue announcing a low or a high intensity, and rated expected and perceived intensity. One continuous recording per participant (`task-cuepainexpectation`). EEG only: the record's ratings, session files, processed EEG features and analysis scripts are not included. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

## Source

- Source title: Replication Data for: Cue-based modulation of pain stimulus expectation: do ongoing oscillations reflect changes in pain perception? A Registered Report
- Source record: Leu, Chiara (2024). Harvard Dataverse, Version 3.0 (released 2024-03-26, 113 files; Version 1.0 had 89 files without `EEG data - original`, Version 2.0 added the 41 files of `EEG data - original` with identical file IDs/MD5s to Version 3.0, and Version 3.0 is the exact release harvested here), https://doi.org/10.7910/DVN/40ZRQR , https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/40ZRQR&version=3.0
- Licence of the source record: CC0 1.0 (public domain dedication). This dataset is distributed under the same licence (`CC0-1.0`).
- Publication: Leu, C., Glineur, E., & Liberati, G. (2024). Cue-based modulation of pain stimulus expectation: do ongoing oscillations reflect changes in pain perception? A registered report. Royal Society Open Science, 11(6), 240626. https://doi.org/10.1098/rsos.240626 . Its Methods and Data accessibility sections state that all anonymized raw datasets are in Harvard Dataverse at 10.7910/DVN/40ZRQR. The record's description says the study was published as a Registered Report with the Peer Community in Registered Reports (PCI-RR); that registration is not a source of this dataset.

## What was converted and what was left out

- Converted: the 39 BDF files in the record's folder `EEG data - original` (participant codes S1 to S40 without S29), one BIDS recording per file. One of them is named `S25 - first 4 trials not saved.bdf` in the source; its recording is converted as deposited.
- Left out from `EEG data - original`: the EEG of participant code S29, which the record holds only as a Letswave dataset (`ds S29 left.lw6` and `ds S29 left.mat`), not as a BDF file. It was not converted.
- Left out from the other folders: `EEG data - processed` (4 tables of extracted frequency-of-interest peaks), `Letswave pre-processing` (pipelines and notes), `MATLAB` (experiment script, cue figures, a zip archive), `MATLAB session file` (40 per-participant session files with randomisation and ratings), `Ratings` (9 rating tables), `Statistical Analysis` (R Markdown files and a Letswave pipeline) and the record's README. They remain available in the source record.
- The BDF signal data were not modified. The BDF header's start date and the patient and recording identification fields were anonymised.

## Participants and recordings

- Participant count: the publication states that 40 healthy participants were recruited. The record holds a BDF recording for 39 of the 40 participant codes; participant code S29's EEG is only in Letswave format (see above). This dataset therefore has 39 participants.
- Subject labels are the participant numbers of the source file names, zero-padded (`sub-01` to `sub-40`, without `sub-29`). `participants.tsv` lists the labels only; no demographic data were added.
- Recordings: 39 continuous recordings, one per participant, 52.01 h in total, measured from the file headers (64 to 100 minutes each).
- Task label `cuepainexpectation`: the cue-based expectation modulation paradigm described in the publication (five blocks of 50 s stimulation trials with matched or unmatched low/high cues, followed by intensity ratings).
- Events: no `events.tsv` files were written. Trigger codes are in the BDF `Status` channel; the record does not document the code values.

## Channels and sampling rate

Each recording has 65 channels: 64 scalp EEG electrodes (10-10 system, as described in the publication) and the trigger channel `Status`. 38 recordings are sampled at 1024 Hz and one (`sub-01`) at 2048 Hz, as recorded.

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (section 2.1, Participants, and its Ethics statement): "The local Research Ethics Committee approved all experimental procedures (Commission d’Ethique Hospitalo-Facultaire Saint-Luc UCLouvain, B403201316436)."

## Citation

Please cite the source record (Leu, 2024, Harvard Dataverse, https://doi.org/10.7910/DVN/40ZRQR , version 3.0) and the publication (Leu, Glineur & Liberati, 2024, https://doi.org/10.1098/rsos.240626).
