# Medical Appointment No-Show Prediction

Machine Learning Course Project — Muhammad Mahad (SAP ID: 70146988) and Muhammad Ramzan (SAP ID: 70146367).

## How to run
1. Extract the ZIP folder.
2. Install dependencies with `pip install -r Code/requirements.txt` in the project root if needed.
3. Open `Code/ML_Project_Step_by_Step.ipynb` in Jupyter.
4. Run the cells from top to bottom. The 98 code cells already contain outputs from a verified local run.

In Google Colab, upload the notebook and `Dataset/Medical_Appointment_No_Shows_10500.csv`. Run the cells in order. Colab execution has not been separately verified.

## Files
- `Code/`: latest segmented notebook and required libraries.
- `Dataset/`: supplied dataset and source information.
- `Report/`: compact 11-page PDF reference draft, editable Word document, section word counts, scholarly reading list, result CSVs and 12 figures.
- `Presentation/`: updated 15-slide editable PowerPoint with speaker notes and a demonstration plan for a 7–10 minute presentation.
- `Viva_Guide.txt`: 30 practice questions and answers.
- `Links.txt`: dataset and existing project folder links.

## Verified experiment
10,500 appointments; 13 prepared predictors; 7,347 training and 3,153 test appointments; zero shared patients. Selected Gradient Boosting: test ROC-AUC 0.7405, recall 76.40%, precision 32.81%, F1 0.4590. The original verified notebook and result files were not modified when preparing this package. The presentation uses the same results as the report and notebook.

## Before submission
The report is an AI-assisted reference draft. Read and verify the cited papers, revise the report in your own words, and check the instructor's academic integrity and similarity requirements. The original sampling script was not supplied. Confirm that the final presentation/video is uploaded to Google Drive and that the link in Links.txt is correct and accessible to the instructor. Both students should practice the notebook demonstration and viva.
