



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665OJRBBJB%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T180528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIEgtfoXZilA3HKS6H8mT2k5gVaBmPX%2BA%2B9DtR0%2BKTdF8AiEAgLWn5iuOq0zlHZb5%2BQ9MPfqAgiCg2LreUf8FUVWpXcAqjgQIABAAGgw2Mzc0MjMxODM4MDUiDDAXjwhBaqGTfr%2FKxirrAycqaAv%2FhCWnttubY8XYtlHs%2F4DWSqBeWwNRwaln56Yk90yZXq3lDttMTIdN%2Bxn5rL4xCKmYbcK4DbfSyiuv4BagkgvGQORGOodgSdnBQVCGufVYGUNHJGldcvH3Ko05o%2Fa1ZuXZNWJgfPn9robnocDwTVo%2FDR%2FiEbfbnPYwX6smjHeyk2wVyazPVVQIc3MKu1O6FT%2Be9C39650VwzFPJPSfA3zvKKiEAYQHUr9y0OModNqJjAzktMDj9Q58qkJDXhq0kVbmv6UhHCcXrwuuIMZti3xZzEvI8q7SRCy0k2ZK17bXy%2FRr2FvbYkbS9BexySSDsOwgVOczr2ewTShoRs1uAo2jJ5mkF3eao5FMpGgQt1GWeGfEMC0WmVwqRadAMOKt4tsBF516x0tueQZZoK40631LUIkZtDbNI9X0Zwo9iJq%2FVU%2FYADS1f66tfdhGuwaF1S%2Fa7jO%2F2KekakxZBvK%2Bhe4EIKrhpgXr%2F9DoPY7ahyYjkcjXIs%2BO%2FIj6sYRmr8puA2SgNXMGhRCLJG1z9nV6QaxVPsPKsLWQI%2FPd46ID0%2FBrtv6B073fHMBO6zRW%2FN%2FTPr6mpw%2BXmxqOMu2ByFG%2B%2FuMYmg2t9Hwxx%2BBsXdMqitSRWEEBUhai3%2BXWepqXO%2B3tUSV7YQJj%2B6L4MNPUn9kGOpYBontcJEI1m7RgDGV5jwV6V23lSTSW7Ner8kZoQHT3PGU6UWdVmZxckf2O0mXzbyW3eG%2FsCBIL8SyXE%2BBxEljq%2Bjkei1dx3defcrsnAlTSJGkppTe1%2BooSqGwbP9FRf8yZRXZOU%2FtAFpfUPFX5M6qzXQHJuzCEDv25TjMB%2B1bXmxcPLvRXnu2KHgiar0xv8dgnLJiQgcyz&X-Amz-Signature=761a2fc807c16b799cbc64f3da86ae59fa296b2256244af4f81772a9f03365bf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a84a06b1f65c5a7b&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665OJRBBJB%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T180528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIEgtfoXZilA3HKS6H8mT2k5gVaBmPX%2BA%2B9DtR0%2BKTdF8AiEAgLWn5iuOq0zlHZb5%2BQ9MPfqAgiCg2LreUf8FUVWpXcAqjgQIABAAGgw2Mzc0MjMxODM4MDUiDDAXjwhBaqGTfr%2FKxirrAycqaAv%2FhCWnttubY8XYtlHs%2F4DWSqBeWwNRwaln56Yk90yZXq3lDttMTIdN%2Bxn5rL4xCKmYbcK4DbfSyiuv4BagkgvGQORGOodgSdnBQVCGufVYGUNHJGldcvH3Ko05o%2Fa1ZuXZNWJgfPn9robnocDwTVo%2FDR%2FiEbfbnPYwX6smjHeyk2wVyazPVVQIc3MKu1O6FT%2Be9C39650VwzFPJPSfA3zvKKiEAYQHUr9y0OModNqJjAzktMDj9Q58qkJDXhq0kVbmv6UhHCcXrwuuIMZti3xZzEvI8q7SRCy0k2ZK17bXy%2FRr2FvbYkbS9BexySSDsOwgVOczr2ewTShoRs1uAo2jJ5mkF3eao5FMpGgQt1GWeGfEMC0WmVwqRadAMOKt4tsBF516x0tueQZZoK40631LUIkZtDbNI9X0Zwo9iJq%2FVU%2FYADS1f66tfdhGuwaF1S%2Fa7jO%2F2KekakxZBvK%2Bhe4EIKrhpgXr%2F9DoPY7ahyYjkcjXIs%2BO%2FIj6sYRmr8puA2SgNXMGhRCLJG1z9nV6QaxVPsPKsLWQI%2FPd46ID0%2FBrtv6B073fHMBO6zRW%2FN%2FTPr6mpw%2BXmxqOMu2ByFG%2B%2FuMYmg2t9Hwxx%2BBsXdMqitSRWEEBUhai3%2BXWepqXO%2B3tUSV7YQJj%2B6L4MNPUn9kGOpYBontcJEI1m7RgDGV5jwV6V23lSTSW7Ner8kZoQHT3PGU6UWdVmZxckf2O0mXzbyW3eG%2FsCBIL8SyXE%2BBxEljq%2Bjkei1dx3defcrsnAlTSJGkppTe1%2BooSqGwbP9FRf8yZRXZOU%2FtAFpfUPFX5M6qzXQHJuzCEDv25TjMB%2B1bXmxcPLvRXnu2KHgiar0xv8dgnLJiQgcyz&X-Amz-Signature=df6f598d7f64b42362d2992a2cbf0ddf3a6151dda3e1c5c4adc16c301ae5e894&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7e8316f6754e9afe&x-notion-source=api)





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







