# CI/CD Final Project

![Build Status](https://github.com/samadi64/fin/actions/workflows/workflow.yml/badge.svg)

## Project Details
This repository contains the Continuous Integration and Continuous Delivery (CI/CD) Final Project, implementing:
- **GitHub Actions CI Pipeline** (`.github/workflows/workflow.yml`) for linting (`flake8`) and unit testing (`nosetests`).
- **Tekton Tasks** (`.tekton/tasks.yml`) for workspace cleanup, linting, and unit testing.
- **OpenShift CI/CD Pipeline** (`.tekton/pipeline.yaml`) for cloning, linting, testing, building with `buildah`, and deploying to an OpenShift cluster.
