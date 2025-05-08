## Bring up the Blue Core Stack with Docker
To develop using the Blue Core stack, make sure you have Docker available and then follow these steps:
1. Clone the Blue Core [terraform](https://github.com/blue-core-lod/terraform) repository.
1. Create a local `.env` file with the variables defined in the Terraform [README](https://github.com/blue-core-lod/terraform?tab=readme-ov-file#configuration)
1. Use [docker-compose](https://github.com/blue-core-lod/terraform?tab=readme-ov-file#for-local-development) to bring up the stack.

## Setting the Authorization header for Blue Core API Calls
1. Follow the directions in the Terraform [README](https://github.com/blue-core-lod/terraform/?tab=readme-ov-file#setup-keycloak) to set-up Keycloak
1. After the `bluecore_api` client is set-up, click on the `Credentials` tab and copy the `Client Secret` value.  
![Screenshot 2025-05-08 at 8 47 40 AM](https://github.com/user-attachments/assets/71a76124-fade-497f-b74c-f6bdac10f577)
1. Retrieve the Access Token with a call to http://localhost/keycloak/realms/bluecore/protocol/openid-connect/token 
> [!IMPORTANT]
> _Directions below assume a Python REPL, [Jupyter notebook](https://github.com/blue-core-lod/bluecore_info/wiki/DevNotes#jupyter-labs), or in Python code with [httpx](https://www.python-httpx.org/) installed:_
  ```python
  import httpx

  keycloak_request = httpx.post("http://localhost/keycloak/realms/bluecore/protocol/openid-connect/token",
    data={
        "client_id": "bluecore_api",
        "username": "<username>",
        "password": "<password>",
        "grant_type": "password",
        "client_secret": "<copied client secret>"
   })
  access_token = keycloak_request.json().get('access_token')
  ```
4. Use the `access_token` in Authorization header in GET, POST, or PUT requests to the API:
  ```python
  work_request = httpx.get("http://localhost/api/works/234",
    headers={
       "Authorization": f"Bearer {access_token}"   
  })

  print("Access Token:", access_token)
  print("Status Code:", work_request.status_code)
  print("JSON:", work_request.json())
  ```