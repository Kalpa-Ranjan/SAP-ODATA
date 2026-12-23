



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665A364ZFX%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T060729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIF4d1ObTa9XczMY0iCuMCmOchs6kIfMtlcPUjqWCuXJSAiEArTlCvkDYfrBge8hqSBqjTh%2FnWqshLSEJm35zrKRWHaoqjgQIPRAAGgw2Mzc0MjMxODM4MDUiDA%2FwI2jkCmKe1vjZASrrAyg9nUrwMqGBxhniQ%2BQYVpfRk1d3UW8SygnKAyF3Adqd15KYlym%2FAa43l6Rbcgez%2BOR683WysauKVDvOMawylH06%2B4Q7gGblf6mhjsWKXBt6UvxP%2Fmv2DZKYm7EbwrJbZX2ERLJY8Ns1OmA85Duuaiw5fPMjMc2a3Hv%2F6pSHfnd8L%2BWZxqOBSg3MZpzy%2B2C2Z%2Fr18cJobXd8aK4XsA%2Bi6LTH7O5eVkxj6%2B7ccmHM%2B%2BKNpuieHLlxJWUDK0Nyn6z5pBh4BDpgrVJ8mmS1kwPjH244cmuKDYNeP498ibHb63wV8r8th4H1yIGJ7h2aivewD4I3yWXPbhMagTw1ZlEHCKBq6ZWSXsdqNj%2FLieT5nTuebUDTf3KEqeisBhxHoyOxYyaYFkr2vpZyXgDE0PGl5snQaj33pDf%2FOMjXAysVXKMj8mfHOhTzL%2B13Zp5Js4EmhlQ%2BVsgeXlQ9G9BCzoUYXC%2B4665ZlClqc1c0rFdrrGBiMOc9g7l%2Bs%2FwD354%2Bm62w9qAGSMQNJB6vTJvKlfnpjeleXvyRVHe%2FwexME5kPklvknrzT756Q6hKHy7BvcdMGhPXPRaFkXHeJ3T%2BQXbuVMUpC2IzUcsBYUxrN8GjFbRk7HHpP5s%2Bi%2FjxarX%2BnvUO6FcZ4wVtw7EpVQ0pSMN6mrdkGOpYBvi2qKhqdfHNB4OCy7YKwFfwdGe%2Bf%2FETNCQgF%2FPlMRVjkyhVd%2BKijwvjzN3g0f6VSVhOqvdvzx8jQmmnXVB9kVCHcbuEYJHNMzL7WsVeQ7X36c3HtvknfgiHmnkb3k%2FFMAyE81JY6NWDFrYH%2BK6u3WCRqWgza9tfSHaqW57ItmN5DwS1TF6lIF0QsATIPPfygDTuNX6P5&X-Amz-Signature=04bd3b30ceb96eaef1746fe12be2b7916dcf2e2e7dda98b53aee2676fbde6652&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a370c8b9209b5703&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665A364ZFX%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T060729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIF4d1ObTa9XczMY0iCuMCmOchs6kIfMtlcPUjqWCuXJSAiEArTlCvkDYfrBge8hqSBqjTh%2FnWqshLSEJm35zrKRWHaoqjgQIPRAAGgw2Mzc0MjMxODM4MDUiDA%2FwI2jkCmKe1vjZASrrAyg9nUrwMqGBxhniQ%2BQYVpfRk1d3UW8SygnKAyF3Adqd15KYlym%2FAa43l6Rbcgez%2BOR683WysauKVDvOMawylH06%2B4Q7gGblf6mhjsWKXBt6UvxP%2Fmv2DZKYm7EbwrJbZX2ERLJY8Ns1OmA85Duuaiw5fPMjMc2a3Hv%2F6pSHfnd8L%2BWZxqOBSg3MZpzy%2B2C2Z%2Fr18cJobXd8aK4XsA%2Bi6LTH7O5eVkxj6%2B7ccmHM%2B%2BKNpuieHLlxJWUDK0Nyn6z5pBh4BDpgrVJ8mmS1kwPjH244cmuKDYNeP498ibHb63wV8r8th4H1yIGJ7h2aivewD4I3yWXPbhMagTw1ZlEHCKBq6ZWSXsdqNj%2FLieT5nTuebUDTf3KEqeisBhxHoyOxYyaYFkr2vpZyXgDE0PGl5snQaj33pDf%2FOMjXAysVXKMj8mfHOhTzL%2B13Zp5Js4EmhlQ%2BVsgeXlQ9G9BCzoUYXC%2B4665ZlClqc1c0rFdrrGBiMOc9g7l%2Bs%2FwD354%2Bm62w9qAGSMQNJB6vTJvKlfnpjeleXvyRVHe%2FwexME5kPklvknrzT756Q6hKHy7BvcdMGhPXPRaFkXHeJ3T%2BQXbuVMUpC2IzUcsBYUxrN8GjFbRk7HHpP5s%2Bi%2FjxarX%2BnvUO6FcZ4wVtw7EpVQ0pSMN6mrdkGOpYBvi2qKhqdfHNB4OCy7YKwFfwdGe%2Bf%2FETNCQgF%2FPlMRVjkyhVd%2BKijwvjzN3g0f6VSVhOqvdvzx8jQmmnXVB9kVCHcbuEYJHNMzL7WsVeQ7X36c3HtvknfgiHmnkb3k%2FFMAyE81JY6NWDFrYH%2BK6u3WCRqWgza9tfSHaqW57ItmN5DwS1TF6lIF0QsATIPPfygDTuNX6P5&X-Amz-Signature=cfcc2d5ede3f3a141c96c136d043d639ebb9d1fe4af197b91ee0181faff3cdcb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7c6341db073a7cf8&x-notion-source=api)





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







