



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666E4PLZIC%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T180644Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC7l8pZDA3egfUmgR%2FUHJdAtdzhFEN8Aez0TCzlqvEb%2BwIgJviG8x9fiBH3cPq%2BYcNGd17rYtTDrr7Zk%2Fe7HprTjIEqiAQIi%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPG6Sf8DX33xHix1PSrcAyq1EFdL3Uv46hJ%2ByWf8RJLvKnXfZPpXv1skNLBL2c%2FcUBrTDgNxP1ywpWJ6OiRSwAK3Zin%2FCuUvPbp9MHOMeU%2FTkDlAPlhUC0NeEWE%2FC85fHQFLwEWGb92ro8XjymY2hF1T3ZUlIVInh1zdNO8FfBNVOQOqde3jyaPj8oazuapCtQe1dsn8qtl0mJaBeB4VT13tpvgDCo%2FKU1UJcuwTWi0c6U1v%2BuguzpzOw%2FF0RqRLggr3l9vePdf8tfuhZXnFCu2Fy4494D1eFVF9NRudLU8XqEOBuPYLmxtO5jaVTlIEm3FHKE0aAdGoRJl04LFCYQn3fcovSXSeqXC3zHEwz%2FM3EQHaGy7nMsYgLRwi9amuXCYj70U0lPifM0jLQYytxeYd%2FIkUlMLRGS0nBWPzOfU%2FyDjFuK9yR45hExGfOerflwMuwDPs50OIZilsV7UzotOa5vMlA7UrxL5XoL04dgL56vq3InsPLnJuCCBnGHjrzLn2IB9dgsTz9PYKKbdRUnpWTcAI%2B9YRoR%2BvyyouuXlFzhItmbYsjbmH4xld%2FUCv0PP2lbqaGPLePf3W7OIYjHvzwz2i%2BvJlbulzNmVlqBbdxX5JOLz9EXSdcA952jff%2BVXRUXzBxRwAaxZoMNWBhtkGOqUBN1n2zRCd748Qs%2B8gfz4vGvH3PSyLWc%2FIz%2BMwev6pNMVoeApRZI6NAeiNngEZ8yk6gfFUhfxDjRdITmmRQA3KTn1xJ7j2TILaLf1yjYl%2BDCUYLj3zv%2FqK47ZsYnnMXv03b%2BrGWAA%2FUL0HEZ4mkRRaIk2LeDg1YXzcLeNNNZmwtn1POa29K7z9zQ%2B%2FpsxURYcloXd%2Bja869GaK6njAXHQ%2B2wqnUmyc&X-Amz-Signature=a4fcae43fac38297215796045ad7e038015df47f62efa855ce739be9636d8fc0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3792c2a5cdcd5f84&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666E4PLZIC%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T180644Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC7l8pZDA3egfUmgR%2FUHJdAtdzhFEN8Aez0TCzlqvEb%2BwIgJviG8x9fiBH3cPq%2BYcNGd17rYtTDrr7Zk%2Fe7HprTjIEqiAQIi%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPG6Sf8DX33xHix1PSrcAyq1EFdL3Uv46hJ%2ByWf8RJLvKnXfZPpXv1skNLBL2c%2FcUBrTDgNxP1ywpWJ6OiRSwAK3Zin%2FCuUvPbp9MHOMeU%2FTkDlAPlhUC0NeEWE%2FC85fHQFLwEWGb92ro8XjymY2hF1T3ZUlIVInh1zdNO8FfBNVOQOqde3jyaPj8oazuapCtQe1dsn8qtl0mJaBeB4VT13tpvgDCo%2FKU1UJcuwTWi0c6U1v%2BuguzpzOw%2FF0RqRLggr3l9vePdf8tfuhZXnFCu2Fy4494D1eFVF9NRudLU8XqEOBuPYLmxtO5jaVTlIEm3FHKE0aAdGoRJl04LFCYQn3fcovSXSeqXC3zHEwz%2FM3EQHaGy7nMsYgLRwi9amuXCYj70U0lPifM0jLQYytxeYd%2FIkUlMLRGS0nBWPzOfU%2FyDjFuK9yR45hExGfOerflwMuwDPs50OIZilsV7UzotOa5vMlA7UrxL5XoL04dgL56vq3InsPLnJuCCBnGHjrzLn2IB9dgsTz9PYKKbdRUnpWTcAI%2B9YRoR%2BvyyouuXlFzhItmbYsjbmH4xld%2FUCv0PP2lbqaGPLePf3W7OIYjHvzwz2i%2BvJlbulzNmVlqBbdxX5JOLz9EXSdcA952jff%2BVXRUXzBxRwAaxZoMNWBhtkGOqUBN1n2zRCd748Qs%2B8gfz4vGvH3PSyLWc%2FIz%2BMwev6pNMVoeApRZI6NAeiNngEZ8yk6gfFUhfxDjRdITmmRQA3KTn1xJ7j2TILaLf1yjYl%2BDCUYLj3zv%2FqK47ZsYnnMXv03b%2BrGWAA%2FUL0HEZ4mkRRaIk2LeDg1YXzcLeNNNZmwtn1POa29K7z9zQ%2B%2FpsxURYcloXd%2Bja869GaK6njAXHQ%2B2wqnUmyc&X-Amz-Signature=060bd52addfe4168741d9db7ade9d17e2f04b9bfe7ce31b70873f7f5c417e514&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6af7f06b3dece971&x-notion-source=api)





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







