# Zomato Order Intelligence

**An end-to-end AI/ML capstone for intelligent food delivery operations**

Developed by **CA Avishi Gupta** | AI & Machine Learning Capstone

> Independent educational project inspired by food-delivery workflows. It is not affiliated with Zomato and uses synthetic data rather than proprietary customer records.

## Live application

- [Backend API](https://zomato-intelligence.onrender.com)
- [Interactive dashboard](https://zomato-intelligence.onrender.com/dashboard)
- [Swagger API documentation](https://zomato-intelligence.onrender.com/docs)
- [GitHub repository](https://github.com/avishigupta700-svg/zomato-intelligence)

Deployment links are based on the previously reported deployment; availability and dashboard integration have not been independently rechecked for this README. A free-tier deployment may take time to respond after inactivity.

## 1. Project overview

Food delivery platforms must estimate delivery times, anticipate cancellations, personalize recommendations and respond consistently to customer queries. This project combines these capabilities into a unified order intelligence system, exposing model predictions and customer support functionality through a FastAPI backend and a web dashboard.

### Objectives

- Predict estimated delivery time (ETA).
- Identify orders at risk of cancellation.
- Generate personalized recommendations.
- Answer customer support questions using a supplied help-center knowledge base.
- Provide a usable interface and reproducible evaluation workflow.

## 2. Features

| Component | Function | Task type |
|---|---|---|
| ETA prediction | Estimate delivery duration | Regression |
| Cancellation risk | Estimate the likelihood of cancellation | Classification |
| Recommendations | Support personalized food-delivery choices | Recommender system |
| Customer support | Respond to questions using help-center content | Knowledge-grounded question answering |
| Dashboard | Present order intelligence capabilities through a web interface | Frontend |
| REST API | Serve predictions and support responses | Backend |

## 3. System architecture

```mermaid
flowchart TD
    A[Synthetic data generator] --> B[Raw datasets]
    B --> C[Data cleaning and preprocessing]
    C --> D[ETA regression]
    C --> E[Cancellation classification]
    C --> F[Recommendation engine]
    D --> G[Model artifacts]
    E --> G
    F --> H[Recommendation results]
    I[Help-center knowledge base] --> J[Support QA]
    G --> K[FastAPI backend]
    J --> K
    L[Web dashboard] <--> K
    K --> M[Swagger API documentation]
    H --> N[Evaluation reports]
    G --> N
    J --> N
```

This diagram describes the logical architecture, not a verified file-by-file implementation map. The recommendation engine is shown separately because a deployed recommendation endpoint has not been confirmed.

## 4. Technology stack

| Layer | Technology |
|---|---|
| Programming | Python |
| Data generation and processing | NumPy, pandas |
| Machine learning | Python-based regression, classification and recommendation models |
| API framework | FastAPI |
| Application server | Uvicorn |
| Frontend | Web dashboard |
| Packaging | Docker, Python dependencies |
| Version control | Git and GitHub |
| Hosting | Render |

See `requirements.txt` for the exact dependency versions and the source files for model algorithms and frontend implementation details.

## 5. Dataset and reproducibility

The supplied synthetic data generator uses a fixed NumPy random seed of **2026**. The simulated dataset represents food-delivery operations across Bengaluru, Mumbai, Delhi, Hyderabad and Pune.

| Dataset characteristic | Value |
|---|---:|
| Raw order rows | 12,400 |
| Unique orders | 12,000 |
| Duplicate rows | 400 |
| Random seed | 2026 |

The generator writes CSV datasets, `help_center.json` and `golden_set.json` into the `data/` directory. The golden set provides reference questions for evaluating the support module.

From the repository root, regenerate the data using:

```bash
python data/generate_data.py
```

This command can overwrite existing generated data. Preserve modified datasets before rerunning it. Synthetic data enables controlled experimentation but does not establish real-world predictive performance.

## 6. Model evaluation

The following results were reported for the original capstone build. They have not been independently rerun for this README.

| Module | Metric | Reported result |
|---|---|---:|
| ETA prediction | Mean absolute error (MAE) | 4.15 |
| ETA prediction | Root mean squared error (RMSE) | 5.58 |
| Cancellation risk | Reported cancellation evaluation count | 103 / 157 (65.6%) |
| Recommendation engine | RMSE | 1.006 |
| Support QA | Golden-set questions passed | 14 / 16 (87.5%) |

For ETA, errors should be interpreted in the units used by the target variable (typically minutes). The cancellation count is deliberately not labelled accuracy, precision or recall because the exact denominator definition has not been verified here. Consult the evaluation reports for split methodology, metric definitions and detailed results. The support golden set is small and should not be treated as evidence of broad production reliability.

The original build also reported passing API and release checks. Docker execution was not verified in that evaluation.

## 7. Repository structure

Indicative layout based on the original project package; actual filenames and nesting should be checked against the current repository.

```text
zomato-intelligence/
├── data/
│   ├── generate_data.py
│   ├── *.csv
│   ├── help_center.json
│   └── golden_set.json
├── src/                 # Application and model source
├── tests/               # Automated checks
├── requirements.txt    # Python dependencies
├── Dockerfile          # Container configuration
└── README.md            # Project documentation
```

The original project package additionally included trained model artifacts, seven reports and verification logs. The frontend was also delivered separately; its final directory location depends on how it was integrated into the repository.

## 8. Getting started locally

### Prerequisites

Install Git and a compatible Python 3 version (use the version specified by the project or Dockerfile). Docker is optional.

### Step 1: Clone the repository

```bash
git clone https://github.com/avishigupta700-svg/zomato-intelligence.git
cd zomato-intelligence
```

If the repository is private, authenticate with a GitHub account that has access.

### Step 2: Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

For Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Step 3: Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Step 4: Prepare the application

Use the included datasets and trained artifacts, if available. To reproduce the data, run `python data/generate_data.py`. Consult the source and evaluation reports for the exact training commands before rebuilding model artifacts; regeneration alone does not retrain models.

### Step 5: Start the backend

For a root-level `main.py` exporting the FastAPI object `app`:

```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

If the actual entry point is nested, replace `main:app` with its Python module path, as specified by the Dockerfile or deployment configuration.

Open:

- API: http://localhost:8000/
- Swagger: http://localhost:8000/docs
- Dashboard: http://localhost:8000/dashboard (when the frontend is integrated)

## 9. API reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application entry point |
| GET | `/health` | Service health check |
| GET | `/info` | Application information |
| POST | `/predict/eta` | Delivery time prediction |
| POST | `/predict/cancel-risk` | Cancellation risk prediction |
| POST | `/support/ask` | Customer support question answering |

### Example requests

```bash
curl https://zomato-intelligence.onrender.com/health
curl https://zomato-intelligence.onrender.com/info
```

For prediction or support requests, open [Swagger UI](https://zomato-intelligence.onrender.com/docs), expand the relevant POST endpoint, select **Try it out**, fill in the documented request schema and click **Execute**. This avoids guessing required input fields. Exact JSON schemas and response types are defined by the application OpenAPI specification at `/openapi.json`.

## 10. Deployment on Render

1. Push the complete repository, including required runtime model artifacts and the integrated frontend, to GitHub.
2. Create a Render Web Service and connect the repository's `main` branch.
3. Use the Docker runtime if deploying with the included Dockerfile. Alternatively, configure a compatible Python runtime.
4. For Python runtime, use `pip install -r requirements.txt` as the build command and `uvicorn main:app --host 0.0.0.0 --port $PORT` as the start command, adjusting the module path if necessary.
5. Configure `/health` as the health check path, if supported by the deployment settings.
6. Add any required environment variables through the hosting dashboard; never commit secrets to GitHub.
7. Deploy and validate the health endpoint, API documentation, prediction requests and dashboard.

### Optional Docker workflow

```bash
docker build -t zomato-intelligence .
docker run --rm -p 8000:8000 -e PORT=8000 zomato-intelligence
```

This example assumes the container listens on port 8000. Confirm the Dockerfile configuration before running it. Docker runtime validation remains outstanding.

## 11. Testing and verification

If the bundled tests use pytest, execute them from the repository root:

```bash
python -m pytest -q
```

Validate the following before submission:

- Data generation produces the expected order counts and reproducible outputs.
- Preprocessing handles duplicate records consistently.
- Model artifacts load and prediction endpoints accept valid requests.
- Invalid input produces appropriate validation errors.
- The support module is evaluated against the golden set.
- Dashboard controls communicate with the backend rather than displaying only static data.
- Evaluation reports agree with the submitted code and artifacts.
- The GitHub repository and deployed URLs are accessible to evaluators.

## 12. Limitations and future scope

- Synthetic datasets cannot fully represent real customer behavior or operational variability.
- Offline evaluation does not demonstrate production performance or live business impact.
- Additional support questions, edge cases and unseen data are required for robust evaluation.
- Production deployment would require monitoring, authentication, rate limiting, privacy safeguards and model drift checks.
- Future enhancements could include real-time order tracking, explainable predictions, recommendation API integration (if not already present), automated model retraining and expanded support coverage.

## 13. Author and acknowledgements

**CA Avishi Gupta**  
Chartered Accountant | AI & Machine Learning

GitHub: [avishigupta700-svg](https://github.com/avishigupta700-svg)

Created as an academic capstone to demonstrate applied data science, machine learning, API development and deployment. Thanks to the capstone assessment team for the problem statement and synthetic data specification.

No open-source license is asserted by this README; refer to any license included in the repository.
