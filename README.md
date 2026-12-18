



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665KOOW363%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T060714Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCXDM0S7%2FgnsivqznQiFCuhRRSWDbXhHqk1Q4foeUdsyQIhAKx3J02SbWAVyFBH3fqrerVkw7zkBlb1%2F73eIQLGTpR2KogECMb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwSyUUq0jIJyVKNrvEq3AOXHoCyBeO3Xe1QpwIO7cAjPVQpkzpObGObge8RIaZlxmJ14vHhRnr7aMAuhBcQaSTtDmq8qiQcs2I6MvUgllPDSK5ZapL7mAvFlUqWDTOiNeXwC0ZGI34rXRAALK8SnMFe9bdzl3qx7kQFqfT6sr%2B3wmEhjcin93tYm7yQBwnoJfBy030fqYTBuQRdH0c9kCmJu3TwGnbGnq9%2FS7kZyiqSKpmpvNX7r6A4pRJY470hc34stmTWkkva4iluDkwqNPn%2Bv07K6Al9H08F7jpyaDowP40djtcEP0l8RE5Pdmk7VQU00wKUfIfxa2Qpg%2FS7%2BuezfQ8oE1WGptHmvorQnFw489%2BfZLQ0xvJg972CesiabuX9SmkqrvKoyKv6zZcCMB3J2jHXZ2Vw2toQrdohPLVowciV%2B3Itc7uEvSLlA09MzBoxXS6fXqZTp9yQxOrpwzWOqUBUO0jU8M1gblz7I1gaPPhdntNVfPhIzjGwT3TZ0UnBllZY%2BWU7ElRArQAvrc25df2o%2Bev3%2FkrsB4MIkfQkilnfAeGUVaA0TkARwP9nWOHDstPnktd3UlqtYjjuqBMcE9fBkVpmLor2aD9vwtaiHW7joGdxxo%2BaEe%2Bd0WpGJJ9JrrpmLGnAyQuG%2BjCMl5PZBjqkAb3AcAODY1sbSPJf50MQCkdRhHT25JRtrC%2FPZ%2B42U1VxhaE%2F3H1%2B0PwYi%2BD9dPA1iGsSqIAEz0iMHchW1Q3iVyqLNZj94YgAzwNC7SHcdVYbeGyIn5Zei%2FNIZh8HEM1QM5NrNGgKhsg%2FPf8f8zlpxiUvJGPD6x%2F%2BEELuiX%2FwS3AIrcUl3sBwvpvAomM%2B68caxj7wq%2BhnSF399Qvw0YIHLxZ5jLtt&X-Amz-Signature=d4ba11ac79410aea0d745bdb0b07d18c7663433b7176e99b3e2e5d2ac38ca67b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7405563a6297b91a&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665KOOW363%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T060714Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCXDM0S7%2FgnsivqznQiFCuhRRSWDbXhHqk1Q4foeUdsyQIhAKx3J02SbWAVyFBH3fqrerVkw7zkBlb1%2F73eIQLGTpR2KogECMb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwSyUUq0jIJyVKNrvEq3AOXHoCyBeO3Xe1QpwIO7cAjPVQpkzpObGObge8RIaZlxmJ14vHhRnr7aMAuhBcQaSTtDmq8qiQcs2I6MvUgllPDSK5ZapL7mAvFlUqWDTOiNeXwC0ZGI34rXRAALK8SnMFe9bdzl3qx7kQFqfT6sr%2B3wmEhjcin93tYm7yQBwnoJfBy030fqYTBuQRdH0c9kCmJu3TwGnbGnq9%2FS7kZyiqSKpmpvNX7r6A4pRJY470hc34stmTWkkva4iluDkwqNPn%2Bv07K6Al9H08F7jpyaDowP40djtcEP0l8RE5Pdmk7VQU00wKUfIfxa2Qpg%2FS7%2BuezfQ8oE1WGptHmvorQnFw489%2BfZLQ0xvJg972CesiabuX9SmkqrvKoyKv6zZcCMB3J2jHXZ2Vw2toQrdohPLVowciV%2B3Itc7uEvSLlA09MzBoxXS6fXqZTp9yQxOrpwzWOqUBUO0jU8M1gblz7I1gaPPhdntNVfPhIzjGwT3TZ0UnBllZY%2BWU7ElRArQAvrc25df2o%2Bev3%2FkrsB4MIkfQkilnfAeGUVaA0TkARwP9nWOHDstPnktd3UlqtYjjuqBMcE9fBkVpmLor2aD9vwtaiHW7joGdxxo%2BaEe%2Bd0WpGJJ9JrrpmLGnAyQuG%2BjCMl5PZBjqkAb3AcAODY1sbSPJf50MQCkdRhHT25JRtrC%2FPZ%2B42U1VxhaE%2F3H1%2B0PwYi%2BD9dPA1iGsSqIAEz0iMHchW1Q3iVyqLNZj94YgAzwNC7SHcdVYbeGyIn5Zei%2FNIZh8HEM1QM5NrNGgKhsg%2FPf8f8zlpxiUvJGPD6x%2F%2BEELuiX%2FwS3AIrcUl3sBwvpvAomM%2B68caxj7wq%2BhnSF399Qvw0YIHLxZ5jLtt&X-Amz-Signature=4776474a413c957ab2ce2fbeedf1f43666a109adc862eecf101288495dff3522&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1f3fbf6e1c65dd3c&x-notion-source=api)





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







