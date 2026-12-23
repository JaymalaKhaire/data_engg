# 🚀 Realtime Data Streaming | Data Engineering Project

<div align="center">

*Collect data from different sources, process it in real time, and store it for future use.*

![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=for-the-badge&logo=apachecassandra&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## 📖 Overview

This project demonstrates how to build a real-time data streaming pipeline using modern data engineering technologies.

The pipeline collects data from different sources, transfers it through Apache Kafka, processes it using Apache Spark, and stores the processed data in Cassandra.

Apache Airflow is used to schedule and orchestrate pipeline tasks, while Docker Compose manages the services and their execution.

The main goal is to understand how different components work together to build a scalable and reliable data engineering pipeline.

---

## 🎯 Project Objectives

- Understand real-time data streaming architecture.
- Collect data using Python.
- Publish and consume messages using Apache Kafka.
- Process streaming data using Apache Spark.
- Store processed data in Cassandra.
- Schedule and orchestrate tasks using Apache Airflow.
- Manage services using Docker Compose.
- Understand how different data engineering tools communicate with each other.

---

## 🏗️ Architecture

The following diagram represents the architecture of the real-time data streaming pipeline.

![Streaming Architecture](docs/images/architecture.png)

### Architecture Components

1. **Data Source:** Provides the input data for the pipeline.
2. **Python Producer:** Collects data and publishes messages to Kafka.
3. **Apache Kafka:** Receives and distributes streaming messages through topics.
4. **Apache Spark:** Reads messages from Kafka and performs real-time transformations.
5. **Apache Cassandra:** Stores the processed streaming data.
6. **Apache Airflow:** Schedules and orchestrates pipeline tasks.
7. **Docker Compose:** Runs and manages all required services.

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Apache Airflow | Pipeline scheduling and orchestration |
| Python | Data collection and producer development |
| Apache Kafka | Real-time message streaming |
| Apache Zookeeper | Kafka coordination (if required by the selected Kafka version) |
| Apache Spark | Real-time data processing |
| Cassandra | NoSQL database for processed data |
| PostgreSQL | Airflow metadata database |
| Docker | Containerization |
| Docker Compose | Managing multiple services |

---

## ⚙️ How the Pipeline Works

The pipeline follows these steps:

**Step 1: Data Collection**

Python collects data from the configured source.

**Step 2: Data Publishing**

The Python producer sends collected data to an Apache Kafka topic.

**Step 3: Data Streaming**

Kafka receives and distributes messages to consumers.

**Step 4: Data Processing**

Apache Spark consumes the Kafka stream and performs the required transformations.

**Step 5: Data Storage**

Spark writes the processed data into Cassandra.

**Step 6: Pipeline Orchestration**

Apache Airflow manages and schedules the required pipeline tasks.

**Step 7: Deployment**

Docker Compose runs the required services together.

---

## 🔄 Data Flow

```text
Data Source
    |
    v
Python Producer
    |
    v
Apache Kafka
    |
    v
Apache Spark
    |
    v
Data Transformation
    |
    v
Apache Cassandra
```

Airflow manages the scheduled pipeline tasks, and Docker Compose manages the application services.

---

## 📁 Project Structure

```text
realtime-data-streaming/
│
├── dags/
│   └── streaming_dag.py
│
├── scripts/
│   └── data_producer.py
│
├── docs/
│   └── images/
│       └── architecture.png
│
├── .gitignore
├── README.md
├── docker-compose.yaml
├── requirements.txt
└── spark_stream.py
```

---

## 🚦 Getting Started

### Prerequisites

Make sure you have installed:

- Python 3.10+
- Docker
- Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/JaymalaKhaire/<repo-name>.git

cd <repo-name>
```

### 2. Create a Python Virtual Environment

```bash
python3 -m venv venv
```

Activate the environment:

**Linux / WSL:**

```bash
source venv/bin/activate
```

**Windows:**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Start Docker Services

```bash
docker compose up -d
```

### 5. Check Running Containers

```bash
docker compose ps
```

### 6. Check Container Logs

```bash
docker compose logs -f
```

### 7. Stop the Services

```bash
docker compose down
```

---

## 🔍 Monitoring and Troubleshooting

Check the status of all containers:

```bash
docker compose ps
```

View logs for a specific service:

```bash
docker compose logs -f kafka
```

Restart services:

```bash
docker compose restart
```

Stop and remove containers:

```bash
docker compose down
```

---

## 💡 Key Learning Outcomes

Through this project, you can learn:

- How real-time data pipelines work.
- How Kafka producers and consumers communicate.
- How Spark processes streaming data.
- How to store processed data in Cassandra.
- How Airflow manages pipeline execution.
- How Docker Compose manages multiple services.
- How to troubleshoot and monitor a data engineering pipeline.

---

## 🚀 Future Improvements

- Add data validation and error handling.
- Implement logging and monitoring.
- Add retry mechanisms for failed tasks.
- Improve Kafka consumer reliability.
- Implement data quality checks.
- Add support for multiple data sources.
- Optimize Spark streaming performance.

---

## 👩‍💻 Author

**Jaymala Khaire**

GitHub: [@JaymalaKhaire](https://github.com/JaymalaKhaire)

---

⭐ If you find this project useful, feel free to explore and learn from it!