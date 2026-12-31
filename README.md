# 🇱🇰 CeylonLens – Sri Lanka Tourism Data Intelligence Platform

**Transforming public tourism data into meaningful insights about Sri Lanka.**

CeylonLens is a Python-based data intelligence platform designed to collect, process, store, and analyse publicly available tourism statistics related to Sri Lanka.

The platform aims to make tourism information easier to explore by bringing data from public sources into one place and presenting meaningful insights through an interactive dashboard.

Users will be able to explore historical tourism trends, compare tourist arrivals across different years, identify major tourist source countries, and understand how Sri Lankan tourism has changed over time.

## 🎯 Project Objectives

- Automate the collection of publicly available Sri Lankan tourism statistics.
- Clean, validate, and transform raw datasets into structured information.
- Store processed tourism data in a relational database.
- Analyse historical tourism trends and calculate meaningful statistics.
- Provide REST APIs to access tourism data and analytical results.
- Present insights through an interactive data visualization dashboard.

## ✨ Key Features

### 🌐 1. Data Collection

- Retrieve tourism statistics from publicly available APIs and datasets.
- Support structured data formats such as CSV and JSON.
- Organize and maintain collected raw datasets.

### 🧹 2. Data Processing

- Clean and transform collected datasets.
- Handle missing and invalid values.
- Identify and remove duplicate records.
- Prepare consistent datasets for database storage and analysis.

### 🗄️ 3. Database Management

- Store processed tourism statistics in a relational database.
- Organize historical tourism records and relevant country information.
- Support efficient data retrieval and querying.

### 📊 4. Tourism Analytics

- Analyse annual tourist arrivals in Sri Lanka.
- Calculate year-over-year tourism growth.
- Identify countries contributing the most tourist arrivals.
- Compare tourism statistics across selected years.
- Explore historical tourism trends.

### ⚡ 5. REST API

- Provide endpoints to retrieve tourism statistics.
- Support filtering and querying of historical records.
- Expose analytical results to the frontend application.

### 📈 6. Interactive Dashboard

- Display tourism statistics using charts and tables.
- Visualize historical tourism trends.
- Compare tourist arrivals across different years.
- Explore tourist arrivals by source country.

## 🏗️ System Architecture

CeylonLens follows a modular architecture that separates data collection, processing, storage, analytics, and presentation.

```text
          🌐 Public Data Sources
                    |
                    v
            📥 Data Collection
                 (Python)
                    |
                    v
            🧹 Data Processing
                 (Pandas)
                    |
                    v
              🗄️ Database
              (PostgreSQL)
                    |
                    v
               📊 Analytics
                    |
                    v
                ⚡ FastAPI
                    |
                    v
          📈 Interactive Dashboard
                  (React)
```

## 🛠️ Technology Stack

| Category             | Technologies                     |
| -------------------- | -------------------------------- |
| Programming Language | Python                           |
| Backend Framework    | FastAPI                          |
| Data Processing      | Pandas                           |
| Data Collection      | Requests, urllib, Beautiful Soup |
| Data Formats         | CSV, JSON, XML                   |
| Database             | PostgreSQL                       |
| ORM                  | SQLAlchemy                       |
| Frontend             | React, JavaScript                |
| Data Visualization   | Plotly                           |
| Testing              | Pytest                           |
| Version Control      | Git, GitHub                      |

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
├── docs/
├── .gitignore
├── README.md
└── LICENSE
```

## 📚 Data Sources

The project is intended to use publicly available datasets and information from reliable sources, including:

- [Sri Lanka Tourism Development Authority](https://www.sltda.gov.lk/) – Tourism statistics and industry information.
- [World Bank Open Data](https://data.worldbank.org/country/sri-lanka) – Economic and development indicators.
- [Our World in Data](https://ourworldindata.org/) – Public datasets and historical indicators.

*Data availability, access methods, and permitted usage will be verified for each source before integration.*

## 🔍 Example Use Cases

CeylonLens aims to help users answer questions such as:

- How has the number of tourist arrivals in Sri Lanka changed over the years?
- Which countries contribute the most tourists to Sri Lanka?
- Which years experienced the highest and lowest tourist arrivals?
- How does tourism growth compare between different periods?
- What historical trends can be identified from tourism statistics?

## 🚀 Installation and Setup

### 📋 Prerequisites

- Python 3.10 or later
- Node.js and npm
- PostgreSQL
- Git

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ceylonlens.git
cd ceylonlens
```

### 2️⃣ Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

**Linux:**

```bash
source venv/bin/activate
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3️⃣ Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Configure the required database connection and application settings.

### 4️⃣ Run the Backend

```bash
uvicorn app.main:app --reload
```

The API will be available at:

`http://127.0.0.1:8000`

FastAPI interactive documentation:

`http://127.0.0.1:8000/docs`

### 5️⃣ Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Follow the development server URL displayed in the terminal.

## 🧪 Testing

The project uses Pytest for backend testing.

Run the test suite from the backend directory:

```bash
pytest
```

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

## 📌 Project Status

**Currently under development.**

CeylonLens is being developed as a personal portfolio project to explore Python-based data collection, processing, database management, API development, and data analytics.

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**🇱🇰 CeylonLens – Making Sri Lankan tourism data easier to understand.**
