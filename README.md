# bathing-water-GLUC-FCM-XAI
Accompanying machine lerning code for the study "High temporal variability in beta-D-glucuronidase activity, together with online flow cytometric fingerprints, improves prediction of microbial bathing-water quality and identifies naturalized sediment-associated *E. coli* using explainable AI"

This study uses high-resolution beta-D-glucuronidase activity to indicate *E. coli* levels together with flow cytometric and hydrometeorological data to identify the most important drivers of feacal contamination at the site. Additionally, this study explores the potential of using flow cytometric measurements as a FIB surrogate to indicate microbial compromised water quality more efficiently. 

The respository contains the Jupyter notebooks that were used for the machine learning anlyses used in this study inlcuding 
  - Machine Learning code for Random Forest models 
  - Feature selcetion procedure for the LSTMs models
  - Machine learning code for the final LSTMs model

GitHub Copilot was used to assist with code debugging, formatting, and improving code readability. All analyses, code modifications, and outputs were reviewed and verified by the authors.

## Repository contents
- `Explainable-ML-models.ipynb` – Machine Learning code for explainable Random Forest models with SHAP analyses 
- `Feature-selection.ipynb` – LSTM feature selction based on best SHAP rankings, starting with the least important of the five. 
- `LSTM-final_models.ipynb` – LSTM forecasting analyses of the best final models afte optimized feature seletcion 

## Running the code 
Analyses were performed in Python using Jupyter notebooks.
Required Python packages are listed in `requirements.txt`
The input data for teh ML model  be found in:
`data/processed/Input_GLUC_Hydromet_Pixel.xlsx`
