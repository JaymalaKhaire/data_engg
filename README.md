<div align="center">

# 🚀 Realtime Data Streaming | Data Engineering Project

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

This project is about creating a complete data system that collects data from different sources, processes it, and stores it for future use.

It uses tools like **Apache Airflow, Python, Kafka, Zookeeper, Spark, and Cassandra** to manage and handle data.

**Docker** is used to run all these tools together, making the project easier to set up and manage.

---

## 🏗️ Architecture

![Streaming Architecture](/mnt/c/Users/JaymalaKhaire/Downloads/streaming_architecture_top_down.png" docs/images/streaming_architecture_top_down.png)

---

## 🧰 Technologies

| Technology | Purpose in this project |
|---|---|
| **Apache Airflow** | Schedules and orchestrates the pipeline |
| **Python** | Fetches data and glues the components together |
| **Apache Kafka** | Message broker that carries data as a real-time stream |
| **Apache Zookeeper** | Coordinates and manages the Kafka brokers |
| **Apache Spark** | Processes the streaming data |
| **Cassandra** | Stores the processed data for future use |
| **PostgreSQL** | Relational database (Airflow metadata / source data) |
| **Docker** | Runs every service together with one command |

---

## ⚙️ How It Works

1. **Source**: Python code (triggered by Airflow) collects data.
2. **Stream**: the data is published to a Kafka topic.
3. **Process**: Spark reads the stream from Kafka and transforms it.
4. **Store**: the processed data is written to Cassandra.
5. **Orchestrate**: Airflow manages and schedules the whole flow.
6. **Run anywhere**: Docker Compose starts all services together.

---

## 🚦 Getting Started

### Prerequisites

- Docker and Docker Compose
- Python 3.10+
- Git

### Run the project

```bash
git clone https://github.com/JaymalaKhaire/<repo-name>.git
cd <repo-name>
docker compose up -d
docker compose ps
```

### Stop the project

```bash
docker compose down
```

---

## 👩‍💻 Author

**Jaymala Khaire**
GitHub: [@JaymalaKhaire](https://github.com/JaymalaKhaire)