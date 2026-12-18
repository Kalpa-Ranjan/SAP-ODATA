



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46677R7EEEN%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T120610Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAMaCXVzLXdlc3QtMiJHMEUCIAsRH9iftyp1eu3n%2FlE2phfeY1Sl%2FiBHEduIM3hWdaFZAiEAqvHa3GCvYKnHPBSD%2BxhCNzp9AyfTCYUkSbSWCUES99cqiAQIzP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGeDXnF7W%2Fkas3GXqyrcA2sRBNCPfICkUveyS2nFIR8c4eQn39JPHkogRgr5WBUyH5EtMw2ZY2Y0d3DkjR7nVThpUJb80%2FBkI7D2gOPPUYRxj1fZvV3cn2iK4A0HgIiq1kaNa2QHU9mmy0l4x0TFm2rxHxQUO4fqgfZsWsucpkXguyZQsyB7CwV2FCORNYt5UEAuRDfpIpVCbjAyvcelGjSCDcue7rVMgk9xzlHZ3lBcldDQqcKaHr99uMh%2BSRVq3YnBm4BpyeJM8DuPtBzSlZOW6FMGx1PwRkHiATromb8ujKt%2BjTSAIRPUztrFnHkdfNObUsqd4rQ48x5e2ynw7V9l1ApNyIsANAEW%2BcsAbVDOxLKP9n8i77%2BZYa4oIXDOGH1YPh8X9EOkrKpT%2FNiPtframQHPxfUO7t3iS%2F7sjUHxHqbKcfh4FdTCzHJjfs4VeRatxRpwzO3G5aMvQPgfMUx0rk0oT857SiCTMSYVjlR1q4UtrTh%2F7YEORo05z6SLWoDAK9k2Q3im8uaeZj7xB3MmQscJkFJg9EJvRtBP7Y63TR4d4joQwWrIZc5MBccqM0H%2BzvucUPqJz65oB3OWN6tmIWl7QbXfX8qEq77pv2c%2BVcZt4KpceCeuJSycDUcWfQ1L3%2BcaAXq%2FEPxbMNOelNkGOqUB2WM53T%2FUHQZqcGsgvDcUKSb5l4oxa1oc8dJB8Ki4a0fkh1VwPMS81eO2rBhZbXsP4NRZhZ6gB1zWDGpwpVvhl3czTdCF62Ls1%2BFtQ52mcHK133WkLucqoDpETLXevta5B%2BvrwdRiRcvaxAKvOw%2FcfpKDo3wLcjAkPqx8Nlvyeelpr%2FYxVcAV8oCV1TqqRhBrh3qDHMqRo46ZEicMJOQdjr2yR%2Fhd&X-Amz-Signature=3d2f9a6545424f8638becb1e338b8c4e9942da57ab5319cdd9a86210153a4573&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=edd39b01ea0f2d84&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46677R7EEEN%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T120610Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAMaCXVzLXdlc3QtMiJHMEUCIAsRH9iftyp1eu3n%2FlE2phfeY1Sl%2FiBHEduIM3hWdaFZAiEAqvHa3GCvYKnHPBSD%2BxhCNzp9AyfTCYUkSbSWCUES99cqiAQIzP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGeDXnF7W%2Fkas3GXqyrcA2sRBNCPfICkUveyS2nFIR8c4eQn39JPHkogRgr5WBUyH5EtMw2ZY2Y0d3DkjR7nVThpUJb80%2FBkI7D2gOPPUYRxj1fZvV3cn2iK4A0HgIiq1kaNa2QHU9mmy0l4x0TFm2rxHxQUO4fqgfZsWsucpkXguyZQsyB7CwV2FCORNYt5UEAuRDfpIpVCbjAyvcelGjSCDcue7rVMgk9xzlHZ3lBcldDQqcKaHr99uMh%2BSRVq3YnBm4BpyeJM8DuPtBzSlZOW6FMGx1PwRkHiATromb8ujKt%2BjTSAIRPUztrFnHkdfNObUsqd4rQ48x5e2ynw7V9l1ApNyIsANAEW%2BcsAbVDOxLKP9n8i77%2BZYa4oIXDOGH1YPh8X9EOkrKpT%2FNiPtframQHPxfUO7t3iS%2F7sjUHxHqbKcfh4FdTCzHJjfs4VeRatxRpwzO3G5aMvQPgfMUx0rk0oT857SiCTMSYVjlR1q4UtrTh%2F7YEORo05z6SLWoDAK9k2Q3im8uaeZj7xB3MmQscJkFJg9EJvRtBP7Y63TR4d4joQwWrIZc5MBccqM0H%2BzvucUPqJz65oB3OWN6tmIWl7QbXfX8qEq77pv2c%2BVcZt4KpceCeuJSycDUcWfQ1L3%2BcaAXq%2FEPxbMNOelNkGOqUB2WM53T%2FUHQZqcGsgvDcUKSb5l4oxa1oc8dJB8Ki4a0fkh1VwPMS81eO2rBhZbXsP4NRZhZ6gB1zWDGpwpVvhl3czTdCF62Ls1%2BFtQ52mcHK133WkLucqoDpETLXevta5B%2BvrwdRiRcvaxAKvOw%2FcfpKDo3wLcjAkPqx8Nlvyeelpr%2FYxVcAV8oCV1TqqRhBrh3qDHMqRo46ZEicMJOQdjr2yR%2Fhd&X-Amz-Signature=762f1c4cbc18b2e5fb3262ded3d8f3bd78c87fdc38d4f625277ca4f4b7ce774a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=07f1d5872a2dc05a&x-notion-source=api)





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







