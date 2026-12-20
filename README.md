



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q6LG5OVF%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T060700Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC4aCXVzLXdlc3QtMiJHMEUCIDYYGkOA8UdaH8GkHWoCMKf1GWiIrLrTiV9%2BOqYCmHfhAiEAm7MgZvbcjzisz%2B5qji46KCuffcvnYQ1JH3vfoHUxVKAqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPpVwuLaCFwlsuAd4SrrAzrWnSF9HDcwPmuISGWseTIO36zmO5w4xj37yWBwLRKcq8kj%2FkPb2ePcWNsC8dOLqVzYgSqNUoWKi6Z6sjEPBBm86y0EFFDLWuszWR1mqqWP9z9Mgt7K5AmVEZRkPVPytRr3eXgyeO2SAmRX%2BpGKD6O%2FYYESz2JOnw1mNUV%2Fczym8Le8ZWTUG4m2pb7aI%2BX4ySgIrNd3BgVuO4fWtWN56fxIRW6HaQawKt9q9MbAkmpo5tblb%2BkIVsZ6b%2B0pQL6BCEAuegjUjjbpWIK8KIKvINn72NSClPRGhklU%2F7J3An6v52pR%2F67CbRJZIAGdbpfk0PAt%2FKMLrlgrQBK0xvUoVUAp7DkCR2K1ombZHG6B7htQafk9EXFdpXaxA%2FGsyzt7D4Msbeq2eNL7QLhGEzTPP8e3yk4hFejj0kNoc4PMAsRb7wc8pPs3Ufmn%2BsPdFjhvDO1yLWz9MCVSAxFCxZxSabBp7LavU%2Fg7mb%2FqU9aZ4gXQ%2BzD8SlnKpB%2B0RTu3g2vgz81g%2B6jspVgHLb6v0yV7HTComDgtO0bYmPHXX8saFiXyYZ%2FriKSDvPxrogyROTQ7Sbhm9Wnt8MxrwnFmsmZV43DRTR%2BeF7OsckNWhFtOGywpe%2BdBCRugSiYb2BH%2BGfyGKvLv8i4NpaLZfVAJMIrUndkGOpYBRV0ZIaVHKCbjRNnZnjG068wHX5%2Bz1kq%2FgUJkMwMnGWxmVYu3RWumzsKvNt2ojH%2FxPCgX0zcqPDYCF3jpRVNZkTGhspBdntzPrRV7GhZ2ew43na8pL5fHVDVuama4V7FHZDaSipOQfZW4mU4dbZlBxFTF2jfF6HeohdNPKiCaPIHpLt3%2FXRNwfn%2FmjBQZclOCzTtdzlRk&X-Amz-Signature=ac38091e96eda1912677ffa652c3f64b6f43c6e71127ce40985f662870460c84&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=99e76d347025fee9&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q6LG5OVF%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T060700Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC4aCXVzLXdlc3QtMiJHMEUCIDYYGkOA8UdaH8GkHWoCMKf1GWiIrLrTiV9%2BOqYCmHfhAiEAm7MgZvbcjzisz%2B5qji46KCuffcvnYQ1JH3vfoHUxVKAqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPpVwuLaCFwlsuAd4SrrAzrWnSF9HDcwPmuISGWseTIO36zmO5w4xj37yWBwLRKcq8kj%2FkPb2ePcWNsC8dOLqVzYgSqNUoWKi6Z6sjEPBBm86y0EFFDLWuszWR1mqqWP9z9Mgt7K5AmVEZRkPVPytRr3eXgyeO2SAmRX%2BpGKD6O%2FYYESz2JOnw1mNUV%2Fczym8Le8ZWTUG4m2pb7aI%2BX4ySgIrNd3BgVuO4fWtWN56fxIRW6HaQawKt9q9MbAkmpo5tblb%2BkIVsZ6b%2B0pQL6BCEAuegjUjjbpWIK8KIKvINn72NSClPRGhklU%2F7J3An6v52pR%2F67CbRJZIAGdbpfk0PAt%2FKMLrlgrQBK0xvUoVUAp7DkCR2K1ombZHG6B7htQafk9EXFdpXaxA%2FGsyzt7D4Msbeq2eNL7QLhGEzTPP8e3yk4hFejj0kNoc4PMAsRb7wc8pPs3Ufmn%2BsPdFjhvDO1yLWz9MCVSAxFCxZxSabBp7LavU%2Fg7mb%2FqU9aZ4gXQ%2BzD8SlnKpB%2B0RTu3g2vgz81g%2B6jspVgHLb6v0yV7HTComDgtO0bYmPHXX8saFiXyYZ%2FriKSDvPxrogyROTQ7Sbhm9Wnt8MxrwnFmsmZV43DRTR%2BeF7OsckNWhFtOGywpe%2BdBCRugSiYb2BH%2BGfyGKvLv8i4NpaLZfVAJMIrUndkGOpYBRV0ZIaVHKCbjRNnZnjG068wHX5%2Bz1kq%2FgUJkMwMnGWxmVYu3RWumzsKvNt2ojH%2FxPCgX0zcqPDYCF3jpRVNZkTGhspBdntzPrRV7GhZ2ew43na8pL5fHVDVuama4V7FHZDaSipOQfZW4mU4dbZlBxFTF2jfF6HeohdNPKiCaPIHpLt3%2FXRNwfn%2FmjBQZclOCzTtdzlRk&X-Amz-Signature=631d5a121fa3de7284a35dde6febaa14d568e5b1b37d199b2fb56a7e11e3cee1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8eddb6b17af1f9f8&x-notion-source=api)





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







