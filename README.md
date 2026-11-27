# LearnMate AI

### Personalized Intelligent Learning Platform

**Learn Smarter. Grow Faster. Achieve More.**

![Python](https://img.shields.io/badge/Python-3.11-blue) ![React](https://img.shields.io/badge/Frontend-React-61DAFB) ![Flask](https://img.shields.io/badge/Backend-Flask-black) ![Machine Learning](https://img.shields.io/badge/AI-Machine%20Learning-orange)

## Overview

LearnMate AI is an AI-powered personalized learning platform designed to adapt to individual knowledge levels, identify learning gaps and provide personalized educational recommendations. It combines adaptive assessments, machine learning and Bayesian Knowledge Tracing to support a more individualized learning experience.

## Key Features

-   **Personalized learning paths:** Recommendations based on learner progress and knowledge levels.
-   **Adaptive assessments:** Topic-based quizzes and performance evaluation.
-   **AI tutor:** Concept explanations and learning resource recommendations.
-   **Knowledge tracking:** Estimates topic mastery using Bayesian Knowledge Tracing (BKT).
-   **Intelligent revision:** Supports spaced repetition and weak-topic identification.
-   **Progress dashboard:** Visualizes learning progress and assessment results.
-   **Learning resources:** Access to curated courses, videos and study materials.
-   **AutoML:** Compares machine learning models for learner performance prediction.

## Technology Stack

  ----------------------------------------------------------------------------------------------------
  Layer                               Technologies
  ----------------------------------- ----------------------------------------------------------------
  Frontend                            React.js, JavaScript, HTML, CSS, Tailwind CSS

  Backend                             Python, Flask

  Machine learning                    scikit-learn, NumPy, Pandas

  Learner modeling                    Bayesian Knowledge Tracing, adaptive recommendation algorithms

  Data storage                        SQLite

  Visualization                       Matplotlib, React dashboard components
  ----------------------------------------------------------------------------------------------------

## System Architecture

``` mermaid
flowchart TD
    A[Student] --> B[React Frontend]
    B <--> C[Flask API]
    C --> D[Assessment and Tutor Services]
    C --> E[Knowledge Tracking and ML]
    C <--> F[Learning Data Store]
    E --> G[Personalized Recommendations]
    G --> C
```

## How It Works

1.  The learner selects a learning goal and completes assessments.
2.  The system records responses and estimates topic mastery.
3.  Adaptive algorithms identify weak areas and recommend learning activities.
4.  The tutor and learning resources support concept understanding.
5.  Progress is updated as the learner completes additional activities.

The codebase also contains experimental reinforcement learning and DQN components. These are not assumed to be enabled in the default application.

## Project Structure

``` text
LearnMate-AI/
├── app.py                    # Flask application
├── requirements.txt           # Python dependencies
├── frontend/                 # React application
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── package-lock.json
├── services/                 # AI, ML and learning services
├── templates/                # HTML templates
├── static/                   # Static assets
├── docs/                     # Technical documentation
├── reports/                  # Evaluation reports
├── screenshots/              # Application screenshots
├── tests/                    # Automated tests
└── README.md
```

## Getting Started

### Prerequisites

-   Python 3.11
-   Node.js and npm
-   A modern web browser

Download and extract the project ZIP, or clone the repository if the source files are available directly in GitHub. Open the extracted project directory containing `app.py` in a terminal.

### 1. Start the backend (Windows PowerShell)

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Backend: http://127.0.0.1:5001

### 2. Start the frontend

Open a second terminal in the project root:

``` powershell
cd frontend
npm install
npm start
```

Frontend: http://localhost:3000

Keep both terminals running while using the application. Consult `.env.example` for optional configuration. Never publish real API keys or private learner data.

## Screenshots

The source archive includes reference screenshots in the `screenshots/` directory, covering the dashboard, onboarding, adaptive quizzes, learning paths, AI tutor and resources. These may reflect the upstream interface rather than the latest LearnMate AI branding.

## Future Enhancements

-   Improved learner-model calibration using real-world evaluation.
-   Secure authentication and cloud deployment.
-   Expanded subject coverage and multilingual tutoring.
-   Enhanced mobile accessibility and learning analytics.

## Acknowledgements

LearnMate AI is a customized academic project based on the open-source [AI-ML-Adaptive-Learning-Platform](https://github.com/Sanjayt215/AI-ML-Adaptive-Learning-Platform) repository by Sanjayt215. Credit belongs to the original authors and contributors for the underlying implementation. LearnMate AI includes customized branding and presentation.

The upstream project describes its license as MIT. The original copyright and license notice must be retained with redistributed source code; consult the upstream repository for the applicable license terms.

------------------------------------------------------------------------

**LearnMate AI \| Personalized learning through intelligent technology**
