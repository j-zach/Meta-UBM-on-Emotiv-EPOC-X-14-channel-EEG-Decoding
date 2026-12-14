# Meta UBM on a simulated Emotiv EPOC X (14-channel EEG decoding)

Does Meta's Universal Brain Model (UBM Tiny) still improve EEG decoding when only a consumer headset's 14 channels are available?

## Setup

**Data:** MNE sample dataset (60-channel EEG).

**Simulated headset:** 14 of the 60 electrodes, matched to the Emotiv EPOC X 10-20 positions (AF3, F7, F3, FC5, T7, P7, O1, O2, P8, T8, FC6, F4, F8, AF4).

**Features:** raw signal vs UBM tokens.

**Classifier:** ridge classifier, 5-fold cross-validation.

**Reference:** the same pipeline on the full 60-channel EEG.

## Results

| Channels | Features | Accuracy (5-fold CV, mean ± SD) |
|---|---|---|
| 14 (EPOC X layout) | Raw | TBD |
| 14 (EPOC X layout) | UBM tokens | TBD |
| 60 (full) | Raw | TBD |
| 60 (full) | UBM tokens | TBD |

## Limitations

This simulates the EPOC X **channel layout only**. It does not model the headset's noise, sampling rate, saline electrodes or signal quality, so real-device performance is likely to be lower.

## Run it

Open the notebook in this repo in Google Colab and run all cells.
