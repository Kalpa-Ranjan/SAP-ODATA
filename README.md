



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XMMKRJBG%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T060825Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG4aCXVzLXdlc3QtMiJIMEYCIQDUVfrD75SDln2U2dw7CyR6RztwEAoP9gJIqwNBoLBZQwIhAOOehVPyp%2Fl6c6n6It3tpFXNmHZ0k%2F53UqhIKiQf2h5dKv8DCDYQABoMNjM3NDIzMTgzODA1IgwgfR1PlzWpT9wL%2FB0q3AOB33rnd1jv5%2Fo2FmbkQNP8XT8uWGS84osqvCjVX0rbZjQuYw1z0aw5oRTmjP9yhAJup4Nd4HZrkpfeCCY5qzbUPK5JuTOE0luCaY5AlPrF59NUImrP8mRqO%2BEesUUJa6g23d95gj%2Bl3D6tDijSD4flPxntAv7vOZ3JR1%2FX4lvq1gJPbShMDQgwxpfLrmiBCdxkf%2BVHjc5x7cgqB1iymbKo9jjUZzOp2UxL7o3QUBFuUCMoErlAeZ9xjAv8pqob3OG0OrKyuALU9R5thxiWSggpna%2FJr2bY2GS3iiUMnGAqRbbfq0%2FlVomn9MAcnzmyfF0ySyfXEWCtUDckOWDh1ft46Qw7rKTeyPK95GNeJuZl4bfJyPsOGPrVG1RxsFpofbJ1dGwF%2FW8JVNVquK80W3lxHJfRydlKeSzPzqS46ErKDysHdYm%2FfawJVWEcngt%2FiQeT26I8kEDNjAflLc5SQL0QhJDSOpnFg3zDg52hn6S9lLnGosVfl%2BE77WFN1ZSxYr4kG456kSRikfx6ZR7QVFzh0gO%2FUwT%2FgE00Fw35OG4OOrT59qeJxhIyo7XmsfxggMWVe98KJYl0V6xMPy2zlp9JWci9iGcCQLP8salcteeENgWbsuG9oFaGGkeIDjDcufPYBjqkAWLTjgp1j8%2Fb9KPtSHC6WhXdXpRF0n73ETz5DZsint%2F3%2F6Ced4K4gZeVJqWqVV8WCLrRph%2FOC%2BakaRG3WrHZeCHqfg40pVV%2F32GrM8poMIMsmDgwMXP%2FH0lBBYPvE9YqtrFMH%2FFF5Gy3qNuSU0%2FYa5Bt3vMe9rE9FE9UKkVoW3eD2gEXjNFxX9wsGRoU05uUEnt7kaHX1DWnkztlxPjwPIjJPzao&X-Amz-Signature=6c16518e965418ca5ccb87e7a5250a5971d0fff837470097318ff07cc0f44559&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6acf127745c77d95&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XMMKRJBG%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T060825Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG4aCXVzLXdlc3QtMiJIMEYCIQDUVfrD75SDln2U2dw7CyR6RztwEAoP9gJIqwNBoLBZQwIhAOOehVPyp%2Fl6c6n6It3tpFXNmHZ0k%2F53UqhIKiQf2h5dKv8DCDYQABoMNjM3NDIzMTgzODA1IgwgfR1PlzWpT9wL%2FB0q3AOB33rnd1jv5%2Fo2FmbkQNP8XT8uWGS84osqvCjVX0rbZjQuYw1z0aw5oRTmjP9yhAJup4Nd4HZrkpfeCCY5qzbUPK5JuTOE0luCaY5AlPrF59NUImrP8mRqO%2BEesUUJa6g23d95gj%2Bl3D6tDijSD4flPxntAv7vOZ3JR1%2FX4lvq1gJPbShMDQgwxpfLrmiBCdxkf%2BVHjc5x7cgqB1iymbKo9jjUZzOp2UxL7o3QUBFuUCMoErlAeZ9xjAv8pqob3OG0OrKyuALU9R5thxiWSggpna%2FJr2bY2GS3iiUMnGAqRbbfq0%2FlVomn9MAcnzmyfF0ySyfXEWCtUDckOWDh1ft46Qw7rKTeyPK95GNeJuZl4bfJyPsOGPrVG1RxsFpofbJ1dGwF%2FW8JVNVquK80W3lxHJfRydlKeSzPzqS46ErKDysHdYm%2FfawJVWEcngt%2FiQeT26I8kEDNjAflLc5SQL0QhJDSOpnFg3zDg52hn6S9lLnGosVfl%2BE77WFN1ZSxYr4kG456kSRikfx6ZR7QVFzh0gO%2FUwT%2FgE00Fw35OG4OOrT59qeJxhIyo7XmsfxggMWVe98KJYl0V6xMPy2zlp9JWci9iGcCQLP8salcteeENgWbsuG9oFaGGkeIDjDcufPYBjqkAWLTjgp1j8%2Fb9KPtSHC6WhXdXpRF0n73ETz5DZsint%2F3%2F6Ced4K4gZeVJqWqVV8WCLrRph%2FOC%2BakaRG3WrHZeCHqfg40pVV%2F32GrM8poMIMsmDgwMXP%2FH0lBBYPvE9YqtrFMH%2FFF5Gy3qNuSU0%2FYa5Bt3vMe9rE9FE9UKkVoW3eD2gEXjNFxX9wsGRoU05uUEnt7kaHX1DWnkztlxPjwPIjJPzao&X-Amz-Signature=eb550fd5811d13aae1573e80ca0ab9fb47681e4c83abb88e880624e8b801a6d7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3ebc3b0a43c9dd76&x-notion-source=api)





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







