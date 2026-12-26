[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001172-blue)](https://doi.org/10.82901/nemar.nm001172)

# Overnight Polysomnographic Records of Patients with Chronic Disorders of Consciousness, Part 1

**Combined BIDS release of Parts 1 and 2.** This copy contains 38 raw overnight polysomnography recordings from patients with chronic disorders of consciousness. It includes all 23 available EDFs from Part 1 and 15 of the 16 from Part 2. The dataset title follows the first Mendeley record.

## Dataset overview

Overnight clinical polysomnographic (PSG) recordings in BIDS `raw` EEG format from adult inpatients with chronic disorders of consciousness (vegetative state / unresponsive wakefulness syndrome and minimally conscious state) resulting from traumatic, anoxic, vascular, or inflammatory brain injury at the Federal Research and Clinical Center of Intensive Care Medicine and Rehabilitology (Moscow, Russia). This repository combines recordings from both parts of the Mendeley Data release by Julia Nekrasova, Mikhail Kanarskii, and Dmitriy Yankevich:

- Part 1 (*Overnight Polysomnographic Records of Patients with Chronic Disorders of Consciousness, Part 1*, Version 2): https://data.mendeley.com/datasets/7byy6n8fwr/2 (`10.17632/7byy6n8fwr.2`, CC-BY-4.0) — 23 EDF+ recordings (`369.86 hours`)
- Part 2 (*Overnight Polysomnographic Records of Patients with Chronic Disorders of Consciousness, Part 2*, Version 2): https://data.mendeley.com/datasets/cz4mp794z7/2 (`10.17632/cz4mp794z7.2`, CC-BY-4.0) — 15 of its 16 EDF+ recordings (`226.52 hours`)
- Companion study: Nekrasova et al. (2020), *Sleep Medicine: X*, https://doi.org/10.1016/j.sleepx.2020.100024

Total duration across all 38 EDF+ files (`task-overnightpsg`) is `596.38 hours` measured directly from the EDF headers.

## Source

This dataset redistributes two Mendeley Data records by Julia Nekrasova, Mikhail Kanarskii and Dmitriy Yankevich, both under CC-BY-4.0:

- Part 1, Version 2: https://data.mendeley.com/datasets/7byy6n8fwr/2, DOI https://doi.org/10.17632/7byy6n8fwr.2
- Part 2, Version 2: https://data.mendeley.com/datasets/cz4mp794z7/2, DOI https://doi.org/10.17632/cz4mp794z7.2

The recordings are described in Nekrasova et al. (2020), *Sleep Medicine: X*, https://doi.org/10.1016/j.sleepx.2020.100024. Both Mendeley records list Julia Nekrasova, Mikhail Kanarskii and Dmitriy Yankevich as contributors. The `Authors` field follows those lists. DataCite lists Julia Nekrasova alone as creator.

Both Mendeley records direct readers to the Supplementary Data folder in Part 1 for demographic and clinical information. This BIDS copy omits the supplementary documents and contains no diagnosis, etiology or sleep-stage scores. Its `participants.tsv` contains only `participant_id`.

## Directory layout

- Each `sub-*/eeg/` directory contains one EDF+ recording, an EEG JSON sidecar and a channel table. The 37 recordings with markers also have event tables and event dictionaries.
- The root contains the dataset description, participant table and dictionary, README, licence and change history.
- `code/events_code_table.json` describes marker codes. The quality-control report is in `derivatives/neuralreport/`.

## Participant count and scope

The study describes 40 patients. Part 1 covers numbers 1–24, but its file list has no `10.edf`. Part 2 covers numbers 25–40. Its `36.edf` was absent from the original 15-file BIDS conversion of Part 2. The conversion history gives no reason for that omission. The file is listed in the [Part 2 source](https://data.mendeley.com/datasets/cz4mp794z7/2).

The 38 subject directories use the two-digit recording numbers, with gaps at 10 and 36. The task label `overnightpsg` denotes overnight polysomnography. The three omitted Word documents in Part 1 cover demographic and clinical characteristics, radiological characterization and software for sleep pattern analysis.

## Acquisition, channel layouts, and sampling rates

Recordings were collected overnight (afternoon/evening to the following morning) using a `SOMNOmedics SOMNOscreen plus` PSG system (`50 Hz` mains) with six Ag/AgCl 10-20 scalp EEG electrodes (`F3`, `F4`, `C3`, `C4`, `O1`, `O2`) referenced to earlobe electrodes (`A1`, `A2`), cross-montage EOG (`EOG1`, `EOG2`), deltoid EMG, and optional bipolar ECG (`ECG 2`). Across the 38 EDF+ files, total stored signal channels vary according to which unipolar/bipolar derivations and auxiliary sensors were exported:

- `24` channels in `29` recordings: unipolar (`F3, F4, C3, C4, O1, O2, A1, A2, EOG1, EOG2`) and bipolar (`F3:A2, F4:A1, C3:A2, C4:A1, O1:A2, O2:A1, EOG1:A2, EOG2:A1, EOG1:A1, EOG2:A2`) derivations, `EMG`, `EMG+`, `EMG-`, and `ECG 2`.
- `23` channels in `7` recordings: identical layout without `ECG 2` (`ECG 2` is present in `30` of the `38` files).
- `9` channels in `1` recording (`sub-25`): `EMG` plus the 8 unipolar channels (`EOG1, EOG2, F3, F4, C3, C4, O1, O2`; no `:A1/:A2` bipolar derivations).
- `25` channels in `1` recording (`sub-35`): the 24-channel layout plus photoplethysmogram `Pleth` (typed `MISC`, `128 Hz`, units `n/a`).

`SamplingFrequency: 256.0` in `*_eeg.json` reflects the highest channel sampling rate in each EDF+ data record, while exact per-channel rates are recorded in `*_channels.tsv`: scalp `EEG` channels are `128 Hz` across recordings except `sub-07` where `A2` and `O1` are `64 Hz`; `EOG2` derivations are `128 Hz`; `EOG1` is `256 Hz` in `22` recordings and `128 Hz` in `16`; its derivations `EOG1:A1` and `EOG1:A2`, absent from `sub-25`, are `256 Hz` in `21` recordings and `128 Hz` in `16`; `EMG`, `EMG+`, `EMG-`, and `ECG 2` are `256 Hz`; and `sub-35` `Pleth` is `128 Hz`. Per-channel filter settings (`HP:0.2Hz LP:35.0Hz` on EEG, `HP:0.2Hz LP:10.0Hz` on EOG, `HP:10.0Hz` + `50 Hz` notch on EMG, `HP:0.2Hz LP:1000.0Hz` + `50 Hz` notch on ECG) come from the EDF+ channel headers. The channel tables give the high-pass and low-pass settings and units (`uV`, or `n/a` for `Pleth`). Only the EDF+ headers give the notch settings. EDF header patient/recording fields were anonymized, the header start date was set to `01.01.85` and the start time to `00.00.00`. The original time of day cannot be recovered from these headers.

## Events and quality-control derivatives

- `*_events.tsv` and `*_events.json` preserve the EDF+ annotation markers present in 37 of the 38 files (`code/events_code_table.json`): specifically `37` instances of `'Старт измерения'` (`value=1`, "Start of measurement", Russian SOMNOscreen system label decoded from CP1251 to UTF-8, one at the start of each of the 37 annotated files) and `5` instances of `'Patient Marker'` (`value=2`) (zero patient-identifying strings).
- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching both upstream Mendeley Data v2 records).
- Ethics approval (from Nekrasova et al., 2020, https://doi.org/10.1016/j.sleepx.2020.100024, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "This study was carried out in compliance with the Declaration of Helsinki and was approved by the Ethical Committee of Federal Research and Clinical Center of Intensive Care Medicine and Rehabilitology. Patients’ relatives provided written informed consent for the participation in the study."
