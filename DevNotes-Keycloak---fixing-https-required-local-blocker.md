## Setting Keycloak to work with HTTP

### Run one of these CLI commands to turn SSL off in the keycloak config based on the local stack being used

## With Blue Core Stack

```yaml
  docker exec -it bluecore-stack-keycloak-1 sh -lc '
  S=http://localhost:8080$(printenv KC_HTTP_RELATIVE_PATH || echo "")
  echo "Using server: $S"
  CFG=/tmp/kcadm.conf
  /opt/keycloak/bin/kcadm.sh config credentials \
    --server "$S" \
    --realm master \
    --user admin \
    --password "gracious-professed" \
    --config "$CFG" && \
  /opt/keycloak/bin/kcadm.sh update realms/master \
    -s sslRequired=NONE \
    --config "$CFG" && \
  /opt/keycloak/bin/kcadm.sh update realms/bluecore \
    -s sslRequired=NONE \
    --config "$CFG" && \
  /opt/keycloak/bin/kcadm.sh get realms/master --config "$CFG" | grep sslRequired && \
  /opt/keycloak/bin/kcadm.sh get realms/bluecore --config "$CFG" | grep sslRequired
  '

```


## With Terraform

```yaml
docker exec -it terraform-keycloak-1 sh -lc '
S=http://localhost:8080$(printenv KC_HTTP_RELATIVE_PATH || echo "")
echo "Using server: $S"
CFG=/tmp/kcadm.conf
/opt/keycloak/bin/kcadm.sh config credentials \
  --server "$S" \
  --realm master \
  --user admin \
  --password "gracious-professed" \
  --config "$CFG" && \
/opt/keycloak/bin/kcadm.sh update realms/master \
  -s sslRequired=NONE \
  --config "$CFG" && \
/opt/keycloak/bin/kcadm.sh update realms/bluecore \
  -s sslRequired=NONE \
  --config "$CFG" && \
/opt/keycloak/bin/kcadm.sh get realms/master --config "$CFG" | grep sslRequired && \
/opt/keycloak/bin/kcadm.sh get realms/bluecore --config "$CFG" | grep sslRequired
'
```



---

## With Workflows

```yaml
docker exec -it bluecore-workflows-keycloak-1 sh -lc '
S=http://localhost:8080$(printenv KC_HTTP_RELATIVE_PATH || echo "")
echo "Using server: $S"
CFG=/tmp/kcadm.conf
/opt/keycloak/bin/kcadm.sh config credentials \
  --server "$S" \
  --realm master \
  --user admin \
  --password "admin" \
  --config "$CFG" && \
/opt/keycloak/bin/kcadm.sh update realms/master \
  -s sslRequired=NONE \
  --config "$CFG" && \
/opt/keycloak/bin/kcadm.sh update realms/bluecore \
  -s sslRequired=NONE \
  --config "$CFG" && \
/opt/keycloak/bin/kcadm.sh get realms/master --config "$CFG" | grep sslRequired && \
/opt/keycloak/bin/kcadm.sh get realms/bluecore --config "$CFG" | grep sslRequired
'
```