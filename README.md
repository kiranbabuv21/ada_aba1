# AQUILA // AI-Powered Stock Market Analysis & Prediction Platform

Aquila is a full-stack, production-grade Quantitative Finance and Stock Prediction platform. Combining **6 Classical Machine Learning Models**, **3 Deep Learning Recurrent Architectures**, news sentiment analysis, MPT portfolio optimization, and professional-grade financial charts, Aquila offers a comprehensive dashboard inspired by a futuristic Bloomberg Terminal.

---

## Technical Stack & Architecture

### Backend (Python FastAPI)
- **FastAPI**: Async performance with native OpenAPI/Swagger docs (`/docs`).
- **yfinance**: Real-time market data ingestion & historical pricing.
- **Scikit-Learn**: Machine learning regression models (Linear Regression, Random Forest, Decision Tree, AdaBoost, SVR).
- **XGBoost**: High-performance gradient boosting regressor.
- **TensorFlow/Keras**: Time-series sequential neural networks (LSTM, GRU, Hybrid LSTM + Attention).
- **TextBlob**: Financial NLP news headlines polarity & subjectivity analysis.
- **SciPy**: SLSQP optimizer for Modern Portfolio Theory asset weight distribution.

### Frontend (React + Vite)
- **React.js & Tailwind CSS v4**: Modular interface designed with glassmorphic cards and a neon-dark AI color scheme.
- **Framer Motion**: Micro-interactions, animated numeric counters, and spring page transitions.
- **Three.js**: Rotating global quantitative network sphere and 3D pulsing neural synapses.
- **Recharts**: Responsive financial charts including sparklines, area plots, indicators, and Efficient Frontier scatter plots.

---

## Machine Learning Models Ingested

1. **Linear Regression**: Baselines rolling trend directions.
2. **Random Forest Regressor**: Maps technical indicator features (RSI, Bollinger, MACD) to price patterns.
3. **Decision Tree Regressor**: Captures branch-splits for trend breakouts.
4. **AdaBoost Regressor**: Blends decision tree base classifiers to reduce prediction bias.
5. **XGBoost Regressor**: Standard gradient boosting mapping extreme moves.
6. **SVR (Support Vector Regression)**: Maps non-linear relationships using kernel boundaries.
7. **LSTM Neural Network**: 60-day window sequential memory model.
8. **GRU Network**: Faster alternative capturing sequence parameters.
9. **LSTM + Attention**: Computes self-attention weights over memory state coordinates.

---

## Quick Start Setup

### Prerequisites
- Python 3.11+
- Node.js 20+

### Manual Local Launch

#### 1. Launch FastAPI Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```
The server will boot on `http://127.0.0.1:8000`. You can inspect endpoints at `http://127.0.0.1:8000/docs`.

#### 2. Launch React Frontend
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser. API requests are configured to proxy directly to the FastAPI server.

---

## Launching via Docker Compose

Run the entire multi-container app with one command:
```bash
docker-compose up --build
```
This boots:
- The **backend service** exposed on `http://localhost:8000`
- The **frontend service** served via Nginx on `http://localhost:5173`
- A volume-backed **ml_cache** for trained model logs.
