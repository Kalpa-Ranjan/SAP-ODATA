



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666GSDPDVK%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120711Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCL7eYDQHI05n6AzBV7uzHOpO7RT3dnd313RIFXtHtDsgIgBHNQL%2FFXhgsSSQDaXRz%2FnnM2%2B7pY3qyuhcoutoFP%2BAAq%2FwMIfBAAGgw2Mzc0MjMxODM4MDUiDBIw4sawQ4YgW2H%2ByyrcA3TlZqJz3Gzqnvqi4cXe9ihioruuo10SPsnyDOeU49cwr8wlle2XosBu6AGv5lEmbL9lU914Md9Dx7vw7tGLtecsVq3h67jxIXur5Kr%2BbT1EkgeCyWPhEjknTBCYqHYUGakp7k9Ldp3hKdZI1PudIF4GfhfeQDvgl7T4FSNddzM2oSKf4H2WzqUFp1OcdKujU4QcISoPh62RpJs%2FDuvS%2FACbE6FevDc1Tz5uMnrqCkhoCTA%2F8bNOS8Q55cAtpi3yiQVqy%2F6PBFGBzGJeRujB5%2F1epCFEY0NXLbWijQVNoBBU4xScoeHvbodNapu8lXI0q78p%2B092QmXgzupUIXYtWe0jmXMj8Hs2ozxpJjUdx8bwgpoL2akr5LmRFptp7bpLLBkSQ4HtPmSJ3YR7qNJIFJZCym5IWnkm5YGUcVidsu6cY6%2F04oS%2BF4%2B7iuVuhIdEmWN%2BLOGd%2BS581%2BQaBzhwm%2FAOV%2Fm%2BwGd7RBZRJBuO7m7gKPa%2BSOPzXpwaURJeKphKKXiVJGm5yssnp6ihHe5Duo5LqZ9wWALMwiad0IdMtbF2zHwJzNb3vuj3DoftOuukAiGOghsDCRGfg1FfkUPExUVq169XbivlG8q9v%2FnykA5vyvViM%2BsOLxvy6S0gMOLHytgGOqUB405utQAWGoYi9v4HMc9hxnDDQ%2BMbFQa0xzY25SinCA3onBcX64DqsV7sy9odZa36%2FF2qcKiIjDy0URkH8Ft4HY1t98TtiB46H5MRbIKQr1JEpfvCdmWJMsC2caLqNQaAZaecFWST26KiwwzKX60jH2SlKtCKEhNX%2FX2HrvnrgmWf9v2hvA8OxHqj58SsYOf0UnFdj4Ujff8FVWguK7ZY8bxDc%2BzZ&X-Amz-Signature=786aa741725bff8877e253873bcde608f84612b726b873985e7ff7318bca4fd1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666GSDPDVK%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120711Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCL7eYDQHI05n6AzBV7uzHOpO7RT3dnd313RIFXtHtDsgIgBHNQL%2FFXhgsSSQDaXRz%2FnnM2%2B7pY3qyuhcoutoFP%2BAAq%2FwMIfBAAGgw2Mzc0MjMxODM4MDUiDBIw4sawQ4YgW2H%2ByyrcA3TlZqJz3Gzqnvqi4cXe9ihioruuo10SPsnyDOeU49cwr8wlle2XosBu6AGv5lEmbL9lU914Md9Dx7vw7tGLtecsVq3h67jxIXur5Kr%2BbT1EkgeCyWPhEjknTBCYqHYUGakp7k9Ldp3hKdZI1PudIF4GfhfeQDvgl7T4FSNddzM2oSKf4H2WzqUFp1OcdKujU4QcISoPh62RpJs%2FDuvS%2FACbE6FevDc1Tz5uMnrqCkhoCTA%2F8bNOS8Q55cAtpi3yiQVqy%2F6PBFGBzGJeRujB5%2F1epCFEY0NXLbWijQVNoBBU4xScoeHvbodNapu8lXI0q78p%2B092QmXgzupUIXYtWe0jmXMj8Hs2ozxpJjUdx8bwgpoL2akr5LmRFptp7bpLLBkSQ4HtPmSJ3YR7qNJIFJZCym5IWnkm5YGUcVidsu6cY6%2F04oS%2BF4%2B7iuVuhIdEmWN%2BLOGd%2BS581%2BQaBzhwm%2FAOV%2Fm%2BwGd7RBZRJBuO7m7gKPa%2BSOPzXpwaURJeKphKKXiVJGm5yssnp6ihHe5Duo5LqZ9wWALMwiad0IdMtbF2zHwJzNb3vuj3DoftOuukAiGOghsDCRGfg1FfkUPExUVq169XbivlG8q9v%2FnykA5vyvViM%2BsOLxvy6S0gMOLHytgGOqUB405utQAWGoYi9v4HMc9hxnDDQ%2BMbFQa0xzY25SinCA3onBcX64DqsV7sy9odZa36%2FF2qcKiIjDy0URkH8Ft4HY1t98TtiB46H5MRbIKQr1JEpfvCdmWJMsC2caLqNQaAZaecFWST26KiwwzKX60jH2SlKtCKEhNX%2FX2HrvnrgmWf9v2hvA8OxHqj58SsYOf0UnFdj4Ujff8FVWguK7ZY8bxDc%2BzZ&X-Amz-Signature=b5e84213a224d8b4e8a9248606916879690a061768fedd8fbb99e20c11697cfc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







