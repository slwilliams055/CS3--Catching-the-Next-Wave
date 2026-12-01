# Catching the Next Wave: Forecasting Influenza Activity in Virginia

## Contents

This repository contains the data, scripts, documentation, and supplemental materials needed to complete a case study exploring the use of time-series forecasting in public health decision-making.

In this case study, you will take on the role of a Data Analyst for the Virginia Department of Health (VDH), investigating whether historical influenza activity can be used to anticipate future flu seasons. Using CDC FluView clinical laboratory data and Seasonal Autoregressive Integrated Moving Average (SARIMA) modeling, you will forecast weekly influenza positivity rates, predict the timing and magnitude of seasonal influenza peaks, and evaluate the reliability of these predictions.

The repository includes:
- A hook document introducing the case study scenario and objectives
- A rubric outlining assignment requirements and deliverables
- The original and preprocessed CDC FluView datasets for Virginia
- Python scripts for data preprocessing, SARIMA model development, and evaluation
- Supplemental materials to support understanding of the data and modeling approach
- Model outputs, including forecast visualizations, performance metrics, seasonal peak predictions, and summary results

The analysis uses historical influenza data from the 2016–17 through 2023–24 seasons to develop and select a SARIMA forecasting model. The model is then evaluated on the 2024–25 and 2025–26 seasons by comparing predicted and observed weekly influenza positivity rates and seasonal peak timing. Forecast performance is assessed using mean absolute error (MAE), root mean squared error (RMSE), and peak prediction errors, with results compared against a seasonal-naïve baseline.

The ultimate goal of this case study is to determine whether these forecasts are reliable enough to inform public health decisions and support preparation for future influenza seasons.

## Getting Started

Before beginning your analysis:

1. Read the Hook Document to familiarize yourself with the case study scenario and your role.
2. Review the Rubric for assignment requirements and expected deliverables.
3. Explore the Supplemental Materials folder for background information and resources related to influenza surveillance and time-series forecasting.
4. Follow the instructions below to set up your environment and reproduce the analysis.

## Software and Platform Selection

### Software Types Used
- Visual Studio Code (VS Code)
- Python 3.13
- Git/GitHub
- Windows 11 / macOS 26.2

### Add-on Packages
- pandas 3.0.3
- numpy 2.4.6
- matplotlib 3.11.2
- statsmodels 0.15.0

### Platforms Used

The original analysis was conducted using Visual Studio Code (VS Code) with Python 3.13 and the VS Code integrated terminal, running on Windows 11 and macOS 26.2.

## Map of Documentation

* Case Study Repository
  * Data: Original and preprocessed datasets used for analysis.
    * README.md: Documentation describing the dataset.
    * ICL_NREVSS_Clinical_Labs.csv: Original data obtained from CDC FluView with filters for Virginia and seasons 2016–17 through 2025–26.
    * VirginiaFlu_cleaned.csv: Initial preprocessed dataset (output of 01_Preprocessing.py).
    * VirginiaFlu.csv: Final preprocessed dataset used for modeling.
  * Scripts:
    * 01_Preprocessing.py
    * 02_Preprocessing2.py
    * 03_Model.py
  * Supplemental Materials: References and 2 educational resources to support completion of the case study.
    * Flu.CDC.pdf
    * README.md
    * References.md
    * Sarima.GeeksForGeeks.pdf
  * Output: Reference outputs from the original analysis.
    * forecast_accuracy_summary.csv: Weekly forecast accuracy (MAE and RMSE).
    * influenza_forecast_comparison.png: Historical data and forecast visualization.
    * model_results_summary.txt: Overall model results and performance summary.
    * sarima_model_comparison.csv: SARIMA model selection.
    * sarima_residual_diagnostics.png: Model residual diagnostics.
    * seasonal_peak_comparison.png: Seasonal peak prediction visualization.
    * seasonal_peak_results.csv: Peak timing and magnitude errors.
    * weekly_forecast_predictions.csv: Actual vs. predicted weekly positivity.
  * README.md
  * Hook.pdf: Introduction to the case study scenario and objectives.
  * Rubric.pdf: Assignment requirements and expected deliverables.

## Instructions for Reproducing Results

### Software and Environment

Ensure that Python and Visual Studio Code are installed on your computer.

Install the required Python packages by running the following command in your terminal:

```bash
pip install pandas numpy matplotlib statsmodels
```

### Data Preprocessing

Both the original CDC FluView dataset and the preprocessed datasets are provided in the `Data` folder.
To reproduce the data preparation process from the original dataset `ICL_NREVSS_Clinical_Labs.csv`, run the following commands in order from the repository's root directory:

```bash
python Scripts/01_Preprocessing.py
python Scripts/02_Preprocessing2.py
```

The first script generates `Data/VirginiaFlu_cleaned.csv`, and the second script generates `Data/VirginiaFlu.csv`.

Review these scripts to understand how the original influenza surveillance data was prepared for time-series modeling. Running these scripts is optional because the final preprocessed dataset is already provided.

### Reproduce Final Results

The preprocessed Virginia influenza dataset required for modeling is provided in the `Data` folder. You do not need to download or preprocess the original CDC FluView dataset to reproduce the final modeling results.

1. **Clone or download** this GitHub repository and open the project folder in Visual Studio Code.

2. **Confirm that the required dataset is available:**
   - `Data/VirginiaFlu.csv`

3. **Install the required Python packages** using the command provided in the Software and Environment section above.

4. **Run the modeling script** from the repository's root directory:

   ```bash
   python Scripts/03_Model.py
   ```

5. **The modeling script will:**
   - Load and validate the preprocessed Virginia influenza dataset.
   - Split the data chronologically into training (2016–17 through 2023–24) and testing (2024–25 through 2025–26) seasons.
   - Develop and select a SARIMA model based on Akaike Information Criterion (AIC).
   - Generate weekly influenza positivity forecasts and compare them against a seasonal-naïve baseline.
   - Evaluate forecast accuracy using MAE, RMSE, and seasonal peak timing and magnitude errors.
   - Generate forecast comparison figures, residual diagnostics, and summary results.
  
     > [Note] The modeling script takes approximately 2–5 minutes to run, depending on your computer. All generated results and visualizations are saved to the `Output/` folder. Running the script will overwrite existing output files with matching filenames.
6. **Review the generated results**, including forecast predictions, performance metrics, figures, and summary files. Reference outputs from the original analysis are provided in the `Output` folder for comparison.

7. **Interpret your findings** and use the assignment rubric to guide the development of your final analysis and public health recommendation.

## Data Source

The data used in this case study was obtained from the Centers for Disease Control and Prevention (CDC) FluView Interactive surveillance platform.

[CDC FluView Interactive](https://gis.cdc.gov/grasp/fluview/fluportaldashboard.html)

Additional information regarding the dataset can be found in the `Data` folder.

## Acknowledgments

This case study was adapted from a time-series forecasting project originally completed for DS 4002 at the University of Virginia by Bryson, Emma, Lily, and Yifan.

[Original Project Repository](https://github.com/emmchung/DS-Project-2)
