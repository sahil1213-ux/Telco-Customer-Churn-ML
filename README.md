## Telco Churn – End-to-End ML Project

### Purpose

Build and deploy a machine-learning solution to predict customer churn, from data preparation and model training to a REST API and web interface hosted on Render.

### Problem Solved & Benefits

- **Faster decisions:** Identifies customers who may be likely to churn, helping teams prioritize retention efforts.
- **Accessible predictions:** Provides a REST API and a Gradio interface for trying predictions without opening a notebook.
- **Repeatable deployments:** Docker packages the application and its dependencies for consistent builds and deployments on Render.
- **Experiment tracking:** MLflow records model runs, metrics, and artifacts.

### What I Built

- **Data and modeling:** Prepared features and trained an XGBoost classifier to predict customer churn.
- **Model tracking:** Logged model experiments, metrics, and artifacts with MLflow.
- **Inference service:** Built a FastAPI application with a `POST /predict` endpoint and a `GET /` health check.
- **Web interface:** Mounted a Gradio interface at `/ui` for manual predictions.
- **Containerization:** Created a Docker image that runs the FastAPI application with Uvicorn at `src.app.main:app`.
- **Deployment:** Deployed the Dockerized application to Render.

### Deployment Flow

- Push code changes to the repository connected to Render.
- Render builds the Docker image and deploys the updated service.
- Render monitors the service using the configured health check.
- Users can open the Gradio interface at `/ui` or send prediction requests to `POST /predict`.

### Roadblocks & How I Solved Them

#### Health Check

- **Cause:** The hosting platform needs an endpoint to confirm that the application is running.
- **Fix:** Added `GET /`, which returns `{"status": "ok"}`. The prediction interface is available at `/ui`.

#### Container Import Error (`ModuleNotFoundError: serving`)

- **Cause:** Python could not find modules inside the `src` directory.
- **Fix:** Set `PYTHONPATH=/app/src` in the Dockerfile and configured Uvicorn to run `src.app.main:app`.

#### Dependency Conflicts During the Docker Build

- **Cause:** Some pinned package versions were incompatible with one another.
- **Fix:** Aligned the FastAPI, Starlette, Gradio, and MarkupSafe versions in `requirements.txt`.

#### Model Loading in the Deployed Container

- **Cause:** A model available in a local MLflow directory may not be available at the same path in the deployed container.
- **Fix:** Packaged the model artifacts into the Docker image and configured inference to load the model from the container path.

### Prediction Explainability & Limitations

- The current app returns a churn prediction: **“Likely to churn”** or **“Not likely to churn.”**
- It does not currently show a churn probability or explain which customer details influenced the result.
- The model identifies patterns in historical data. Its prediction is an estimate, not a confirmed outcome or an explanation of a customer’s intentions.
- Adding per-customer feature explanations, such as SHAP values, would help show which inputs influenced each prediction.
