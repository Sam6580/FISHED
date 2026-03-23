---
name: ml-model-impl
overview: Implement a Random Forest fish-stress ML pipeline (audio feature extraction, dataset building, training/evaluation, saved model) and a Streamlit real-time MVP that uses mock input first and can later be wired to ESP32 serial chunks.
todos:
  - id: scaffold
    content: "Create initial project scaffold: `src/`, `models/`, `data/`, `requirements.txt`, and a `streamlit_app.py` skeleton with placeholders for data source and inference calls."
    status: pending
  - id: features
    content: Implement `src/features.py` to extract MFCC (13 coeffs, aggregated), RMS energy, spectral centroid (frequency proxy) from a WAV segment, then append `temperature_c` to form the feature vector used by both training and inference.
    status: pending
  - id: dataset
    content: Implement `src/dataset.py` to build `X,y` from `data/metadata.csv` when present; otherwise generate the synthetic Normal vs Stress dataset using temperature/energy/frequency distributions from the docs.
    status: pending
  - id: train
    content: Implement `src/train.py` to train `RandomForestClassifier(n_estimators=100, random_state=42)`, evaluate (accuracy/precision/recall/F1 + confusion matrix), optionally tune `stress_threshold` to prioritize recall, and save `models/fish_stress_model.pkl` + artifact JSON.
    status: pending
  - id: inference
    content: Implement `src/inference.py` to load saved model/artifacts and expose `predict_from_audio(...)` that returns `status`, `stress_proba`, and demo PSI (`PSI = stress_proba * 100` initially).
    status: pending
  - id: realtime-mock
    content: Implement `src/realtime_input.py` with `MockSensorStream` to simulate normal->disturbance->stress episodes and yield `(audio_source, temperature_c)` on each tick; add an `Esp32SerialStream` stub interface for later replacement.
    status: pending
  - id: streamlit
    content: "Implement `streamlit_app.py` UI and live update loop: call inference each tick, display fish status, PSI, and sensor values, and run with mock stream by default (matching PRD’s real-time dashboard requirement)."
    status: pending
isProject: false
---

## Overview

Build an end-to-end ML component for the Fish Stress Detection System described in [ProjectMariyan_PRD.md](DOCU/ProjectMariyan_PRD.md) and the ML training steps in [ProjectMariyan_KNOWLEGDE.md](DOCU/ProjectMariyan_KNOWLEGDE.md) / [ProjectMariyan_INSTRUCTIONS.md](DOCU/ProjectMariyan_INSTRUCTIONS.md):

- Convert fish sound + temperature into numeric features (MFCC + Energy/Frequency + Temp)
- Train `RandomForestClassifier` and save the model
- Evaluate with recall prioritized
- Provide an inference API for real-time updates
- Provide a Streamlit dashboard that updates continuously using a **mock stream** first (per your preference), with a clear seam to replace it with ESP32 serial input later

## Proposed repository layout (new)

- `data/`
  - `raw_audio/` (optional) WAV files
  - `metadata.csv` (optional) columns: `file_path,label`
- `models/`
  - `fish_stress_model.pkl`
  - `model_artifacts.json` (feature config/thresholds)
- `src/`
  - `features.py` (MFCC/energy/frequency extraction)
  - `dataset.py` (build X/y from audio files; synthetic fallback)
  - `train.py` (train, evaluate, save)
  - `inference.py` (load model, predict, compute PSI)
  - `realtime_input.py` (mock stream now; ESP32 serial hook later)
- `streamlit_app.py` (dashboard + live updating)
- `requirements.txt` (Python deps)

## Data model and feature vector

Follow the documents’ feature intent: `[MFCC..., Energy, Frequency, Temp]` → label (`Normal` vs `Stress`) as described in [ProjectMariyan_KNOWLEGDE.md](DOCU/ProjectMariyan_KNOWLEGDE.md) and [ProjectMariyan_PRD.md](DOCU/ProjectMariyan_PRD.md).

Concretely, implement features from a WAV segment:

- MFCC: use `librosa.feature.mfcc` and aggregate each coefficient with mean (and optionally std for richer vectors)
- Energy: RMS energy (librosa)
- Frequency: spectral centroid (mean) as “frequency/pitch proxy”
- Temperature: supplied from UI/input (scalar)

Example feature schema (for training/inference consistency):

```text
feature_vector = [mfcc_1_mean, ..., mfcc_13_mean, rms_energy, spectral_centroid_mean, temperature_c]
```

## Training pipeline (offline)

1. `src/dataset.py`
  - Load audio from `metadata.csv` (audio paths) when available
  - Extract features per file/segment and assemble `X`, `y`
  - If no metadata/raw audio exists yet, generate a synthetic dataset using the ranges in [ProjectMariyan_KNOWLEGDE.md](DOCU/ProjectMariyan_KNOWLEGDE.md) (normal ~27–28C, stress ~30–32C; higher/lower energy & frequency distributions)
2. `src/train.py`
  - Train `RandomForestClassifier(n_estimators=100, random_state=42)` (per docs)
  - Evaluate on a holdout split (80/20) using metrics required by PRD: accuracy, precision, recall (priority), F1; show confusion matrix
  - Use probability outputs to tune a `stress_threshold` if needed to improve recall
  - Save:
    - model file: `models/fish_stress_model.pkl`
    - artifact JSON: feature configuration and threshold used
3. `models/` folder ensured

## Inference pipeline (used by dashboard)

1. `src/inference.py`
  - `predict_features(feature_vector)`
  - `predict_from_audio(audio_source, temperature_c)` which:
    - runs the same feature extraction as training
    - runs the model
    - maps probability to:
      - `status`: `Normal` vs `Stressed`
      - `PSI` (demo-friendly): start with a direct mapping like `PSI = stress_proba * 100` (PRD describes PSI as a weighted score; we can refine weighting later once feature-level weights are defined)

## Streamlit “real-time” MVP (mock input now)

1. `realtime_input.py`
  - Implement `MockSensorStream` that simulates:
    - periodic “episodes” (normal then disturbance/stress)
    - temperature values in the documented ranges
    - audio input strategy for demo:
      - MVP option A: use a single uploaded WAV repeatedly, varying only temperature and injecting light noise before feature extraction
      - MVP option B: if multiple WAVs exist, randomly pick from label groups
  - Provide an interface that returns `(audio_chunk_or_path, temperature_c)` at each tick
  - Leave a clearly marked `Esp32SerialStream` stub for later (COM port → chunked audio bytes + temperature)
2. `streamlit_app.py`
  - Sidebar controls:
    - upload WAV (optional) or “use sample audio” toggle (once you provide samples)
    - current temperature (manual override) and/or mock-stream temperature
    - threshold slider (optional, default from artifacts)
  - Main panel:
    - current fish status
    - PSI score
    - current sensor values
  - Live update loop using `st.empty()` + `time.sleep()` while “Start” is enabled

## Acceptance criteria (from PRD)

- Prediction latency target: structure inference so it runs well under 1 second for the MVP (short audio window / pre-aggregation)
- Real-time dashboard updates
- Recall target: ensure evaluation report includes recall; optionally adjust `stress_threshold` to prioritize stressed recall (PRD: 70%+ target)
- Clear demo cause-effect: mock stream introduces disturbance → dashboard shows alert

## Implementation sequence

1. Create base project scaffolding (`requirements.txt`, `src/`, `models/`, `streamlit_app.py` skeleton)
2. Implement feature extraction (`src/features.py`) and dataset builder (`src/dataset.py`)
3. Implement training + evaluation + model saving (`src/train.py`)
4. Implement inference (`src/inference.py`)
5. Implement mock real-time stream + Streamlit loop (`realtime_input.py`, `streamlit_app.py`)
6. Later: replace `MockSensorStream` with `Esp32SerialStream` to read ESP32 data chunks

## Minimal testing plan

- Run training on synthetic fallback first and verify:
  - confusion matrix prints
  - model artifact files are created
- Run Streamlit with a WAV upload and verify:
  - status + PSI updates on each tick
  - feature extraction/inference uses consistent feature schema

