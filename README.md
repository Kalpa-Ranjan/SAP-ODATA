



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664LSQF6V6%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T061048Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCONphoTgTN5EOMy59oooxkET8YRsUNa1VLIqd0ZttFigIgdZ3xz7caXdDVuiI1SYCttsr4ZKaiebCS2H%2BORT4K1DAqlwQIsv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF8BQ7HFUxiaezyEmSrrAynCvweoOM7PaezNEkt0Fy1OPiK1Pd3CoRNNW4hkw7NrsQ6cL6wlHAkxnR%2F2BjJwXcbTGcZEVzCI4Gi6RgKLFPr%2F0haMdgtAZ3a%2BSB6E%2Bwdd7oIUpVzDKnIr5j21EzRU1w%2B%2FeBUrrJws8UHR5D3IngjG2SVZAOitAA1uiWvpTcICCHDKFwY8EUMlKtuLsPBIjViAgy3kWbRezZSDXqUUZbIB%2F82%2BHuibRAYwDtcmME5b6VLMyntSXAYrVVUNYinu%2BeZzkAR8U9VYP240BRQjP92Wen%2Ba9Fc%2Fcntme4db%2FbRrUmUdrIOkpT%2B4VIVDXJtR9aRZJSO7WdooTi9eVTbOKYa4bvRs9c1aahIAKqKsqccdw1t0SmwRx1z4HBe4lu2ixcGkOiffndXrjXhLvc58ikx5YX0RkZIN4fgIsf%2BpEo4ph%2F2XfYLsj%2FCPyl9R9MZ4wBkb0kNw5m6uBb7KBvsMq9eXyfRMHPCgcirW7pTTWQO%2F%2BYRvVCXjRZfdJcdfp4QmmGeDp%2FzujDa%2BUQRkWL45TVkucbgdZG73G8nA2WneL%2BL%2BDcBP%2Fqx5YZFPmQKgV3FUGG8aza9dyi0AA2q8TmsOcL0LTX8%2FjywWMpWubiOhXELysGv1iZFXXKbEsZJeBvhUTrNENnCFDWdxrCC%2BMNz2xtkGOpYBM%2Bc2js29roaBi7FLfNzy73dmW2zUw%2FBd4qUg2YalkJbAnrEiDjqsRQjvWVtiGCErpd3XWLRDJpvcIblqSbBb71ibuglgczlkjatsU0tyi0HiT%2FAfnIe8sM8elmT3ZiFxzeZ050f2gpOE6O%2BA52kID9lsSTsNSqU9WR7fzWUqfLKKHoHQm6eui7drWgzlv95l420dFZHd&X-Amz-Signature=5ccaf4f5e9bb2f59e483521d9f76c72a6e3a43844d0d815984936eb2f8242df9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2db74dd113e3a328&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664LSQF6V6%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T061048Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCONphoTgTN5EOMy59oooxkET8YRsUNa1VLIqd0ZttFigIgdZ3xz7caXdDVuiI1SYCttsr4ZKaiebCS2H%2BORT4K1DAqlwQIsv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF8BQ7HFUxiaezyEmSrrAynCvweoOM7PaezNEkt0Fy1OPiK1Pd3CoRNNW4hkw7NrsQ6cL6wlHAkxnR%2F2BjJwXcbTGcZEVzCI4Gi6RgKLFPr%2F0haMdgtAZ3a%2BSB6E%2Bwdd7oIUpVzDKnIr5j21EzRU1w%2B%2FeBUrrJws8UHR5D3IngjG2SVZAOitAA1uiWvpTcICCHDKFwY8EUMlKtuLsPBIjViAgy3kWbRezZSDXqUUZbIB%2F82%2BHuibRAYwDtcmME5b6VLMyntSXAYrVVUNYinu%2BeZzkAR8U9VYP240BRQjP92Wen%2Ba9Fc%2Fcntme4db%2FbRrUmUdrIOkpT%2B4VIVDXJtR9aRZJSO7WdooTi9eVTbOKYa4bvRs9c1aahIAKqKsqccdw1t0SmwRx1z4HBe4lu2ixcGkOiffndXrjXhLvc58ikx5YX0RkZIN4fgIsf%2BpEo4ph%2F2XfYLsj%2FCPyl9R9MZ4wBkb0kNw5m6uBb7KBvsMq9eXyfRMHPCgcirW7pTTWQO%2F%2BYRvVCXjRZfdJcdfp4QmmGeDp%2FzujDa%2BUQRkWL45TVkucbgdZG73G8nA2WneL%2BL%2BDcBP%2Fqx5YZFPmQKgV3FUGG8aza9dyi0AA2q8TmsOcL0LTX8%2FjywWMpWubiOhXELysGv1iZFXXKbEsZJeBvhUTrNENnCFDWdxrCC%2BMNz2xtkGOpYBM%2Bc2js29roaBi7FLfNzy73dmW2zUw%2FBd4qUg2YalkJbAnrEiDjqsRQjvWVtiGCErpd3XWLRDJpvcIblqSbBb71ibuglgczlkjatsU0tyi0HiT%2FAfnIe8sM8elmT3ZiFxzeZ050f2gpOE6O%2BA52kID9lsSTsNSqU9WR7fzWUqfLKKHoHQm6eui7drWgzlv95l420dFZHd&X-Amz-Signature=73d22ce4759952153ec63dc70efb54255084dbd8565f10ea7c832267a184dc82&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=565de0e65d1f1d0e&x-notion-source=api)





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







