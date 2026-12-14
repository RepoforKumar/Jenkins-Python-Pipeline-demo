# Jenkins CI Pipeline for a Python Application

A Jenkins Declarative Pipeline that automates the validation of a small Python application using a containerized Python build environment.

The pipeline checks out the source code, prepares an isolated Python environment, runs static code analysis with Flake8, executes automated tests with Pytest, and publishes test and coverage reports in Jenkins.

## Project Highlights

- **Jenkins Declarative Pipeline** with clearly separated stages.
- **Docker-based build agent** using `python:3.11-slim` for a consistent Python runtime.
- **Python virtual environment** to isolate project dependencies.
- **Static code analysis** with Flake8.
- **Automated unit testing** with Pytest.
- **Test coverage reporting** with `pytest-cov`.
- **JUnit test results** published in Jenkins.
- **Build artifact retention** for the coverage report.
- **Workspace cleanup** after each build.

## CI Pipeline Workflow

```mermaid
flowchart TD
    A[Start Jenkins Build] --> B[Checkout Source from SCM]
    B --> C[Start Python 3.11 Docker Agent]
    C --> D[Create Virtual Environment]
    D --> E[Install Dependencies]
    E --> F[Run Flake8 Lint]
    F --> G[Run Pytest and Coverage]
    G --> H[Publish JUnit Results]
    H --> I[Archive Coverage Report]
    I --> J[Clean Workspace]
    J --> K[Build Complete]
```

## Pipeline Stages

| Stage | What it does |
|---|---|
| Checkout Code | Retrieves the source code from the configured SCM repository. |
| Set Up Environment | Creates a Python virtual environment and installs packages from `requirements.txt`. |
| Lint | Runs Flake8 against `app.py` and the `tests/` directory. |
| Run Tests | Executes Pytest, generates a JUnit XML report, and produces a coverage XML report. |
| Archive Reports | Publishes the JUnit report and archives the coverage report in Jenkins. |
| Post-build | Displays the build outcome and cleans the workspace. |

## Technology Stack

- Jenkins
- Jenkins Declarative Pipeline
- Docker
- Python 3.11
- Pytest and pytest-cov
- Flake8
- Git

## Repository Structure

```text
.
├── Jenkinsfile
├── app.py
├── app1.py
├── requirements.txt
├── dockerfile
└── tests
    └── test_app.py
```

- `Jenkinsfile` — defines the CI pipeline.
- `app.py` — contains the Python functions validated by the unit tests.
- `tests/test_app.py` — contains the Pytest unit tests.
- `requirements.txt` — lists the Python dependencies and test tools.
- `app1.py` and `dockerfile` — provide a separate Flask containerization example included in this repository.

## Run the Checks Locally

Prerequisites: Python 3.11 or later and Git.

1. Clone the repository:

   ```bash
   git clone https://github.com/RepoforKumar/Jenkins-Python-Pipeline-demo.git
   cd Jenkins-Python-Pipeline-demo
   ```

2. Create and activate a virtual environment:

   **Linux / macOS**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   **Windows PowerShell**
   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. Run linting:

   ```bash
   flake8 app.py tests/
   ```

5. Run tests and generate reports:

   ```bash
   mkdir -p reports
   pytest tests --junitxml=reports/test-results.xml --cov=app --cov-report=xml
   ```

   On Windows PowerShell, use `New-Item -ItemType Directory -Force reports` instead of `mkdir -p reports`.

## Jenkins Configuration

1. Create a Jenkins Pipeline job.
2. Configure the job to use this repository as its source-control repository.
3. Select the repository's `Jenkinsfile` as the pipeline definition (Pipeline script from SCM).
4. Ensure the Jenkins agent can run Docker and has permission to use the configured Docker daemon.
5. Run the job and review the stage results, test report, and archived coverage report.

The pipeline uses the Docker agent declared in the Jenkinsfile; a separate Jenkins agent installation of Python is not required for the build container.

## Expected Build Outputs

After a successful run, Jenkins should show:

- Successful checkout, environment setup, lint, and test stages.
- A published JUnit test report.
- An archived `coverage.xml` report.
- A completed build with the workspace cleaned by the post-build action.

## What This Project Demonstrates

This project demonstrates practical CI automation for a Python codebase: defining a Jenkins pipeline, using a Docker build agent, isolating dependencies, enforcing lint checks, running unit tests, and publishing test and coverage results.

---

**Author:** Harish Kumar  
**GitHub:** [RepoforKumar](https://github.com/RepoforKumar)
