## Realm Exporting Instructions for `dev.bcld.info`
To export the most updated realm config from `https://dev.bcld.info/` do the following:
- SSH into EC2 instance
- cd into the `terraform` directory
- Enter the following Docker command int he terminal:

  - ``` bash
    docker compose -f compose.yaml run --rm \
      -v /home/ubuntu/keycloak-export:/opt/keycloak/data/export \
      keycloak export --dir=/opt/keycloak/data/export --realm=bluecore --users=realm_file
    ```

> [!NOTE]
> Once you run the docker command, the realm config export will me located at `/home/ubunut/keycloak-export`