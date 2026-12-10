# SHABAH | الشبح

## Wi-Fi CSI-Based Human Activity Recognition and Avatar Visualization

**University of Jeddah**  
College of Computer Science and Engineering  
Department of Computer Science and AI  
Senior Project 1 | Academic Year 2026–2027

## Project Overview

SHABAH investigates device-free Human Activity Recognition (HAR) using Wi-Fi Channel State Information (CSI). The project focuses on recognizing human activities performed by previously unseen participants using prerecorded CSI signals.

The proposed hybrid CNN–BiGRU architecture combines temporal, spectral, and motion-related feature representations.

## Dataset

- Dataset: WiMANS, Kaggle Version 1
- Frequency band: 5 GHz
- Participants: 6
- Recordings: 1,188
- Single-person activity recognition
- Evaluation: Leave-One-Participant-Out (LOPO)

### Activity Classes

- Nothing
- Walking
- Jumping
- Waving
- Relaxed (Sitting Down and Lying Down)

## Primary Model Results

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 93.43% |
| Balanced Accuracy | 93.28% |
| Pooled Macro-F1 | 93.06% |
| Correct Predictions | 1,110 / 1,188 |

## Experimental Evaluation

- Participant-held-out evaluation
- Feature branch ablation study
- Attention versus mean pooling comparison
- Alternative supervised and unsupervised model experiments

## Repository Structure

- `Models/`: Model training notebooks, attention ablation experiments, and primary hybrid checkpoints.
- `Processed_Data/`: Dataset preprocessing notebook, recording manifest, and dataset attribution.

## Project Scope

Senior Project 1 focuses on dataset preparation, model development, offline evaluation, and Unity interface design.

Unity implementation, model integration, and functional testing are planned for Senior Project 2.

## Team Members

- Hutaf Alkhudaydi
- Maram Moulakhila
- Joud Almansour
- Raghad Alharthi
- Atheer Alsaedi

## Supervisor

Dr. Alyah AlQurashi

## Dataset Attribution

This project uses the WiMANS dataset by Huang et al. (ECCV 2024).

Dataset: https://www.kaggle.com/datasets/shuokanghuang/wimans

Original repository: https://github.com/huangshk/WiMANS

See `Processed_Data/LICENSE_DATA.txt` for dataset attribution and licensing information.

## Download Processed Data

Download [features.zip](https://github.com/i2iid/SHABAH/releases/download/v1.0.0/features.zip) from release v1.0.0. The archive is hosted in Releases because of its size. Extract it locally for model training and evaluation, and configure the notebook data paths as needed. See [Processed_Data](Processed_Data/) for preprocessing and attribution.
