# Meta UBM on a simulated Emotiv EPOC X (14-channel EEG decoding)

Does Meta's Universal Brain Model (UBM Tiny) still improve EEG decoding when only a consumer headset's 14 channels are available?

## Key finding

The UBM gain survives on 14 channels for **visual** (checkerboard left/right) decoding: +12.5 points, close to the +13.9 seen with all 60 channels. It **disappears** for auditory (tone left/right) decoding and mostly disappears for the 4-stimulus task.

## Setup

**Data:** MNE sample dataset (60-channel EEG).

**Simulated headset:** 14 of the 60 electrodes, matched to the Emotiv EPOC X 10-20 positions (AF3, F7, F3, FC5, T7, P7, O1, O2, P8, T8, FC6, F4, F8, AF4).

**Features:** raw signal vs UBM tokens.

**Classifier:** ridge classifier, 5-fold cross-validation.

**Reference:** the same pipeline on the full 60-channel EEG.

## Results

Accuracy (%), mean over 5 CV folds. Gain = UBM minus raw signal, in percentage points.

| Task | Chance | 60-ch signal | 60-ch UBM | 60-ch gain | EPOC X signal | EPOC X UBM | EPOC X gain |
|---|---|---|---|---|---|---|---|
| 4 stimuli | 25 | 68 | 77 | +8.7 | 64 | 66 | +2.4 |
| Tone: left / right | 50 | 56 | 67 | +11.0 | 59 | 57 | -2.1 |
| Checkerboard: left / right | 50 | 77 | 91 | +13.9 | 76 | 88 | +12.5 |

Results recorded 2026-12-14 on Google Colab, Python 3.13.18, universal-brain 0.1.1, mne 1.13.2, torch 2.14.1+cpu, scikit-learn 1.6.1, numpy 2.4.6. UBM weights download from the Hugging Face Hub and aren't version-pinned, so numbers may shift slightly in later runs.

## Interpretation

With all 60 channels, UBM tokens beat the raw signal on every task. On the EPOC X layout, the gain holds only for the visual task. This is consistent with the headset's channel coverage: it keeps occipital and parietal electrodes (O1, O2, P7, P8), but has little central coverage, which matters for auditory responses. Both tone conditions on the EPOC X layout are also close to chance, with wide fold-to-fold spread, so the -2.1 should be read as "no gain" rather than a real loss.

These are single-run results with 5 folds and no significance testing, so treat them as a pilot.

## Limitations

This simulates the EPOC X **channel layout only**. It does not model the headset's noise, sampling rate, saline electrodes or signal quality, so real-device performance is likely to be lower.

## Run it

Open the notebook in this repo in Google Colab and run all cells.

## Credit

Adapted from Meta FAIR's [`eeg_meg_decoding` tutorial](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/eeg_meg_decoding.ipynb) in [facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain) (Banville et al., 2026). Data: [MNE sample dataset](https://mne.tools/stable/documentation/datasets.html#sample).

## Licence

Code adapted from universal-brain is Copyright (c) Meta Platforms, Inc. and affiliates, used under the [MIT licence](https://github.com/facebookresearch/universal-brain/blob/main/LICENSE). The UBM weights are licensed [CC BY-NC 4.0](https://huggingface.co/facebook/universal-brain-tiny) (non-commercial use only).
