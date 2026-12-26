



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WNCIOZTO%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T001111Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCWVNjnJmo5AxXqrlO4%2FXCs2YvjgWZvSGQnj29NGk%2BIXgIgWzA%2BTVW61WCwz4PmqSowCNArx9Y1uWiae5kEthWoYCUqjgQIfxAAGgw2Mzc0MjMxODM4MDUiDNNSHhyWmUSDqe8%2BHSrrA%2F9CEyur6m9AGaGxbOfZWYkxLWGwtglRXLO7u%2BK1wD1alCf0afF%2FW5q5IzhDfXXn0xhAu62ZkwTfQ27ha1ZOrTVKBSQQhxjqVZy7ZBuZMl9QKDFCmOyWUVYBBKrcAzerxEbeTvX4Fpfw7ujs3bQiYWKRR70xFLv3qa3XGMNzhVodTyz0Bw1QOJqq3tqD2s%2FSHBxHewrexVxDuiw6zk2jrJqzNdpCY4pdyQ8sBnhIWPNY87eyshc0TnvcDQPJzUPigXsLilsaMWCpIJnh55id8gDU8x6EPxppBD8vluon1Ahk1lN5%2FaFAyfG4C9trhnWX3Gij9M%2FoKjR95bIgidpRKxZcNw1OHcCV6WcJ8yi7FqLJwbmQ6b%2FbSVA6SlP94IUSLXQrZYDVG8A1vVnO7mkpt4R4hrJto7KHYPeJ308tcRC5OuTbRdvVF%2FnaOUCKAK%2BYuopYneDHdwSeE7JzCAKBdENL4m6iukqGCI6VU3pqtNtWgCBjfCmGSV5TmTKngUEj3bZhkMInyNevXHsMHi%2BKIWFm0YVynBOZDFDbQ3QBdhAWq%2F3E7t2e6oB%2FG6c03fAsbv3tXS1kIRn1IyjsoLVuin9%2BbX2DMMloKtlPjVeH83J3SpyG9L5uI%2Fi2wlAYGQkaftExWIgCIJPMJ0u0MK3Xu9kGOpYB4WqIg1YIG%2FZE3aaHI4nx0ohwuiGyH7XuZoj5bHd7dhx3DmUmR7bGj9CLo4ihT5lQs4Ylqe2gHJ6TYK4tVhiFLYsj%2FN0YJ2AhnyG%2BqaU%2F6oo%2BKF7VP8zWaTfIN75XG1WBL3CiIw88fB615PevUXqKF9j7rjQY%2BMjKNdG7NLpIv8D%2F2sjEAunKuxxJ%2FA3XetGM39uNrBrj&X-Amz-Signature=dc1e5ab6b540ee07ff6c4c029fcb7796b4d5241f7d730555813eebd22815cc09&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=79c7467ee2b18067&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WNCIOZTO%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T001111Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCWVNjnJmo5AxXqrlO4%2FXCs2YvjgWZvSGQnj29NGk%2BIXgIgWzA%2BTVW61WCwz4PmqSowCNArx9Y1uWiae5kEthWoYCUqjgQIfxAAGgw2Mzc0MjMxODM4MDUiDNNSHhyWmUSDqe8%2BHSrrA%2F9CEyur6m9AGaGxbOfZWYkxLWGwtglRXLO7u%2BK1wD1alCf0afF%2FW5q5IzhDfXXn0xhAu62ZkwTfQ27ha1ZOrTVKBSQQhxjqVZy7ZBuZMl9QKDFCmOyWUVYBBKrcAzerxEbeTvX4Fpfw7ujs3bQiYWKRR70xFLv3qa3XGMNzhVodTyz0Bw1QOJqq3tqD2s%2FSHBxHewrexVxDuiw6zk2jrJqzNdpCY4pdyQ8sBnhIWPNY87eyshc0TnvcDQPJzUPigXsLilsaMWCpIJnh55id8gDU8x6EPxppBD8vluon1Ahk1lN5%2FaFAyfG4C9trhnWX3Gij9M%2FoKjR95bIgidpRKxZcNw1OHcCV6WcJ8yi7FqLJwbmQ6b%2FbSVA6SlP94IUSLXQrZYDVG8A1vVnO7mkpt4R4hrJto7KHYPeJ308tcRC5OuTbRdvVF%2FnaOUCKAK%2BYuopYneDHdwSeE7JzCAKBdENL4m6iukqGCI6VU3pqtNtWgCBjfCmGSV5TmTKngUEj3bZhkMInyNevXHsMHi%2BKIWFm0YVynBOZDFDbQ3QBdhAWq%2F3E7t2e6oB%2FG6c03fAsbv3tXS1kIRn1IyjsoLVuin9%2BbX2DMMloKtlPjVeH83J3SpyG9L5uI%2Fi2wlAYGQkaftExWIgCIJPMJ0u0MK3Xu9kGOpYB4WqIg1YIG%2FZE3aaHI4nx0ohwuiGyH7XuZoj5bHd7dhx3DmUmR7bGj9CLo4ihT5lQs4Ylqe2gHJ6TYK4tVhiFLYsj%2FN0YJ2AhnyG%2BqaU%2F6oo%2BKF7VP8zWaTfIN75XG1WBL3CiIw88fB615PevUXqKF9j7rjQY%2BMjKNdG7NLpIv8D%2F2sjEAunKuxxJ%2FA3XetGM39uNrBrj&X-Amz-Signature=4e40c0c441a8c1b84144ece7fc523faa36abdf74910af240cb51c7ebf810ee40&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e439f716ee2920c5&x-notion-source=api)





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







