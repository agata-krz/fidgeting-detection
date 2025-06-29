# Fidgeting Detection Analysis

## Description  
A Python-based analysis pipeline to detect and compare physical restlessness (fidgeting) using wearable sensor data. The goal is to support digital biomarker research by identifying behavioral changes before and after medication, using objective metrics from accelerometer signals.

---

## Features
- Loads sensor data from `.xls` Excel files  
- Computes total acceleration magnitude  
- Visualizes movement intensity and variability over time  
- Calculates summary statistics across conditions (fidgeting, normal, still)  
- Detects fidgeting episodes and extracts frequency, duration, and intensity  

## File Structure
```bash
10-scientific-question/
├── fidgeting_1.xls             # Fidgeting sensor recording
├── normal.xls                  # Normal movement recording
├── still.xls                   # Very still recording
├── fidgeting_analysis.ipynb    # Jupyter notebook with all analysis steps
├── Fidgeting.pptx              # Final presentation slides
└── README.md                   # Documentation
```

## Requirements
- Python 3.10+  
- Jupyter Notebook  
- pandas  
- numpy  
- matplotlib  
- xlrd (`pip install xlrd` for `.xls` support)

## Installation
1. Clone or download the project folder  
2. Create a virtual environment (optional but recommended):  
   ```sh
   python -m venv venv
   source venv/bin/activate  # or venv\\Scripts\\activate on Windows
   ```
3. Install dependencies:  
   ```sh
   pip install pandas numpy matplotlib xlrd
   ```
4. Launch the notebook:  
   ```sh
   jupyter notebook fidgeting_analysis.ipynb
   ```

## Usage
1. Open the Jupyter notebook  
2. Run all cells step by step:
   - Load sensor files
   - Compute acceleration metrics
   - Visualize signal data
   - Analyze fidgeting episodes
3. Use the results (plots + summary stats) for comparison and reporting

---

## Notes
- Adjust the `rolling_std` threshold to fine-tune fidget detection  
- The analysis assumes data was collected using the Sensor Data Collector App  
- Works best when sensor samples are evenly spaced in time  

## Author  
Agata Krzyżaniak