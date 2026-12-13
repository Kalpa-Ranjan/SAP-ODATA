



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R6PFB32S%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T001556Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJGMEQCIC%2Fr8Qb3cpdbTdwT7aCzs0DqnA0iHZ7gPj9okyXrbUSoAiB2%2BPYjBrdg9jtsW6uw4aCuxCXGMMRHfje3JP2Hm1akVCr%2FAwhFEAAaDDYzNzQyMzE4MzgwNSIMJIqGT8DtPRItoef9KtwDLHCFNcNYtECvmzHQ%2F5NaSCo8P1EdcB%2BtWCea8G7AirekECNJDC6FNVvbptcXjlQ%2BB%2B6C0VlOEYB8KBU06hCyol6vmHZUC%2BINZLedQkSZBdV1Qf0Zdybw9HVbcbf5vydDj1ZBUDzf2zg1j8NOZSj5yDo51LliauIldKtV2G%2FCEJ0JMe2AmftQ4ffKZ71RrhLDRjWIrADADTgJiLXs4fMJ3zQNbWujrkJ1gDR%2FBCYZB5%2BV9Mw9kqWdCNCAxr7AjYN7BsKhMDhYJmmymQcZ3mAQcPqDu64ttQJL9gwxhpa5TiWqJfhOV7GGgpq%2FN5DTEwIdYk3IlcA21RuFrdtntaFcTj0reZz6BDy5YVR8PwPLVwRClwWu1QpVuhC9VWHN1KVPuiBJtvPIwHVIoTPJNk6YtWT3x0rNGvhKgnOwaAMPiqtnOkTSP6eZv5chjQbOCt6BXeIFK6j84JPS2QbN0El8kMdmw7er02HX17UA2Ak3z%2F197mTdod%2FdnHoNawN0PLwISm3c0EbJYVrJKcvRadffzWcCdlQqAJTOl6e%2Fbj6HsdoGigGWJXEL1z3tWVvakSyjnF4IR1A%2BruKiNQ9EsX4WGtThB5s12VQhN4ttthgB%2BF92LOwIP8%2BND36HeB4wmtn22AY6pgGqAI%2FgWtsbr%2FWASXWa9D1IC1LV%2BYOOi%2FE5lsFEqz2D%2ByUz9spx%2BIjf3ki6AMb06HwZTIE42v%2FyS5Maem53s2Qd2mq72R4ae9KZKT0Z8el83FrDGAqXft6AxatfIfsaakJbrOw7Y19ZbJOW%2Byq%2Fom8AFOz6slK%2BiAX2QDdJaZzbSnpqfssN0GFtTKDaGz2HyOjaJ%2BP%2FoDQNyNUrh08UWIIk7ZomWuHG&X-Amz-Signature=0ce2c05d7e3a6ec6002412d5ca13669aba5f4a5c5ac38ea608b211a0acda5654&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=09ce055fd300dfc5&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R6PFB32S%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T001556Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJGMEQCIC%2Fr8Qb3cpdbTdwT7aCzs0DqnA0iHZ7gPj9okyXrbUSoAiB2%2BPYjBrdg9jtsW6uw4aCuxCXGMMRHfje3JP2Hm1akVCr%2FAwhFEAAaDDYzNzQyMzE4MzgwNSIMJIqGT8DtPRItoef9KtwDLHCFNcNYtECvmzHQ%2F5NaSCo8P1EdcB%2BtWCea8G7AirekECNJDC6FNVvbptcXjlQ%2BB%2B6C0VlOEYB8KBU06hCyol6vmHZUC%2BINZLedQkSZBdV1Qf0Zdybw9HVbcbf5vydDj1ZBUDzf2zg1j8NOZSj5yDo51LliauIldKtV2G%2FCEJ0JMe2AmftQ4ffKZ71RrhLDRjWIrADADTgJiLXs4fMJ3zQNbWujrkJ1gDR%2FBCYZB5%2BV9Mw9kqWdCNCAxr7AjYN7BsKhMDhYJmmymQcZ3mAQcPqDu64ttQJL9gwxhpa5TiWqJfhOV7GGgpq%2FN5DTEwIdYk3IlcA21RuFrdtntaFcTj0reZz6BDy5YVR8PwPLVwRClwWu1QpVuhC9VWHN1KVPuiBJtvPIwHVIoTPJNk6YtWT3x0rNGvhKgnOwaAMPiqtnOkTSP6eZv5chjQbOCt6BXeIFK6j84JPS2QbN0El8kMdmw7er02HX17UA2Ak3z%2F197mTdod%2FdnHoNawN0PLwISm3c0EbJYVrJKcvRadffzWcCdlQqAJTOl6e%2Fbj6HsdoGigGWJXEL1z3tWVvakSyjnF4IR1A%2BruKiNQ9EsX4WGtThB5s12VQhN4ttthgB%2BF92LOwIP8%2BND36HeB4wmtn22AY6pgGqAI%2FgWtsbr%2FWASXWa9D1IC1LV%2BYOOi%2FE5lsFEqz2D%2ByUz9spx%2BIjf3ki6AMb06HwZTIE42v%2FyS5Maem53s2Qd2mq72R4ae9KZKT0Z8el83FrDGAqXft6AxatfIfsaakJbrOw7Y19ZbJOW%2Byq%2Fom8AFOz6slK%2BiAX2QDdJaZzbSnpqfssN0GFtTKDaGz2HyOjaJ%2BP%2FoDQNyNUrh08UWIIk7ZomWuHG&X-Amz-Signature=5ce7d87e2be6fe94e43f72fe14ba81d65f0965f59ceac3b96d1718f402bc8c31&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=de205ec9523c1542&x-notion-source=api)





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







