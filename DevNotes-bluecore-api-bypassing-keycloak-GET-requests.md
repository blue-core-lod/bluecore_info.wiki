# 🔐 Bypassing Keycloak Authentication for Specific GET Routes

In certain cases, you may want to expose specific `GET` endpoints in the Blue Core API
without requiring Keycloak authentication. 
This is supported via the`BypassKeycloakForGet` middleware located in: `src/bluecore_api/middleware/keycloak_auth.py`

---


## How It Works

The `BypassKeycloakForGet` class wraps the Keycloak middleware and inspects incoming
requests. If a request:

- Uses the `GET` method, and
- Matches one of the configured exact or prefix paths

…it bypasses authentication and directly calls the underlying FastAPI app.

## Exact Paths

The following paths will bypass Keycloak authentication **only if the path matches
exactly**:

```python
EXACT_PATHS = {
    "/",               
    "/api",              
    "/docs",             
    "/api/docs",
    "/openapi.json",     
    "/api/openapi.json",
}
```

## Prefix Paths
The following path prefixes will bypass authentication for all matching subpaths:
```python
PREFIX_PATHS = {
    "/instances/",
    "/works/",
    "/api/instances/",
    "/api/works/",
}
```

## Examples:
- `/works/ac3f36a6-2672-45b7-956e-bad87348ef41123` ✅ bypassed
- `/api/instances/320fd40a-5374-46f7-b2a6-70f004f31191` ✅ bypassed
- `/docs` ✅ bypassed
- `/batches/` ❌ still requires authentication


## Adding More Public GET Routes
To expose new routes publicly:

- For an exact match, add the path to `EXACT_PATHS`
- For a group of paths, add a prefix to `PREFIX_PATHS`

