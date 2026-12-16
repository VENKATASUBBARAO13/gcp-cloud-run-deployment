# GCP Cloud Run Deployment Practice

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-333333?style=flat-square&logo=flask&logoColor=white)

A container deployment learning exercise using a supplied Python Flask web application, Gunicorn and Docker. The Dockerfile builds a Python 3.12 image and serves the application on port 8080. Cloud Run deployment is the learning objective; this repository does not include deployment logs or a Cloud Run configuration.

> **Learning material:** Based on starter files and instructions supplied by my instructor. This repository documents hands-on practice, not original authorship of the starter code. Public redistribution is subject to the original author's permission.

## Local container practice

```bash
docker build -t cloud-run-practice .
docker run --rm -p 8080:8080 cloud-run-practice
```

Open `http://localhost:8080`. For cloud deployment, use your authorized Google Cloud project, configure an image registry and review Cloud Run access settings and costs. No live deployment is claimed by these notes.
