[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001729-blue)](https://doi.org/10.82901/nemar.nm001729)

# Cortical correlates of a translating point-light walker; an event-related potentials study

BIDS conversion of the EEG dataset deposited at Zenodo under https://zenodo.org/records/20044 (DOI: 10.5281/zenodo.20044, CC0-1.0). The source deposit contains 13 participants (S1-S13), each recorded during passive observation of point-light walker (PLW) animations. This conversion includes all 39 source files (13 subjects x .eeg/.vhdr/.vmrk) without omission.

## Participants

Thirteen participants (sub-01 through sub-13) are included, corresponding to source files S1-S13. No demographic information (age, sex, handedness) is available in the upstream Zenodo record. The published study (Inuggi et al., 2018) describes participants as right-handed adults; individual demographics were not deposited. The source file naming S{n} maps directly to BIDS sub-{n:02d}.

## Task: plw

Participants passively observed animations of a point-light walker (PLW). Four stimulus conditions were presented within a single continuous recording session per participant:

| trial_type        | value | Condition                                      |
|-------------------|-------|------------------------------------------------|
| Stimulus/S  1     |     1 | cwalker: coherent PLW presented in place       |
| Stimulus/S  2     |     2 | twalker: coherent PLW translating across screen|
| Stimulus/S  3     |     3 | cscrambled: scrambled PLW presented in place   |
| Stimulus/S  4     |     4 | tscrambled: scrambled PLW translating across   |

Additional trigger codes (S 5, S 6, S 7, S 8, S 10, S 11, S 14, S 15, S 255) are present in the data files but are not described in the upstream Zenodo deposit. BrainVision segment and comment markers (New Segment/, Comment/actiCAP not connected) are retained as-is.

## Sampling rates

Sub-02 (S2) and sub-13 (S13) were recorded at 250 Hz. Sub-01 and sub-03 through sub-12 were recorded at 1000 Hz. This difference exists in the source files and is reflected verbatim in the BIDS conversion; no resampling was performed. Each subject eeg.json sidecar reports the correct SamplingFrequency.

## Total recording time

7.38 hours across all 13 participants (measured from file headers).

## EEG equipment

64-channel BrainAmp system (Brain Products) with actiCAP active electrodes. Recordings in BrainVision format (.eeg/.vhdr/.vmrk). Reference and ground electrodes are not documented in the upstream record (EEGReference: n/a).

## License

CC0-1.0. The upstream Zenodo deposit is in the public domain.

## Ethics

The study has been conducted according to the principles expressed in the revised Declaration of Helsinki (World Medical Association General Assembly, 2008) and was approved by the local ethical committee of ASL-3 ("Azienda Sanitaria Locale," local health unit) of Genova, Italy. All participants provided written informed consent before the experiment began. Source: Inuggi et al. (2018), Front. Psychol. 9:303, doi:10.3389/fpsyg.2018.00303.

## Citation

Inuggi A, Campus C, Keuroghlanian A, Vastano R, Pozzo T. Observation of Point-Light-Walker Locomotion Induces Motor Resonance When Explicitly Represented; An EEG Source Analysis Study. Front Psychol. 2018;9:303. doi:10.3389/fpsyg.2018.00303

## Source

Dataset record: https://zenodo.org/records/20044 (DOI: 10.5281/zenodo.20044)
