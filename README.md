# Modular Healthcare Record Platform

A modular, patient-centered electronic medical record platform for configurable healthcare workflows.

## Overview

This project is built from the OpenMRS Core platform and retains its Java and Maven module structure. It provides the foundation for extending patient records, clinical workflows, integrations, and deployment configuration.

## Build

### Prerequisites

- Java JDK (use a version supported by the project branch)
- Maven (or the included Maven wrapper)

### Package

From the project directory, run:

```bash
./mvnw clean package
```

On Windows, use:

```powershell
.\mvnw.cmd clean package
```

The web application package is produced under `webapp/target/`.

## Project structure

- `api/` — core domain model and services
- `web/` — web layer
- `webapp/` — deployable application
- `tools/` — development and build tooling
- `test/` and `test-suite/` — automated verification modules

## Licensing and notices

This distribution includes OpenMRS Core and other components. The source license, healthcare disclaimer, copyright statements, and trademark notices are retained in the relevant files, including `LICENSE`, `NOTICE.md`, and source headers. Review those terms before distributing modified copies.

OpenMRS is the source platform and its name and marks remain the property of their respective owners. This project title describes this customized distribution and does not claim ownership of the underlying OpenMRS work.
