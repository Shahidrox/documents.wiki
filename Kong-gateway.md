## KONG
<img src="https://github.com/Shahidrox/documents/assets/3455738/d8c44b91-127f-4c09-a2a9-901fe623b360" width="50%">

Kong was first introduced in 2015 as an open-source project by a company called Mashape. It was created to solve the challenges of managing APIs, such as authentication, rate limiting, and logging, in a scalable and efficient manner. In 2019, Mashape rebranded as Kong Inc. and launched a commercial version of Kong, known as Kong Enterprise, to provide additional features and support for enterprise customers.

Kong is a popular open-source API gateway that has gained significant traction in recent years. An API gateway is a software layer that acts as a single entry point for all API calls, and routing requests to the appropriate microservices or backend systems. In this article, we will explore what Kong is, how it works, and why it has become the go-to API gateway for many developers and organizations.

Conclusion:

In today's digital world, APIs have become a crucial part of application development, and the need for an efficient and scalable API gateway has become more important than ever. Kong's popularity can be attributed to its ease of use, flexibility, scalability, and active community support. Its commercial version, Kong Enterprise, also provides enterprises with additional features and support, making it a comprehensive solution for managing APIs. With Kong's growing popularity, it is safe to say that it will continue to be a top choice for API gateways for years to come.

`DOCUMENT URL: https://github.com/Kong/kong`

## Getting Started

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