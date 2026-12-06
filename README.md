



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VMH3ZLIQ%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T180505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC7pyWahFm0syTGAe29SnDXbMpYLQCXrSr5eHNApvzGZgIgLuVbI20g8NP5J1XXLLY30AjVGLzBtJy2F66deZ9wgxoqiAQIsv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDD5da0%2BHHi%2BUMJH%2BTircA%2FS6oZ%2F2GTfqPL%2Bh0DOK33nBjE7N3mud1E7Kp36QPjkno0ukiYL8w2mp0zC2sFeBa16Hh%2BYuMEjlPHDAb3%2FU1iYxvLnnGnkinb05WJrZBnhgnJHsOHpxCUXD1FWGECF7e4DhRgFh6HL7%2BgBnml95z%2B9zEgjBexF%2FvdX1%2BMG9ds%2FYQ4aJOMwx%2FN2SvtfX4mNblGERX9N%2F781z5qYuYJVWdy9v%2F1IvDDJACYrMtH5T4kzUteU8FUVjIzRaKm1IuU%2B505YhGzhMmYgIuYh3SXAOo9vXG%2F9zEbET9BPE4XpkjczxRIf8cCLAuloAQY8y7iox0KjBbYTlrFaWJTuI6axv0eIq0GpwQelyOAR9Ioh4wcowQVgGznnzIN5yPEPUQtbkUj5SCa3qZPWTreptYk0A6Z7u7txt8jE4wsHGiBl2PfB7yLO0xjfO2o6scl70Zon9jRrrs%2FwEnhyRu58uuTYuYK74LTU9lyoTtFMXQBX3HAm5z3CHdf5WrhC50jjem6joppBPLE3%2FLMLZFm3DGCF8cCZBBRxNw79x0ihg1W57S1oVAMue00gd3Tr628k2IXLo3eN5Cm9JMc3%2ByPeTKSW%2F%2BGu7idZ5MGxWr7gbaS6%2BaXk%2B6KQtfg03SiZcQ%2BABMPvA1tgGOqUB48fidO3o%2FCU2lLcdbq3YbI3fsPzhlTgfOmkS5P%2FBZyOSaqDMUsZne48gXTK3vsWkSd4QxQal2M6dzmqGywYBHTZIBZLE8wEfgu32qtyPqKAIQIE8DP5rF4wY7EvHQh9D1fDXEvBKL3dcSHy8%2FW5vZ87zY8NoNI%2FPBHVoECRd7D4n0B1lhaeqsDeOwl0Ho716FLionAzgZHhbhdrFKsFj9H%2BT3pSj&X-Amz-Signature=c04591b294031abdbdd86543435e1ce495c4f3b35a62de189de3b0b792c22c17&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VMH3ZLIQ%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T180505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC7pyWahFm0syTGAe29SnDXbMpYLQCXrSr5eHNApvzGZgIgLuVbI20g8NP5J1XXLLY30AjVGLzBtJy2F66deZ9wgxoqiAQIsv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDD5da0%2BHHi%2BUMJH%2BTircA%2FS6oZ%2F2GTfqPL%2Bh0DOK33nBjE7N3mud1E7Kp36QPjkno0ukiYL8w2mp0zC2sFeBa16Hh%2BYuMEjlPHDAb3%2FU1iYxvLnnGnkinb05WJrZBnhgnJHsOHpxCUXD1FWGECF7e4DhRgFh6HL7%2BgBnml95z%2B9zEgjBexF%2FvdX1%2BMG9ds%2FYQ4aJOMwx%2FN2SvtfX4mNblGERX9N%2F781z5qYuYJVWdy9v%2F1IvDDJACYrMtH5T4kzUteU8FUVjIzRaKm1IuU%2B505YhGzhMmYgIuYh3SXAOo9vXG%2F9zEbET9BPE4XpkjczxRIf8cCLAuloAQY8y7iox0KjBbYTlrFaWJTuI6axv0eIq0GpwQelyOAR9Ioh4wcowQVgGznnzIN5yPEPUQtbkUj5SCa3qZPWTreptYk0A6Z7u7txt8jE4wsHGiBl2PfB7yLO0xjfO2o6scl70Zon9jRrrs%2FwEnhyRu58uuTYuYK74LTU9lyoTtFMXQBX3HAm5z3CHdf5WrhC50jjem6joppBPLE3%2FLMLZFm3DGCF8cCZBBRxNw79x0ihg1W57S1oVAMue00gd3Tr628k2IXLo3eN5Cm9JMc3%2ByPeTKSW%2F%2BGu7idZ5MGxWr7gbaS6%2BaXk%2B6KQtfg03SiZcQ%2BABMPvA1tgGOqUB48fidO3o%2FCU2lLcdbq3YbI3fsPzhlTgfOmkS5P%2FBZyOSaqDMUsZne48gXTK3vsWkSd4QxQal2M6dzmqGywYBHTZIBZLE8wEfgu32qtyPqKAIQIE8DP5rF4wY7EvHQh9D1fDXEvBKL3dcSHy8%2FW5vZ87zY8NoNI%2FPBHVoECRd7D4n0B1lhaeqsDeOwl0Ho716FLionAzgZHhbhdrFKsFj9H%2BT3pSj&X-Amz-Signature=cc9edde243a6f92c2293cd4d1abb868abf8984181344a2dd21646a67fba6bdd2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







