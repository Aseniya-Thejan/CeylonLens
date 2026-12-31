# CeylonLens – Sri Lanka Tourism Data Intelligence Platform

**Turning public tourism data into meaningful insights.**

CeylonLens is a Python-based data intelligence platform designed to collect, process, analyse, and visualize public tourism statistics related to Sri Lanka.

The platform aims to transform raw tourism datasets into meaningful information by identifying historical trends, analysing tourist arrivals, comparing source countries, and presenting insights through an interactive dashboard.

## 🎯 Project Objectives

- Collect tourism-related data from publicly available datasets and APIs.
- Automate data cleaning, validation, and transformation.
- Store structured tourism information in a relational database.
- Analyse historical tourism trends and statistical patterns.
- Provide REST APIs to access processed data and analytical results.
- Present tourism insights through an interactive dashboard.

## ✨ Key Features

### 1. Data Collection
- Retrieve tourism statistics from public data sources.
- Support structured data formats such as CSV and JSON.
- Organize collected datasets for further processing.

### 2. Data Processing
- Handle missing and inconsistent values.
- Remove duplicate records.
- Standardize data formats and structures.
- Prepare datasets for database storage and analysis.

### 3. Database Management
- Store processed tourism statistics in a relational database.
- Organize historical observations and related information.
- Support efficient data retrieval and querying.

### 4. Tourism Analytics
- Analyse annual tourist arrivals in Sri Lanka.
- Identify countries contributing the highest number of tourists.
- Calculate year-over-year tourism growth.
- Compare tourism statistics across different years and countries.

### 5. REST API
- Provide endpoints for retrieving tourism statistics.
- Expose analytical results to the frontend.
- Support filtering and querying tourism information.

### 6. Interactive Dashboard
- Display tourism statistics using charts and visualizations.
- Explore historical tourism trends.
- Compare tourist arrivals across countries and years.
- Present key tourism indicators in an organized interface.

## 🏗️ System Architecture

CeylonLens follows a modular architecture where each component has a clearly defined responsibility.

```text
                 Public Data Sources
                         |
                         v
                 Data Collection
                    (Python)
                         |
                         v
                 Data Processing
                    (Pandas)
                         |
                         v
                    Database
                   (PostgreSQL)
                         |
                         v
                  Analytics Layer
                    (Python)
                         |
                         v
                    REST API
                    (FastAPI)
                         |
                         v
                 Interactive Dashboard
                      (React)
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Data Processing | Pandas |
| Database | PostgreSQL |
| Database Integration | SQLAlchemy |
| Data Retrieval | REST APIs, urllib / Requests |
| Data Formats | CSV, JSON, XML |
| Web Scraping | Beautiful Soup |
| Frontend | React, JavaScript |
| Data Visualization | Plotly |
| Testing | Pytest |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
ceylonlens/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── routes/
│   │   ├── collectors/
│   │   ├── processors/
│   │   ├── analytics/
│   │   ├── database/
│   │   ├── config.py
│   │   └── main.py
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
│
├── data/
│   ├── raw/
│   └── processed/
│
├── tests/
│
├── docs/
│   └── architecture.md
│
├── .gitignore
├── README.md
└── LICENSE
```

## 📊 Example Use Cases

CeylonLens is designed to help users explore questions such as:

- How has tourism in Sri Lanka changed over the past decade?
- Which countries contribute the most international tourists?
- How do tourist arrivals compare between different years?
- What are the historical patterns in tourism growth?
- Which periods experienced significant increases or decreases in tourist arrivals?

## 📚 Data Sources

The platform is intended to use publicly available and appropriately licensed data sources, including:

- [Sri Lanka Tourism Development Authority](https://www.sltda.gov.lk/)
- [World Bank Open Data](https://data.worldbank.org/)
- [Our World in Data](https://ourworldindata.org/)
- [Kaggle Datasets](https://www.kaggle.com/datasets)

Data availability, licensing, and source attribution will be considered when integrating datasets.

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ceylonlens.git
cd ceylonlens
```

### 2. Set Up the Backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment, then install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Configure the required database connection settings.

### 4. Start the Backend

```bash
uvicorn app.main:app --reload
```

The API will be available at:

`http://localhost:8000`

API documentation:

`http://localhost:8000/docs`

### 5. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend development server will display its local URL in the terminal.

## 🧪 Testing

Automated tests will be implemented using Pytest to validate:

- Data collection functionality.
- Data cleaning and transformation.
- Database operations.
- Analytical calculations.
- API endpoint behaviour.

Run backend tests using:

```bash
pytest
```

## 🔮 Future Improvements

Potential future enhancements include:

- Integration with additional public datasets.
- Automated scheduled data collection.
- Advanced statistical analysis.
- Cross-dataset comparisons with economic indicators.
- Exporting analytical reports.
- Cloud deployment and automated CI/CD pipelines.

## 📌 Project Status

**Currently under development.**

The initial development focuses on building a functional tourism data intelligence platform, starting with data collection, processing, database integration, analytics, and dashboard development.

## 👨‍💻 Author

**Aseniya Thejan**

Computer Science Undergraduate  
University of Colombo School of Computing

---

* CeylonLens – Explore data. Discover insights. Understand Sri Lanka.*