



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TD5PQXCG%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T060733Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDDCzc%2FmjMw0z8c8ISFEoA4uzBKGrY8sR3a8AQqtTaQPAIgRQMBK6GisNCjcZOKoNepLNxNYQWPhz8ILI9U%2B3ZPhX0qiAQIpf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDB6sZ2N%2BuGw6je9iCrcAwn%2FcNQrqd36SusxaBGoqcOhoLK%2BZxnFQ6tGxAch%2F1TJ4uQj19WX1Jezf4XbYlFqySFTnNh3fvr0qW%2Fqxk4IjyZy18yN5wznhG7STmSX65ACic03o9cNw%2FplQHUN6%2Bkt%2Fm0HlYoX9e%2F8bdgFkmEoy8vgz%2BIPEzcu1N0Fkuc8rNRuvQ9p7kB9kCer%2B6TDGhuonAH9bGLav%2FLs6DgPXIM%2FRz9i9X0B1DmtP7EIhXMU9y9FhcVbZKO%2FaOxLEAL9gkkF0rQNUerb3qGorTuSUgCg0wzHw1KvXF3jjUjYSv%2FA5Y9t48zr2FnMJ0U0TSvkhs2SQL%2F7LWnMe5Ut6IeX9m5EYHC0FhTh5Lt6u8VtDDDxe8f2luWrgOSQkYMfcUQ1CgONL7itNdEXS%2Bj1zsyPfgJFANXb0pSzLRFCFxFbPnE0IvmFA2j0TCcRd1FwWIExbvuQf89vUo7PLxgLmfLV1nKXY86AIWWHjjOwNHhXhVdgvbbBmWSr7kSFK9ZtZhaeFvgTPkxRw6g95CIfnnz5IyEaPh7YCMOTI0QFzooJEDdmhx7IKXQcKeIwak6v6FidPor7rvazeViD2DA2kf7zZL7ztKGigiuS95q3RtymknmmyhnY%2BU3aWZHHpaVkrAT%2BMJ7Y09gGOqUBNUyUz%2FWceAQ9vR08m%2Flbyrwc68tJbTf2SH%2FFaPxSYaMJHlNcDglJxZZVBAOeVv5z0JXg4zp1qbgPx465J1Y9YbY%2FzWQ808PfXomEiZRnY2WAnSU3U0mb%2Fjs9VG5As2xbW89F0LCaxIUKhYyl6SbSjsqlIbOgbsvLzWXT58esg%2BLXZihvAo%2BHBvzQwj7PRDQghMgnmZetecSfdo3aWouVRM1bkFGB&X-Amz-Signature=65cb931f23d2e57834e326dba9bc6ea0172ee98edea96ae3a8ed10e3f62c08b0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TD5PQXCG%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T060733Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDDCzc%2FmjMw0z8c8ISFEoA4uzBKGrY8sR3a8AQqtTaQPAIgRQMBK6GisNCjcZOKoNepLNxNYQWPhz8ILI9U%2B3ZPhX0qiAQIpf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDB6sZ2N%2BuGw6je9iCrcAwn%2FcNQrqd36SusxaBGoqcOhoLK%2BZxnFQ6tGxAch%2F1TJ4uQj19WX1Jezf4XbYlFqySFTnNh3fvr0qW%2Fqxk4IjyZy18yN5wznhG7STmSX65ACic03o9cNw%2FplQHUN6%2Bkt%2Fm0HlYoX9e%2F8bdgFkmEoy8vgz%2BIPEzcu1N0Fkuc8rNRuvQ9p7kB9kCer%2B6TDGhuonAH9bGLav%2FLs6DgPXIM%2FRz9i9X0B1DmtP7EIhXMU9y9FhcVbZKO%2FaOxLEAL9gkkF0rQNUerb3qGorTuSUgCg0wzHw1KvXF3jjUjYSv%2FA5Y9t48zr2FnMJ0U0TSvkhs2SQL%2F7LWnMe5Ut6IeX9m5EYHC0FhTh5Lt6u8VtDDDxe8f2luWrgOSQkYMfcUQ1CgONL7itNdEXS%2Bj1zsyPfgJFANXb0pSzLRFCFxFbPnE0IvmFA2j0TCcRd1FwWIExbvuQf89vUo7PLxgLmfLV1nKXY86AIWWHjjOwNHhXhVdgvbbBmWSr7kSFK9ZtZhaeFvgTPkxRw6g95CIfnnz5IyEaPh7YCMOTI0QFzooJEDdmhx7IKXQcKeIwak6v6FidPor7rvazeViD2DA2kf7zZL7ztKGigiuS95q3RtymknmmyhnY%2BU3aWZHHpaVkrAT%2BMJ7Y09gGOqUBNUyUz%2FWceAQ9vR08m%2Flbyrwc68tJbTf2SH%2FFaPxSYaMJHlNcDglJxZZVBAOeVv5z0JXg4zp1qbgPx465J1Y9YbY%2FzWQ808PfXomEiZRnY2WAnSU3U0mb%2Fjs9VG5As2xbW89F0LCaxIUKhYyl6SbSjsqlIbOgbsvLzWXT58esg%2BLXZihvAo%2BHBvzQwj7PRDQghMgnmZetecSfdo3aWouVRM1bkFGB&X-Amz-Signature=ac441c395cca0517e2738a86d4d1b5b79963808da712682d76d31864b28f9d2c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







