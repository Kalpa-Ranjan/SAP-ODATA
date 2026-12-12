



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QDZXYCGJ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T001419Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIFnjzUIy7y6Gp3fTUviv3H%2B47x%2B6D991mUzpBN3fULr9AiBYHNXkJFpGzG6%2B83eV6bonJuOf%2Fpwo96%2FvD62Lgjlrfyr%2FAwgvEAAaDDYzNzQyMzE4MzgwNSIMJN7aIAIjBHNgAo0lKtwDSF9OLTyMlRK%2FN0NgDHLNdYTGx%2FGzPuFrYzvXxF4BqfKyhYGhqdUQMjnwEM6PVoj0BAuW%2BsMzLHwUuNMxr20kvguR6MtgIi4FggGxSfZ7s6h0MRziqngZ8F4aQlcJnleTtx%2FHDhnds41C9LNVpz5Z16xcUZAXatVhpnKRjw83LRtxv0cNNKCxEGTbfNUypJ9E4id09ixu0UEp7o7aVODvZ1SUV1ow3hQOPHj1pucNnaKUZyxyNz4P%2BnQBsQ1GKSr3lRdY8rsle4hWIFjM%2BX67imY3nzHyClOgniHbqpxTsfc1G7VS90X1CLihqUaa%2Fj2B%2FmPlzmeY2mrNp8mpjHIGNSDpTKaqGmD8BftB85m1mPRX4Q4cfjfIB26gnFRRpTi%2BYUIzDh0hRN7ih0nnh2jSb%2FSFY7ek5d3JWhi%2BxXvbH57BLRx%2FxRE2XrfutD88vUkpGA2FPAnSeaXYMP9j5zb1%2FYQouIoec53jfb3tLWpLJe7SC%2BA6LCfiX72wwDuc4T6moV%2Fo3vMXb1XVkSuTF7AE%2B0m%2BdUL%2B6akLLmAoykeQsja%2BVREWJl4lYm93hBZKnmWJOcq0BeOisK9HwSyN71J5FKwU5zoEl6NqGEBcHR%2BF9cZ6Wo35GfkssNrjmhgwyNjx2AY6pgE0%2Bt%2Bt5NO1yOfGeza%2BkUy2PDNxrNM7QbhIUJuQwEv8%2BFNEg5d%2BkGneoNcf0LuL07m%2Fo3AoHOtT84A2WNH%2Bf%2BEekPMwlYmdVVCId2PFd0iwDOnWa41PkynyArI3cMvUM%2BAd1rJUQqHmbdpjtLhe0UplOz6tqKKjp%2FZf8B%2FDaTR060%2BmGr8A%2Fm4sPr9JHy%2Bg4UgJPF6KMaG2t%2FYmRjJHqxOgz2RYoQ5D&X-Amz-Signature=d6f3a7e468d76537de54b5d8222f2c4ede879c0341aec91a942d0aa85f1dbf4d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8fd5a3e1c483f35d&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QDZXYCGJ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T001419Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIFnjzUIy7y6Gp3fTUviv3H%2B47x%2B6D991mUzpBN3fULr9AiBYHNXkJFpGzG6%2B83eV6bonJuOf%2Fpwo96%2FvD62Lgjlrfyr%2FAwgvEAAaDDYzNzQyMzE4MzgwNSIMJN7aIAIjBHNgAo0lKtwDSF9OLTyMlRK%2FN0NgDHLNdYTGx%2FGzPuFrYzvXxF4BqfKyhYGhqdUQMjnwEM6PVoj0BAuW%2BsMzLHwUuNMxr20kvguR6MtgIi4FggGxSfZ7s6h0MRziqngZ8F4aQlcJnleTtx%2FHDhnds41C9LNVpz5Z16xcUZAXatVhpnKRjw83LRtxv0cNNKCxEGTbfNUypJ9E4id09ixu0UEp7o7aVODvZ1SUV1ow3hQOPHj1pucNnaKUZyxyNz4P%2BnQBsQ1GKSr3lRdY8rsle4hWIFjM%2BX67imY3nzHyClOgniHbqpxTsfc1G7VS90X1CLihqUaa%2Fj2B%2FmPlzmeY2mrNp8mpjHIGNSDpTKaqGmD8BftB85m1mPRX4Q4cfjfIB26gnFRRpTi%2BYUIzDh0hRN7ih0nnh2jSb%2FSFY7ek5d3JWhi%2BxXvbH57BLRx%2FxRE2XrfutD88vUkpGA2FPAnSeaXYMP9j5zb1%2FYQouIoec53jfb3tLWpLJe7SC%2BA6LCfiX72wwDuc4T6moV%2Fo3vMXb1XVkSuTF7AE%2B0m%2BdUL%2B6akLLmAoykeQsja%2BVREWJl4lYm93hBZKnmWJOcq0BeOisK9HwSyN71J5FKwU5zoEl6NqGEBcHR%2BF9cZ6Wo35GfkssNrjmhgwyNjx2AY6pgE0%2Bt%2Bt5NO1yOfGeza%2BkUy2PDNxrNM7QbhIUJuQwEv8%2BFNEg5d%2BkGneoNcf0LuL07m%2Fo3AoHOtT84A2WNH%2Bf%2BEekPMwlYmdVVCId2PFd0iwDOnWa41PkynyArI3cMvUM%2BAd1rJUQqHmbdpjtLhe0UplOz6tqKKjp%2FZf8B%2FDaTR060%2BmGr8A%2Fm4sPr9JHy%2Bg4UgJPF6KMaG2t%2FYmRjJHqxOgz2RYoQ5D&X-Amz-Signature=795e7a477f30c5a6011d33b1940aa1f7f6e5a25303a4958dbe091a0a53b999b5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=19f3bd70ced30dbc&x-notion-source=api)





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







