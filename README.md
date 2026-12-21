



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UJSKTWSJ%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T001233Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEAaCXVzLXdlc3QtMiJHMEUCIFrr9y32HTqEkFPd5p1Q6TZ6CwxH3ug5fLcIM%2FzsHfAiAiEA33XhA3QHctD3YrEk3fvyNrmuOiOc3CxM4%2BMqRcaFWvQqjgQICRAAGgw2Mzc0MjMxODM4MDUiDEXHewalcTvS%2BVWHkCrrA%2BjNB6pYeN7RJFeuHdggXMu%2FkYqMhq69Pgy8NIquhn3OlkWl2bh%2B7BUFbWWPncjIjswdbDYey7TW7RCTCIIfhuHMXZA%2F7aWkPWIuwfPiniP3Re8Ten12ObMzkSQ8qR1sD%2BKSnHoONtamva12rG8jZFAaXRohcXULHodznsWNYQoITzgs3oHVPj1J%2FuEBSjyrWx9fvCu2bkL8sQjP6u%2F1T572QBt%2BjiWUl6TEZnhlyYY1TYC1%2B57RzfA0mHAnIl81Ou9UyzASWsTdlIcZpKv7EQ5zl%2FkJe%2FNYXVB7wc7bt2qMHzgrYuApfxowoeySCqWlGSMN0usFNlC10RB34HIcbdvJx8lRW9X1Khzqjd9Pw18RVXkS7ZhXHVAYQO%2Fs4nyA0pWjkkSTTM5XlX9L0Y0M6g7K7W20gtBJzXE1PFUuYCp3W2eoJVh7T1%2FKYNMKQBaDMSIdRWtY6OLG0mHqce1KjvHXC%2F9Xm2AvXqnco2ZU743TgX%2F6ofJ%2FJMoRuFTpykffh0cnRMv4%2FI4M2T7P19yB0C5AvJVG21dYn4e1UBuyjVNrWeNgFfwkNCViVwA6mUv15cdkGehphoaFsE21f5tR6Y1tAlrWqToZHtAtrhF%2B%2BbPs%2FpRhhKKySFE9SIjT6N2Gzs09l9gsGaG1RFOAMP7GodkGOpYB5TL0Jmd%2BFaQfg7NtBejnjynDILZCJqqsf0sQdjgRJnGFKbnXK2V3ztYf%2BVIlZ9KJ8c%2BqhC2O46cyVm9%2B7K8TTCnaGoWO5JkdGpfplE29QVDVU9VFqTjl2u9wyBDGwvUng9zi4CCoAjWECVEycmqnlPgwSk17lxTE7k2IyiZ0%2FJQXOBf%2BjXIyIYheSyosLIacvfTXwBkp&X-Amz-Signature=de4a7fe265daad601b01ad107bf0138541769b69b8eab423abc4b0f98e763194&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1b55b4ce920b877d&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UJSKTWSJ%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T001234Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEAaCXVzLXdlc3QtMiJHMEUCIFrr9y32HTqEkFPd5p1Q6TZ6CwxH3ug5fLcIM%2FzsHfAiAiEA33XhA3QHctD3YrEk3fvyNrmuOiOc3CxM4%2BMqRcaFWvQqjgQICRAAGgw2Mzc0MjMxODM4MDUiDEXHewalcTvS%2BVWHkCrrA%2BjNB6pYeN7RJFeuHdggXMu%2FkYqMhq69Pgy8NIquhn3OlkWl2bh%2B7BUFbWWPncjIjswdbDYey7TW7RCTCIIfhuHMXZA%2F7aWkPWIuwfPiniP3Re8Ten12ObMzkSQ8qR1sD%2BKSnHoONtamva12rG8jZFAaXRohcXULHodznsWNYQoITzgs3oHVPj1J%2FuEBSjyrWx9fvCu2bkL8sQjP6u%2F1T572QBt%2BjiWUl6TEZnhlyYY1TYC1%2B57RzfA0mHAnIl81Ou9UyzASWsTdlIcZpKv7EQ5zl%2FkJe%2FNYXVB7wc7bt2qMHzgrYuApfxowoeySCqWlGSMN0usFNlC10RB34HIcbdvJx8lRW9X1Khzqjd9Pw18RVXkS7ZhXHVAYQO%2Fs4nyA0pWjkkSTTM5XlX9L0Y0M6g7K7W20gtBJzXE1PFUuYCp3W2eoJVh7T1%2FKYNMKQBaDMSIdRWtY6OLG0mHqce1KjvHXC%2F9Xm2AvXqnco2ZU743TgX%2F6ofJ%2FJMoRuFTpykffh0cnRMv4%2FI4M2T7P19yB0C5AvJVG21dYn4e1UBuyjVNrWeNgFfwkNCViVwA6mUv15cdkGehphoaFsE21f5tR6Y1tAlrWqToZHtAtrhF%2B%2BbPs%2FpRhhKKySFE9SIjT6N2Gzs09l9gsGaG1RFOAMP7GodkGOpYB5TL0Jmd%2BFaQfg7NtBejnjynDILZCJqqsf0sQdjgRJnGFKbnXK2V3ztYf%2BVIlZ9KJ8c%2BqhC2O46cyVm9%2B7K8TTCnaGoWO5JkdGpfplE29QVDVU9VFqTjl2u9wyBDGwvUng9zi4CCoAjWECVEycmqnlPgwSk17lxTE7k2IyiZ0%2FJQXOBf%2BjXIyIYheSyosLIacvfTXwBkp&X-Amz-Signature=bcdcd2067741a43efa5e3acc27293ad3116ddca841d14774ba19a4c556952ee6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bb2099b8f8696ee1&x-notion-source=api)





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







