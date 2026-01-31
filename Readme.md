# Medical Telegram Warehouse 🏥💊

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)](https://www.getdbt.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Dagster](https://img.shields.io/badge/Dagster-252120?style=for-the-badge&logo=dagster&logoColor=white)](https://dagster.io/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFAA?style=for-the-badge&logo=ultralytics&logoColor=black)](https://ultralytics.com/)

**An end-to-end Data Engineering ecosystem designed to extract, enrich, and analyze medical business intelligence from Ethiopian Telegram channels.**

---

## 🌟 Key Features

-   🕵️ **Intelligent Scraper**: Automated extraction from 5+ high-volume Telegram channels using `Telethon`.
-   🧠 **Computer Vision Enrichment**: Real-time image classification using **YOLOv8** to categorize visual marketing trends.
-   🏗️ **Star Schema Data Warehouse**: Modular data modeling with **dbt** (PostgreSQL) for analytical excellence.
-   🧪 **Robust Data Quality**: 26+ automated tests ensuring schema integrity and business logic consistency.
-   ⚡ **High-Performance API**: Analytical FastAPI interface for lightning-fast keyword search and reporting.
-   🎡 **Enterprise Orchestration**: Full pipeline lineage and automation managed via **Dagster**.

---

## 🏗️ Architecture & Data Flow

```mermaid
graph TD
    subgraph "External Sources"
        TG[Telegram API]
    end

    subgraph "Extraction & Enrichment"
        SC[Python Scraper] --> |Raw JSON| DL[Data Lake /data/raw]
        SC --> |Images| YOLO[YOLOv8 Model]
        YOLO --> |Classifications| DET[Detection CSV]
    end

    subgraph "Data Warehouse (PostgreSQL)"
        DL --> |Loader| RM[raw.telegram_messages]
        DET --> |Loader| RD[raw.yolo_detections]
        
        RM --> STG[dbt Staging Views]
        RD --> STG
        
        STG --> FCT[Fact Table: fct_messages]
        STG --> DET_FCT[Fact Table: fct_image_detections]
        STG --> DIM[Dimension Tables: dim_channels, dim_dates]
    end

    subgraph "Service Layer"
        FCT & DIM & DET_FCT --> API[FastAPI Analytical Service]
        API --> Docs[Swagger UI / OpenAPI]
    end

    TG --> SC
```

---

## 🛠️ Technology Stack

| Category | Tools |
| :--- | :--- |
| **Orchestration** | Dagster |
| **Data Warehouse** | PostgreSQL, dbt (Core) |
| **Languages** | Python 3.12+, SQL |
| **API Framework** | FastAPI, Pydantic, SQLAlchemy |
| **Computer Vision** | YOLOv8 (Ultralytics) |
| **Libraries** | Telethon, Pandas, Psycopg2, Loguru |

---

## 🚀 Getting Started

### 1. Installation & Setup
```bash
# Clone the project
git clone https://github.com/game-ale/medical-telegram-warehouse.git
cd medical-telegram-warehouse

# Setup environment
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

### 2. Configuration
Create a `.env` file in the root directory:
```env
TG_API_ID=your_id
TG_API_HASH=your_hash
TG_PHONE=your_phone
POSTGRES_DB=medical_warehouse
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
```

---

## 🎡 Orchestration & Usage

### The Modern Way: Dagster
Run the entire pipeline (Scrape -> Load -> Enrich -> Transform) with a single command:
```bash
dagster dev
```
Navigate to `http://localhost:3000` to view the **Asset Lineage** and trigger manual materializations.

### The Manual Way
1.  **Extract**: `python src/scraper.py`
2.  **Ingest**: `python scripts/load_to_postgres.py`
3.  **Transform**: `dbt build --profiles-dir .`
4.  **Enrich**: `python src/yolo_detect.py` -> `python scripts/load_detections.py`
5.  **Serve**: `uvicorn api.main:app --reload`

---

## 📊 Analytical Insights (API)

The API exposes high-level metrics derived from the **Star Schema**:
-   **Top Products**: Frequency analysis of medical terms across all channels.
-   **Channel Activity**: Posting trends, engagement rates, and growth metrics.
-   **Keyword Search**: Global case-insensitive search across message history.
-   **Visual Stats**: Object detection clusters (Promotional vs. Product vs. Lifestyle).

---

## 🤝 Results & Impact
-   Successfully processed **1,400+ messages** and **400+ images**.
-   Automated classification reduced manual annotation time by **~95%**.
-   Provides real-time visibility into the Ethiopian pharma-marketing landscape.

---
*Built as part of the 10 Academy Data Engineering Challenge.*
