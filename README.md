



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YNHETUFX%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T120559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJIMEYCIQD37NKdUpO8M%2B2Sapku0gosNbGITbXoH8nYRGzrSAqVUAIhAPYZ8nSKNFycf7RIP1PVHaRmX%2BC%2Fnr92KGPQaGx0ve2GKo4ECCwQABoMNjM3NDIzMTgzODA1IgyYOMv9BB68VwYRHdYq6wOENh5cjnn4cU8T1TI3bKdYhC%2FF79zrwyE2oTID7CjaJO2NtnvWiRWmCmtcO5Fi3IRhLGBT%2FrlNo4J8FSEIY03WUlgZeqlLGVlAHuwP7%2FD2%2B4mcZRfFjFfnl%2F9eZUyWkf3Buc5qvKK5MlwI9WU1XRWou18kuTdc6e52WoOaKOcDv3%2F2UuyUYvZ4GaXreOOl%2F60isC5QLseOily72%2B07qf%2Fr2W52zbS%2FlM93C6mU9vlgnsf0WphsSYLz%2F8TKVABCJ3vwDjph%2BmNdufT1bxv2QnbmIGuI1zZvC8d%2FdPDL%2FjdWcPEl4vRRjisv%2Bq5lc8G2gWA7x6RSrszkPccNjoL3GMdAJBl7q3Sq7UUvx1oKU4SJWfGRYTLSneJhwrf5aLQzzwvGCUSUWzklJAVDpOppK1SJo8M825jgR2jXcc%2FwFEeOUWI5%2BbHKiuUhW2w0zSmwvJlIDB%2FLSjzgkcgM8eh0XaDvNEGs2VWPmz3CvWiC3h8s%2FO7hUlrLBeNXn5SO9AQBbzR2%2BsSkSDQfoOLT2Ycf4Mt%2BaUZQ9soU1NXZYArzgmU5838hThT0k%2FyJicfrilEDmdugFslGl4KpDx9ORoJ7g6PuYmd0lCtTbDYA4h9mHj%2BxmPoZrmEMSspDk3p6GyQK2wJbmefP%2FCmED61jlDDksKnZBjqVAZA02m1nl4QlegJSDxU4xGfOqdaqBlWVE7v15rK7hUOftytNhA%2FXk4aRJzMHuzsAq7XYP2zqSz%2B6%2FUJI65amGT780LNJcAsJ5NO3Q398teEHNaNJQ9sksmvv7WvUavzyJHyi8HSBfVa1gFPhDYDUEqFbYZxuCIotBlRi%2FfApRvpN784Xu7gULjun3uaQ%2BTOh5%2B7r8VlY&X-Amz-Signature=6e934d6c203bf488a871a192623a98f1f13dd9f751293d10f177cb39def8228f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2de9227fdb0776b2&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YNHETUFX%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T120559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJIMEYCIQD37NKdUpO8M%2B2Sapku0gosNbGITbXoH8nYRGzrSAqVUAIhAPYZ8nSKNFycf7RIP1PVHaRmX%2BC%2Fnr92KGPQaGx0ve2GKo4ECCwQABoMNjM3NDIzMTgzODA1IgyYOMv9BB68VwYRHdYq6wOENh5cjnn4cU8T1TI3bKdYhC%2FF79zrwyE2oTID7CjaJO2NtnvWiRWmCmtcO5Fi3IRhLGBT%2FrlNo4J8FSEIY03WUlgZeqlLGVlAHuwP7%2FD2%2B4mcZRfFjFfnl%2F9eZUyWkf3Buc5qvKK5MlwI9WU1XRWou18kuTdc6e52WoOaKOcDv3%2F2UuyUYvZ4GaXreOOl%2F60isC5QLseOily72%2B07qf%2Fr2W52zbS%2FlM93C6mU9vlgnsf0WphsSYLz%2F8TKVABCJ3vwDjph%2BmNdufT1bxv2QnbmIGuI1zZvC8d%2FdPDL%2FjdWcPEl4vRRjisv%2Bq5lc8G2gWA7x6RSrszkPccNjoL3GMdAJBl7q3Sq7UUvx1oKU4SJWfGRYTLSneJhwrf5aLQzzwvGCUSUWzklJAVDpOppK1SJo8M825jgR2jXcc%2FwFEeOUWI5%2BbHKiuUhW2w0zSmwvJlIDB%2FLSjzgkcgM8eh0XaDvNEGs2VWPmz3CvWiC3h8s%2FO7hUlrLBeNXn5SO9AQBbzR2%2BsSkSDQfoOLT2Ycf4Mt%2BaUZQ9soU1NXZYArzgmU5838hThT0k%2FyJicfrilEDmdugFslGl4KpDx9ORoJ7g6PuYmd0lCtTbDYA4h9mHj%2BxmPoZrmEMSspDk3p6GyQK2wJbmefP%2FCmED61jlDDksKnZBjqVAZA02m1nl4QlegJSDxU4xGfOqdaqBlWVE7v15rK7hUOftytNhA%2FXk4aRJzMHuzsAq7XYP2zqSz%2B6%2FUJI65amGT780LNJcAsJ5NO3Q398teEHNaNJQ9sksmvv7WvUavzyJHyi8HSBfVa1gFPhDYDUEqFbYZxuCIotBlRi%2FfApRvpN784Xu7gULjun3uaQ%2BTOh5%2B7r8VlY&X-Amz-Signature=d66a8ab2ab836a90671386bf2291b390149c98d0234078032df18e2c4e7325d6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6b9214dd3dee917d&x-notion-source=api)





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







