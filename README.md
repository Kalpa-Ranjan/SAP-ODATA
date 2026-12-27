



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QIUHI2FF%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T120619Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBDTsyLtfTsUMf0LM478exFU7s2n5F3oqCzFEJtsI6l2AiEA3KDwQ%2BuoXckxj5aRrqz0aNbu5aCVjk40bFFDJnzZtgEqlwQIof%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIc%2BB9ZxKWmVKuRASrrA2sI67KlAAC4RPUe0i0076ctGzzIrinGjA%2FOJOfR6P39mkTngKQt7Csg1j9FqJCLLI5mMBSLaaH2ZSsKY%2BgIedw2UnY0JCvG2lIIl1AN6Tw%2FMdjK5JhkbYNPTGgUBPYKf2aWR%2Bb08kt7ClGL3eBaKdcg14F8HiPRHqQhvpYlXkUeXwBN%2Fe4igSizm2Qd5W6qN2d77phYg8%2Bp6QaHJsJz4VJvQslqsKnyZpUSP%2Bl7GpS8btNfKsb8Lt1tl%2F1lYuXWfV4VTReVJLCGQPKJ%2Bfro6pdh0YK%2B0Hv%2FHx5ddMcA9kGt%2FsSatlv6IY%2FXcQNDOnFUUyaP2MCNXHUFAdSyVoiQKXy7CUyUJtgtfMN7bKOUdw1mxCmiDeVx3DOvbdag3ED3oQbY5tWV7KkrEoBIdSDsXsHrre53IThAF%2FsJquBtLWYk%2BWgYLJZPyzJC1K2vOvs6S%2BSiL5Zs3JJp1VXqMPS7Kzr18uazulfHxPU6JLvH7qgC448WdLvEQXx0uca8PSFpROn38o4KXJWxxesX0L4eviy8Eua4DU2QdRxbEvJfqm9BKHVJj%2B66nrT9i1hBRy7Rplw%2FtwVlbbTDd%2B1IKz5oRUxWYOuEkPIKQF%2FvNOZ6nz7%2BP34RJgYo81qa9OYb86ZgH%2FHv2GND1Ghef%2BGMMK%2Bcw9kGOpYBhzUToWCeqOA6DQc%2BcVEXlLhxECSyk7d0B6DZulFK4LOnVkeGYHnaD40NHFHGLODS5iadqHijA4azj1yYInNZTtGxP5B%2BRN0pvgR1TQSQgGYznJp%2BO8%2FvqXNz%2BRQgBtOzJj0zYAQQ4kkJTFsoqhMA1rZAHPzp0E9dR1jMa%2BVh%2BxaVr80IU85iGyRuRaia1gB8SlaMPQ9L&X-Amz-Signature=8fddbd23a38628c6a594ecb6b9b3a2b297f168b0c2d785c1fe30f14e1cc650a4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0e7db51359ccb471&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QIUHI2FF%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T120619Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBDTsyLtfTsUMf0LM478exFU7s2n5F3oqCzFEJtsI6l2AiEA3KDwQ%2BuoXckxj5aRrqz0aNbu5aCVjk40bFFDJnzZtgEqlwQIof%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIc%2BB9ZxKWmVKuRASrrA2sI67KlAAC4RPUe0i0076ctGzzIrinGjA%2FOJOfR6P39mkTngKQt7Csg1j9FqJCLLI5mMBSLaaH2ZSsKY%2BgIedw2UnY0JCvG2lIIl1AN6Tw%2FMdjK5JhkbYNPTGgUBPYKf2aWR%2Bb08kt7ClGL3eBaKdcg14F8HiPRHqQhvpYlXkUeXwBN%2Fe4igSizm2Qd5W6qN2d77phYg8%2Bp6QaHJsJz4VJvQslqsKnyZpUSP%2Bl7GpS8btNfKsb8Lt1tl%2F1lYuXWfV4VTReVJLCGQPKJ%2Bfro6pdh0YK%2B0Hv%2FHx5ddMcA9kGt%2FsSatlv6IY%2FXcQNDOnFUUyaP2MCNXHUFAdSyVoiQKXy7CUyUJtgtfMN7bKOUdw1mxCmiDeVx3DOvbdag3ED3oQbY5tWV7KkrEoBIdSDsXsHrre53IThAF%2FsJquBtLWYk%2BWgYLJZPyzJC1K2vOvs6S%2BSiL5Zs3JJp1VXqMPS7Kzr18uazulfHxPU6JLvH7qgC448WdLvEQXx0uca8PSFpROn38o4KXJWxxesX0L4eviy8Eua4DU2QdRxbEvJfqm9BKHVJj%2B66nrT9i1hBRy7Rplw%2FtwVlbbTDd%2B1IKz5oRUxWYOuEkPIKQF%2FvNOZ6nz7%2BP34RJgYo81qa9OYb86ZgH%2FHv2GND1Ghef%2BGMMK%2Bcw9kGOpYBhzUToWCeqOA6DQc%2BcVEXlLhxECSyk7d0B6DZulFK4LOnVkeGYHnaD40NHFHGLODS5iadqHijA4azj1yYInNZTtGxP5B%2BRN0pvgR1TQSQgGYznJp%2BO8%2FvqXNz%2BRQgBtOzJj0zYAQQ4kkJTFsoqhMA1rZAHPzp0E9dR1jMa%2BVh%2BxaVr80IU85iGyRuRaia1gB8SlaMPQ9L&X-Amz-Signature=5a37b19ad6158dfea913d4f22a5fd52d4b0fa14dd02466104c8c0601c5733b21&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d62248c403ab3f08&x-notion-source=api)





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







