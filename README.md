# FLIGHT-FARE-PREDICTION

✈️ SkyPredict: Intelligent Flight Fare Estimation
SkyPredict is a machine learning-powered web application that predicts flight ticket prices based on user inputs like airline, route, journey date, duration, and stops. The app is built using Streamlit and leverages Ensemble Learning (Random Forest Regressor) for accurate predictions.
🚀 Features
Predicts flight fares instantly
Uses Random Forest (Ensemble Learning)
Modern UI with premium styling
Considers multiple factors:
Airline
Source & Destination
Journey Date
Duration
Number of Stops
Departure Time
🛠️ Tech Stack
Frontend/UI: Streamlit
Backend: Python
ML Model: Random Forest Regressor
📂 Project Structure
├── app.py  
├── Ensemble_Learning_Techniques.ipynb  
├── model.pkl  
├── scaler.pkl  
├── model_features.pkl  
└── README.md
⚙️ How It Works
User inputs flight details
Data is preprocessed and scaled
Model predicts the fare
Result is displayed instantly
▶️ How to Run
```bash
git clone https://github.com/your-username/flight-fare-predictor.git
cd flight-fare-predictor
pip install -r requirements.txt
streamlit run app.py
```
📊 Model Details
Algorithm: Random Forest Regressor
Type: Ensemble Learning
