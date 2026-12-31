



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X5A4HHJC%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T180511Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJHMEUCIQCchP%2B0OXdH8VMIO3sMbrzMJrDT7UVaA5nuB3X7mbbSbQIgfUrgD3sdHqh9kIy9AWutgaSiJghRbklIkuXlxVCppSUqjgQIChAAGgw2Mzc0MjMxODM4MDUiDD8n4BOmh05jGRAPNCrrA%2B%2FX5YOTn3sw0IaENveJ5HNwbThTmrTofJ9u%2Fjf7PR2EaAZpgoUzxAy%2FmgCATQiu4aN%2FiytRpwlAVaIRd6%2FcVMnv%2FdkFpdNgDKAvcbmKXvrMDAPxS0z1wKcUM0tR4qNyhT12vqdw2Rvc4E4r2M7QcJhfFAu4cQgUUUZVU4vpbAX63ZPdkdce695STvo5lfsQmBUxcqztJYHhEM1omkVQUoZUyhqPrIoduAr%2BZTt7s0vhE2laUc7e2cPgVa3BHkX2kiolZ3xnZI858Zgq0kpdWhOF7WGBE4NYkS6XieRRwY2jHUOK2LU0ks8mvWXHtOoM3BzQPZoL2v%2BvX4i1HQmyQIVXIcPahjH9vR3ZWQ8ybhlZOcW5amXYKp5tbXxiPR1AK%2BKCdajQBIELQEWib2p9rMxo85rpvm7NrkVQohMjczVl2H2bhhoyZx08WX4gPux6EjyOkqRA9jBxcfvsjY6TCvV6LM0cgN3xFE84Z9DQbRfkZLA%2B1oNZX8WAfQLWY3dmloTu%2BUbSO3BlLYkUoJpST6mVunD%2B4SdU89TAsLkCy3UwPje9z5v9Hes7a5SwXFHoTKLMFEnft0uM8wVvqbKU1Nl%2FYucky0HZSrplGiH97fE2LGvC%2F%2BHapgy26nUowOfiFj6j0i4geerbQbdwMJ%2BK2tkGOpYBPia5CM3jIppFE4hEYwfrNtFuBj5trAzZwKFLTvfhwqDaAfcfMyU%2BvFMrduMsTUfdJDVunchI%2FrVJQnBm5eskehJJ96KbGr3ReibA%2BfNk3MXoKxTq3Q5vWpKzpNFA%2Fr2GS6RX35mtQ9Y51hah1meuJJkNFCnPgPwtDRN8HpmEm5%2B0xDaSY7NGmVIBBE8xRbGl2tT%2FvjS%2F&X-Amz-Signature=8090e42ad1b7dd27795accb2d3a6e1776c1a904564dcfe3bd1680040ec4ab83b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4c3fe97130ad0a13&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X5A4HHJC%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T180511Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJHMEUCIQCchP%2B0OXdH8VMIO3sMbrzMJrDT7UVaA5nuB3X7mbbSbQIgfUrgD3sdHqh9kIy9AWutgaSiJghRbklIkuXlxVCppSUqjgQIChAAGgw2Mzc0MjMxODM4MDUiDD8n4BOmh05jGRAPNCrrA%2B%2FX5YOTn3sw0IaENveJ5HNwbThTmrTofJ9u%2Fjf7PR2EaAZpgoUzxAy%2FmgCATQiu4aN%2FiytRpwlAVaIRd6%2FcVMnv%2FdkFpdNgDKAvcbmKXvrMDAPxS0z1wKcUM0tR4qNyhT12vqdw2Rvc4E4r2M7QcJhfFAu4cQgUUUZVU4vpbAX63ZPdkdce695STvo5lfsQmBUxcqztJYHhEM1omkVQUoZUyhqPrIoduAr%2BZTt7s0vhE2laUc7e2cPgVa3BHkX2kiolZ3xnZI858Zgq0kpdWhOF7WGBE4NYkS6XieRRwY2jHUOK2LU0ks8mvWXHtOoM3BzQPZoL2v%2BvX4i1HQmyQIVXIcPahjH9vR3ZWQ8ybhlZOcW5amXYKp5tbXxiPR1AK%2BKCdajQBIELQEWib2p9rMxo85rpvm7NrkVQohMjczVl2H2bhhoyZx08WX4gPux6EjyOkqRA9jBxcfvsjY6TCvV6LM0cgN3xFE84Z9DQbRfkZLA%2B1oNZX8WAfQLWY3dmloTu%2BUbSO3BlLYkUoJpST6mVunD%2B4SdU89TAsLkCy3UwPje9z5v9Hes7a5SwXFHoTKLMFEnft0uM8wVvqbKU1Nl%2FYucky0HZSrplGiH97fE2LGvC%2F%2BHapgy26nUowOfiFj6j0i4geerbQbdwMJ%2BK2tkGOpYBPia5CM3jIppFE4hEYwfrNtFuBj5trAzZwKFLTvfhwqDaAfcfMyU%2BvFMrduMsTUfdJDVunchI%2FrVJQnBm5eskehJJ96KbGr3ReibA%2BfNk3MXoKxTq3Q5vWpKzpNFA%2Fr2GS6RX35mtQ9Y51hah1meuJJkNFCnPgPwtDRN8HpmEm5%2B0xDaSY7NGmVIBBE8xRbGl2tT%2FvjS%2F&X-Amz-Signature=e0060b3b151d324b8bd36e104c4cbf50f2de1f7ab61f22483bbac95e79f5f3c7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4b509b8563f0e4bf&x-notion-source=api)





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







