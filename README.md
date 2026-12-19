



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466252JEIBJ%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T120532Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJIMEYCIQC8GtvhiZQ1QzTy5uKgVAC7VoWECatp9KE3QDAGGa3D4gIhAIiUwcPgfiZD042fRY8PWQwEGTkY40rSON%2Fq8kucLjlAKpcECOL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzBL8xdIc57qwwPMSoq6wP0PpRQnmFuSlljYwU681Jn5tZnB9gN3%2FGvKFqt1yS0cB1iVOvYpdiBmzbnWratcqDe3ouRCvq85gC1ckMRHrMWvkrFFBaZQtxwupIgIGG%2FoY2%2BY7%2FC2avF1VvW8jrueEWYVkz8DOiqGD9vEy00fi%2BxNFbEBYSS%2FsHq9d%2B4Ewp5FbhWNIDcMauxpMqyku51%2BpgY7WBQDEnm8kP7%2Bt3n0H9ZH1ZSkfn58KhoVlKxmAY1f%2FxAYAWldTBJGXBFPJb9m4cvDch2Nfu0BNuSnk3qu7CyRJQITLx%2F9f8eaTf6%2BpQyjs1lpoeFzCu2prsyQwWFXz7eVmuSrWKO0EovfvZMtPK1skghubgZddDK3%2FQ1JRAA85GjVgM9AYSs5hrxI6zX5zlym37jRWtr2qOd1xskqedr15Jzat3R%2FUyCBSJG1Y3jrCXrxTeiBuShHxqqQcdY67AUuw6t1S%2FFL%2F4ohJe6vEMnSyngHbgAW%2B6nYi18AZzV6LkaR4LRnLkr8l1rCM8yyj%2F5N1Q097YvSKNYJmTqw%2B3GoQP4on4R%2Fb7PyEV6qsqyrYtusxsMJPdMHMNa8NLySaVkRCHmpQKgthsNb2ZaOfH%2F7ElTe89gSGb3N9ERH%2F8jA5MvTJg2kkL9iJyHJ75tELTTan6%2F4VHm%2BiCOTjDDqpnZBjqVAaCV1taVqp1XvInbwDwRDCd7khpWnPrNpf45tI6Gg%2BtjxyhbJvi22pNPmRMmss3qz6dw2uO8X7IiqHbg0fgUr2%2FHk0%2Baw6SmKELY%2BWP%2B%2B9%2FJy%2FXq8Ted9%2FuosCbKJObisJX%2FTA7NJI9LCjaWHAUgBcVft8tDnpzFDDrJXOoUkP47P7ohivo0kY5jziMCtdmMWcAAk30C&X-Amz-Signature=492b118228d30cb77d6e15cf4a88f2a74dcc93c6b8f9a4b34c3d8ff268b5358f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5cdcea5534de34ff&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466252JEIBJ%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T120532Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJIMEYCIQC8GtvhiZQ1QzTy5uKgVAC7VoWECatp9KE3QDAGGa3D4gIhAIiUwcPgfiZD042fRY8PWQwEGTkY40rSON%2Fq8kucLjlAKpcECOL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzBL8xdIc57qwwPMSoq6wP0PpRQnmFuSlljYwU681Jn5tZnB9gN3%2FGvKFqt1yS0cB1iVOvYpdiBmzbnWratcqDe3ouRCvq85gC1ckMRHrMWvkrFFBaZQtxwupIgIGG%2FoY2%2BY7%2FC2avF1VvW8jrueEWYVkz8DOiqGD9vEy00fi%2BxNFbEBYSS%2FsHq9d%2B4Ewp5FbhWNIDcMauxpMqyku51%2BpgY7WBQDEnm8kP7%2Bt3n0H9ZH1ZSkfn58KhoVlKxmAY1f%2FxAYAWldTBJGXBFPJb9m4cvDch2Nfu0BNuSnk3qu7CyRJQITLx%2F9f8eaTf6%2BpQyjs1lpoeFzCu2prsyQwWFXz7eVmuSrWKO0EovfvZMtPK1skghubgZddDK3%2FQ1JRAA85GjVgM9AYSs5hrxI6zX5zlym37jRWtr2qOd1xskqedr15Jzat3R%2FUyCBSJG1Y3jrCXrxTeiBuShHxqqQcdY67AUuw6t1S%2FFL%2F4ohJe6vEMnSyngHbgAW%2B6nYi18AZzV6LkaR4LRnLkr8l1rCM8yyj%2F5N1Q097YvSKNYJmTqw%2B3GoQP4on4R%2Fb7PyEV6qsqyrYtusxsMJPdMHMNa8NLySaVkRCHmpQKgthsNb2ZaOfH%2F7ElTe89gSGb3N9ERH%2F8jA5MvTJg2kkL9iJyHJ75tELTTan6%2F4VHm%2BiCOTjDDqpnZBjqVAaCV1taVqp1XvInbwDwRDCd7khpWnPrNpf45tI6Gg%2BtjxyhbJvi22pNPmRMmss3qz6dw2uO8X7IiqHbg0fgUr2%2FHk0%2Baw6SmKELY%2BWP%2B%2B9%2FJy%2FXq8Ted9%2FuosCbKJObisJX%2FTA7NJI9LCjaWHAUgBcVft8tDnpzFDDrJXOoUkP47P7ohivo0kY5jziMCtdmMWcAAk30C&X-Amz-Signature=fc347a9cd51d6d59b527ecb866945810a55c7c497aa98e49d44162116ae47d30&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=486d87aeba36fd4e&x-notion-source=api)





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







