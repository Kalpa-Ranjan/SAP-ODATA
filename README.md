



ODATA —> Open Data Protocol 

                  (ISO International Organization for Standardization/

               IEC International Electrotechnical Commission approved)

    

    OASIS (Organization for the Advancement of Structured Information Standards) standard that defines a set of best practices for building and consuming RESTful APIs

     

## What is API?

    API (Application Programming Interface) is a set of rules, protocols, and tools that allows different software applications to communicate with each other.

## Four different ways API can work

    1. SOAP APIs:- XML, Used in past
    2. RPC APIs:- Remote Procedure Calls
    3. WebSocket APIs:- Used JSON objects, two way communication
    4. REST API: - Most Popular
    

# REST Principles/ 
architectural constraints

    

```mermaid

flowchart LR
  A[REST]
  A --> B[Uniform Interface]
  A --> C[Statelessness]
  A --> D[Client-Server]
  A --> E[Cacheabilit]
  A --> F[Layered System]
  A --> G[Code on Demand]
  
  style A fill:#64bef9, stroke:#000, stroke-width:2px,color:#000
  style B fill:#bce2fb, stroke:#000, stroke-width:2px,color:#000
  style A fill:#bce2fb, stroke:#000, stroke-width:2px,color:#000
  style C fill:#bce2fb, stroke:#000, stroke-width:2px,color:#000
  style D fill:#bce2fb, stroke:#000, stroke-width:2px,color:#000
  style E fill:#bce2fb, stroke:#000, stroke-width:2px,color:#000
  style F fill:#bce2fb, stroke:#000, stroke-width:2px,color:#000
  style G fill:#bce2fb, stroke:#000, stroke-width:2px,color:#000

```

## Uniform Interface

    It indicates Server transfers information in a standard format.

    5. The formatted resource is called a Representation in REST.
    6. Request should identify recourses by using URI
    7. Clients have enough information in the resource representation to modify, delete the resource. The server meets this condition by sending metadata that describes the resource further. 
    8. Client receive information about how to process the representation further. The server achieves this by sending self descriptive messages that contain metadata about how the client can best use them.
    9. For other related resourses server sends hyperlink in the represenation. So client can dynamically discover more resources.
    

## Statelessness

    

    10. Communication method in which the server completes every client request independently of all previous request.
## Layered System

    

    The client can connect to other authorized intermediaries between client and server.

## Catchability

    It stores some responses on the client or an intermediary to improve server response time.

## Code on Demand

    Server can temporarily extend or customize client functionality by transferring softare programming code to client

    Example:

    When you fill registration form on any websites, your browser heighlights mistake. Such as incorrect phone number. It can do this by the code sent by server. 

    

    

    



```mermaid
graph LR
  A[ODATA]--as --> B[Web SQL]
  style A fill:#0287de
  style B fill:#0287de
```





## Remote API vs Web API

Remote API: designed to interact with communication network. By remote, we mean that resources being manipulated by the API are somewhere outside computer making the request.



Web API: Communication Network(WWW)

ALL Web services are APIs, but not all APIs are web services.

## What does the RESTful API Client Request contain?

1. Unique recourse identifier:- URI ⇒ (URL- Location + URN-Name)
1. HTTP Method: GET, POST, DELETE, PUT, PATCH
1. HTTP Headers: Extra information


## What does the RESTful API server response contain?



- Status  line 
  1XX :- Informational → Processing 102

  2XX :- Success →Ok 200, Ok Created 201

  3XX :- Redirection → moved to new URL 301

  4XX :- Client Side Error → Bad request 400

  5XX:- Server Side Error → Not implemented 501



- Message body
  Contains recourse representation

-  Header


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665VY2HIYG%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T001121Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDefDhDn4AiVIpEnIqnZ849YtgBgFivipD5PvX5svW%2F2gIgEHRpbxywf%2F%2F7YwW5dVWXkNZJrW5UemCI7xYVfLPTfVAqjgQIUBAAGgw2Mzc0MjMxODM4MDUiDKhlsTTWUK9Je1JgGirrA5mgs3yo7ZX3tVUws1JwzYSqFxwdhYORRObOqL2FwENSIiSNhBzQmjxvCEQVJRGjy%2B%2Bmux3ws%2FHoxQe%2F%2F0Kwl88lO9MjB03bAOSS6xBhTktRTC2rEHFGq%2BHK4ZlGyBiILLmu%2FEkhnJYVVjGXvURW3DE%2F%2ByliftE8Yj1yN85%2FFDS0gf2VRRC8A7xr3Fu394Aok6u6eXSFRtmt%2BW8%2FDR3ngXVO5UhrkLzDfNOqfS7MG9ktugL3WVo%2F0lTjkaxzxB2LmJ9dUsqGC9ER5gxM9GRUvsVCff14fwVoQAWkIweM2q0w%2FM4RkKH7Om%2F2S0DJ9hAxRJ%2F1w8gLUbtX%2B4xdb1UdN5wbVOigHQp5m3ifoCQkCiwELUwWBj0jTTeyVwZ4%2BYam3TBw%2FmseYtYdLfIV%2BKLdCafUGt7PS%2FODZE4TtpehbAIiabkR5v5yiPFppI2vf4erHfo3HC9yPTYu0mDPZb6c5%2F8OXEgf%2FVfZfZGWPZWQ%2F9oL6KR4A5Uco5zWS373WQ6G%2BpKEFYh023vZ%2BYnFOCwqDkG7NfSJv6Ynh5nqD6cUv7zn9v2eYlNoNGWIZBt9mz7CLkMUcdTSek8mcNajE4FID6HCifQtPHbL3Iid4lWVT66u6vMzaWGZrCvh%2B0SOPWdHkX%2B2%2BikiE%2BB0jk2%2FMNarsdkGOpYB8gPaEep9wln5hUzSvhUxCHH7%2BmpfWHnaZMDXW5YUqyZWGIaWVhZl6n8UlR4JFY1t6Z1zjT0GpQzH0kj%2BsA0QKYs823ZRHGtWwoc4i6CklRKt5jTf%2B108xyz%2B73tC2Pevzm6RFE2n9rcuTJnOJNqLCm5o52Wos5Oi4hU%2FUX45uoy4kMfSm6LXcbtYVW3eEJ1AR4TMJ%2Fzf&X-Amz-Signature=dced22471d1e2ab9e93aff21a6f8372d23ae621577c6f3ff5d2aeba30c5225be&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9c5047e3677dd17f&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665VY2HIYG%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T001121Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDefDhDn4AiVIpEnIqnZ849YtgBgFivipD5PvX5svW%2F2gIgEHRpbxywf%2F%2F7YwW5dVWXkNZJrW5UemCI7xYVfLPTfVAqjgQIUBAAGgw2Mzc0MjMxODM4MDUiDKhlsTTWUK9Je1JgGirrA5mgs3yo7ZX3tVUws1JwzYSqFxwdhYORRObOqL2FwENSIiSNhBzQmjxvCEQVJRGjy%2B%2Bmux3ws%2FHoxQe%2F%2F0Kwl88lO9MjB03bAOSS6xBhTktRTC2rEHFGq%2BHK4ZlGyBiILLmu%2FEkhnJYVVjGXvURW3DE%2F%2ByliftE8Yj1yN85%2FFDS0gf2VRRC8A7xr3Fu394Aok6u6eXSFRtmt%2BW8%2FDR3ngXVO5UhrkLzDfNOqfS7MG9ktugL3WVo%2F0lTjkaxzxB2LmJ9dUsqGC9ER5gxM9GRUvsVCff14fwVoQAWkIweM2q0w%2FM4RkKH7Om%2F2S0DJ9hAxRJ%2F1w8gLUbtX%2B4xdb1UdN5wbVOigHQp5m3ifoCQkCiwELUwWBj0jTTeyVwZ4%2BYam3TBw%2FmseYtYdLfIV%2BKLdCafUGt7PS%2FODZE4TtpehbAIiabkR5v5yiPFppI2vf4erHfo3HC9yPTYu0mDPZb6c5%2F8OXEgf%2FVfZfZGWPZWQ%2F9oL6KR4A5Uco5zWS373WQ6G%2BpKEFYh023vZ%2BYnFOCwqDkG7NfSJv6Ynh5nqD6cUv7zn9v2eYlNoNGWIZBt9mz7CLkMUcdTSek8mcNajE4FID6HCifQtPHbL3Iid4lWVT66u6vMzaWGZrCvh%2B0SOPWdHkX%2B2%2BikiE%2BB0jk2%2FMNarsdkGOpYB8gPaEep9wln5hUzSvhUxCHH7%2BmpfWHnaZMDXW5YUqyZWGIaWVhZl6n8UlR4JFY1t6Z1zjT0GpQzH0kj%2BsA0QKYs823ZRHGtWwoc4i6CklRKt5jTf%2B108xyz%2B73tC2Pevzm6RFE2n9rcuTJnOJNqLCm5o52Wos5Oi4hU%2FUX45uoy4kMfSm6LXcbtYVW3eEJ1AR4TMJ%2Fzf&X-Amz-Signature=669d86769829264c23dbec6c12a0e8c6a5619e74d36542683066544aba26057f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6ec330f311a86ea1&x-notion-source=api)





For HTTP PORT is 80



What is ODATA?

  ODATA is a Web protocol based om REST, for querying and updating Data.

Applying and building on Web technologies such as

  1. HTTP
  2. Atom publishing Protocol
  3. RSS ( Really Simple Syndication) 


Provide access information from Variety of applications.



## 

```mermaid
graph LR
  A[ODATA]
  A --> B[Format]
  A --> C[Protocol]
```

Format:- How data is described and how it is serialized.

Protocol:- How that Data is manipulated.



Origin of ODATA format





Final Test







