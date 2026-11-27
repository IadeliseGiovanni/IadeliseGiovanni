# HR Data & AI Platform

## Overview

HR Data & AI Platform è un progetto end-to-end che simula una piattaforma aziendale moderna utilizzata da una società di consulenza come Minsait, Accenture, Reply o Engineering.

L'obiettivo è mostrare come costruire una soluzione completa che integri:

- Data Engineering
- Data Warehouse
- Data Analytics
- Machine Learning
- Generative AI
- Computer Vision
- Time Series Analysis
- Anomaly Detection
- GeoAI / GIS
- Point Cloud Analysis
- Text-to-SQL
- RAG (Retrieval Augmented Generation)

L'applicazione è sviluppata in Python e Streamlit.

---

# Obiettivi Didattici

Attraverso questo progetto puoi imparare:

- ETL con Pandas
- SQLAlchemy
- PostgreSQL
- Modellazione Data Warehouse
- Fact Tables
- Dimension Tables
- Dashboarding
- AI Generativa
- Machine Learning
- Data Quality
- Data Cleaning
- Data Imputation
- Forecasting
- Geospatial Analytics

---

# Architettura

```text
Excel Files
     |
     V
Pandas ETL
     |
     V
PostgreSQL
     |
     +----------------+
     |                |
     V                V

Data Warehouse       AI Layer
     |                |
     |                |
Fact Tables      Text-to-SQL
Dimension Tables RAG
     |                |
     +--------+-------+
              |
              V

          Streamlit
```

---

# Tecnologie

## Backend

- Python
- Pandas
- SQLAlchemy
- PostgreSQL

## AI

- OpenAI
- LangChain
- Sentence Transformers

## Machine Learning

- Scikit Learn
- XGBoost

## Dashboard

- Streamlit
- Plotly

## GIS

- GeoPandas
- Folium

## Computer Vision

- OpenCV
- YOLO

## Point Cloud

- Open3D

---

# Database Design

## Fact Table

### fact_employee_metrics

| Campo |
|---------|
| employee_id |
| department_id |
| hire_date |
| salary |
| absenteeism_days |
| performance_score |

Questa tabella contiene le metriche numeriche.

---

## Dimension Table Employee

### dim_employee

| Campo |
|---------|
| employee_id |
| first_name |
| last_name |
| gender |
| age |

---

## Dimension Department

### dim_department

| Campo |
|---------|
| department_id |
| department_name |

---

# ETL Pipeline

## Estrazione

I dati vengono caricati da file Excel:

```python
df = pd.read_excel("employees.xlsx")
```

---

## Trasformazione

Pulizia:

```python
df.drop_duplicates(inplace=True)
```

Correzione valori nulli:

```python
df["salary"].fillna(df["salary"].median())
```

---

## Caricamento

```python
df.to_sql(
    "employees",
    engine,
    if_exists="append",
    index=False
)
```

---

# Dashboard Streamlit

## Sezione 1

### KPI HR

Visualizza:

- Numero dipendenti
- Salario medio
- Turnover
- Assenteismo

---

## Sezione 2

### Analytics

Grafici:

- Distribuzione salari
- Performance dipendenti
- Assenze per reparto

---

# Text-to-SQL

## Cos'è

Permette all'utente di scrivere una domanda in linguaggio naturale.

Esempio:

```text
Quanti dipendenti guadagnano più di 3000€?
```

L'AI genera:

```sql
SELECT COUNT(*)
FROM employees
WHERE salary > 3000;
```

---

# RAG

## Cos'è

RAG significa:

Retrieval Augmented Generation.

L'LLM consulta documenti aziendali prima di rispondere.

---

## Flusso

```text
PDF HR
    |
Chunks
    |
Embedding
    |
Vector DB
    |
LLM
    |
Risposta
```

---

## Esempio

Domanda:

```text
Qual è la policy ferie aziendale?
```

Il sistema cerca il PDF e risponde usando il contenuto reale.

---

# Anomaly Detection

## Obiettivo

Individuare comportamenti anomali.

---

## Caso Reale

Produzione normale:

```text
100 pezzi/ora
```

Produzione attuale:

```text
20 pezzi/ora
```

Il sistema segnala un'anomalia.

---

## Modello

```python
IsolationForest()
```

---

# Time Series

## Obiettivo

Analizzare dati nel tempo.

---

## Caso Reale

Monitoraggio:

- Pressione
- Temperatura
- Consumi

---

## Forecast

Previsione:

```text
Consumi prossimi 30 giorni
```

---

# Computer Vision

## Obiettivo

Analizzare immagini e video.

---

## Caso Reale

Telecamera industriale.

Il modello rileva:

- Caschi mancanti
- Operatori presenti
- Oggetti pericolosi

---

## Librerie

```python
opencv-python
ultralytics
```

---

# GeoAI / GIS

## Obiettivo

Analizzare dati geografici.

---

## Caso Reale

Monitoraggio incendi.

Input:

- Coordinate
- Mappe satellitari

Output:

- Zona rischio incendio

---

## Librerie

```python
geopandas
folium
```

---

# Point Cloud

## Cos'è

Una Point Cloud è una rappresentazione tridimensionale di un oggetto o ambiente.

---

## Come viene generata

Tramite:

- LiDAR
- Scanner 3D
- Droni

---

## Caso Reale

Linee elettriche.

Controllo:

- Vegetazione vicina
- Distanze di sicurezza

---

## Libreria

```python
open3d
```

---

# Machine Learning

## Modelli utilizzabili

### Regression

Previsione stipendi

### Classification

Dipendente a rischio turnover

### Clustering

Segmentazione dipendenti

---

# MVP

## Minimum Viable Product

Prima versione funzionante.

Comprende:

- ETL
- Database
- Dashboard
- Text-to-SQL

---

# PoC

## Proof of Concept

Serve per dimostrare che una tecnologia funziona.

Esempio:

Costruire una demo che legge un PDF e risponde alle domande con RAG.

---

# Roadmap

## Fase 1

PoC

- ETL
- PostgreSQL
- Dashboard

---

## Fase 2

MVP

- Text-to-SQL
- RAG
- Forecasting

---

## Fase 3

Advanced AI

- Computer Vision
- GIS
- Point Cloud
- Anomaly Detection

---

## Fase 4

Production Ready

- Logging
- Monitoring
- CI/CD
- Docker
- Testing

---

# Struttura Progetto

```text
hr-ai-platform/

│
├── data/
│
├── docs/
│
├── models/
│
├── notebooks/
│
├── src/
│   ├── etl/
│   ├── database/
│   ├── text_to_sql/
│   ├── rag/
│   ├── anomaly_detection/
│   ├── forecasting/
│   ├── computer_vision/
│   ├── geoai/
│   └── point_cloud/
│
├── streamlit_app.py
│
├── requirements.txt
│
└── README.md
```

---

# Concetti da ricordare per un colloquio

- ETL = Extract Transform Load
- Fact Table = contiene misure numeriche
- Dimension Table = contiene attributi descrittivi
- Text-to-SQL = linguaggio naturale → SQL
- RAG = documenti + LLM
- Anomaly Detection = rileva anomalie
- Time Series = analisi temporale
- Computer Vision = analisi immagini/video
- GIS = analisi geografica
- Point Cloud = dati 3D da LiDAR
- PoC = verifica fattibilità
- MVP = prima versione utilizzabile
