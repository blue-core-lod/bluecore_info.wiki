# Exporting and Importing a Keycloak Realm

## Exporting
To export a Keycloak realm, run the following command with your compose file:

```bash
docker compose -f compose-dev.yaml run --rm keycloak \
  export --dir=/opt/keycloak/data/export --realm=bluecore --users=realm_file
```
This will create a realm.json file in the export directory inside the container.\
You may want to mount a volume to copy it to your local machine, like so:

```bash
volumes:
  - ./keycloak-export:/opt/keycloak/data/export
```

After running the export command, the exported realm file will be available at:

```bash
./keycloak-export/bluecore-realm.json
```

<br/>


## Importing

To import a previously exported Keycloak realm into a container:
1. Ensure you have the exported `realm.json` file available.
2. Mount the file into the container using a volume.
3. Use the `--import-realm` flag in the `command` section of your Compose config.

 
> [!NOTE]
> The realm.json file must exist and be accessible at container startup.
> Keycloak will automatically detect and import the realm on first boot if the flag is set.\
> ⚠️ Import will only happen if there if the realm is not already present in the Keycloak environment.

**Example `docker-compose.yaml` Configuration**
```bash
services:
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    command: --import-realm
    volumes: # ⚠️ Ensure to mount volume to correct realm config
      - ./keycloak-export/bluecore-realm.json:/opt/keycloak/data/import/realm.json
    environment:
      # Environment variables
    ports:
      - # Ports
```
Once started, Keycloak will automatically import the realm from the mounted file (If the realm does not exist already in Keycloak).

