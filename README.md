# Diabetes Risk Check India

A data-driven screening webapp for undiagnosed and future diabetes risk in Indian adults.

## Why
India has a high burden of undiagnosed diabetes. Lab testing everyone is costly, but simple non-invasive risk scores using age, waist circumference, BMI, family history, and lifestyle can identify high-risk people who need HbA1c testing first.

## What it does
- Single common input form, no duplicate questions
- Calculates IDRS (India), FINDRISC (Finland), and ADA (USA) together
- Shows score, risk group, cutoff, and recommended next action
- Compare tab: variables, total score, AUC, sensitivity, specificity
- About tab: paper, population, limitation, and reference for each score

## Architecture
PubMed papers -> Raw extraction as-is -> Structured JSON -> Streamlit webapp
No scoring points are hardcoded in Python. The app loads JSON files from data/ and builds inputs and calculations from them.

## Disclaimer
For screening and education only. Not a medical diagnosis. Consult a healthcare professional and confirm with HbA1c / blood glucose testing.
