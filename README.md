# Node.js Application with Prometheus Monitoring

This project is a simple Node.js application that demonstrates how to instrument an Express server to expose metrics for Prometheus. It also includes a `docker-compose.yml` file to run a Prometheus server for scraping and visualizing the metrics.

## Components

- **Node.js Application (`index.js`):** An Express server with the following endpoints:
  - `/`: A simple endpoint that returns a welcome message.
  - `/slow`: An endpoint that simulates a slow task and demonstrates how to measure the duration of a request.
  - `/metrics`: Exposes metrics for Prometheus scraping.
- **Prometheus Client (`prom-client`):** The `prom-client` library is used to instrument the Node.js application and create custom metrics.
- **Docker Compose (`docker-compose.yml`):** Defines a service for running a Prometheus server.
- **Prometheus Configuration (`prometheus-config.yml`):** Configures the Prometheus server to scrape metrics from the Node.js application.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed
- [Docker](https://www.docker.com/) installed

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Install the dependencies:
   ```bash
   npm install
   ```

### Running the Application

1. Start the Node.js application:
   ```bash
   node index.js
   ```
   The application will be running at `http://localhost:8000`.

2. Start the Prometheus server using Docker Compose:
   ```bash
   docker-compose up -d
   ```
   The Prometheus server will be running at `http://localhost:9090`.

## Metrics

The following metrics are exposed by the application:

- `http_express_req_res_time`: A histogram that measures the request/response time of the Express server.
- `total_req`: A counter that tracks the total number of requests.
- Default metrics collected by `prom-client`.

You can view the metrics by navigating to `http://localhost:8000/metrics`.

## Prometheus

The Prometheus server is configured to scrape the metrics from the Node.js application every 4 seconds. You can access the Prometheus UI at `http://localhost:9090`.

To query the metrics, use the Prometheus query language (PromQL). For example, to see the total number of requests, you can use the following query:

```
total_req
```
