## Purpose and Use-Case 
Normally `Terraform` and `Blue-stack` pull the `:latest` released docker images that are available in GitHub.

Bypassing GitHub releases and using local code is useful for rapid development and testing when you want to test changes that are not currently on the latest release.

⚠️ Another use-case example is when wanting to ensure `Marva` points to the local `bluecore_api`. 
<br/> 
(Currently released images point to the Production API (Not local API) due to how the image is built tin GitHub.)

## Using local code and building images
In order to bypass the `:latest` GitHub image releases you can modify the `compose-base.yaml` file to point to your code and build images from that instead.

## Modifications Required
1. Either remove or comment out the `image` section of the app image you want to bypass. (IE: `image: ghcr.io/blue-core-lod/marva:latest`)
2. Add the `build:` section to your app compose section.
    - Add `context:` which is the location of your code repo (IE: `context: <FILE_LOCATION>`)
    - Add `dockerfile:` which points to the `Dockerfile` name used to build the image in relation to the provided `context` location (IE: `dockerfile: Dockerfile`)

example:

``` yaml

  marva:
    restart: always
    # image: ghcr.io/blue-core-lod/marva:latest # ⬅️ Comment out the GitHub image path
    # ⬇️ Add the Build section pointing to your local code
    build:
      context: "/Users/jpd294/Code/BLUECORE_EDITORS/marva_editor"
      dockerfile: Dockerfile
    expose:
      - 8080
    depends_on:
      - bc_api
      - marva-keycloak-middleware

  marva-keycloak-middleware:
    restart: always
    # image: ghcr.io/blue-core-lod/marva-keycloak-middleware:latest # ⬅️ Comment out the GitHub image path
    # ⬇️ Add the Build section pointing to your local code
    build:
      context: "/Users/jpd294/Code/BLUECORE_EDITORS/marva_editor"
      dockerfile: Dockerfile.middleware
    expose:
      - 9401
    env_file:
      - ./.env

```
3. If you need to use a branch for a python dependency (for example, bluecore-models is a python dependency of bluecore_api) you can modify the dependency source adding a section to the `pyproject.toml` file:
``` yaml
[tool.uv.sources]
package-name = { git = "https://github.com/blue-core-lod/<package-name>", branch = "<branch-name>" }
```
