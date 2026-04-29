# 🛒 Amazon Reviews Sentiment Analysis Pipeline

[![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-000?style=for-the-badge&logo=apachekafka)](https://kafka.apache.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

A robust, real-time end-to-end data engineering pipeline designed to ingest, process, and visualize sentiment analysis on Amazon product reviews. This project leverages a modern big data stack to handle high-velocity data streams and provide actionable insights through a live dashboard.

---

## 📸 Project Workflow & Architecture

![Project Workflow](./assets/workflow.jpeg)

*Detailed visualization of the data flow from ingestion to visualization.*

---

## 🚀 Key Features

- **Real-time Ingestion**: Seamlessly streams Amazon review data using **Apache Kafka**.
- **Stream Processing**: High-performance sentiment prediction using **Apache Spark Structured Streaming**.
- **Machine Learning Integration**: Built-in sentiment analysis using pre-trained NLP models.
- **Scalable Storage**: Efficiently stores enriched data in **MongoDB** for rapid retrieval.
- **Interactive Dashboard**: A sleek **Flask-based web interface** to visualize sentiment trends and review statistics.
- **Containerized Deployment**: Fully orchestrated environment using **Docker Compose** for easy setup and scaling.

---

## 🛠️ Tech Stack

- **Data Ingestion**: Apache Kafka & ZooKeeper
- **Stream Processing**: Apache Spark (Structured Streaming)
- **Database**: MongoDB (NoSQL)
- **Web Framework**: Flask (Python)
- **NLP/ML**: NLTK, Pandas, Scikit-learn
- **Infrastructure**: Docker & Docker Compose

---

## 📂 Project Structure

```bash
├── assets/             # Project images and documentation assets
├── kafka_producer/     # Python script to simulate/stream review data
├── spark_streaming/    # Spark application for real-time processing
├── web_dashboard/      # Flask application for data visualization
├── notebooks/          # Jupyter notebooks for EDA and model training
├── data/               # Local data storage for datasets
├── config/             # Configuration files for different services
├── docker-compose.yml  # Multi-container orchestration
└── requirements.txt    # Python dependencies
```

---

## 🏁 Quick Start

### 📋 Prerequisites
- [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/install/)
- Python 3.8+ (for local development)

### ⚙️ Installation & Setup

1. **Clone the Repository**
   ```bash
   https://github.com/helqadiri03/Amazon-Reviews-Sentiment-Analysis-Pipeline.git
   cd amazon-reviews-sentiment
   ```

2. **Launch the Environment**
   Run the following command to build and start all services (Kafka, Spark, MongoDB, Flask):
   ```bash
   docker-compose up --build -d
   ```

3. **Verify Services**
   - **Spark Master UI**: `http://localhost:8080`
   - **Web Dashboard**: `http://localhost:5000`
   - **Kafka Manager** (if added): `http://localhost:9000`

---

## 📊 Usage

Once the containers are running:
1. The `kafka_producer` will start sending Amazon reviews to the `amazon_reviews` topic.
2. The `spark_streaming` job will consume these reviews, apply the sentiment model, and save the results to MongoDB.
3. Open `http://localhost:5000` in your browser to view the real-time sentiment analysis dashboard.

---

## 🛡️ License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

**Developed with ❤️ by [helqadiri03](https://github.com/helqadiri03)**
