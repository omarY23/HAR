# Activity Onset Detection | PPG-DaLiA

**Wearable ACC + EDA · 15 subjects · Random Forest and Temporal Convolutional Networks**

Detect **when an activity begins** in highly imbalanced sensor streams. We benchmarked steady-state activity recognition, then explored temporal onset detectors.

## Pipeline

```mermaid
flowchart LR
    A[ACC + EDA] --> B[8 s past + 8 s current + 8 s future]
    B --> C[TCN: onset + activity scores]
    C --> D[Peak selection → onset time]
```

> **Offline:** the model sees 8 seconds of future signals. Localization error and real-time latency are different measures.

## Experimental results

![Onset event F1 and false alarms per hour across models](assets/onset_results.png)

**Onset detection:** S1 development evaluation, 5-second matching tolerance. The **Past–Current–Future TCN** achieved the highest observed event F1 (**0.125**) with **2.74 false alarms/hour**, but detected only **1 of 8** annotated onsets. Training objectives and settings differ between runs; these figures are **not a controlled architecture benchmark**.

**Activity recognition (Random Forest, LOSO, steady-state windows):** accuracy improved from **59.12%** (8 s baseline) to **67.40%** (8 s enhanced features) and **70.95%** (24 s enhanced features). These are *not* onset metrics.

## Findings and direction

- **Transient ≠ onset:** preceding transient intervals ranged from **1–771 s** on S1.
- Direct boundary prediction and segmentation generated frequent false alarms; a four-type transition-aware head did **not** improve S1 detection.
- **Current research baseline:** the 24-second Past–Current–Future TCN. Next: refine event localization and verify results through subject-independent evaluation with all tuning confined to training/validation subjects.

**Evaluation:** event precision, recall and F1; false alarms/hour; timing error. Results are exploratory and S1 has been used during development.
