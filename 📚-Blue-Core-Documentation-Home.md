> [!NOTE] 
_This page provides a centralized index of key resources, links, and documentation_
_related to the Blue Core project. It includes descriptions of deployed_
_apps, and project boards_
_Use this as your quick-access guide for navigating the Blue Core ecosystem._


## 📚 Descriptions 

### 🌀 Blue Core Description
* [Blue Core Information Site](https://bluecore.info/)
* [Blue Core Project Overview](https://sites.google.com/stanford.edu/blue-core-project-site/home)
* [Blue Core Prototype Plan](https://docs.google.com/document/d/1WG4ikc5UIQPMFR7L_pmEkg6dMzDBE8Z4i2PQR50ZmU8/edit?tab=t.0#heading=h.giyd7jg5592f)
* [Blue Core Vision](https://docs.google.com/document/d/1Qa9SSRyHq8fAdUZswnNnhxnfHPUahUuse0F9xQzodeU/edit?tab=t.0#heading=h.ia3m63d5u9kh)

### 💠 BCL-UP Description
* [BCL-UP Information](https://github.com/cul-it/bcl-up_server/blob/dev/README.md)


## 🌐 Deployed Apps
* 🌀 [Blue Core Development Environment](https://dev.bcld.info/)
* 💠 [BCL-UP Public Site](https://bcl-up.library.cornell.edu/)


## 🗂️ Project Boards
* 🌀 [Blue Core Project Status Board](https://github.com/orgs/blue-core-lod/projects/4/views/1)
* 💠 [BCL-UP Project Board](https://github.com/orgs/cul-it/projects/19/views/1)

## 📐 Blue Core Technical Stack
```mermaid
graph LR;
    sinopia["Sinopia"] --> keycloak["Keycloak"]
    marva["Marva"] --> keycloak
    graph_explorer["Graph Explorer"] --> keycloak
    notebooks@{ shape: docs, label: "Jupyter Notebooks"} --> keycloak

    keycloak <--> api["Blue Core API"]
    keycloak <--> workflows["Blue Core Workflows (Airflow)"]
    api <--> db[("Blue Core Database")]
    api --> workflows
    workflows <--> db
    db <--> vector_db[("Triples Vector Datastore")]
    api <--> vector_db
    workflows <--> vector_db
    api <--> ai_agents@{ shape: procs, label: "LLM AI Agents"}
    ai_agents <--> workflows
    ai_agents <--> vector_db
```

## 📄 Documentation & Notes
* 🌀 [Blue Core Google Share Drive](https://drive.google.com/drive/folders/0AAhAJgoVw1ArUk9PVA)
* 🌀 [Blue Core Prototype Timeline](https://docs.google.com/spreadsheets/d/1FmFiExgw83cKLV7Hk9DNc0MR5RSGfEAOim0AFxdUg6c/edit?gid=0#gid=0)
* 🌀 [Blue Core MVP Diagram](https://docs.google.com/drawings/d/1LBNa5ZcUd8gDxayuS1pXF4Rky2iYN67hOhSe6Oq4V3U/edit)
* 💠 [BCL-UP Sprint Notes — Confluence](https://confluence.cornell.edu/pages/viewpage.action?pageId=549982911)
* 🧰 [Development Documentation](./🧰-Blue-Core-Development-Documentation-Home)

### 📝 URI Notes
  - [Blue Core: Best Practices for URI Hygiene](https://docs.google.com/document/d/1qUKrcqAzFE3d1PABg5XHL0F05irbv24GqRhIp608XF0/edit?usp=sharing) - Review URI best practices doc
  - [URIs for Works and Instances in Blue Core](https://docs.google.com/document/d/1lqvI3p-KEwn6CefFRWKZ7QyDLsDqrwhCjTzcaDvE7vc/edit?tab=t.0) - Review URIs doc from the met/cat group 
  - [Managing URIs in BlueStore](https://docs.google.com/document/d/1miq6KiRmSxXitviCwj1uJY0p7C8K6QiVvwlPDjZLDHc/edit?tab=t.0) - Review URIs doc from the technical systems group 

## 💬 Community & Communication

* [Blue Core Google Group](https://groups.google.com/g/blue-core-lod)

  

