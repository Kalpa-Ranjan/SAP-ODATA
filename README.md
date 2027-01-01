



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QB6FD67R%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T060758Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIQD8F0%2Fpw3Ma%2Fbv9PZ5aQred3cgSw894gB2DbHnV%2BJ3bpwIgBmJEvbiHGPmYGthmdOoxTMIblQnSHkBBnFgc59Jvd54qjgQIFBAAGgw2Mzc0MjMxODM4MDUiDCC88zwZO8NbQoQ7KyrrA8AeJEUB5sGZWgYogyP1%2BG%2F9%2FhDGo3coLwCSjmrzr7HqTYJc%2BDy8Tg88C0BjyxQYIurQppoD9uobsFX4tJaag3ruvTw%2B1GFDm3%2BT5S8DRDuxWyhkvfV4fybmgf2M2ANW4W6iHWDxlSg3r12LtfzZhBm2048gfv4IsbTEdQEigdrvy8O9DGbg7rSXCB5HZNm5tZc8qys1Tfl6Uhy%2FpOt0HAQ5tnxa6VtZo4A4H5uQEffnDKdmLYA52fvObO3G%2F6%2F%2BPCn1uIhwBJnOZQF1y0oXFOQFl2Fi%2F8RyAJSuhsKcCxpZrPQbaaLtBpbMqfmIAHwA7NZoCIuCaYgAvbEXX%2BnbojuPcmWXfMI2%2FRrBOc3Ln0UoxnU8nacBPQUCelHiU%2B%2B%2Btb0hCngAykmOtpkmzvC4HTDJw7u4T8tBMBpbHvCeYwcAJ0IUyFKnzd3KXouXC%2FXXTLYYQDeXQi%2F67wMrJPv%2BltR4YcRg7IsZ48W3UMPyFq30n0ELJwnmVO5Qx0%2BrGDY6YighZXjNOTyilKZROvDFiX9V4mjfDCCxd%2BK%2BfWM2ZmvgIkedSkpEimVc4lxYzDNGuP1UWyL1i%2FHfdDFe8D5bbby5SOLFTn%2Fs4fiT20%2BZqx3SCZgRzCjRcvBotTL8GHUi%2FjnAiqre5JCFzPt3MJ%2FC3NkGOpYBS3jLc4sZu7mwXYug3YP554XYnM71rIAPLor6w9BBAMZRu7WovnrrJ9VjgG60B8c%2BtFjJEjGxafhACVrGh9hrI5S7kbAPVdIHzWkrS6vMk9lCxkZoZdilMZlApDKhSp%2FxnxwBvyH%2BKnaKs%2BqUoOg9V3cTX7lRVnGnWsW0eDitQf%2BSuUIyCbf43yskQnCd%2FTzEXdSu2lQp&X-Amz-Signature=b270fdb4ef41ae4915852eb473852a174f58656b5282f5e36d713b420a3b9e8c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=891d962f596393e9&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QB6FD67R%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T060758Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIQD8F0%2Fpw3Ma%2Fbv9PZ5aQred3cgSw894gB2DbHnV%2BJ3bpwIgBmJEvbiHGPmYGthmdOoxTMIblQnSHkBBnFgc59Jvd54qjgQIFBAAGgw2Mzc0MjMxODM4MDUiDCC88zwZO8NbQoQ7KyrrA8AeJEUB5sGZWgYogyP1%2BG%2F9%2FhDGo3coLwCSjmrzr7HqTYJc%2BDy8Tg88C0BjyxQYIurQppoD9uobsFX4tJaag3ruvTw%2B1GFDm3%2BT5S8DRDuxWyhkvfV4fybmgf2M2ANW4W6iHWDxlSg3r12LtfzZhBm2048gfv4IsbTEdQEigdrvy8O9DGbg7rSXCB5HZNm5tZc8qys1Tfl6Uhy%2FpOt0HAQ5tnxa6VtZo4A4H5uQEffnDKdmLYA52fvObO3G%2F6%2F%2BPCn1uIhwBJnOZQF1y0oXFOQFl2Fi%2F8RyAJSuhsKcCxpZrPQbaaLtBpbMqfmIAHwA7NZoCIuCaYgAvbEXX%2BnbojuPcmWXfMI2%2FRrBOc3Ln0UoxnU8nacBPQUCelHiU%2B%2B%2Btb0hCngAykmOtpkmzvC4HTDJw7u4T8tBMBpbHvCeYwcAJ0IUyFKnzd3KXouXC%2FXXTLYYQDeXQi%2F67wMrJPv%2BltR4YcRg7IsZ48W3UMPyFq30n0ELJwnmVO5Qx0%2BrGDY6YighZXjNOTyilKZROvDFiX9V4mjfDCCxd%2BK%2BfWM2ZmvgIkedSkpEimVc4lxYzDNGuP1UWyL1i%2FHfdDFe8D5bbby5SOLFTn%2Fs4fiT20%2BZqx3SCZgRzCjRcvBotTL8GHUi%2FjnAiqre5JCFzPt3MJ%2FC3NkGOpYBS3jLc4sZu7mwXYug3YP554XYnM71rIAPLor6w9BBAMZRu7WovnrrJ9VjgG60B8c%2BtFjJEjGxafhACVrGh9hrI5S7kbAPVdIHzWkrS6vMk9lCxkZoZdilMZlApDKhSp%2FxnxwBvyH%2BKnaKs%2BqUoOg9V3cTX7lRVnGnWsW0eDitQf%2BSuUIyCbf43yskQnCd%2FTzEXdSu2lQp&X-Amz-Signature=f3f80dc05a71e1ee04acc4358b18baa884e867bc518c30b1729487af2b26de01&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3b1626d056575632&x-notion-source=api)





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







