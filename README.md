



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666GLZCS5P%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T180508Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC5ugS5wz238F9k1%2B5wStJ6PN4VpbRPjzUc6UVJ%2FWqumwIhAPycedMbQO%2Fulo8I12nDQ%2Fq8Rif7IVXOwGPoW2%2BaACitKogECJf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwL%2BxcKOSaULNWfT5Uq3AMh2ZDfoRrOGJBrqUVRRa8yJ98Iah3jCJxBGOlLWuAvAq%2BUx%2F8rt2Sb2wqrex1TZ%2Bw8lZ%2Fd4OU0t8oujXGjAx%2BPLDQRzBfbBbANxhINJaicgOWDqL0T9BT2WNt39CEm2bLg73Cow8ij2R4KbunQEQUIaO%2BWiHIZrtgVIf25psy2cX%2Bm8wlbG1K%2BI2R3fCT1AY9A%2Fgh1C7uz21rLlijb2jiRNw%2FdkxC%2FuzITehoCSu1B84OHbv0CTb%2F%2BgPgQZM8tA4FfS4fst%2Bn%2FHae5tZcZ3xKxM5FmiQoFBs38SiIHJZIoAacA7hIEv7pMUA873LbfaJGLQmLf3SZfF1YV1zkqI7UxkBVBQmCGT%2Beh2u2s2LRd5O6xqlkrpoGK8m5z1LysQYC8y8cjqWne6p5kgO1OQa%2BwYwaW5yCzZO7O%2BdH%2BGCFuSBN4nuwp8oY9exjlVSmgG5dYOmhMaj0huAV%2F6KePP96QriLZOvVd%2FZHNeQ%2FqaZ1mzfaw3EAYWdFKQ%2B2UWwzgD7VRCHcmMbaiAuOk6vWBxcGL2xlETqQPFm64HTIJr783CQjoqSeWS6Zn8eniOpcw%2B3Qp4xBEIHZZkgV0NwWr5BOgJ9rC8KrV4BGldtdNOLlo%2FpEQeWR%2FelY8rmJ5sjDfzNDYBjqkAWtD5AVWLbXrsyU8j9qJCnPrVZyI6dCYSIMyZq63ZnJkBlG6OO%2BwV5sVbL6cvNU4Vs54YFfCLMvfuC8KtM8pk7oYO8fSTpVOc%2BmSsA77FSedX0R6kruiocMc3bW%2BngBPEmrxGv5%2Fwn3Z%2Bryfyd%2F4m2W0uRnXO2nNH6Mza2LVTytKSFPO2%2FHZFbL2j5CzUhLbv5Wh%2FPT3A7y2id3yVxclEjYsYkus&X-Amz-Signature=a5ba0d50bff3748f73785123dcdeb151eb54f3aa9cd8a6efb1dfef0acf30b6f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666GLZCS5P%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T180508Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC5ugS5wz238F9k1%2B5wStJ6PN4VpbRPjzUc6UVJ%2FWqumwIhAPycedMbQO%2Fulo8I12nDQ%2Fq8Rif7IVXOwGPoW2%2BaACitKogECJf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwL%2BxcKOSaULNWfT5Uq3AMh2ZDfoRrOGJBrqUVRRa8yJ98Iah3jCJxBGOlLWuAvAq%2BUx%2F8rt2Sb2wqrex1TZ%2Bw8lZ%2Fd4OU0t8oujXGjAx%2BPLDQRzBfbBbANxhINJaicgOWDqL0T9BT2WNt39CEm2bLg73Cow8ij2R4KbunQEQUIaO%2BWiHIZrtgVIf25psy2cX%2Bm8wlbG1K%2BI2R3fCT1AY9A%2Fgh1C7uz21rLlijb2jiRNw%2FdkxC%2FuzITehoCSu1B84OHbv0CTb%2F%2BgPgQZM8tA4FfS4fst%2Bn%2FHae5tZcZ3xKxM5FmiQoFBs38SiIHJZIoAacA7hIEv7pMUA873LbfaJGLQmLf3SZfF1YV1zkqI7UxkBVBQmCGT%2Beh2u2s2LRd5O6xqlkrpoGK8m5z1LysQYC8y8cjqWne6p5kgO1OQa%2BwYwaW5yCzZO7O%2BdH%2BGCFuSBN4nuwp8oY9exjlVSmgG5dYOmhMaj0huAV%2F6KePP96QriLZOvVd%2FZHNeQ%2FqaZ1mzfaw3EAYWdFKQ%2B2UWwzgD7VRCHcmMbaiAuOk6vWBxcGL2xlETqQPFm64HTIJr783CQjoqSeWS6Zn8eniOpcw%2B3Qp4xBEIHZZkgV0NwWr5BOgJ9rC8KrV4BGldtdNOLlo%2FpEQeWR%2FelY8rmJ5sjDfzNDYBjqkAWtD5AVWLbXrsyU8j9qJCnPrVZyI6dCYSIMyZq63ZnJkBlG6OO%2BwV5sVbL6cvNU4Vs54YFfCLMvfuC8KtM8pk7oYO8fSTpVOc%2BmSsA77FSedX0R6kruiocMc3bW%2BngBPEmrxGv5%2Fwn3Z%2Bryfyd%2F4m2W0uRnXO2nNH6Mza2LVTytKSFPO2%2FHZFbL2j5CzUhLbv5Wh%2FPT3A7y2id3yVxclEjYsYkus&X-Amz-Signature=2992ee68c21346a1228623d73404b804d676ba74d1aa3e1a9418880199bc6d1d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







