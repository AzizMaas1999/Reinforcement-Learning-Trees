# 🌲 RLT Dashboard - Reinforcement Learning Trees

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![React](https://img.shields.io/badge/React-18.2-61DAFB.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104-009688.svg)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

**An interactive web dashboard for training, visualizing, and comparing Reinforcement Learning Trees (RLT) models**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [API](#-api-reference) • [Architecture](#-architecture)

</div>

---

## 📋 Overview

RLT Dashboard is a full-stack application that provides an intuitive interface for working with **Reinforcement Learning Trees** - an advanced ensemble machine learning algorithm that combines traditional decision trees with reinforcement learning concepts for improved predictive performance.

The platform allows users to:
- Upload and prepare datasets
- Train RLT models with customizable hyperparameters
- Benchmark against traditional ML models (Random Forest, XGBoost, Gradient Boosting, etc.)
- Visualize model training history and tree structures
- Compare model performances with interactive charts

## ✨ Features

### 📊 Data Management
- **Dataset Upload**: Support for CSV and Excel files
- **Data Exploration**: Preview data structure, statistics, and distributions
- **Data Preparation**: Handle missing values, encode categorical variables, normalize features

### 🤖 Model Training
- **RLT Algorithm**: Custom implementation with configurable parameters:
  - Number of trees (`ntrees`)
  - Pilot model selection (Random Forest, XGBoost, Gradient Boosting)
  - Reinforcement learning with muting mechanism
  - Combined split strategies
  - Feature importance tracking
- **Benchmark Models**: Compare against:
  - Random Forest
  - XGBoost
  - Gradient Boosting
  - Logistic Regression / Linear Regression
  - Decision Tree

### 📈 Visualizations
- **Training History Player**: Animated replay of tree construction
- **Tree Structure Visualization**: Interactive tree diagrams with ReactFlow
- **Performance Metrics**: Accuracy, Precision, Recall, F1-Score, R², MSE, MAE
- **Feature Importance Charts**: Bar charts and heatmaps
- **Model Comparison**: Side-by-side performance comparison

### 💾 Session Management
- Persistent sessions with automatic saving
- Export/download trained models
- Dataset versioning

## 🚀 Installation

### Prerequisites
- **Docker** and **Docker Compose** (recommended)
- Or manually: **Python 3.10+** and **Node.js 18+**

### Using Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/your-username/reinforcement-learning-trees.git
cd reinforcement-learning-trees

# Build and start the containers
docker-compose up --build
```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000

### Manual Installation

#### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the server
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

#### Frontend Setup

```bash
cd my-react-app

# Install dependencies
npm install --legacy-peer-deps

# Start development server
npm run dev
```

## 📖 Usage

### 1. Upload Dataset

Navigate to **Data Upload** and drag & drop your CSV/Excel file. The system automatically detects column types and provides initial statistics.

### 2. Prepare Data

In **Data Preparation**:
- Select target column
- Handle missing values (mean, median, mode, or drop)
- Encode categorical variables (one-hot or label encoding)
- Normalize numerical features (standard, min-max, or robust scaling)

### 3. Train Models

Go to **Model Training** and configure:

```python
# RLT Configuration Example
{
    "ntrees": 100,           # Number of trees in ensemble
    "pilot_model": "random_forest",  # Pilot model for importance
    "nmin": 10,              # Minimum samples per node
    "mtry": 5,               # Features to consider at each split
    "alpha": 0.1,            # Reinforcement learning rate
    "reinforcement": True,   # Enable RL mechanism
    "muting": -1,            # Auto-calculate muting rate
    "combsplit": 1           # Combined split strategy
}
```

### 4. Compare & Visualize

- View **Model Comparison** for performance benchmarks
- Explore **Visualizations** for training history playback and tree structures
- Download trained models for production use

## 🔌 API Reference

### Core Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `POST` | `/api/upload-dataset` | Upload new dataset |
| `GET` | `/api/sessions` | List all sessions |
| `GET` | `/api/session/{session_id}` | Get session details |
| `POST` | `/api/prepare-dataset/{session_id}` | Prepare dataset for training |
| `POST` | `/api/train-rlt/{session_id}` | Train RLT model |
| `POST` | `/api/train-benchmark/{session_id}` | Train benchmark models |
| `GET` | `/api/models/{session_id}` | Get trained models |
| `GET` | `/api/visualizations/{session_id}` | Get available visualizations |
| `GET` | `/api/tree-data/{session_id}` | Get tree structure data |
| `DELETE` | `/api/session/{session_id}` | Delete session |

### Example API Call

```bash
# Train RLT model
curl -X POST "http://localhost:8000/api/train-rlt/my-session" \
  -H "Content-Type: application/json" \
  -d '{
    "ntrees": 50,
    "pilot_model": "xgboost",
    "reinforcement": true,
    "capture_history": true
  }'
```

## 🏗 Architecture

```
reinforcement-learning-trees/
├── backend/                    # FastAPI Backend
│   ├── api/
│   │   └── main.py            # API endpoints
│   ├── core/
│   │   ├── rlt.py             # RLT algorithm implementation
│   │   ├── builder.py         # Tree builder
│   │   ├── node.py            # Tree node class
│   │   └── history_capture.py # Training history collector
│   ├── data/
│   │   ├── datasets/          # Uploaded datasets
│   │   ├── models/            # Saved models
│   │   └── sessions.json      # Session metadata
│   ├── Dockerfile.back
│   └── requirements.txt
│
├── my-react-app/              # React Frontend
│   ├── src/
│   │   ├── components/        # Reusable components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── TrainingPlayer.jsx
│   │   │   └── ...
│   │   ├── pages/             # Page components
│   │   │   ├── Dashboard.jsx
│   │   │   ├── DataUpload.jsx
│   │   │   ├── DataPreparation.jsx
│   │   │   ├── ModelTraining.jsx
│   │   │   ├── ModelComparison.jsx
│   │   │   ├── Visualizations.jsx
│   │   │   └── SessionManager.jsx
│   │   ├── utils/
│   │   │   ├── api.js         # API client
│   │   │   ├── constants.js
│   │   │   └── formatters.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── Dockerfile.front
│   └── package.json
│
├── RLT_notebook/              # Research notebooks
│   └── CSV/                   # Benchmark results
│
├── docker-compose.yml
└── README.md
```

## 🔧 Technology Stack

### Backend
- **FastAPI** - Modern Python web framework
- **scikit-learn** - Machine learning library
- **XGBoost** - Gradient boosting framework
- **Pandas/NumPy** - Data manipulation
- **Matplotlib/Seaborn** - Visualization generation
- **Joblib** - Model serialization

### Frontend
- **React 18** - UI framework
- **Material-UI (MUI)** - Component library
- **ReactFlow** - Tree visualization
- **Recharts** - Interactive charts
- **Axios** - HTTP client
- **React Router** - Navigation

### Infrastructure
- **Docker** - Containerization
- **Nginx** - Production frontend serving
- **Uvicorn** - ASGI server

## 📊 RLT Algorithm

The Reinforcement Learning Trees algorithm extends traditional random forests with:

1. **Pilot Model Embedding**: Uses an embedded model (RF/XGBoost/GB) to estimate feature importance at each node
2. **Reinforcement Mechanism**: Adjusts feature sampling probabilities based on split performance
3. **Muting Strategy**: Temporarily reduces probability of poor-performing features
4. **Combined Splits**: Option to combine multiple features for split decisions

### Key Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ntrees` | Number of trees in the forest | 100 |
| `pilot_model` | Model for importance estimation | `random_forest` |
| `mtry` | Features to try at each split | `n_features / 3` |
| `nmin` | Minimum samples per leaf | `log(n_samples)` |
| `alpha` | Learning rate for reinforcement | 0.1 |
| `muting` | Feature muting rate (-1 = auto) | -1 |
| `protect` | Protected features from muting | `log(n_features)` |
| `combsplit` | Combined split strategy | 1 |

## 🧪 Running Tests

```bash
# Backend tests
cd backend
pytest tests/ -v

# Frontend tests
cd my-react-app
npm test
```

## 📝 Jupyter Notebooks

The project includes Jupyter notebooks for research and experimentation:

- **`RLT.ipynb`** - Main RLT implementation and experiments
- **`FV.ipynb`** - Feature visualization experiments
- **`RLT_notebook/as_fking_zhu_says.ipynb`** - Extended analysis

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by the RLT paper and implementation concepts
- Built with modern web technologies for accessibility
- Designed for educational and research purposes

---

<div align="center">

**Made with ❤️ for Machine Learning enthusiasts**

[⬆ Back to top](#-rlt-dashboard---reinforcement-learning-trees)

</div>
