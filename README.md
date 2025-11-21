# Streaming Data Pipeline Project
 


## 🏗 Architecture

The pipeline consists of the following core components:

*   **Apache Airflow**: Orchestrates data workflows and pipelines.
    *   *Webserver*: UI for managing DAGs.
    *   *Scheduler*: Schedules tasks.
    *   *Worker*: Executes tasks (CeleryExecutor).
    *   *Triggerer*: Handles deferrable operators.
*   **Apache Kafka (Confluent Platform)**: Handles real-time data streaming.
    *   *Zookeeper*: Manages cluster state.
    *   *Broker*: Handles message storage and retrieval.
    *   *Schema Registry*: Manages Avro schemas.
    *   *Control Center*: UI for monitoring Kafka.
*   **Apache Cassandra**: NoSQL database for high-volume data storage.
*   **PostgreSQL**: Metadata database for Airflow.
*   **Redis**: Message broker for Airflow Celery executor and caching.

## 🚀 Getting Started

### Prerequisites

*   **Docker**: Ensure Docker is installed and running.
*   **Docker Compose**: Required to orchestrate the multi-container setup.

### Installation & Running

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd StreamingProject
    ```

2.  **Environment Setup**:
    Ensure you have a `.env` file if required (or rely on default values in `docker-compose.yml`).
    *Note: The `AIRFLOW_UID` is automatically handled in the `airflow-init` service, but you can set it in `.env` if needed.*

3.  **Start the Services**:
    Run the following command to build and start all services in detached mode:
    ```bash
    docker-compose up -d
    ```

4.  **Verify Services**:
    Check the status of the containers:
    ```bash
    docker-compose ps
    ```

## 🖥 Accessing Interfaces

Once the services are up and running, you can access the following web interfaces:

| Service | URL | Default Credentials |
| :--- | :--- | :--- |
| **Airflow UI** | [http://localhost:8080](http://localhost:8080) | `airflow` / `airflow` |
| **Confluent Control Center** | [http://localhost:9021](http://localhost:9021) | N/A |
| **Schema Registry** | [http://localhost:8081](http://localhost:8081) | N/A |

## 📂 Project Structure

```plaintext
StreamingProject/
├── config/             # Airflow configuration files
├── dags/               # Airflow DAGs (Directed Acyclic Graphs)
├── docker-compose.yml  # Docker services definition
├── logs/               # Airflow logs
├── plugins/            # Airflow plugins
├── postgres/           # PostgreSQL initialization scripts
├── python_codes/       # Custom Python modules/scripts
├── requirements.txt    # Python dependencies for Airflow
└── spark_stream.py     # Spark streaming script
```

## 🛠 Development

### Adding Python Dependencies
To add new Python packages to the Airflow environment:
1.  Add the package name to `requirements.txt`.
2.  Restart the Airflow services (or rebuild if using a custom image).

## 📝 Notes

*   **Spark**: Spark services are currently commented out in `docker-compose.yml`. Uncomment them if Spark processing is required.
    * This project created with youtube video tutorial https://www.youtube.com/watch?v=GqAcTrqKcrY 
    * Since spark version problems this project ends on kafka publishing phase
    * New airflow version needs redis for Celery architecture and redis needs to be in same network in docker
    * Broker is the main kafka service. Producer and consumer integrates data from here
    * Control center is the UI interface for our kafka
    * We need JDK for this project. If you don't have in your PC you need to install and add its path to .zshrc file. (For UNIX) 
