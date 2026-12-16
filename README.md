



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466USFYYJQC%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T120612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHBWYZXJHixgIS1J6PS9r01qaX5%2F0I6HEYzxShx%2BdiJ6AiA5il92hqdq77ByVCcbSElhyGuloP%2BZEGjtM0k618hCDyqIBAic%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2BcbsWsQS%2Ba5iXLiZKtwDDgt2ovP9nrzaY7tWJtX8RPaUL3Z6ilFs%2BH2Da4f5%2FPlCnBdK41dV2Sqrk%2BaHoak1%2BpIPRnfffWFUPGH0WosEc9euiCjrauEMZ1HrELrHSXjnKZM%2BPxwTN0zS7CLWuY%2Bh%2Bq3LoaasJgpCcLhIOGaKmirH%2F3NLJQSK4dg7MFUcDA8XXIkhtVCDLuFcf%2FOi5mmbWiTBvUkvEqjX1t%2FTDLxAQCPqawzfNxixtwAu8FfBul1h4%2FFsjKSmDYdEwcwRlcPZP%2BnjGg4v1Io983puHWhOZMVy00qc84X593zhsIZvCxB%2BcnSeOhO%2B1lKBMFjuVwdfmuj0FyQx%2B9ZYZCsPwix6pZjFm%2FIOTIK6eEaeTQE8fsy7Finhnu7D23jwJ5zTz%2FbpazXhcvJSLJH4hdVR3tZUuhT6Q9G6ZK3Qnkirssi%2FJysOPYegj7iftpbFdgwhvahYyAs9pG6Be61Lecy1u1OBL7mjEiarK8tl2sC%2F%2FUQsu8ou0kqarnoFGPdfgrFvCJw3plNAwRYM7Yoy74CKvfvxHb8XXSCwpBvQI%2F5kMQDj1T%2BhuIgnJqM9MjmgY%2FsqXirXJUQ2sZC4UxCNJ3zpXyp3LtqJy5aZQaQ43w5cTAftTmO2sgSLuUuB4agVMjYw8t6J2QY6pgHNJvAD5Rznn%2FEYXk0v02%2FVvP%2B5hAMH7C5kbokgzbeMAigDC%2BGdzuw2ZKerOKbOVK21tOckCRD42qrahuq4ybFkAmSG63liN6Wsi3w0fkJjE44uTiR%2BVFp%2FTwsUl4e96%2FSkpS%2B3qGEH29XN8DBNisUwCaBIRYCCfYMEqH%2Bat7RlEaWLW19c6U4xNlnSJ4QgRUyPrWBIbOZuTRFuWNsJU3OoJvLx4I4P&X-Amz-Signature=9024a046c036d7268f4f7e81e9d295f7fe905b8f47b222a9b373d0b48b49a45d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7b9ca05d410ef721&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466USFYYJQC%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T120612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHBWYZXJHixgIS1J6PS9r01qaX5%2F0I6HEYzxShx%2BdiJ6AiA5il92hqdq77ByVCcbSElhyGuloP%2BZEGjtM0k618hCDyqIBAic%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2BcbsWsQS%2Ba5iXLiZKtwDDgt2ovP9nrzaY7tWJtX8RPaUL3Z6ilFs%2BH2Da4f5%2FPlCnBdK41dV2Sqrk%2BaHoak1%2BpIPRnfffWFUPGH0WosEc9euiCjrauEMZ1HrELrHSXjnKZM%2BPxwTN0zS7CLWuY%2Bh%2Bq3LoaasJgpCcLhIOGaKmirH%2F3NLJQSK4dg7MFUcDA8XXIkhtVCDLuFcf%2FOi5mmbWiTBvUkvEqjX1t%2FTDLxAQCPqawzfNxixtwAu8FfBul1h4%2FFsjKSmDYdEwcwRlcPZP%2BnjGg4v1Io983puHWhOZMVy00qc84X593zhsIZvCxB%2BcnSeOhO%2B1lKBMFjuVwdfmuj0FyQx%2B9ZYZCsPwix6pZjFm%2FIOTIK6eEaeTQE8fsy7Finhnu7D23jwJ5zTz%2FbpazXhcvJSLJH4hdVR3tZUuhT6Q9G6ZK3Qnkirssi%2FJysOPYegj7iftpbFdgwhvahYyAs9pG6Be61Lecy1u1OBL7mjEiarK8tl2sC%2F%2FUQsu8ou0kqarnoFGPdfgrFvCJw3plNAwRYM7Yoy74CKvfvxHb8XXSCwpBvQI%2F5kMQDj1T%2BhuIgnJqM9MjmgY%2FsqXirXJUQ2sZC4UxCNJ3zpXyp3LtqJy5aZQaQ43w5cTAftTmO2sgSLuUuB4agVMjYw8t6J2QY6pgHNJvAD5Rznn%2FEYXk0v02%2FVvP%2B5hAMH7C5kbokgzbeMAigDC%2BGdzuw2ZKerOKbOVK21tOckCRD42qrahuq4ybFkAmSG63liN6Wsi3w0fkJjE44uTiR%2BVFp%2FTwsUl4e96%2FSkpS%2B3qGEH29XN8DBNisUwCaBIRYCCfYMEqH%2Bat7RlEaWLW19c6U4xNlnSJ4QgRUyPrWBIbOZuTRFuWNsJU3OoJvLx4I4P&X-Amz-Signature=3e8784877bf43ba76084f2c062b0b19751e05b1d68c71a030fb8f52b900a01a4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=242e58db95ea3ce7&x-notion-source=api)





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







