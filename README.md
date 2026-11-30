[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001048-blue)](https://doi.org/10.82901/nemar.nm001048)

# Dataset for: Shedding light on the prefrontal correlates of cognitive offloading: A functional near-infrared spectrosco-py study on the supportive effects of a personal knowledge assistant

Prefrontal fNIRS recorded while adults solved modular arithmetic problems after the facts they had collected in a web inquiry were either saved or deleted by a personal knowledge assistant (an interactive sidebar). NEMAR copy of the fNIRS part of the PsychArchives release by Geißler and Gauselmann (2023), converted to BIDS-NIRS (SNIRF). Please cite the original release and the paper.

## What was recorded

- Continuous-wave fNIRS light intensity at 760 and 850 nm over the left and right dorsolateral prefrontal cortex (middle frontal gyrus), one recording per participant (35 to 51 minutes, sampled at 7.8125 Hz).
- The release record describes its content as behavioural data (proportion of recalled facts, reaction times and accuracy in the arithmetic tasks) and prefrontal fNIRS recordings during mental arithmetic. Only the fNIRS recordings are in this copy; the behavioural data stay in the release.

## Participants

- 26 adults (22 female; mean age 25.4 years, SD 6.11), who took part for course credit or 15 euros, as reported in the paper. participants.tsv lists the 26 participant labels only; the release gives no per-participant demographics.

## Task

- Within-subject design, 2 (sidebar saved vs. sidebar deleted) x 2 (first vs. second inquiry), with the order of the saved and deleted trials balanced between participants.
- In each trial participants searched the web for facts needed to answer a fact sheet and could store information in the sidebar. They were interrupted by blocks of modular arithmetic problems; before the interruption the sidebar content was either saved or deleted. They then filled in the fact sheet.
- events.tsv holds the markers as stored in the release (trial_type stim_channel1 to stim_channel11, value 1). The release does not say which marker stands for which phase, so they are kept under their stored names.

## Device and montage

- NIRSport (NIRx Medical Technologies), 8 sources and 8 detectors, two wavelengths, NIRScaps 10-10 cap, recorded with NIRStar at 7.81 Hz (paper).
- Sources at AF3, AF4, AF7, AF8, F3, F4, FC1, FC2 and detectors at FP1, FP2, F1, F2, F5, F6, FC3, FC4 (fOLD v2.2 placement), giving 18 channels (36 channel-wavelength pairs in the files).

## Files

- sub-01 to sub-26, each with nirs/sub-XX_task-nirs_nirs.snirf and its _nirs.json, _channels.tsv, _events.tsv/.json, _optodes.tsv and _coordsystem.json.
- participants.tsv at the root.

## Processing

- The release file Neuro_SemanticDesktop_Data.mat holds one NIRS Brain AnalyzIR toolbox data object per participant. Each object's light-intensity values, time vector, measurement list (source, detector, wavelength) and stimulus marks were written to SNIRF with the values as stored in the object.
- In the paper the authors converted the raw data to light intensity and then to oxygenated and deoxygenated haemoglobin with the modified Beer-Lambert law in the NIRS Brain AnalyzIR toolbox; those processed values are not part of this copy.

## Optode positions
- The recording files now carry optode positions (SNIRF probe/sourcePos3D and detectorPos3D, millimetres) and optodes.tsv lists the same coordinates.
- Source: the probe.optodes table of the NIRS-toolbox objects in the release file 'Neuro_SemanticDesktop_Data.mat' (Name Source-0001..0008 / Detector-0001..0008, X, Y, Z, Units 'mm'). Values are written as stored; nothing was fitted, scaled or re-referenced.
- All 26 objects of the file hold identical coordinates: this is the montage layout of the probe, not per-participant digitised positions.
- The release does not name the coordinate frame, so coordsystem.json says 'Other'. The coordinates give the arrangement of the optodes and their source-detector distances; they are not stated to be head, MNI or 10-20 coordinates.
- Added on 2026-11-28; signal samples, time vectors, channel lists, wavelengths and events are unchanged.

## Licence

- ODC-By-1.0 (Open Data Commons Attribution License), the licence the release states on PsychArchives (https://opendatacommons.org/licenses/by/1-0/). This copy is distributed under the same licence.

## Ethics

> Participants gave written informed consent to participation as well as publication of anonymized data before examination. The study was conducted in accordance with the Declaration of Helsinki (World Medical Association, 2003). Furthermore, the local ethical review committee at the University of Trier (Ethik-Kommission des Senats der Universität Trier) evaluated and approved the study (Decision to motion 72/2018, 11.12.2018).

  (Quoted from the paper, PMC10457398.)

## Citation

- Data: Geißler, C., & Gauselmann, P. (2023). Dataset for: Shedding light on the prefrontal correlates of cognitive offloading: A functional near-infrared spectroscopy study on the supportive effects of a personal knowledge assistant. PsychArchives. https://doi.org/10.23668/psycharchives.12527
- Paper: Geissler, C., Gauselmann, P., Jilek, C., Maus, H., Frings, C., & Tempel, T. (2023). A functional near-infrared spectroscopy study on the prefrontal correlates of cognitive offloading via a personal knowledge assistant. Scientific Reports. https://doi.org/10.1038/s41598-023-39540-5
- The authors' analysis code is published separately on PsychArchives (https://www.psycharchives.org/jspui/handle/20.500.12034/8066) and is not part of this copy.
