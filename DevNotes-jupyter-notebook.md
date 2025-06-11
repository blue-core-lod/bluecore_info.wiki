## Notes on Using Jupyter Notebooks with Blue Core
### In your Python environment 
Recommend creating a virtualenv (`python3 -m venv py3-env`) or use [uv](https://docs.astral.sh/uv/) rather than installing these dependencies in your global Python environment.
1. Install [jupyter lab](https://jupyter.org/) `pip install jupyterlab` or `uv add jupyterlab`
2. Install [httpx](https://www.python-httpx.org/) `pip install httpx` or `uv add httpx`

### Using the Blue Core API
1. Set a variable for the Keycloak URL, either the development server or locally:
```python
local_keycloak_url = "http://localhost/keycloak/realms/bluecore/protocol/openid-connect/token"
dev_keycloak_url = "https://dev.bcld.info/keycloak/realms/bluecore/protocol/openid-connect/token"
```
2. Retrieve a token for the Keycloak API client:
```python
keycloak_token_result = httpx.post(
    local_keycloak_url,
    data={
        "client_id": "bluecore_api",
        "username": "developer",
        "password": "123456",
        "grant_type": "password",
    })
token = keycloak_token_result.json()["access_token"]
```
3. Make a call to the Blue Core API, a json payload may be required and will vary depending on the endpoint:
```python
bluecore_api_home = httpx.get("http://localhost/api/",
                              headers={
                                   "Authorization": f"Bearer {token}"
                              },
                              follow_redirects=True)
bluecore_api_home.json()
{'message': 'Blue Core API'}
```