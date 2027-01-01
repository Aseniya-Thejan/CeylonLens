# CeylonLens – Sri Lanka Tourism Data Intelligence Platform

CeylonLens is a Python-based data intelligence platform designed to collect, process, store, analyse and visualize publicly available tourism statistics related to Sri Lanka.

The platform transforms raw tourism data into meaningful information through data processing, analytical calculations, REST APIs and interactive visualizations.

The main objective of CeylonLens is to answer two important questions:

- How has tourism in Sri Lanka changed over the years?
- Which countries contribute the most tourist arrivals to Sri Lanka?

---

## 🎯 Project Objectives

- Automate the collection of Sri Lankan tourism statistics.
- Process and clean raw tourism datasets using Python and Pandas.
- Store structured tourism statistics in a relational database.
- Analyse historical tourism trends and growth rates.
- Identify the leading tourist source countries.
- Provide tourism information through REST APIs.
- Visualize tourism statistics through an interactive dashboard.

---

## 🏗️ System Architecture

```text
        External Tourism Data Sources
                    |
                    v
          Python Data Collection
                    |
                    v
          Raw Data Storage
                    |
                    v
         Data Cleaning & Processing
                    |
                    v
             Database
                    |
                    v
          Tourism Analytics
                    |
                    v
             FastAPI
                    |
                    v
          React Dashboard
                    |
                    v
          Data Visualization
```

---

## 🛠️ Technology Stack

| Area | Technology |
|---|---|
| Programming Language | Python |
| Data Collection | Requests, BeautifulSoup |
| Data Processing | Pandas |
| Excel Processing | OpenPyXL |
| Database | SQLite |
| Database Interaction | SQLAlchemy |
| Backend Framework | FastAPI |
| API Architecture | REST API |
| Frontend | React.js |
| Data Visualization | Plotly |
| Testing | Pytest |
| Version Control | Git & GitHub |

---

## 📊 Main Features

### 1. Automated Data Collection
- Retrieve tourism statistics from official public sources.
- Automatically discover available Excel datasets.
- Download tourism statistics using Python.
- Preserve original datasets for reference.

### 2. Data Cleaning and Processing
- Handle missing values.
- Remove duplicate records.
- Standardize country names and date formats.
- Transform raw datasets into structured formats.
- Validate tourism arrival statistics.

### 3. Database Management
- Store processed tourism statistics.
- Maintain country and tourist arrival records.
- Implement database operations using SQLAlchemy.
- Prevent duplicate data insertion.

### 4. Tourism Analytics
- Calculate annual tourist arrivals.
- Calculate year-over-year tourism growth.
- Identify the top 10 tourist source countries.
- Analyse historical tourism trends.
- Compare tourism statistics between different years.
- Analyse monthly tourist arrivals.

### 5. REST API Development
Develop REST API endpoints using FastAPI to provide tourism statistics and analytical results.

### 6. Interactive Dashboard
Build a React-based dashboard with:
- Annual tourist arrival statistics.
- Tourism growth charts.
- Top 10 tourist source countries.
- Monthly tourism trends.
- Yearly comparisons.
- Interactive filters.

---

## 🗺️ Development Roadmap

- [ ] Set up the backend project structure.
- [ ] Identify and integrate tourism data sources.
- [ ] Implement data collection modules.
- [ ] Develop data cleaning and processing functionality.
- [ ] Design and implement the database schema.
- [ ] Implement tourism analytics.
- [ ] Develop REST API endpoints.
- [ ] Build the interactive dashboard.
- [ ] Implement automated testing.
- [ ] Complete project documentation.

---

## 📁 Project Structure

```text
CeylonLens/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── routes/
│   │   │       ├── tourism.py
│   │   │       └── analytics.py
│   │   │
│   │   ├── collectors/
│   │   │   └── tourism_collector.py
│   │   │
│   │   ├── processors/
│   │   │   └── tourism_processor.py
│   │   │
│   │   ├── analytics/
│   │   │   └── tourism_analysis.py
│   │   │
│   │   ├── database/
│   │   │   ├── connection.py
│   │   │   └── models.py
│   │   │
│   │   ├── main.py
│   │   └── config.py
│   │
│   └── requirements.txt
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       │   └── Dashboard.jsx
│       ├── services/
│       │   └── api.js
│       └── App.jsx
│
├── data/
│   ├── raw/
│   │   └── sltda/
│   └── processed/
│
├── notebooks/
├── scripts/
├── tests/
├── docs/
│   └── workflow.md
│
├── .gitignore
├── README.md
└── LICENSE
```

---