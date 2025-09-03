
# Generic Classes Mega Project

A collection of 31 generic, production-ready Python classes organized by topic.
Each module is **self-contained** with a `main()` so it can run independently.
Docstrings are provided for every class and method.

## Topics
- databases/ — MongoDB, SQL (SQLAlchemy), CRUD, Elasticsearch, Redis, Files, S3
- messaging/ — Kafka, RabbitMQ, WebSocket, EventBus, Queue
- api/ — FastAPI server, HTTP client, Auth (JWT), Rate Limiter, Middleware
- utils/ — Logger, Config, Cache (TTL), Encryption, Validator
- data_processing/ — DataCleaner, Transformer, Serializer, Metrics, JobRunner
- scheduling_monitoring/ — TaskScheduler, HealthCheck, FileWatchdog
- spark/ — SparkManager (PySpark)

## Quick start
```bash
pip install -r requirements.txt
# Run any module, e.g.:
python databases/mongo_client.py
python api/api_server.py
```
Note: some modules require backing services (MongoDB, Kafka, Redis, Elasticsearch, etc.).
