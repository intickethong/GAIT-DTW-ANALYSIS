# Gait Similarity Analysis using DTW, RMSD, CMC, and SPM

## Overview

This project investigates the differences between walking and running gait patterns using right knee flexion angle trajectories extracted from motion capture (C3D) files.

The objective is to compare multiple waveform analysis techniques and evaluate how each method quantifies similarity and difference between gait conditions.

Implemented methods:

* Dynamic Time Warping (DTW)
* Root Mean Square Difference (RMSD)
* Coefficient of Multiple Correlation (CMC)
* Statistical Parametric Mapping (SPM)

---

## Dataset

### Participants

* Healthy adults (n = 6)

### Conditions

* Walking
* Running

### Data Type

* Motion Capture (C3D)
* Force Plate (GRF)
* Right Knee Flexion Angle

---

## Analysis Pipeline

```text
C3D Files
    ↓
Marker Filtering
    ↓
Right Knee Flexion Calculation
    ↓
Force Plate Initial Contact Detection
    ↓
Gait Cycle Extraction
    ↓
Time Normalization (0–100%)
    ↓
Subject Mean Waveform
    ↓
DTW / RMSD / CMC / SPM
```

---

## Repository Structure

```text
GAIT-DTW-ANALYSIS
│
├─ README.md
├─ requirements.txt
├─ .gitignore
│
├─ data
│   ├─ raw
│   └─ processed
│
├─ docs
│   └─ analysis_overview.md
│
├─ notebooks
│   ├─ 01_preprocessing_knee_angle.ipynb
│   ├─ 02_dtw_analysis.ipynb
│   ├─ 03_rmsd_analysis.ipynb
│   ├─ 04_cmc_analysis.ipynb
│   ├─ 05_spm_analysis.ipynb
│   ├─ 06_batch_preprocessing.ipynb
│   └─ 07_group_similarity_analysis.ipynb
│
├─ results
│   ├─ figures
│   └─ tables
│
└─ src
```

---

## Methods

### Dynamic Time Warping (DTW)

Measures waveform similarity while allowing temporal misalignment.

Outputs:

* DTW Total Distance
* DTW Normalized Distance
* Warping Path Length

### Root Mean Square Difference (RMSD)

Measures absolute difference between two waveforms.

Interpretation:

* Lower RMSD indicates greater similarity.

### Coefficient of Multiple Correlation (CMC)

Measures waveform consistency.

Interpretation:

* Values closer to 1 indicate stronger agreement.

### Statistical Parametric Mapping (SPM)

Identifies statistically significant differences across the entire gait cycle.

Analysis:

* Paired t-test
* α = 0.05

---

## Results

Generated outputs include:

### Figures

* Group Mean Waveform
* DTW Comparison
* RMSD Comparison
* CMC Comparison
* SPM Statistical Map

### Tables

* Subject-level Similarity Metrics
* Group-level Summary Statistics
* SPM Summary Results

---

## Example Results

### Group Mean Knee Flexion Waveform

![Group Mean Knee Flexion](results/figures/group/group_mean_walk_run.png)

### DTW Example: Walk vs Run

![DTW Walk vs Run](results/figures/dtw/walk1_vs_run1_dtw.png)

### Group DTW Results

![Group DTW](results/figures/group/dtw_normalized_distance_group_bar.png)

### Group RMSD Results

![Group RMSD](results/figures/group/rmsd_group_bar.png)

### Group SPM Result

![Group SPM](results/figures/group/spm_walk_vs_run_group.png)

---

## Key Findings

* Walking and running exhibited distinct knee flexion patterns.
* DTW successfully quantified waveform similarity while accounting for temporal shifts.
* RMSD reflected magnitude differences between conditions.
* CMC quantified waveform consistency.
* SPM identified gait cycle regions with statistically significant differences.

---

## Future Work

* Hip and ankle joint analysis
* EMG waveform comparison
* Multi-joint DTW analysis
* Machine learning classification
* Deep learning feature-space analysis

---

## Author

Inpyo Hong

M.S. Candidate, Biomechanics

Korea University
