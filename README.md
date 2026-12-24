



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663RXKIZHX%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T060738Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCVUAN3QzzfnVvdkFmp5g3GSXWhRa7AQw9byXPM19F7CgIgePv%2B24ef7x61ocZZ5TCaFEUkwJD6twAhqVIQYGn08UQqjgQIVRAAGgw2Mzc0MjMxODM4MDUiDGmVMFjUaRzw4kPPHSrrA%2BCzbnzvPjDV07Fot0WbIkaZHVF0r4U9Wov4D2oK02LDYP5603kwc3GoFosl%2BtInim%2BUZqOun8BvQmL5gdJFqJwad6%2FG3Bw9qBNOXwCQ7kp70Je96FUzv%2F9bWVOIVSl%2FQs3lkOho30bd3Fcvzco061Zvc88Z0%2FKtcnWxFiVnA4kr7gTht7GheYRXSFQbbqlbrhE5zzVK1%2BOQyBFT6eO1UFnQC8TuSVxIiBF3Z2E1IsyFTN9%2BcZGsYgFSJTCgpj3kwrb2ITtV7nvMzwuseX8aM7FG4dGavNJquKXcwo4azLil2D1%2FLRu9tQXU76JbmzA%2BBv5RTpFbvjYzCfz7pVvW%2BiiUndtHpDCiL0Qt1ICvTCAH9%2BMxmnNXc8fRvSN6LnGgLakcKEgH1aKrcJ9tKshFYtXqT52MBvScUBOspmlVai5naPsdQzG0g%2FCPS7x8%2BXiJ6OBHEOlOGufcvDoPx2eSyPrsTKIM%2F2pLjfjKO9bZGcx3zbTxMdjL1HkyYAP7HAyuxDOp%2BiWEYREOmYx1CImr8a2ciGTogWGCfVG0YPtI3Piqf07ys7kDnDYAsFJlwcrOXScRUE9iUQU1E0uvBiD2K2aOeaWYDD7T9yMV4ba%2BO60EaCMKmzB%2FhoCa%2FYIt%2BrqrlCB9wDUl0gUgsPMIMOewstkGOpYBq1owDJd0xQ52v8PrV8zF7wY0YJ2jC644h5BrE5QxpsUkEGiN1idxwN9sweEHIJm95dXwkH6jqYQy%2BMf7H5TZ4htHOD9sDRnWlyya6xLy2AEYS720bJoS%2FNpXLnH4GBolNKek2QiXw17955bLp4019gDKPgQt1LYjqBhBYBqMzFCHvboPyA2H2M%2By6AHAzIP7Gm9WscwM&X-Amz-Signature=061f1e9f082e5d7336d869f3200430fcd068db0a91c2ecd2c1b99b825b5a04fc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=40f832a0bede1423&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663RXKIZHX%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T060738Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCVUAN3QzzfnVvdkFmp5g3GSXWhRa7AQw9byXPM19F7CgIgePv%2B24ef7x61ocZZ5TCaFEUkwJD6twAhqVIQYGn08UQqjgQIVRAAGgw2Mzc0MjMxODM4MDUiDGmVMFjUaRzw4kPPHSrrA%2BCzbnzvPjDV07Fot0WbIkaZHVF0r4U9Wov4D2oK02LDYP5603kwc3GoFosl%2BtInim%2BUZqOun8BvQmL5gdJFqJwad6%2FG3Bw9qBNOXwCQ7kp70Je96FUzv%2F9bWVOIVSl%2FQs3lkOho30bd3Fcvzco061Zvc88Z0%2FKtcnWxFiVnA4kr7gTht7GheYRXSFQbbqlbrhE5zzVK1%2BOQyBFT6eO1UFnQC8TuSVxIiBF3Z2E1IsyFTN9%2BcZGsYgFSJTCgpj3kwrb2ITtV7nvMzwuseX8aM7FG4dGavNJquKXcwo4azLil2D1%2FLRu9tQXU76JbmzA%2BBv5RTpFbvjYzCfz7pVvW%2BiiUndtHpDCiL0Qt1ICvTCAH9%2BMxmnNXc8fRvSN6LnGgLakcKEgH1aKrcJ9tKshFYtXqT52MBvScUBOspmlVai5naPsdQzG0g%2FCPS7x8%2BXiJ6OBHEOlOGufcvDoPx2eSyPrsTKIM%2F2pLjfjKO9bZGcx3zbTxMdjL1HkyYAP7HAyuxDOp%2BiWEYREOmYx1CImr8a2ciGTogWGCfVG0YPtI3Piqf07ys7kDnDYAsFJlwcrOXScRUE9iUQU1E0uvBiD2K2aOeaWYDD7T9yMV4ba%2BO60EaCMKmzB%2FhoCa%2FYIt%2BrqrlCB9wDUl0gUgsPMIMOewstkGOpYBq1owDJd0xQ52v8PrV8zF7wY0YJ2jC644h5BrE5QxpsUkEGiN1idxwN9sweEHIJm95dXwkH6jqYQy%2BMf7H5TZ4htHOD9sDRnWlyya6xLy2AEYS720bJoS%2FNpXLnH4GBolNKek2QiXw17955bLp4019gDKPgQt1LYjqBhBYBqMzFCHvboPyA2H2M%2By6AHAzIP7Gm9WscwM&X-Amz-Signature=d67d5b780131b8374e964b7e8d0c15141dfe9f0376826704d586c457cdee4b95&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d537d3bee74f38d1&x-notion-source=api)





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







