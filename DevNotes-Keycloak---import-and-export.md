# Exporting and Importing a Keycloak Realm
>[!TIP]
> 🛠️ `Importing` and `Exporting` Realms can help save time in development by preserving consistent configuration across environments. This includes reusing the same `realm name`, `client IDs`, `roles`, `client secrets`, and `redirect URIs` — which reduces manual setup, prevents configuration drift, and ensures authentication integrations (like with Airflow or APIs) work out-of-the-box.


## 📤 Exporting
To export a Keycloak realm, run the following command with your compose file:

```bash
docker compose -f compose-dev.yaml run --rm keycloak \
  export --dir=/opt/keycloak/data/export --realm=bluecore --users=realm_file
```
This will generate a `bluecore-realm.json` file inside the container.\
To copy it to your local machine, mount a volume in your `docker-compose.yaml`:

```yaml
volumes:
  - ./keycloak-export:/opt/keycloak/data/export
```

After running the export command, the exported realm file will be available at:

```bash
./keycloak-export/bluecore-realm.json
```

<br/>


## ⬇️ Importing

To import a previously exported Keycloak realm into a container:
1. Make sure `bluecore-realm.json` exists locally.
2. Mount it into the container at `/opt/keycloak/data/import/realm.json`.
3. Add the --import-realm flag to the container’s command.

> [!NOTE]
> ⚠️ The import will only run if the realm does not already exist in Keycloak.
> This happens only once at initial startup.ycloak environment.

**🔧 Example docker-compose.yaml (Importing)**
```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    command: --import-realm
    volumes: # ⚠️ Ensure to mount volume to correct realm config
      - ./keycloak-export/bluecore-realm.json:/opt/keycloak/data/import/realm.json
    environment:
      # Your Keycloak environment variables
    ports:
      - # Ports
```
Once started, Keycloak will automatically import the realm from the mounted file (If the realm does not exist already in Keycloak).

---

<br/>

## 🧪 bluecore-workflows Import + Export Configuration
Here’s the current configuration used in `bluecore-workflows`:
```yaml
  keycloak:
    image: quay.io/keycloak/keycloak:26.1.2
    command: start-dev  --import-realm
    environment:
      <<: *keycloak-env
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "8081:8080"
    volumes:
      - ./keycloak-export/bluecore-realm.json:/opt/keycloak/data/import/realm.json
      - ./keycloak-export/:/opt/keycloak/data/export
    healthcheck:
      test: ["CMD-SHELL", "exec 3<> /dev/tcp/127.0.0.1/9000; echo -e 'GET /health/ready HTTP/1.1\\r\\nhost: http://localhost\\r\\nConnection: close\\r\\n\\r\\n' >&3; if [ $? -eq 0 ]; then echo 'Healthcheck Successful'; exit 0; else echo 'Healthcheck Failed'; exit 1; fi;"]
      interval: 10s
      timeout: 10s
      retries: 20
    restart: always
```


---

<br/>

## ⚠️ Exporting Production Realm

See: [[Exporting Production Realm From EC2|DevNotes Exporting Production Realm]]

