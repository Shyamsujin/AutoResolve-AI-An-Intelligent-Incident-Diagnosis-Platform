<<<<<<< HEAD
# AutoResolve AI

Enterprise-grade AI-powered incident diagnosis platform on the Databricks Lakehouse.

AutoResolve AI ingests operational telemetry (logs, metrics, alerts, deployment events), correlates it through a Medallion architecture, retrieves similar historical incidents via Databricks Vector Search, and produces evidence-backed LLM diagnoses through a secured FastAPI backend and React dashboard.

## Status

All planned phases **1–22** are **COMPLETE** (offline-complete where cloud credentials were not required). Operational apply of Databricks/registry/prod cutover follows `docs/engineering/deployment-phase22.md`.

| Phase | Name | Status |
|---|---|---|
| 1 | Repository analysis & engineering documentation | **COMPLETE** |
| 2 | Architecture review & refinement | **COMPLETE** |
| 3 | Repository structure | **COMPLETE** |
| 4 | Databricks infrastructure | **COMPLETE** |
| 5 | Bronze layer | **COMPLETE** |
| 6 | Silver layer | **COMPLETE** |
| 7 | Gold layer | **COMPLETE** |
| 8 | Historical Knowledge Base | **COMPLETE** |
| 9 | Embeddings | **COMPLETE** |
| 10 | Databricks Vector Search | **COMPLETE** |
| 11 | RAG | **COMPLETE** |
| 12 | LLM diagnosis | **COMPLETE** |
| 13 | FastAPI | **COMPLETE** |
| 14 | React Dashboard | **COMPLETE** |
| 15 | Authentication | **COMPLETE** |
| 16 | Feedback System | **COMPLETE** |
| 17 | Monitoring | **COMPLETE** |
| 18 | MLflow | **COMPLETE** |
| 19 | Docker | **COMPLETE** |
| 20 | CI/CD | **COMPLETE** |
| 21 | Testing | **COMPLETE** |
| 22 | Deployment | **COMPLETE** |

## Documentation (start here)

| Document | Path |
|---|---|
| Product Blueprint | [`docs/Product_Blueprint.md`](docs/Product_Blueprint.md) |
| Project rules | [`.cursor/rules.md`](.cursor/rules.md) |
| Architecture | [`.cursor/architecture.md`](.cursor/architecture.md) |
| Architecture review (Phase 2) | [`docs/engineering/architecture-review-phase2.md`](docs/engineering/architecture-review-phase2.md) |
| Coding standards | [`.cursor/coding-standards.md`](.cursor/coding-standards.md) |
| Implementation plan | [`.cursor/implementation-plan.md`](.cursor/implementation-plan.md) |
| Docs index | [`docs/README.md`](docs/README.md) |

## Technology Stack

- **Databricks:** Unity Catalog, Delta Lake, DLT, Auto Loader, Workflows, PySpark, SQL Warehouse, MLflow, Vector Search, Mosaic AI, Model Serving
- **Backend:** Python, FastAPI, SQLAlchemy, Alembic, Pydantic, JWT
- **Frontend:** React, TypeScript, Tailwind CSS, Shadcn UI, React Query
- **Database:** PostgreSQL
- **Infrastructure:** Docker, Docker Compose, GitHub Actions

## Architecture (summary)

```
Bronze (raw) → Silver (clean/correlate) → Gold (incidents/RCA/knowledge)
    → Embeddings → Vector Search → RAG → LLM Diagnosis → FastAPI → React
```

## Working on this repository

1. Read `.cursor/` and `docs/` before changing anything.
2. Implement only the next incomplete phase.
3. Do not regenerate completed work.
4. Meet the phase completion checklist in `.cursor/rules.md`.

## Quick start

### Docker Compose (recommended local stack)

```bash
docker compose -f infra/compose/docker-compose.yml --env-file infra/compose/.env.compose up --build
```

- UI: http://localhost:8080  
- API: http://localhost:8000  
- Details: [`docs/engineering/docker-phase19.md`](docs/engineering/docker-phase19.md)  
- Deploy / migrate / rollback: [`docs/engineering/deployment-phase22.md`](docs/engineering/deployment-phase22.md)

### Local venv / npm

```bash
# Backend
cd backend
python -m venv .venv
.\.venv\Scripts\activate   # Windows
pip install -e ".[dev]"
pytest

# Frontend
cd frontend
npm install
npm run dev
```

Copy `.env.example` to `.env` and set secrets before running against real services.

## License

Proprietary — all rights reserved unless otherwise stated by the project owner.
=======
## Title of the Project
Small description about the project like one below
The integration of a chatbot within a hostel booking system, aimed at streamlining the reservation process for students and improving the overall user experience.

## About
<!--Detailed Description about the project-->
Tailored Chatbot for Hostel Booking System is a project designed to integrate a chatbot that leverages advanced natural language processing techniques to understand and respond to user queries to the hostel booking system. Traditional hostel booking processes are often time-consuming and involve manual searches and extensive communication with hostel staff. This project seeks to overcome these challenges by creating an easy-to-use chatbot interface that assists students in addressing inquiries.

## Features
<!--List the features of the project as shown below-->
- Implements advance neural network method.
- A framework based application for deployment purpose.
- High scalability.
- Less time complexity.
- A specific scope of Chatbot response model, using json data format.

## Requirements
<!--List the requirements of the project as shown below-->
* Operating System: Requires a 64-bit OS (Windows 10 or Ubuntu) for compatibility with deep learning frameworks.
* Development Environment: Python 3.6 or later is necessary for coding the sign language detection system.
* Deep Learning Frameworks: TensorFlow for model training, MediaPipe for hand gesture recognition.
* Image Processing Libraries: OpenCV is essential for efficient image processing and real-time hand gesture recognition.
* Version Control: Implementation of Git for collaborative development and effective code management.
* IDE: Use of VSCode as the Integrated Development Environment for coding, debugging, and version control integration.
* Additional Dependencies: Includes scikit-learn, TensorFlow (versions 2.4.1), TensorFlow GPU, OpenCV, and Mediapipe for deep learning tasks.

## System Architecture
<!--Embed the system architecture diagram as shown below-->

![Screenshot 2023-11-25 133637](https://github.com/<<yourusername>>/Hand-Gesture-Recognition-System/assets/75235455/a60c11f3-0a11-47fb-ac89-755d5f45c995)


## Output

<!--Embed the Output picture at respective places as shown below as shown below-->
#### Output1 - Name of the output

![Screenshot 2023-11-25 134037](https://github.com/<<yourusername>>/Hand-Gesture-Recognition-System/assets/75235455/8c2b6b5c-5ed2-4ec4-b18e-5b6625402c16)

#### Output2 - Name of the output
![Screenshot 2023-11-25 134253](https://github.com/<<yourusername>>/Hand-Gesture-Recognition-System/assets/75235455/5e05c981-05ca-4aaa-aea2-d918dcf25cb7)

Detection Accuracy: 96.7%
Note: These metrics can be customized based on your actual performance evaluations.


## Results and Impact
<!--Give the results and impact as shown below-->
The Sign Language Detection System enhances accessibility for individuals with hearing and speech impairments, providing a valuable tool for inclusive communication. The project's integration of computer vision and deep learning showcases its potential for intuitive and interactive human-computer interaction.

This project serves as a foundation for future developments in assistive technologies and contributes to creating a more inclusive and accessible digital environment.

## Articles published / References
1. N. S. Gupta, S. K. Rout, S. Barik, R. R. Kalangi, and B. Swampa, “Enhancing Heart Disease Prediction Accuracy Through Hybrid Machine Learning Methods ”, EAI Endorsed Trans IoT, vol. 10, Mar. 2024.
2. A. A. BIN ZAINUDDIN, “Enhancing IoT Security: A Synergy of Machine Learning, Artificial Intelligence, and Blockchain”, Data Science Insights, vol. 2, no. 1, Feb. 2024.




>>>>>>> origin/main
