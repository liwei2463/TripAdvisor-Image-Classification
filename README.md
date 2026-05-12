# TripAdvisor Image Classification
A python program trained with <b>XGBoost Regressor</b> to classify image content into <b>People</b>, <b>Food</b>, <b>Building</b> or <b>Others</b>.<br>
The prediction accuracy reached <b>91.67%</b>.

<img width="215" height="110" alt="XGBoost prediction result" src="https://github.com/user-attachments/assets/c8041b43-ae93-45f0-88d6-ebe789f3daa2" />

## Installation Guide
Python kernel version: 3.11.5, higher version might not supported by tensorflow

1. Run below commands in terminal (CMD):
   ```bash
   git clone https://github.com/liwei2463/TripAdvisor-Image-Classification
   cd "[File Path to the project folder]"
   pip install -r requirements.txt
   ```

3. Open the folder in VS Code

4. Run all cells in Image Classification Project.ipynb
   - You can delete the <b>XGBClassifier trained with 300 images.json</b> & <b>label_encoder.pkl</b>, to retrain the model
   - You can modify the export file name of model & label
     <img width="1137" height="40" alt="image" src="https://github.com/user-attachments/assets/7bf7c04c-454e-451e-886a-5d1456030750" />
   - You can change the image file path to test the image classification [*note: use absolute file path if image is placed out of project folder]
     <img width="962" height="70" alt="Screenshot 2026-05-12 232636" src="https://github.com/user-attachments/assets/68296135-dc43-4bd7-841d-133e5f91cc37" />

## Remarks
The model evaluation results(accuracy, precision, recall, f1-sccore) will only shown after model training.<br>
To view it, delete the existing model file & retrain the model.
