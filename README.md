# Azure Local Sandbox: WeatherForecast Deployment Architecture

Welcome to my Azure development sandbox! This repository demonstrates how to architect, containerize, and deploy a .NET Core Minimal API locally using high-level deployment strategies. It simulates enterprise-level cloud deployment concepts completely free on a local machine using Docker.

## Tech Stack & Architecture
* **Framework:** .NET Core Minimal API (WeatherForecast)
* **Containerization:** Docker & Docker Desktop
* **Architecture Concepts:** Port mapping, runtime environment variable overrides, traffic isolation.

*     +-------------------------------------------------------------+

       |                        DOCKER DESKTOP                       |
       |                                                             |
       |    [ Canary / A/B Testing Port Routing ]                    |
       |    Host Port: 8001  <--->  Internal Container Port: 8081    |
       |    Host Port: 8002  <--->  Internal Container Port: 8082    |
       |                                                             |
       |         +-------------------+     +-------------------+     |
       |         |   WebAppMini:1.0  |     |   WebAppMini:2.0  |     |
       |         |   (Blue/Current)  |     |   (Green/New)     |     |
       |         +-------------------+     +-------------------+     |
       |                                                             |
       +-------------------------------------------------------------+

---

## Advanced Deployment Strategies Implemented

### 1. 🔵🟢 Blue-Green Deployment (Zero-Downtime Concept)
To simulate how applications are updated in production without causing downtime, I implemented a Blue-Green switching strategy.
* **The Logic:** Version 1.0 (Blue) owns `port 8000`. When Version 2.0 (Green) is built, the old container is stopped, and the new one instantly spins up on the exact same port. 
* **Azure Alignment:** This mimics **Azure App Service Deployment Slots** and production swaps perfectly, ensuring a seamless user experience during releases.

### 2. Canary Deployments & A/B Testing
To demonstrate how to test new features safely with a subset of real users, I isolated the container environments dynamically at runtime.
* **The Logic:** Instead of hardcoding container ports in the image, I overrode the internal .NET listening port using the `-e ASPNETCORE_HTTP_PORTS` environment variable during the `docker run` command. 
* **The Execution:** Version 1.0 runs on host port `8001:8081` and Version 2.0 runs simultaneously on host port `8002:8082`. 
* **The Result:** Both containers live side-by-side. In a production cloud scenario, an Azure Load Balancer or ingress controller would sit in front to route a small percentage of traffic (e.g., 10%) to the new V2 container to monitor stability.

---

## How to Run the Environment

### Prerequisites
Make sure you have **Docker Desktop** installed and running.

### 1. Build the Images
```bash
# Build Version 1.0 (Blue)
docker build -t webappmini:1.0 .

# Build Version 2.0 (Green with custom VersionHeader)
docker build -t webappmini:2.0 .
```

### 2. Run Canary / Side-by-Side Environment
```bash
# Run V1 on port 8001
docker run -d --name canary_v1 -e ASPNETCORE_HTTP_PORTS=8081 -p 8001:8081 webappmini:1.0

# Run V2 on port 8002
docker run -d --name canary_v2 -e ASPNETCORE_HTTP_PORTS=8082 -p 8002:8082 webappmini:2.0
```
* Access V1: `http://localhost:8001/weatherforecast`
* Access V2: `http://localhost:8002/weatherforecast`

---
*Created by [Zeena Yalda] - Aiming to design resilient, scalable, and automated cloud architectures in Microsoft Azure.*
