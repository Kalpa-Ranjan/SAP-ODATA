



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VTTOVX3A%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T060747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCIC6tDCUXvZzDu%2FKP3lWTCzo0iE93OEVAsB8y3gH97VlUAiEAo9cYDSbatWDbZIxYPzUYg6QQWlWsz2vWLi%2Bh3DPGG78qjgQIJBAAGgw2Mzc0MjMxODM4MDUiDK2Otzor07DhvomgbCrrA18NyvPhhK1bSAPakFMgbL6YvMiPg5yZEwGV9Y7cSoEHkquwOuF%2F6lHY2UPte3mMMhdRLhQ%2BGbBTpA546W%2FWhOcY8Xz4m4RblBVw9sIDpPrcwR6ctqMKKG1qSGA3VVnfywvomipCnOOzP0AMiQXVGUTxoOw2yLIT8nlJ6WU%2BQ6uZiwvooPYc%2FHxLjY9v5mT1WECuN8QB2rjMla8pV9L0624k2t%2Bsr0Uj7OSU3TObF2FdBBuM7zFRiKpp33g3xTl85jUvAkztZDVQcdAjNhNM4j2xsLNjy%2F3cQGR9ZZ8%2FwymF4WpYpoSuz9w0qapLBsKD0GM4PqidOLupBS76hoCNqaSbfGIcc1Tn4NVHRNi8LEk44%2BSTfGJax2dIpFaz8AaovLBBjj19U4HOCq%2F52LginSt4gCxaU%2F7EO0Jl7RLlfBeuqN%2F6CLwkqDjXM1o0BTBPUM%2B5pBzVzj3dOoj%2BGNno1jk8PJDHh1cBLPsqAB6iSA44tbZGJhRpZUlkHy5oTPvgDtQJLOJAq9P1nEku%2F7JfJ2xok0uyo6LChvFVtzYwtAo3z7keKuNF7wwJHi8rd5aGrYTEIwisEnPSXnXEJKthwxYZb7cVh9MfKsvl1tXoue%2FzV71qyLSGZA2FNqIWSpAtdarMLzuY8coaviEbMOLrp9kGOpYBbsV9wPzOO5P8BdLUKBUS45crLIRHg9%2FPHlHPaGVvzPvGKLHn6Fa46GbpXHRBTfezna81E9GYQgMonZOjuxhIqE2HNAeJBI05KolPCb98YbNOMwpwpHLG0V69Q9gLEDGVkLNicEq62nKs0%2BXOBFbyeTprdmjQkNiOjtIbZ7Lph417BNuyyUcUlS9bmzGlM8YJWaHEs510&X-Amz-Signature=164b626be8dda79599a664505306abacaedab39e4d20c382b7c63d61f2c2753c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8ff972a987c9f933&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VTTOVX3A%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T060747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCIC6tDCUXvZzDu%2FKP3lWTCzo0iE93OEVAsB8y3gH97VlUAiEAo9cYDSbatWDbZIxYPzUYg6QQWlWsz2vWLi%2Bh3DPGG78qjgQIJBAAGgw2Mzc0MjMxODM4MDUiDK2Otzor07DhvomgbCrrA18NyvPhhK1bSAPakFMgbL6YvMiPg5yZEwGV9Y7cSoEHkquwOuF%2F6lHY2UPte3mMMhdRLhQ%2BGbBTpA546W%2FWhOcY8Xz4m4RblBVw9sIDpPrcwR6ctqMKKG1qSGA3VVnfywvomipCnOOzP0AMiQXVGUTxoOw2yLIT8nlJ6WU%2BQ6uZiwvooPYc%2FHxLjY9v5mT1WECuN8QB2rjMla8pV9L0624k2t%2Bsr0Uj7OSU3TObF2FdBBuM7zFRiKpp33g3xTl85jUvAkztZDVQcdAjNhNM4j2xsLNjy%2F3cQGR9ZZ8%2FwymF4WpYpoSuz9w0qapLBsKD0GM4PqidOLupBS76hoCNqaSbfGIcc1Tn4NVHRNi8LEk44%2BSTfGJax2dIpFaz8AaovLBBjj19U4HOCq%2F52LginSt4gCxaU%2F7EO0Jl7RLlfBeuqN%2F6CLwkqDjXM1o0BTBPUM%2B5pBzVzj3dOoj%2BGNno1jk8PJDHh1cBLPsqAB6iSA44tbZGJhRpZUlkHy5oTPvgDtQJLOJAq9P1nEku%2F7JfJ2xok0uyo6LChvFVtzYwtAo3z7keKuNF7wwJHi8rd5aGrYTEIwisEnPSXnXEJKthwxYZb7cVh9MfKsvl1tXoue%2FzV71qyLSGZA2FNqIWSpAtdarMLzuY8coaviEbMOLrp9kGOpYBbsV9wPzOO5P8BdLUKBUS45crLIRHg9%2FPHlHPaGVvzPvGKLHn6Fa46GbpXHRBTfezna81E9GYQgMonZOjuxhIqE2HNAeJBI05KolPCb98YbNOMwpwpHLG0V69Q9gLEDGVkLNicEq62nKs0%2BXOBFbyeTprdmjQkNiOjtIbZ7Lph417BNuyyUcUlS9bmzGlM8YJWaHEs510&X-Amz-Signature=edbb5d72b862acd51a2a0e869150d6fb0d473407e326b9f5177b3fd3a8b1ead4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=abb894a273333619&x-notion-source=api)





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







