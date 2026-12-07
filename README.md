# Quantum-Deepfake-Detection-with-Vertical-QVC-and-Adaptive-Routing

A hybrid classical–quantum deepfake video detection system combining computer vision, Vertical Variational Quantum Circuits (VQCs), and adaptive resource-aware routing.

## Overview

This project explores quantum machine learning for REAL and DEEPFAKE video classification. It uses YuNet and pretrained ResNet18 for facial feature extraction, PCA for dimensionality reduction, and four independent Vertical Variational Quantum Circuits (QVCs) for quantum feature processing.

An adaptive routing mechanism is also implemented to reduce the average number of circuit executions while evaluating the trade-off between computational resources and classification performance.

## Architecture

```text
Input Video
    |
8-Frame Sampling
    |
YuNet Face Detection
    |
ResNet18 Feature Extraction
    |
512-D Features
    |
Mean Pooling
    |
PCA (512 -> 16)
    |
Importance-Based Feature Allocation
    |
4 Vertical Quantum Circuits
(4 Qubits Each)
    |
    +---------------------+
    |                     |
 Full B4 Execution    Adaptive Routing
    |                     |
 Feature Fusion       Early Exit
    |                     |
    +----------+----------+
               |
        REAL / DEEPFAKE
```

## Methodology

1. **Video preprocessing:** Eight frames are sampled from each video, and faces are detected using YuNet.
2. **Feature extraction:** Pretrained ResNet18 generates 512-dimensional frame-level features. Mean pooling produces a video-level representation.
3. **Dimensionality reduction:** PCA reduces the feature representation from 512 to 16 dimensions.
4. **Feature allocation:** The 16 features are distributed among four independent 4-qubit QVCs using importance-based allocation.
5. **Quantum processing:** The circuits use RY/RZ rotations, ring CNOT entanglement and Pauli-Z expectation measurements.
6. **Feature fusion:** In full B4 execution, the four circuit output vectors are concatenated into a 16-dimensional representation for classification.
7. **Adaptive routing:** A distilled neural network decides whether to stop or execute another QVC based on the available circuit outputs and execution mask.

## Adaptive Routing

The adaptive router uses the architecture:

`20 → 32 → 16 → 1`

It uses ReLU activations in its hidden layers and Sigmoid in its output layer.

- QVC execution order: QVC4 → QVC3 → QVC2 → QVC1.
- Early-exit threshold: 0.55.
- Final classification threshold: 0.50.

The router attempts to reduce unnecessary circuit executions while maintaining useful classification performance.

## Experimental Results

| Metric | Full B4 | Adaptive |
|---|---:|---:|
| Accuracy | 68.22% | 57.75% |
| Precision | 67.05% | 56.76% |
| Recall | 71.56% | 64.83% |
| F1-score | 69.23% | 60.53% |
| ROC-AUC | 74.66% | 61.24% |
| Average QVCs | 4.00 | 1.83 |
| Circuit reduction | 0% | 54.32% |

The adaptive approach achieves a 54.32% reduction in average circuit executions, with a corresponding decrease in classification performance. This highlights the resource-performance trade-off.

## Dashboard

The project includes an interactive Streamlit dashboard with:

- Live Video Analysis - Tested on videos (REAL/DEEPFAKE) from the dataset and even from foreign datasets.
- Quantum Decision Trace
- Resource–Performance Analysis
- Experimental Evidence
- Reproducibility Audit

## Technologies Used

- Python
- PyTorch
- PennyLane
- OpenCV and YuNet
- Scikit-learn
- Streamlit
- NumPy
- Google Colab

## Limitations

- Quantum circuits are simulator-based; physical quantum hardware was not used.
- The adaptive routing approach reduces circuit executions at the cost of classification performance.
- Temporal mean pooling does not explicitly capture frame ordering or motion.
- The results do not establish quantum advantage over classical approaches.

## Project Objective

To investigate how vertically partitioned variational quantum circuits and adaptive routing can be applied to deepfake video detection, with particular emphasis on the trade-off between classification performance and circuit execution requirements.
