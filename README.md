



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZQWGCY27%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T120619Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD5NTW8F%2BTXX9LGa3Dsazutp4EHPY0MMALCDOiC6Gvf%2BgIhAN1NLY8n8YYCuvTE4xds%2BCexRUd%2FaV6WjFs%2BsZZxF27UKo4ECHQQABoMNjM3NDIzMTgzODA1IgxhEsh2hNKkZhGC4qQq6wNrmQYaLUqBKj5gZzTw%2Bn%2BK22nOdRah5VrNFV8e8uKyt4em9U8sziGB%2Fu05LZN3VgElgYHIlX8MLBHI7NmqooqQULsl%2Bbz23se%2BlGblWdWGCXC7tDySJT7UmP44bEkrA81jaD0Fao6%2FHC0I0YBAtCk0UP%2Bx7vVxNtyqacdoOsSE27GU8IaEuFP%2BqKTp2%2B5GdrvRI57VK9tw%2F4oL4Acd4HWJHuvS3S1ntdJO74Xcu9Vzp4xvpYeqbpg3vtxssooLQj2AwSEEOO3TIubmKOoOMp4zOAAD2uZv8fW0L3dMt3nhMH0vExA5GnA9c6%2F2fyKDZWFcOl7ehYGDjQDFBBAdHH9AB2i4DKSVANLyzWhrfGbD4i2yOBT3epkhPk%2BglxlhEF9dZUFr6OrZymem2aU27f43URtEDIIag5E%2FTVpyHUcW9%2B39VJQolBkD3LEVOOA9Fk8tyhdDxsmkX00lXg2FhBnXThb5QIaeMjLCbkUxz64lFlZKOTGVXeV4625GgCczfSideBBSwnDeySkbAjMAQumDUtS913cSAiXGBO%2BR%2B2OgkzXRqO9JOudIL2KYC4nLq5FGudqYQ7N9qdvuLF55K4l%2B5E7vOcw%2B17IcFO67Wo8pKqtj0GuZQRb5xkbgMj1STjhgRiWyRVGEnmTLqTDPl7nZBjqVAVxzcHuH46XAXg1945yA9Et4Ec4PVHgC3fXXXV2wjb7sJnHzmASNXYHC0Qw78hMGG6uBcLmjJGFaQdzdf2sPgKs8wGtmp2Kw5IfaWm%2FL2dWO2%2BAhsL9c0wCYmenhrgBnMPjhpYZWM%2F3xz3Xk99WM1o01ShkSvaDEzFhmevdz0wGIHHzFHK9HsC8p0OY5vO0EodTNscdv&X-Amz-Signature=52ca8420264015885ce7d3ed11aa107a335bc4c4ae5c9ca2e5defc1c114ac2d9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=918c02b02ddef815&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZQWGCY27%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T120619Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD5NTW8F%2BTXX9LGa3Dsazutp4EHPY0MMALCDOiC6Gvf%2BgIhAN1NLY8n8YYCuvTE4xds%2BCexRUd%2FaV6WjFs%2BsZZxF27UKo4ECHQQABoMNjM3NDIzMTgzODA1IgxhEsh2hNKkZhGC4qQq6wNrmQYaLUqBKj5gZzTw%2Bn%2BK22nOdRah5VrNFV8e8uKyt4em9U8sziGB%2Fu05LZN3VgElgYHIlX8MLBHI7NmqooqQULsl%2Bbz23se%2BlGblWdWGCXC7tDySJT7UmP44bEkrA81jaD0Fao6%2FHC0I0YBAtCk0UP%2Bx7vVxNtyqacdoOsSE27GU8IaEuFP%2BqKTp2%2B5GdrvRI57VK9tw%2F4oL4Acd4HWJHuvS3S1ntdJO74Xcu9Vzp4xvpYeqbpg3vtxssooLQj2AwSEEOO3TIubmKOoOMp4zOAAD2uZv8fW0L3dMt3nhMH0vExA5GnA9c6%2F2fyKDZWFcOl7ehYGDjQDFBBAdHH9AB2i4DKSVANLyzWhrfGbD4i2yOBT3epkhPk%2BglxlhEF9dZUFr6OrZymem2aU27f43URtEDIIag5E%2FTVpyHUcW9%2B39VJQolBkD3LEVOOA9Fk8tyhdDxsmkX00lXg2FhBnXThb5QIaeMjLCbkUxz64lFlZKOTGVXeV4625GgCczfSideBBSwnDeySkbAjMAQumDUtS913cSAiXGBO%2BR%2B2OgkzXRqO9JOudIL2KYC4nLq5FGudqYQ7N9qdvuLF55K4l%2B5E7vOcw%2B17IcFO67Wo8pKqtj0GuZQRb5xkbgMj1STjhgRiWyRVGEnmTLqTDPl7nZBjqVAVxzcHuH46XAXg1945yA9Et4Ec4PVHgC3fXXXV2wjb7sJnHzmASNXYHC0Qw78hMGG6uBcLmjJGFaQdzdf2sPgKs8wGtmp2Kw5IfaWm%2FL2dWO2%2BAhsL9c0wCYmenhrgBnMPjhpYZWM%2F3xz3Xk99WM1o01ShkSvaDEzFhmevdz0wGIHHzFHK9HsC8p0OY5vO0EodTNscdv&X-Amz-Signature=79e937e69666b1b9701290fb5f509a93130c265b1d518e3f31b9d91de4502ca3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=80889f584e877127&x-notion-source=api)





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







