## Welcome to the Blue Core Info Wiki

### 🏠 Blue Core Documentation Home
- 📚 [Blue Core Documentation](./📚-Blue-Core-Documentation-Home) - General documentation and important Blue Core links.
  

### 🛠️ Developer Documentation
- 📋 [Developer Onboarding](./📋-Developer-Onboarding) - A quickstart guide for new team members.
- 💻 [Local Development Setup](./💻-Blue-Core-Local-Development-Setup)  - Step-by-step setup instructions for running Blue Core locally.
- 🧰 [Developer Documentation](./🧰-Blue-Core-Development-Documentation-Home) - Guidelines, architecture overview, and contribution instructions.  
- [[📝 Dev Notes|DevNotes]] - Contains useful notes and tips from developers.

### 📐 Blue Core Technical Stack
```mermaid
graph LR;
    sinopia["Sinopia"] --> keycloak["Keycloak"]
    marva["Marva"] --> keycloak
    graph_toolkit["Graph Toolkit"] --> keycloak
    notebooks@{ shape: docs, label: "Jupyter Notebooks"} --> keycloak

    keycloak <--> api["Blue Core API"]
    keycloak <--> workflows["Blue Core Workflows (Airflow)"]
    api <--> db[("Blue Core Database")]
    api --> workflows
    workflows <--> db
    api <--> ai_agents@{ shape: procs, label: "LLM AI Agents"}
    ai_agents <--> workflows
    ai_agents <--> db
```

### Record Load History
- [16-17 May 2025](https://gist.github.com/jermnelson/233667a616cfe9ab1eb28ffd19fd8dd8)
<br/>

> [!NOTE] 
> _This wiki provides centralized documentation for the Blue Core project._\
> _If you're not sure where to begin, start with [Developer Onboarding](./📋-Developer-Onboarding)._
\
> _Wiki writing and formatting syntax can be found [here](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)._
