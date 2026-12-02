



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666FC2OJ6W%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T120920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCa%2FTeOq%2BpoFg0fVc4K%2BpSiPSATaIjAolmg%2F%2FfUq3FMXAIgMub1abdjmvfuu37M1bVvAnZ2fH3Dqp8pLfsLFKKU1BMq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDKATCKz3wOrA06Vr7yrcA1hMSDG1oJa2mRcid4U9Gfs%2BUWQuYNkOW%2FvyqeWsreiOQjRV7f0ON5skuGtMM7SrqEzfDp9nDtdIePS1OVa3O0PAh12KNa2krWX9CEl49P0kzkWnAsDpbkACGEo4huARQUR%2Fuat2%2BxCWrxohMUAmKCEATZZ80bfFurcAWA5MKYMU%2FKWKdPPjYSnEOYG7KeQMdKZWwGBg38ECrieuXtGrlkHMh1xzYizx7JZi9sI3Pw9pEcNAm3kLLe7y2YnnUi%2FYQLBgTJNoAz0sPBMd26u0bJ7j4Y216ooOzTYEsTtX3Vqwe8bAOw%2Bm6p4IFeqdjZMgoMH7HiiuNAUxMi5ymPmlcCGfAloRHkI5svmknnOFmaSN7IiJbtX7PmyA9cL6yYruhIl8Grydj%2Bm%2BziOvMPP%2F9doT5twVDMihdfa41E00GZ7sUsgzI9Iemug3Uah2qaNohPImMf6%2FxKdnN%2FIL5lKaK4U20V%2Fi4ip3iepNI2HI9iK3cKw2vhk4DSWzUoBEr6rmJKkARMRdNffaWTiga5vnZTAj%2FtdigFZbepE14uhZOAoJkaQDdCvvpBC%2F%2BuaI2z6gsSywD8CshITe3L8UUQJkVvy%2BY5H8mCQDNe66W4%2BkrCeHb1a2CxWXZPwozmitMOGCwNgGOqUB5fpQbfa0CQGctc32rxtOM4EswTwaj%2FPooV55cS1gKAGHKyTr%2FUaAz4KIniY6EPRoBqPqNZAnUEP%2BXS4UDKHS8hzYBZ2ZZm7Va5mqgm6LiaMN25GyCzG%2FoN%2BebFlSxzIQWMe9EBDRgvSiv8yQ%2FlEVrF0GIfKO6mFrukXSt8NydNKbJpFTfDx0XCdSNRXxPMWY9um%2FqRU9IWAvzoBjABnvXNvEra7J&X-Amz-Signature=9c3308c6fc63c962d0acd8c2dcca88f95b2857058f1d3aa59fc7126b5875103d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666FC2OJ6W%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T120920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCa%2FTeOq%2BpoFg0fVc4K%2BpSiPSATaIjAolmg%2F%2FfUq3FMXAIgMub1abdjmvfuu37M1bVvAnZ2fH3Dqp8pLfsLFKKU1BMq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDKATCKz3wOrA06Vr7yrcA1hMSDG1oJa2mRcid4U9Gfs%2BUWQuYNkOW%2FvyqeWsreiOQjRV7f0ON5skuGtMM7SrqEzfDp9nDtdIePS1OVa3O0PAh12KNa2krWX9CEl49P0kzkWnAsDpbkACGEo4huARQUR%2Fuat2%2BxCWrxohMUAmKCEATZZ80bfFurcAWA5MKYMU%2FKWKdPPjYSnEOYG7KeQMdKZWwGBg38ECrieuXtGrlkHMh1xzYizx7JZi9sI3Pw9pEcNAm3kLLe7y2YnnUi%2FYQLBgTJNoAz0sPBMd26u0bJ7j4Y216ooOzTYEsTtX3Vqwe8bAOw%2Bm6p4IFeqdjZMgoMH7HiiuNAUxMi5ymPmlcCGfAloRHkI5svmknnOFmaSN7IiJbtX7PmyA9cL6yYruhIl8Grydj%2Bm%2BziOvMPP%2F9doT5twVDMihdfa41E00GZ7sUsgzI9Iemug3Uah2qaNohPImMf6%2FxKdnN%2FIL5lKaK4U20V%2Fi4ip3iepNI2HI9iK3cKw2vhk4DSWzUoBEr6rmJKkARMRdNffaWTiga5vnZTAj%2FtdigFZbepE14uhZOAoJkaQDdCvvpBC%2F%2BuaI2z6gsSywD8CshITe3L8UUQJkVvy%2BY5H8mCQDNe66W4%2BkrCeHb1a2CxWXZPwozmitMOGCwNgGOqUB5fpQbfa0CQGctc32rxtOM4EswTwaj%2FPooV55cS1gKAGHKyTr%2FUaAz4KIniY6EPRoBqPqNZAnUEP%2BXS4UDKHS8hzYBZ2ZZm7Va5mqgm6LiaMN25GyCzG%2FoN%2BebFlSxzIQWMe9EBDRgvSiv8yQ%2FlEVrF0GIfKO6mFrukXSt8NydNKbJpFTfDx0XCdSNRXxPMWY9um%2FqRU9IWAvzoBjABnvXNvEra7J&X-Amz-Signature=f7e236ebc765529d62a4d08321266f6c45fe7af9a9e642228123fa2307b4738b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







