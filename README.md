# X-Ray Attenuation Simulation & Energy Optimization

# Overview
This project is a computational model developed in Python to simulate X-ray attenuation across different biological tissues. The main objective is to determine the optimal X-ray energy levels that satisfy strict physical and clinical criteria: adequate optical contrast, sufficient photon collection at the detector, and safe radiation absorption levels for the patient.

# Τechnologies & Tools
* **Python** 
* **Pandas** (Data ingestion, structuring, and Excel I/O operations)
* **NumPy** (Vectorized mathematical calculations and exponential modeling)

# Key Features
* **Data Extraction:** Automated extraction of primary linear absorption coefficients directly from raw Excel datasets, bypassing metadata headers.
* **Mathematical Modeling:** Custom algorithms to calculate photon flux, absolute optical contrast, and total radiation absorption based on exponential decay physical laws.
* **Automated Filtering:** Application of logic-based constraints to isolate energy levels (MeV) that meet specific diagnostic thresholds for soft tissue, bone, and blood.
* **Automated Export:** Dynamic appending of the calculated results back to the original Excel file (`.xlsx`) using `openpyxl` without overwriting existing data structures.

# Context
Developed as a technical project for the **MSc in Computational Medicine & Biology** (University of Thessaly).
