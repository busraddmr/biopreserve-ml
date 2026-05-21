# BioPreserve ML

BioPreserve ML is a machine learning supported decision system for screening antimicrobial peptides that may be used as natural food preservatives.

The project combines biological rule filtering, a Random Forest classifier, pathogen compatibility checks, and food matrix constraints in a single pipeline. It also includes a FastAPI backend and a React/Vite frontend for running peptide screening from a web interface.

## Live Demo

https://bio-preserve-ml-1.onrender.com/

## Features

- Peptide feature extraction from amino acid sequences
- Biological filtering based on length, charge, hydrophobicity, and key amino acid ratio
- AMP activity prediction with a trained Random Forest model
- Food matrix and pathogen compatibility checks
- CSV upload support for custom peptide lists
- Candidate report generation
- FastAPI backend and React frontend

## Project Structure

```text
Bio-Preserve-ML/
├── backend/              # FastAPI API
├── frontend/             # React + Vite interface
├── data/                 # Small project data and configuration files
├── data_ingestion/       # Dataset build scripts
├── features/             # Peptide feature extraction
├── ml/                   # Model training and saved model
├── gorseller/            # Report figures and tables
├── pipeline.py           # Main screening pipeline
├── split_and_retrain.py  # Train/test split and model retraining
├── run_test_stats.py     # Pipeline statistics
├── Dockerfile
└── render.yaml
```

Large raw datasets, generated reports, output files, and helper figure-generation scripts are excluded from Git with `.gitignore`.

## Dataset Files

The repository keeps only the smaller files needed to run or demonstrate the project:

- `data/amp_dataset.csv`
- `data/database_peptides.csv`
- `data/biological_rules.json`
- `data/food_context.json`
- `data/raw/custom_sample_amp_data.csv`
- `data/raw/plant_amps.csv`

Large DRAMP CSV files and generated outputs are not included in the repository.

## Installation

### Backend

```bash
cd backend
pip install -r requirements.txt
```

Start the API:

```bash
uvicorn main:app --reload
```

The API will run at:

```text
http://localhost:8000
```

Swagger documentation:

```text
http://localhost:8000/docs
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend development server usually runs at:

```text
http://localhost:5173
```

## Usage

Run the pipeline from Python:

```bash
python pipeline.py
```

Retrain the model:

```bash
python split_and_retrain.py
```

View pipeline statistics:

```bash
python run_test_stats.py
```

## API Overview

Main endpoints:

- `GET /api/health`
- `GET /api/options`
- `GET /api/run-pipeline`
- `POST /api/run-pipeline`
- `GET /api/reports/{filename}`
- `POST /api/food-matrices`
- `POST /api/pathogens`

## Model

The current model is a Random Forest classifier saved as:

```text
ml/model.pkl
```

It uses four peptide features:

- sequence length
- net charge
- hydrophobic ratio
- key amino acid ratio

## Deployment

The project includes a `Dockerfile` and `render.yaml` for deployment on Render.

## Team

Istanbul Sabahattin Zaim University  
Engineering and Natural Sciences Faculty  
Design Project, 2026
