# EcoSort
### Development of an Automated Waste Classification System Using Convolutional Neural Networks

**Course:** Software Engineering 2  
**Institution:** Laguna University – College of Computing Studies  
**Program:** BS Computer Science – Specialization in Data Science  
**Academic Year:** 2026–2027, Second Semester  
**Group:** 13  
**Researchers:** Hans Andrew P. Armenta and Gianne L. Arrieta

## Project Overview
EcoSort is a proposed image-based waste classification system. A user will submit an image of a waste item, and a trained Convolutional Neural Network (CNN) will predict one of the project's selected categories: cardboard, glass, metal, paper, plastic, or trash.

The project is currently in the proposal and planning stage. The model and web application have not yet been implemented. No accuracy or performance result is claimed.

## Research Focus
The project will investigate CNN-based image classification for the six selected waste categories. The initial experimental plan is to compare:
1. A baseline CNN trained without data augmentation.
2. The same CNN trained with an agreed data augmentation strategy.

The comparison will use the same data partitions and evaluation procedure. The final architecture, split, and training settings will be documented before experimentation.

## Proposed Dataset
TrashNet is being considered as the initial dataset candidate:
- Repository: https://github.com/garythung/trashnet
- Dataset listing: https://huggingface.co/datasets/garythung/trashnet

Dataset download, sample inspection, integrity checks, and verification of image licensing/usage conditions must be completed before treating the dataset as approved for use.

## Proposed Technology Stack
- Python – primary programming language
- TensorFlow/Keras – CNN development and training candidate
- NumPy – numerical operations
- Matplotlib – plots and training curves
- scikit-learn – evaluation metrics
- Flask – proposed web backend
- HTML, CSS, JavaScript – proposed user interface
- Google Colab – candidate training environment
- Git/GitHub – version control and collaboration

These are proposed choices and may be revised after the team's framework comparison and instructor feedback.

## Planned Repository Structure
```text
EcoSort/
├── data/                 # Dataset instructions/metadata; do not commit large or restricted data
├── docs/                 # Proposal, feasibility pack, architecture, reports
├── notebooks/            # Exploratory data analysis and model experiments
├── src/
│   ├── model/            # Data pipeline, CNN training and inference code
│   └── web/              # Flask application and web interface
├── tests/                # Unit and integration tests
├── .gitignore
└── README.md
```

## Getting Started
The repository is being prepared. Installation instructions will be added after dependencies and supported Python versions are finalized. Do not assume the application is currently runnable.

## Team and Collaboration
Both researchers are expected to contribute to coding, analysis, testing, documentation, and review. Proposed lead assignments are recorded in `docs/task_backlog.csv`; confirm the division together before treating it as final.

## Project Controls
- Record meaningful changes in Git commits.
- Do not commit passwords, API keys, private data, or large dataset archives.
- Keep original dataset files unchanged and document preprocessing.
- Record actual experiment settings and results; do not fabricate results.
- Use issues or the task backlog to track work.

## Current Status
**Week 01 – Conceptualization and technology selection.** The repository currently contains planning documentation. Model training and web application implementation are future tasks.
