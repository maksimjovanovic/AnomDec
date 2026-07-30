# AnomDec

AnomDec is an explainable machine learning system for detecting suspicious player behavior in Counter-Strike 2 demo files.

## Project status

The project is currently in the initial design and setup phase.

## Initial scope

The first version of AnomDec will focus on:

- parsing Counter-Strike 2 demo files
- extracting player aiming and combat behavior
- engineering explainable behavioral features
- detecting suspicious aiming patterns
- evaluating anomaly detection and classification models
- presenting model decisions through interpretable metrics

## Planned architecture

The system will consist of the following components:

1. Demo parsing
2. Data preprocessing
3. Feature engineering
4. Machine learning models
5. Model evaluation
6. Explainability
7. API
8. Visualization interface

## Project structure

```text
AnomDec/
├── configs/
├── data/
├── docs/
├── models/
├── notebooks/
├── reports/
├── src/
│   ├── api/
│   ├── evaluation/
│   ├── features/
│   ├── models/
│   ├── parsing/
│   ├── preprocessing/
│   ├── utils/
│   └── visualization/
├── tests/
├── main.py
├── requirements.txt
└── README.md