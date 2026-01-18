# Public Instagram Media Collector & Dashboard

## Overview

This project is an **educational, end-to-end media collection platform** designed to demonstrate systems programming, networking, web development, and CI/CD skills.

The system accepts **public Instagram profile or post URLs**, retrieves **publicly accessible media files** (photos, videos, reels), and makes them available through a **REST API and web dashboard**.

> ⚠️ This project is intended for **educational and technical demonstration purposes only**.
> It operates **exclusively on public content**, does **not require authentication**, and does **not bypass access controls**.

---

## Key Features

* Public Instagram profile & post URL ingestion
* Download of publicly available:

  * Photos
  * Videos
  * Reels
* Concurrent media downloads
* REST API for job management and status
* Web dashboard to trigger and monitor downloads
* Containerized deployment with CI/CD
* Unit testing and automated test scripts

---

## Technology Stack

### Core (Systems & Networking)

* **C++17**
* libcurl (HTTP/HTTPS networking)
* Multi-threading (std::thread / async)
* CMake build system
* Linux-based development

### Backend API

* NodeJS (Express / Fastify)
  *or*
* C++ REST server (Crow / Pistache)

### Frontend

* React
* HTML / CSS
* REST API integration

### Infrastructure & DevOps

* Docker & docker-compose
* GitHub Actions (CI/CD)
* Git version control

### Testing

* GoogleTest / Catch2 (C++ unit tests)
* Automated test scripts (API + integration tests)

---

## Project Goals

This project is designed to demonstrate:

* **Strong C/C++ programming skills**
* **Networking fundamentals** (HTTP, TLS, request handling)
* **Operating system concepts** (threads, I/O, resource management)
* **Web development** (REST APIs and dashboards)
* **CI/CD pipelines and containerization**
* **Test automation and reliability engineering**
* **Professional git workflows**

---

## Repository Structure

```
.
├── cpp-engine/        # C++ downloader engine
│   ├── src/
│   ├── include/
│   ├── tests/
│   └── CMakeLists.txt
│
├── api-server/        # REST API layer
│   ├── routes/
│   ├── controllers/
│   └── server.js
│
├── web-ui/            # React dashboard
│   ├── src/
│   └── public/
│
├── scripts/           # Automation & test scripts
│
├── docker/            # Dockerfiles
├── docker-compose.yml
└── .github/workflows/ # CI/CD pipelines
```

---

## How It Works (High Level)

1. User submits a **public Instagram URL**
2. API creates a download job
3. C++ engine:

   * Performs HTTP/HTTPS requests
   * Parses public responses to locate media URLs
   * Downloads media files concurrently
4. Media files are stored locally or in mounted storage
5. Dashboard shows job status and downloaded content

---

## Build & Run (Local)

### Prerequisites

* Docker
* Git

### Start the system

```bash
docker-compose up --build
```

### Access

* Web UI: `http://localhost:3000`
* API: `http://localhost:8080`

---

## Testing

### C++ Unit Tests

```bash
cd cpp-engine
cmake -S . -B build
cmake --build build
ctest --test-dir build
```

### Automated Integration Tests

```bash
./scripts/run_tests.sh
```

---

## CI/CD Pipeline

The CI pipeline automatically:

1. Builds the C++ engine
2. Runs unit tests
3. Builds Docker images
4. Runs integration tests
5. Produces deployable artifacts

---

## Ethical & Legal Considerations

* Only **publicly accessible content** is downloaded
* No authentication, cookies, or credentials are used
* No private or restricted data is accessed
* Intended strictly for learning and technical demonstration

---

## Future Improvements

* Improved rate limiting and retry handling
* Download progress metrics and monitoring
* Bandwidth and concurrency tuning
* Support for additional public media platforms
* Enhanced error handling and logging

---

## Disclaimer

This project is **not affiliated with Instagram or Meta**.
Use responsibly and in accordance with applicable laws and platform policies.
