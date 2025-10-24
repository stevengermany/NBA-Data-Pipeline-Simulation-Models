# NBA Data Pipeline & Simulation Models

> 🚧 **Work in Progress** - Building a production-grade ML pipeline for NBA game predictions


## Overview

A data engineering system for ingesting, transforming, and organizing NBA game data into simulation- and model-ready datasets, with support for scheduled pipelines and predictive model integration.

**Goal:** Demonstrate production-level data engineering and ML skills for landing data/ML engineering roles.

## Architecture

### Data & ML Pipeline Architecture

![NBA Data & ML Pipeline Architecture](images/NBA%20Data%20%26%20ML%20Pipeline%20Architecture.png)

### Data Flow

1. **Ingestion (Daily 6 AM):** Collect game schedules, scores, player stats, team metrics from NBA API
2. **ETL (Daily 7 AM):** Validate data quality, clean, transform, engineer features (rolling averages, head-to-head, home/away splits)
3. **ML Training (Weekly):** Train and evaluate multiple models, select best performer, store in model registry
4. **Prediction (Daily 8 AM):** Generate predictions for today's games with confidence scores
5. **Serving (Real-time):** API and dashboard provide access to predictions and analytics

## Tech Stack

| Category | Technologies |
|----------|-------------|
| **Orchestration** | Apache Airflow |
| **Data Storage** | PostgreSQL |
| **ML/Analytics** | scikit-learn(XGBoost, Random Forest and Logisitic Regression), pandas, numpy |
| **API** | FastAPI, WebSockets |
| **Visualization** | Streamlit, Plotly |
| **DevOps** | Docker, Docker Compose |
| **Testing** | pytest |

## Data Quality & Cleaning

This project maintains high data quality standards through systematic validation and cleaning processes.

**Data Cleaning Performed:**
- Removed 15 games (0.4%) involving invalid team IDs from NBA API
- Filtered out non-NBA team records (All-Star/exhibition games)
- Validated all 3,691 games have complete scores and valid team references

**Final Dataset:**
- 3,691 NBA regular season games (2021-2024)
- 30 official NBA teams
- 99.6% data completeness
- Zero missing or invalid records

For detailed data cleaning documentation, see [`docs/DATA_CLEANING.md`](docs/DATA_CLEANING.md).

## Features (Planned)

### Backend Pipeline
- ✅ Automated daily data ingestion
- ✅ Data quality validation and monitoring
- ✅ Feature engineering pipeline
- ✅ Multi-model training and comparison
- ✅ Prediction generation with confidence scores

### Interactive Dashboard
- 📊 Live game predictions for today's matchups
- 📈 Model performance analytics and trends
- 🔍 Team comparison and matchup analysis
- ⚙️ Pipeline health monitoring
- 📜 Historical predictions browser

### API Endpoints
- `GET /predictions/today` - Today's game predictions
- `GET /predictions/history` - Historical predictions with filters
- `GET /models/performance` - Model accuracy metrics
- `GET /teams/{team_id}/stats` - Team statistics
- `GET /pipeline/status` - DAG run status and health
- `WS /ws/live-updates` - Real-time prediction updates

## Project Status

- [x] Project architecture and design
- [x] Development environment setup
- [x] Database schema design
- [x] Data ingestion pipeline
- [ ] ETL and feature engineering
- [ ] Airflow DAG implementation
- [ ] ML training pipeline
- [ ] Model evaluation and selection
- [ ] REST API development
- [ ] Interactive dashboard
- [ ] Testing and validation
- [ ] Docker containerization
- [ ] Documentation and demo

## Local Development Setup

### Prerequisites
- Python 3.9+
- PostgreSQL 14+
- Docker & Docker Compose

### Installation
```bash
# Clone repository
git clone https://github.com/stevengermany/NBA-Data-Pipeline-Simulation-Models.git
cd NBA-Data-Pipeline-Simulation-Models

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your database credentials

# Set up database
createdb nba_pipeline
psql -d nba_pipeline -f config/db_schema.sql

# More detailed setup instructions coming as project develops...
```

## Project Structure
```
NBA-Data-Pipeline-Simulation-Models/
├── dags/                   # Airflow DAGs
├── src/
│   ├── ingestion/         # Data collection modules
│   ├── etl/               # Data transformation
│   ├── models/            # ML training and prediction
│   ├── api/               # FastAPI application
│   └── dashboard/         # Streamlit UI
├── tests/                 # Unit and integration tests
├── config/                # Configuration files
├── docs/                  # Documentation and architecture
└── notebooks/             # Exploratory analysis
```

## Why This Project?

This project demonstrates:
- **Data Engineering:** Building production pipelines with proper orchestration
- **ML Engineering:** End-to-end model development, training, and deployment
- **Software Engineering:** Clean code, testing, documentation, version control
- **System Design:** Scalable architecture with separation of concerns
- **DevOps:** Containerization and deployment best practices

## Future Enhancements

- Real-time game updates during live games
- Advanced models (neural networks, ensemble methods)
- Player prop predictions (points, rebounds, assists)
- Betting odds integration and value analysis
- Kubernetes deployment for cloud scalability
- CI/CD pipeline with GitHub Actions

## License

MIT License - See LICENSE file for details

## Contact

**Steven Germany**  
GitHub: [@stevengermany](https://github.com/stevengermany)

---

*Last updated: October 24, 2025*
