# Onlina

**Onlina: Conformal Gating and Online Learning for Trustworthy Computational Pathology**

## Abstract

Pathology foundation models produce strong slide representations, yet static downstream classifiers struggle in clinical deployment. They can lose calibration under hospital shift, miss rare diseases, and fail to accommodate new diagnoses. Direct online retraining also risks catastrophic forgetting, while self-training can amplify out-of-distribution (OOD) errors. We present Onlina, a lightweight, backbone-agnostic framework for online learning on frozen slide embeddings. It combines an adaptive OOD Meta-Gate, a streaming classifier, and conformal prediction sets without backpropagation. This pipeline further defers unfamiliar or uncertain slides to pathologists before release. Clinician verdicts and sparse audits guide subsequent model updates. Curated promotion allows selected rare diagnoses to become reportable classes. Across lung and brain tumor benchmarks with simulated clinician feedback, selective supervision approaches fully supervised accuracy. By contrast, self-training substantially degrades accuracy and calibration under hospital shift. Moreover, Onlina incorporates new diagnostic classes while retaining accuracy on previously learned classes.

*Code release coming soon.*
