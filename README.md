# Prosody Analysis: Tamil Speech vs ESPnet TTS

![Python](https://img.shields.io/badge/python-3.10+-blue)
![License](https://img.shields.io/badge/license-MIT-green)

How do pitch (F0), energy, duration and pauses change with sentence type, emphasis and emotion, and how closely do pretrained TTS models reproduce that behaviour?

This repo answers it in two parts:

1. **Human speech (Tamil).** 12 recordings analysed with Praat via [Parselmouth](https://github.com/YannickJadoul/Parselmouth).
2. **Machine speech (English).** Five experiments on two pretrained ESPnet models, [`ljspeech_fastspeech2`](https://huggingface.co/kan-bayashi/ljspeech_fastspeech2) and [`ljspeech_vits`](https://huggingface.co/kan-bayashi/ljspeech_vits), compared against my own English recordings.

> **Scope:** single speaker, small sample. Everything below is an observation from these recordings, not a general claim about Tamil or English prosody.

---

## Key findings

| Question | What I found |
|---|---|
| Does a question sound different from a statement? | Yes. Mean F0 was higher for questions (sentence 1: 167 to 210 Hz, sentence 2: 161 to 209 Hz), but both forms still fell at the end. In my Tamil recordings the question was marked more by raised pitch than by a final rise. |
| Does emphasis show up in pitch? | Yes. F0 peaked at the emphasised word: Ravi (~308 Hz at 0.36 s), netru (~283 Hz at 0.93 s) and Chennai (~283 Hz at 1.27 s). Energy differences were less clear than pitch differences. |
| What does emotion change? | Neutral was flattest (peak ~185 Hz). Happy (~340 Hz) and angry (~300 Hz) had much larger pitch movement and were louder than neutral. |
| Does adding "?" make a TTS model rise? | Only inconsistently. FastSpeech2 showed a clear final rise on 1 of 3 pairs (~150 to 200 Hz). VITS raised pitch over much of the sentence but with no consistent final rise. |
| Human vs FastSpeech2 on questions | The model is flatter. My mean F0 rose by 50 to 61 Hz from statement to question, the model's by only 10 to 16 Hz. |
| Does FastSpeech2 speed control change pitch? | No. Alpha 0.7 / 1.0 / 1.3 gave 1.53 / 2.16 / 2.79 s with mean F0 steady at about 195 to 197 Hz. Only timing changes. |
| FastSpeech2 vs VITS run-to-run | FastSpeech2 is deterministic (same length every run, 1.765 s, F0 217.6 to 218.9 Hz). VITS varied from 1.718 to 2.043 s because it samples noise at inference. |
| What does FastSpeech2 do with stress? | Stressed vowels got longer predicted durations (average 9.8 frames) than unstressed ones (5.8) on the one sentence tested. |

### Figures

| Statement vs question (F0) | Emphasis (F0) | Emotion (F0) |
|---|---|---|
| ![](figures/f0_sq_s1.png) | ![](figures/f0_emphasis.png) | ![](figures/f0_emotion.png) |

| Human vs FastSpeech2 | FastSpeech2 predicted durations | VITS: 3 runs |
|---|---|---|
| ![](figures/human_vs_tts_1.png) | ![](figures/durations.png) | ![](figures/runs_VITS.png) |

### Human vs FastSpeech2: F0 range on questions

| Question | Human (Hz) | FastSpeech2 (Hz) |
|---|---|---|
| You are a saviour? | 150 | 98 |
| She is coming to the party? | 183 | 108 |
| The train leaves at six? | 174 | 129 |

F0 range here is the 5th to 95th percentile.

---

## Part 1: Human speech

**Recordings (12):** 3 statements, 3 yes/no questions, 3 emphasis versions of one sentence (emphasis on Ravi, netru and Chennai) and 3 emotions (neutral, happy, angry).

**Features per recording**

| Feature | How it is measured |
|---|---|
| F0 | Praat pitch tracker, floor 75 Hz, ceiling 500 Hz, unvoiced frames set to NaN |
| Energy | Mean Praat intensity (dB) |
| Duration | Length after trimming leading and trailing unvoiced audio |
| Pauses | Runs where intensity drops more than 25 dB below the peak for at least 0.2 s |

The full table is in [`results/features.csv`](results/features.csv).

## Part 2: ESPnet TTS

| Experiment | Question |
|---|---|
| 2b-1 | Does adding "?" change the pitch? |
| 2b-2 | How does human question prosody compare with FastSpeech2? |
| 2b-3 | What does the speed control (alpha) change? |
| 2b-4 | How do FastSpeech2 and VITS differ across repeated runs? |
| 2b-5 | What does FastSpeech2 predict for duration, pitch and energy per token? |

---

## Repo structure

```
prosody-analysis-tts/
  README.md
  requirements.txt
  prosody.py                  # feature extraction (F0, energy, duration, pauses)
  tts_experiments.py          # ESPnet experiments
  notebooks/
    prosody_analysis.ipynb    # the full walkthrough
  tests/
    test_prosody.py           # pause counting on synthetic audio
  data/                       # recordings (see data/README.md)
  figures/                    # plots used above
  results/
    features.csv              # extracted features for all 12 recordings
```

## Run it

```bash
git clone https://github.com/chay123-crypto/prosody-analysis-tts.git
cd prosody-analysis-tts
pip install -r requirements.txt

# extract features from the recordings
python prosody.py data/ --out results/features.csv

# or open the notebook
jupyter lab notebooks/prosody_analysis.ipynb
```

The ESPnet install is heavy, so use a fresh virtual environment.

## Tests

```bash
pip install pytest
python -m pytest
```

The tests build synthetic audio (a 150 Hz tone with silent gaps) and check that `pauses_counts` finds the right number of pauses, ignores gaps shorter than `min_pause`, and respects the `min_pause` setting. They need no recordings.

---

## Limitations

- **One speaker, 12 recordings.** Nothing here supports a claim about speakers in general.
- **Pitch-tracking errors.** A few isolated points near 75 to 100 Hz and 350 Hz look like tracker errors and inflate some F0 ranges.
- **Only one pause was detected** across the 12 recordings (sentence 3, statement), so the pause feature says little about the rest.
- **Different languages.** Part 1 is Tamil and Part 2 is English (LJSpeech models), so the human vs TTS comparison uses my English recordings, not the Tamil ones.
- **Not a pure acoustic-model comparison.** FastSpeech2 uses Griffin-Lim as its vocoder, so FastSpeech2 vs VITS differences mix model and vocoder effects.
- **Single sentence for the duration analysis** in 2b-5, so the stress result is suggestive only.

## Acknowledgements

- [ESPnet](https://github.com/espnet/espnet) and the pretrained models by [kan-bayashi](https://huggingface.co/kan-bayashi)
- [LJSpeech](https://keithito.com/LJ-Speech-Dataset/) dataset
- [Praat](https://www.fon.hum.uva.nl/praat/) and [Parselmouth](https://github.com/YannickJadoul/Parselmouth)

## License

MIT. See [LICENSE](LICENSE).
