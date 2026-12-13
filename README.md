# Predicting Warranty Claim Risk on Commercial PVC Roofing Systems

**MGT 661 Final Project** – Supervised machine learning approach to estimating the probability of a covered warranty claim within five years of installation on commercial low-slope PVC roofing systems.

**Author:** Jen Miller  
Northwood University | DeVos Graduate School of Management

## Business Problem
Warranty claims on commercial PVC roofs generate material, labor, and reputation costs. This project builds a practical classification model using installation, quality-assurance, contractor, and climate features so that quality-assurance and warranty teams can flag higher-risk jobs early for targeted re-inspections or contractor coaching. Target impact: 15–25% reduction in preventable claims (future pilot).

## Data Note
The file `data/processed_installations.csv` is **synthetic**. It was constructed to reflect published industry patterns (including Verisk roof-loss statistics) and the feature relationships described in the project paper. In a real deployment this file would be replaced with a manufacturer’s internal records.

## Setup
```bash
pip install -r requirements.txt
