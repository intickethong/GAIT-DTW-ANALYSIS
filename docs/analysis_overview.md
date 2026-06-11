# Gait Similarity Analysis using DTW, RMSD, CMC, and SPM

## Project Overview

This project investigates the differences between walking and running gait patterns using right knee flexion angle trajectories extracted from C3D motion capture data.

The primary objective is to compare multiple waveform analysis techniques and evaluate how each method quantifies similarity and difference between gait conditions.

The analysis pipeline includes:

1. Dynamic Time Warping (DTW)
2. Root Mean Square Difference (RMSD)
3. Coefficient of Multiple Correlation (CMC)
4. Statistical Parametric Mapping (SPM)

---

## Dataset

### Participants

* Healthy adults (n = 6)

### Conditions

* Walking
* Running

### Data Source

* Motion Capture C3D files
* Right knee flexion angle calculated from marker trajectories

### Marker Configuration

Primary markers:

* RASIS
* RKNEE_L
* RKNEE_M (if available)
* RANKLE_L
* RANKLE_M (if available)

For datasets without medial markers, lateral markers were used automatically.

---

## Processing Pipeline

### Step 1. Marker Filtering

Marker trajectories were filtered using a fourth-order Butterworth low-pass filter.

Parameters:

* Sampling rate: 100 Hz
* Cutoff frequency: 10 Hz

### Step 2. Right Knee Flexion Calculation

Knee flexion angle was calculated using:

* Hip → Knee vector
* Knee → Ankle vector

The internal joint angle was converted to flexion angle:

Knee Flexion = 180° − Internal Angle

### Step 3. Gait Event Detection

Initial Contact (IC) events were detected using vertical ground reaction force (GRF).

Processing steps:

1. Sign inversion of Fz
2. Low-pass filtering
3. Thresholding
4. Initial Contact detection

### Step 4. Gait Cycle Extraction

Each gait cycle was defined as:

IC(n) → IC(n+1)

### Step 5. Time Normalization

All gait cycles were normalized to:

0–100% gait cycle

using linear interpolation (101 points).

### Step 6. Subject Mean Waveform

Multiple gait cycles were averaged within each subject to obtain a representative waveform.

---

## Similarity Metrics

### Dynamic Time Warping (DTW)

Purpose:

* Quantifies waveform similarity while allowing temporal misalignment.

Outputs:

* DTW Total Distance
* DTW Normalized Distance
* Warping Path Length

### Root Mean Square Difference (RMSD)

Purpose:

* Measures absolute waveform difference.

Interpretation:

* Lower RMSD indicates higher similarity.

### Coefficient of Multiple Correlation (CMC)

Purpose:

* Measures waveform consistency.

Interpretation:

* Values closer to 1 indicate stronger agreement.

---

## Statistical Parametric Mapping (SPM)

SPM was applied to evaluate statistically significant differences between walking and running waveforms across the entire gait cycle.

Analysis:

* Paired t-test
* α = 0.05

Output:

* Significant gait cycle regions showing differences between conditions.

---

## Project Outputs

### Figures

* Mean gait waveform
* DTW comparison
* RMSD comparison
* CMC comparison
* SPM statistical map

### Tables

* Subject-level similarity metrics
* Group-level summary statistics
* SPM results summary

---

## Limitations

* Small sample size (n = 6)
* Only right knee flexion angle analyzed
* Healthy adults only
* Single-session data

---

## Future Work

* Hip and ankle joint analysis
* EMG waveform analysis
* Multi-joint DTW
* Deep learning feature space comparison
* Subject classification using machine learning
