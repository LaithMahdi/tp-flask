# Flask Machine Learning API

A simple Flask-based REST API for machine learning predictions using a linear regression model.

## 📋 Project Overview

This project provides a backend API that serves predictions from a trained linear regression model. The model learns a simple linear relationship (y = 2x + 1) and can make predictions based on input features.

## 🚀 Features

- **RESTful API** with Flask
- **CORS enabled** for cross-origin requests
- **Machine Learning** with scikit-learn
- **Model persistence** using joblib
- **Health check endpoint** for monitoring
- **Prediction endpoint** for ML inference

## 📁 Project Structure

```
flask/
├── app.py              # Flask application with API endpoints
├── train_model.py      # Script to train and save the ML model
├── model.pkl           # Trained model (generated after training)
└── README.md           # This file
```

## 🛠️ Installation

### Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

### Install Dependencies

```bash
pip install flask flask-cors scikit-learn joblib numpy
```

## 🎯 Usage

### 1. Train the Model

First, train and save the machine learning model:

```bash
python train_model.py
```

This will create a `model.pkl` file containing the trained linear regression model.

### 2. Start the Flask Server

Run the Flask application:

```bash
python app.py
```

The server will start on `http://localhost:5000` by default.

## 📡 API Endpoints

### Health Check

**GET** `/api/status`

Check if the backend is running properly.

**Response:**

```json
{
  "status": "OK",
  "message": "Backend Flask opérationnel"
}
```

### Make Prediction

**POST** `/api/predict`

Get predictions from the trained model.

**Request Body:**

```json
{
  "features": [1, 2, 3, 4, 5]
}
```

**Response:**

```json
{
  "prediction": [3.0, 5.0, 7.0, 9.0, 11.0]
}
```

**Error Response (400):**

```json
{
  "error": "Les 'features' doivent être une liste"
}
```

**Error Response (500):**

```json
{
  "error": "Modèle non disponible"
}
```

## 🧪 Testing the API

### Using cURL

**Check status:**

```bash
curl http://localhost:5000/api/status
```

**Make prediction:**

```bash
curl -X POST http://localhost:5000/api/predict ^
  -H "Content-Type: application/json" ^
  -d "{\"features\": [1, 2, 3]}"
```

### Using Python

```python
import requests

# Check status
response = requests.get("http://localhost:5000/api/status")
print(response.json())

# Make prediction
data = {"features": [1, 2, 3, 4, 5]}
response = requests.post("http://localhost:5000/api/predict", json=data)
print(response.json())
```

## 🔧 Configuration

- **Debug Mode**: Currently enabled in `app.py`. Disable for production by setting `debug=False`.
- **Port**: Default is 5000. Change with `app.run(port=YOUR_PORT)`.
- **Host**: To make the server accessible externally, use `app.run(host='0.0.0.0')`.

## 📦 Dependencies

- **Flask**: Web framework
- **flask-cors**: Handle Cross-Origin Resource Sharing
- **scikit-learn**: Machine learning library
- **joblib**: Model serialization
- **numpy**: Numerical computing

## 🤖 Model Details

The current model is a simple **Linear Regression** that learns the relationship:

```
y = 2x + 1
```

Training data:

- X: [1, 2, 3, 4, 5]
- y: [3, 5, 7, 9, 11]

You can modify `train_model.py` to train on different data or use different models.

## 🐛 Troubleshooting

### Model Not Loading

If you see "❌ Erreur de chargement du modèle", ensure:

1. You've run `train_model.py` first
2. The `model.pkl` file exists in the project directory
3. File permissions are correct

### Import Errors

If you encounter import errors, install missing dependencies:

```bash
pip install flask flask-cors scikit-learn joblib numpy
```

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements.

---

**Note**: This is a demonstration project. For production use, consider adding:

- Input validation and sanitization
- Authentication and authorization
- Rate limiting
- Logging and monitoring
- Error handling improvements
- Unit and integration tests
