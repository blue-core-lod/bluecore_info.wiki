> [!NOTE]
> This page will contain any useful notes and tips from developers.

# Blue Core Tech Stack
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e75aadbd-d389-449b-b552-8ac53bd25774" />


# Main Blue Core Apps
### bluecore-api
> A FastAPI-based service layer that provides secure access to Blue Core metadata. It integrates with Keycloak for authentication and routes queries to internal models, LLM agents, and database services.
* [README](https://github.com/blue-core-lod/bluecore_api/blob/main/README.md)
* [[bluecore-api notes|DevNotes bluecore‐api]]

### bluecore-workflows
> An Apache Airflow project that orchestrates ETL processes, batch processing, and metadata transformation pipelines for Blue Core. Triggered by API requests or uploads.
* [README](https://github.com/blue-core-lod/bluecore-workflows/blob/main/README.md)
* [[bluecore-workflows notes|DevNotes bluecore-workflows]]

### bluecore-models
> A shared Python package that defines the SQLAlchemy models and Pydantic schemas used across Blue Core applications, including the API and workflow components.
* [README](https://github.com/blue-core-lod/bluecore-models/blob/main/README.md)
* [[bluecore-models notes|DevNotes bluecore-models]]

### terraform
> Infrastructure as Code (IaC) configuration for deploying Blue Core services, databases, and networking to the cloud (e.g., AWS) using Terraform modules.
* [README](https://github.com/blue-core-lod/terraform/blob/main/README.md)
* [[terraform notes|DevNotes terraform]]

### bluecore-agents
> A service that wraps and coordinates LLM-powered AI agents used for entity extraction, data validation, and natural language responses. Connects to the API and workflows.
* [README](https://github.com/blue-core-lod/bluecore-agents/blob/main/README.md)
* [[bluecore-agents notes|DevNotes bluecore-agents]]

<br/>

# Blue Core Frontend Editors
### Marva
> A web-based RDF metadata editor currently tailored for LoC workflows.
* [Marva Manual](https://bibframe.org/docs/view/documentation-marva-manual/index.md)
* [README](https://github.com/lcnetdev/marva-quartz/blob/main/README.md)
* [[Marva notes|DevNotes marva]]

### Sinopia
> A collaborative, LD4P-backed linked data editing environment that allows users to create and manage RDF resources.
* [README](https://github.com/LD4P/sinopia_editor/blob/main/README.md)
* [[Sinopia notes|DevNotes sinopia]]

<br/>

# Supporting Tools & Tech Stack
### uv
> A fast, modern Python package manager designed to replace pip and virtualenv.
* [Official uv Documentation](https://docs.astral.sh/uv/)
* [[Setting up uv|DevNotes uv - setup]]
* [[Using local dependencies in development|DevNotes uv - using local dependencies]]
* [[Upgrading Unpinned Dependencies (bluecore_models, etc)|DevNotes uv  ‐  Upgrading Unpinned Dependencies]]

### Alembic
> A lightweight database migration tool for usage with SQLAlchemy.
* [Official Alembic Documentation](https://alembic.sqlalchemy.org/en/latest/)
* [[Migrating DB with Alembic|DevNotes Alembic - migrating db with alembic]]

### Pypi
> The Python Package Index — the official repository for publishing and installing Python packages.
* [Official Pypi Documentaion](https://docs.pypi.org/)
* [[Publishing to Pypi|DevNotes Pypi - publishing]]

### Keycloak
> An open-source identity and access management solution for modern applications and services.
* [Official Keycloak Documentation](https://www.keycloak.org/documentation)
* [[Importing and Exporting Keycloak Realms|DevNotes-Keycloak---import-and-export]]
  - [[Production Realm Exports|DevNotes-Exporting-Production-Realm]]
* [[Fixing "HTTPS required" in local development|DevNotes-Keycloak---fixing-https-required-local-blocker]]

### Airflow
> A platform to programmatically author, schedule, and monitor workflows using directed acyclic graphs (DAGs).
* [Official Airflow Documentation](https://airflow.apache.org/docs/apache-airflow/stable/index.html)
* [[Setting up Airflow in development|DevNotes Airflow - setup]]

### Jupyter Lab
> web-based interactive development environment for notebooks, code, and data.
* [Official Jupyter Documentation](https://docs.jupyter.org/en/latest/) 
* [Install Instructions](https://jupyter.org/install)

<br/>

---

> **[[← Back to Dev Docs|🧰 Blue Core Development Documentation Home]]**  

