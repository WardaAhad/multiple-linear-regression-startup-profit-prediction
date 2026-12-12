# Startup Profit Prediction (Multiple Linear Regression)

An end-to-end regression application that predicts startup profit from R&D spend, administration cost, marketing spend, and state using Multiple Linear Regression, served with FastAPI and Streamlit.

## Screenshot

![Startup Profit Prediction](screenshots/app_prediction.png)

## Dataset & Features

Trained on `50_Startups.xls` with one-hot encoding applied to `State` (`state_florida`, `state_new_york`, with California as baseline):

- **Inputs:** `R&D Spend`, `Administration`, `Marketing Spend`, `State`
- **Target:** `Profit`

## Project Structure

```text
multiple-linear-regression-startup-profit-prediction/
├── backend/
│   ├── main.py             # FastAPI prediction service
│   ├── model.pkl           # Trained regression model
│   └── requirements.txt
├── frontend/
│   ├── app.py              # Streamlit UI
│   └── requirements.txt
├── notebook/
│   └── Train_model.ipynb   # Model training notebook
├── 50_Startups.xls
└── README.md
```

## Running Locally

### 1. Start the FastAPI backend

```bash
git clone https://github.com/WardaAhad/multiple-linear-regression-startup-profit-prediction.git
cd multiple-linear-regression-startup-profit-prediction/backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Interactive API docs are available at `http://127.0.0.1:8000/docs`.

### 2. Start the Streamlit frontend

```bash
cd ../frontend
pip install -r requirements.txt
streamlit run app.py
```

### Example API Request

`POST http://127.0.0.1:8000/predict`

```json
{
  "rd_spend": 165349.2,
  "administration": 136897.8,
  "marketing_spend": 471784.1,
  "state_florida": 0,
  "state_new_york": 1
}
```

Response:

```json
{
  "predicted_profit": 193197.05
}
```
