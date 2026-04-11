# IDRiD Retinal Lesion Segmentation Project

This repository contains baseline and extended diabetic retinopathy lesion segmentation experiments on IDRiD data.

## Project Files

- `baseline_segmentation.ipynb`: Baseline binary segmentation training and evaluation.
- `improved_segmentation_experiments.ipynb`: Standard vs pretrained U-Net comparison and error analysis.
- `bonus_extensions.ipynb`: Bonus multiclass segmentation and severity scoring experiments.

## Setup

1. Create and activate a Python virtual environment.
2. Install dependencies:

```powershell
pip install -r requirements.txt
```

## Configuration (.env)

The notebooks are portable by default and use project-root-relative paths.

- If no `.env` file is present, the code uses the repository root for all paths.
- If you need custom local paths, create a `.env` file in the project root.
- Use `.env.example` as a template.

### Supported Variables

- `DATA_ROOT`: Directory that contains `DR_Training_Set` and `DR_Testing_Set`.
- `CHECKPOINT_DIR`: Directory for saving and loading model checkpoints (`.pth`).
- `REPORT_DIR`: Directory for generated text reports.

### Defaults (when variables are unset)

- `DATA_ROOT` -> project root
- `CHECKPOINT_DIR` -> project root
- `REPORT_DIR` -> project root

### Quick Start

Copy `.env.example` to `.env` and set only what you need.

Example:

```dotenv
DATA_ROOT=.
CHECKPOINT_DIR=.
REPORT_DIR=.
```

Or use custom local folders:

```dotenv
DATA_ROOT=D:/datasets/idrid
CHECKPOINT_DIR=./artifacts/checkpoints
REPORT_DIR=./artifacts/reports
```

Notes:

- Relative values are resolved from the project root.
- Keep `.env` local and untracked; `.env` is already listed in `.gitignore`.
