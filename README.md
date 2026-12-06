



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SYSRHM3W%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T120622Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEiBlxKAmW0fbfevC5SV%2Br0qK1hBSKQgo56gSMeleFQpAiEA0PvlMlS7yJcuiqtCMOonWrVcI1xLR2T1K%2B4b7g3Ig4EqiAQIp%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKMqzVkV8EOd1ChPnyrcA9qbSrmefMjL7xd9NVkqImyU1g2z%2B56oJRfaCoHOsMZuAzDzx99ualgvy5l0OOaAgcJVbma%2B9ilPHudcF9YReNS2RaP0s02yrficbGEZThwbUp2auZ1HI1moOPB8KybX6tdRf2Km6WgrQF8YmMuwNUJFsPjh3Gy%2BWyKX4qhOwp9OazWJi3bAaC2DUNKILvhNa%2BH65x%2FCD4BlcqI%2FpWA25L2uldYS8fPqYoKAm4jwLgeKTAOY8hIiGVZEbgt1YFkJamWmNmtge1gPKAkaMwCV%2B4lbLQVrBUQiR9bZY8MK48JEjSBKXW5dxBO73t6wzlq4duv66WMmr62XsHvkVbMB9xEvPI0gbY44Zg6jOSBff%2BGSPInsj48ug8CmcPU52Tcbq6xVmURu0bMO%2FdC7rgIEFuOLf2KAHmULk1LtJ%2BnbMPbCzeCoLwrnOJGN4fR216Kme4ld4OaQ7mxexyKXrgjREulqJT7H9mHuCxOJ82vDt9pSmGvDzFsfp4cwPm2x9pFrVwnf3HTunFMfzIc123Q7wgRbnFM9U2lSno0TG0%2BhyLhDyOWNjG6PJsdczXs%2FzbrTVAs1YRD2pHyGo%2F9Hq1AJ1IEwZX%2FCaGoTd6x9nmyHNGJxI9ElI%2F3ytIrgOWENMKyB1NgGOqUBDi3HqemvFGDfaMpqTz1VuYJxsf26yWsjxGfTFxg4y3fdw%2FAtIth%2BpuKu89VCF9T0FHSXX%2BOMtO3N3ocDUigEmdhvm51gUkuw%2FCPXXxN7XZD%2BxD9ynMGU7jsD04Bgq09WlbKxFptYannkoYn%2BAB69EtXQmcw5LD2Wvm%2FNHlENKC61jdy%2F5azfCfHbhmoMgEAxhspSBopsyAhOc6Dy80Ya3WLN3t6U&X-Amz-Signature=0bb2f6caaa8ecc27e17af5f7233f4cd7496f161bdecf48d9246b7285917c224b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SYSRHM3W%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T120622Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEiBlxKAmW0fbfevC5SV%2Br0qK1hBSKQgo56gSMeleFQpAiEA0PvlMlS7yJcuiqtCMOonWrVcI1xLR2T1K%2B4b7g3Ig4EqiAQIp%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKMqzVkV8EOd1ChPnyrcA9qbSrmefMjL7xd9NVkqImyU1g2z%2B56oJRfaCoHOsMZuAzDzx99ualgvy5l0OOaAgcJVbma%2B9ilPHudcF9YReNS2RaP0s02yrficbGEZThwbUp2auZ1HI1moOPB8KybX6tdRf2Km6WgrQF8YmMuwNUJFsPjh3Gy%2BWyKX4qhOwp9OazWJi3bAaC2DUNKILvhNa%2BH65x%2FCD4BlcqI%2FpWA25L2uldYS8fPqYoKAm4jwLgeKTAOY8hIiGVZEbgt1YFkJamWmNmtge1gPKAkaMwCV%2B4lbLQVrBUQiR9bZY8MK48JEjSBKXW5dxBO73t6wzlq4duv66WMmr62XsHvkVbMB9xEvPI0gbY44Zg6jOSBff%2BGSPInsj48ug8CmcPU52Tcbq6xVmURu0bMO%2FdC7rgIEFuOLf2KAHmULk1LtJ%2BnbMPbCzeCoLwrnOJGN4fR216Kme4ld4OaQ7mxexyKXrgjREulqJT7H9mHuCxOJ82vDt9pSmGvDzFsfp4cwPm2x9pFrVwnf3HTunFMfzIc123Q7wgRbnFM9U2lSno0TG0%2BhyLhDyOWNjG6PJsdczXs%2FzbrTVAs1YRD2pHyGo%2F9Hq1AJ1IEwZX%2FCaGoTd6x9nmyHNGJxI9ElI%2F3ytIrgOWENMKyB1NgGOqUBDi3HqemvFGDfaMpqTz1VuYJxsf26yWsjxGfTFxg4y3fdw%2FAtIth%2BpuKu89VCF9T0FHSXX%2BOMtO3N3ocDUigEmdhvm51gUkuw%2FCPXXxN7XZD%2BxD9ynMGU7jsD04Bgq09WlbKxFptYannkoYn%2BAB69EtXQmcw5LD2Wvm%2FNHlENKC61jdy%2F5azfCfHbhmoMgEAxhspSBopsyAhOc6Dy80Ya3WLN3t6U&X-Amz-Signature=7bae382cc7ba30d69dadb60808b4af691cb30b6204cf9c69ebb8c58b047cf7e8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







