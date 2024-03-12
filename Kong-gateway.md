## KONG:
<img src="https://github.com/Shahidrox/documents/assets/3455738/d8c44b91-127f-4c09-a2a9-901fe623b360" width="50%">

Kong was first introduced in 2015 as an open-source project by a company called Mashape. It was created to solve the challenges of managing APIs, such as authentication, rate limiting, and logging, in a scalable and efficient manner. In 2019, Mashape rebranded as Kong Inc. and launched a commercial version of Kong, known as Kong Enterprise, to provide additional features and support for enterprise customers.

Kong is a popular open-source API gateway that has gained significant traction in recent years. An API gateway is a software layer that acts as a single entry point for all API calls, and routing requests to the appropriate microservices or backend systems. In this article, we will explore what Kong is, how it works, and why it has become the go-to API gateway for many developers and organizations.

Conclusion:

In today's digital world, APIs have become a crucial part of application development, and the need for an efficient and scalable API gateway has become more important than ever. Kong's popularity can be attributed to its ease of use, flexibility, scalability, and active community support. Its commercial version, Kong Enterprise, also provides enterprises with additional features and support, making it a comprehensive solution for managing APIs. With Kong's growing popularity, it is safe to say that it will continue to be a top choice for API gateways for years to come.

`DOCUMENT URL: https://github.com/Kong/kong`

## Getting Started:

1. To start, clone the Docker repository and navigate to the compose folder.
```
git clone https://github.com/Kong/docker-kong
```
```
cd docker-kong/compose/
```
2. Start the Gateway stack using:
```
KONG_DATABASE=postgres docker-compose --profile database up
```

The Gateway is now available on the following ports on localhost:
* `:8000` - send traffic to your service via Kong
* `:8001` - configure Kong using Admin API
* `:8002` - access Kong's management Web UI

## Customise:

* **KONG_DATABASE:** Turn it on to connect to the Postgresql database. `KONG_DATABASE: ${KONG_DATABASE:-on}`
* **KONG_PG_HOST:** Set the database IP to connect to an external PostgreSQL database. Change `host.docker.internal` to connect the localhost database.
* **KONG_ADMIN_LISTEN:** Change `0.0.0.0:8001` to be available only on `127.0.0.1:8001`(Localhost).
* **"127.0.0.1:8002:8002/tcp":** Delete this line. We don't need the Kong Admin UI. Konga will be used for the UI dashboard.
* **Add Konga** in `compose/docker-compose.yml`
```
  konga:
    container_name: konga
    image: pantsel/konga
    restart: always
    networks:
      - kong-network
    environment:
      <<: *kong-env
      TOKEN_SECRET: iu7YDcPLiZkozQXzZ9kka3Ee1Vid5ZgQ
    ports:
      - "1337:1337"
```

## GitHub Action to Manage Kong Configs in CI/CD Pipelines:
```
.
├── .github
│   └── workflows
│       ├── CI.yaml
│       ├── sync.yaml
```
<details>
  <summary>CI.yaml</summary>

  ```
    # name: CI
     
    on:
      pull_request:
        branches: [ main ]
     
    jobs:
      build:
        runs-on: ubuntu-latest
     
        steps:
        - uses: actions/checkout@v3
          name: "checkout"
        - name: decK ping
          id: decK_ping
          uses: ./
          with:
            command: "ping"
            options: "--kong-addr ${{ secrets.KONG_ADDR }} --headers ${{ secrets.KONG_HEADERS }}"
        - name: decK validate
          id: decK_validate
          uses: ./
          with:
            command: "validate"
            options: "--kong-addr ${{ secrets.KONG_ADDR }} --headers ${{ secrets.KONG_HEADERS }}" 
            kong_workspaces: "kong"
        - name: decK diff
          id: decK_diff
          uses: ./
          with:
            command: "diff"
            options: "--kong-addr ${{ secrets.KONG_ADDR }} --headers ${{ secrets.KONG_HEADERS }}" 
            kong_workspaces: "kong"

  ```
</details>


<details>
<summary>sync.yaml</summary>

```
name: Sync
 
on:
  push:
    branches: [ main ]
 
jobs:
  build:
    runs-on: ubuntu-latest
 
    steps:
    - uses: actions/checkout@v3
      name: "checkout"
    - name: decK ping
      id: decK_ping
      uses: ./
      with:
        command: "ping"
        options: "--kong-addr ${{ secrets.KONG_ADDR }} --headers ${{ secrets.KONG_HEADERS }}"
    - name: decK validate
      id: decK_validate
      uses: ./
      with:
        command: "validate"
        options: "--kong-addr ${{ secrets.KONG_ADDR }} --headers ${{ secrets.KONG_HEADERS }}" 
        kong_workspaces: "kong"
    - name: decK sync
      id: decK_sync
      uses: ./
      with:
        command: "sync"
        options: "--kong-addr ${{ secrets.KONG_ADDR }} --headers ${{ secrets.KONG_HEADERS }}" 
        kong_workspaces: "kong"

```
</details>