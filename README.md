# Drug Bioactivity Prediction: SARS-CoV-2 Main Protease

## Overview
This project analyses the bioactivity of compounds tested against the 
SARS-CoV-2 Main Protease (3CL Protease) using real pharmaceutical data 
from the ChEMBL database. Compounds are classified as active or inactive 
based on their IC50 values.

## Background
The SARS-CoV-2 Main Protease is essential for viral replication — it cuts 
a large polyprotein into functional pieces the virus needs to replicate. 
Blocking this protease stops viral replication, making it a key drug target 
for COVID-19 treatment. This is the same target as Pfizer's Paxlovid.

## Key Findings
- Downloaded 6,039 compounds from ChEMBL database
- 3,099 compounds (51%) classified as active (IC50 < 1000 nM)
- 2,940 compounds (49%) classified as inactive (IC50 > 1000 nM)
- Active compounds show IC50 values clustered close to 0 nM indicating high potency

## Technologies Used
- Python 3.11
- Pandas
- Matplotlib
- ChEMBL Web Resource Client

## Data Source
ChEMBL Database — European Bioinformatics Institute (EMBL-EBI)
Target: SARS-CoV-2 Main Protease (ChEMBL ID: CHEMBL4523582)
https://www.ebi.ac.uk/chembl/

## Author
Douae Mohib — Biotechnology Student, FH Aachen
