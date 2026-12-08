# Diabetes Detection

**Machine learning classification and web inference prototype**

This project explores diabetes classification using a Python model-training notebook, a Flask inference service and a React-based input interface. It demonstrates the separation of model development, server-side prediction and frontend presentation.

## Architecture

```mermaid
flowchart LR
    NB[Jupyter training notebook] --> MODEL[Serialized classifier]
    UI[React form] --> API[Flask prediction route]
    MODEL --> API
    API --> OUT[Prediction response]
```

## Technology stack

- **Model development:** Python, Jupyter, NumPy, pandas and serialized model artifacts.
- **Backend:** Flask and Python pickle.
- **Frontend:** React 18, Vite, Tailwind CSS and Axios.

## Getting started

```bash
git clone https://github.com/Jacob8817/Diabetes-detection.git
cd Diabetes-detection
npm ci
npm run dev
```

Use the URL printed by Vite.

For the backend, create a Python environment and install the imported dependencies (plus the compatible model-training libraries).

```bash
python -m venv .venv
# Activate the environment using the command for your operating system.
python -m pip install flask numpy pandas scikit-learn
cd diabetes
python app.py
```

The Flask application expects a compatible `model1.pkl` in its working directory and runs in development mode. Review `Diabetes_Alg.ipynb` for training and model requirements. Only load pickle files from trusted sources.

## Integration status

The React client posts prediction input to `http://localhost:5000/predict`. The existing Flask endpoint reads form values and renders an HTML template, while the React client expects a JSON response containing `prediction_text`. Align the request encoding, feature order, response format and CORS configuration before relying on the integrated workflow. The Flask template must also be available for its HTML rendering paths.

## Repository layout

| Path | Purpose |
| --- | --- |
| `diabetes/Diabetes_Alg.ipynb` | Model-development notebook |
| `diabetes/app.py` | Flask model-loading and prediction service |
| `src/diabetes.jsx` | Prediction input interface |
| `src/components/` | Reusable UI components |

Run `npm run lint` and `npm run build` for frontend checks.

## Intended use

Educational machine learning prototype only. Predictions are not clinically validated and must not be used for diagnosis, screening, treatment or individual medical decisions. No performance metric is claimed without a verified evaluation protocol.
