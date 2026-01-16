1. Project Title
- Heart Disease Risk Prediction Web Application

2. Objective
- Predict the risk/severity of heart disease based on 13 patient features.
- Deploy as a responsive web application with probability visualization.

3. Features
- Complete patient input form (13 features)
- Color-coded predictions
- Class probability bars
- Responsive design for mobile, tablet, desktop

4. Tech Stack
- Python, Flask
- Machine Learning: scikit-learn
- Frontend: HTML, CSS, Bootstrap
- Deployment: Joblib saved models

5. Installation
# Clone repository
git clone <repo_url>
cd ITLML_801_S_A_REGNO

# Create virtual environment
python -m venv ITLML_801_S_A_25RP18669
.\Scripts\Activate.ps1  # Windows PowerShell

# Install requirements
pip install -r requirements.txt

# Run the Flask app
python app_25RP18669.py

6. Usage
- Open browser → http://127.0.0.1:5000/
- Fill the patient form and click Predict
- Results show predicted class, confidence, and probabilities

7. File Structure
ITLML_801_S_A_REGNO/
│
├── training/
│   └── heart_disease_training.ipynb
├── deployment/
│   ├── best_model_pipeline.pkl
│   ├── feature_columns.txt
│   └── class_names.txt
├── app_25RP18669.py
├── index_25RP18669.html
├── requirements.txt
├── video/
│   └── video.mp4
└── README.md

8. Testing
- 3 patient test cases verified against both baseline model and frontend.
- Ensure consistency of results.

9. Demo Video
- Include a video.mp4 showing:
- Filling the form
- Clicking Predict
- Seeing the result with colored bars


10. AUTHOR
- NAME: KIRENGA OLIVIER
- REGNO: 25RP18669
