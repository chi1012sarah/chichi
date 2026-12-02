# Magnetically Steered Cardiac Ablation Project

## Project Overview

This project uses Python to simulate magnetic navigation, catheter steering, coil power dissipation, tissue conduction and system integration.

## Instructions

1. Download Cardiac_Ablation_Completed.zip from this repository.
2. Extract the ZIP file.
3. Open a terminal inside the extracted project folder.
4. Install the required libraries:

   pip install -r requirements.txt

5. Run the acceptance tests:

   pytest -q

6. Run the milestone scripts:

   python scripts/m1_navigation_field.py

   python scripts/m2_steering.py

   python scripts/m3_coil_budget.py

   python scripts/m4_tissue.py

   python scripts/m5_system.py

The generated graphs are saved in the figures folder.
