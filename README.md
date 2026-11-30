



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665FGCJU4V%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T180607Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJGMEQCIAQTcSx1gHpls8gyR0DOtrh4GaBPVRnHOi2AV7KYtmohAiBqv5G3h2mV03S7WVvSRQP1yAAoR43Wu415eR0KPpTgzCr%2FAwggEAAaDDYzNzQyMzE4MzgwNSIMkIGKqMy38LkQZRAjKtwDh5QMbDaEgEAJgK1ENH2XM3eR69YT%2FCuZLCUWW9qRmavdMa%2BGlms%2F%2B0Nc1kNZpBu%2BBnz20%2BDrSDnilqIhMUxY5sbPdMgQT4SGJ5mm6ZxF2mvHn1837k%2Fsw36Oygd%2FgYm7J%2BX49gG%2Fm4cHlNvNOgiuTqPVN4H2JwXFbHDOIt7pwouFIPOuTrP5mAwsr%2B0fD8HbH3YoKUKIPUWPdmjG9U2NwXwAgrGcyu1zW%2Bd5CHRGCWUfdqPLsRc7peJ2shTKRUoaNIhWAqrBRvyxhtmphL0UKpZJG1pMoEthdTuk%2FmMW%2FNWDG5FSWOv1ghEG3CbDlYk18cOv19p387E7p%2FQBB7HKobWoXatwWWFTX9Le7sZue%2B974oKfrTsZ88LyGQrmfcTVoxbEMyVtMsK4kZVicx83uCWTAHwdMYlss1BxFE8XxvHpYt2LzNyxEkCcQ5YRk%2FWJaGhLMWeFNxT06tXUyzbSvXzRNPRWfjmxLEJT5RvVgWuTFNFL6ZIzR78AF%2FVMK4VjDQhieura78tt8J2HYPhllcHcMd8imNAsU%2FjefLriLnSRPTQGrq5ovAhW77F1tOZiwChErDrzeKpN6ICgB93z4S%2F2W4quXZyhyVWJnJfgBBSLQ39Cm3B8rAKlL6gwvpu22AY6pgHrqDVBinrnx8mzMDnCeFs5RmgTMbK5SJ%2BKO7wae4EnAz6PsTmcLSJcPuFn6t9WJQc4qDyCJRbpy1IcxGdbApLwXYuU%2FxwZYVlms4tEwj1twX8tlci3IZPmGSm%2BuYnWjphRqwLYNS1VKDKiPCmaiu2%2FJ8a9VuNlMc7GPGJXbS876lTWxQXmREeIyGs0keaxtpAJijrjsrbc4Y3SCgiyzYioIQYpOF5%2B&X-Amz-Signature=a149400c181bb9a2cdf481f5c56168f716fad984a0470d1844add6f1a9a3306f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665FGCJU4V%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T180608Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJGMEQCIAQTcSx1gHpls8gyR0DOtrh4GaBPVRnHOi2AV7KYtmohAiBqv5G3h2mV03S7WVvSRQP1yAAoR43Wu415eR0KPpTgzCr%2FAwggEAAaDDYzNzQyMzE4MzgwNSIMkIGKqMy38LkQZRAjKtwDh5QMbDaEgEAJgK1ENH2XM3eR69YT%2FCuZLCUWW9qRmavdMa%2BGlms%2F%2B0Nc1kNZpBu%2BBnz20%2BDrSDnilqIhMUxY5sbPdMgQT4SGJ5mm6ZxF2mvHn1837k%2Fsw36Oygd%2FgYm7J%2BX49gG%2Fm4cHlNvNOgiuTqPVN4H2JwXFbHDOIt7pwouFIPOuTrP5mAwsr%2B0fD8HbH3YoKUKIPUWPdmjG9U2NwXwAgrGcyu1zW%2Bd5CHRGCWUfdqPLsRc7peJ2shTKRUoaNIhWAqrBRvyxhtmphL0UKpZJG1pMoEthdTuk%2FmMW%2FNWDG5FSWOv1ghEG3CbDlYk18cOv19p387E7p%2FQBB7HKobWoXatwWWFTX9Le7sZue%2B974oKfrTsZ88LyGQrmfcTVoxbEMyVtMsK4kZVicx83uCWTAHwdMYlss1BxFE8XxvHpYt2LzNyxEkCcQ5YRk%2FWJaGhLMWeFNxT06tXUyzbSvXzRNPRWfjmxLEJT5RvVgWuTFNFL6ZIzR78AF%2FVMK4VjDQhieura78tt8J2HYPhllcHcMd8imNAsU%2FjefLriLnSRPTQGrq5ovAhW77F1tOZiwChErDrzeKpN6ICgB93z4S%2F2W4quXZyhyVWJnJfgBBSLQ39Cm3B8rAKlL6gwvpu22AY6pgHrqDVBinrnx8mzMDnCeFs5RmgTMbK5SJ%2BKO7wae4EnAz6PsTmcLSJcPuFn6t9WJQc4qDyCJRbpy1IcxGdbApLwXYuU%2FxwZYVlms4tEwj1twX8tlci3IZPmGSm%2BuYnWjphRqwLYNS1VKDKiPCmaiu2%2FJ8a9VuNlMc7GPGJXbS876lTWxQXmREeIyGs0keaxtpAJijrjsrbc4Y3SCgiyzYioIQYpOF5%2B&X-Amz-Signature=c20d3f1456ca2a612f4add9451f7efc7dd9fb507cdc1a0a6e9dab8bb4aec1914&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







