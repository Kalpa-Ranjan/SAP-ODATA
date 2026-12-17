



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VKJF3PFZ%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T060755Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF19v62J%2BC4A84QdByr4s2JpoFHHB12iEEnof0X56PuvAiEA%2Fy7X%2FGCt86BTWtQWkN4aPaj5O9flvoooBOzeU7IF2YYqiAQIrv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG94ETyAllRCFEuidircAzoKkvLWOzdZlSHhic4uob3Do4eXZj59p3%2FlTl17UDn3QNchdLl1f99jrL2z5Dr%2FOxzeAg6NpOV%2Brj34vw4WAZ5q%2Fi577fDmyar1UqRyLD6Vq12LBrSO3y%2BabOo6EEeGARR3e6vclo%2Bxzn%2BuzelJz8jZClSIx1PZ9mBfuA%2F0QUfQwnv6Jnc1qQEnU7Wznf3opwgtOT8N%2FUmk2Te3ambtuW2TZoieGYjyY0LbvJCobEujX9tewKgREuqHa4ohJ2MrBsf5g5D31ZlrZ8aqwx3cjqiGUjL2whb6sRCApqa5PYbgozOZthD7Lp3mKvh%2FIYIpc6xcjoITPSRwDRbTKF4YyOxFdEhUDOB0SLskA7ijQEivOT%2F60xUQgySVS5cXq5yrV545eRusqX64g8a9vzeOwwyCMo2wG5WJMWBJJ62NTj2gm03canyWsqkwcLuRKcvyCqHPP6FPKW1S5mkQYUv3QB5foMoKLUl38g7KAyT4W422H%2FH8XJHMf61ZxVivZTr%2FW9zwqJhNPnxv%2F4m%2B3ukA14HPfIn7xHoz%2BDyb7n9GvSNaVXeH8pZ%2BIiUwmpqhhtwueuc1B0qc9TEmrQWC1ii8FbhXseZg%2FSZ09EmxMx45QHSkr1acQsroBiBjnsh7MOLyjdkGOqUBAbKS98WeciptZoj4RWty1489PvAoRcPI9vZHO62cIfziEgFeuSG7xDuFj0%2FdCmsiKU7lIZfycXtcjXEJ3cYjk1yIo1rDDlkbgoUtBWYQmJrRlaSqIfSPclz1btwSGOldpdJ1fw%2BjY8V%2B4YfLVMKiBbVAT3veNXzZVs4J0el12%2F4BKmr%2FQCC15z%2BPSZPzTk8CDY5TaBwXg%2B28eyNqE6BrNZWchBEW&X-Amz-Signature=b3ce19c8398f7b633ef0dbcedb1b8a608dfbbaeaa90f9b18ab4f1736006e8b28&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d83628a6d4a21f00&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VKJF3PFZ%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T060755Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF19v62J%2BC4A84QdByr4s2JpoFHHB12iEEnof0X56PuvAiEA%2Fy7X%2FGCt86BTWtQWkN4aPaj5O9flvoooBOzeU7IF2YYqiAQIrv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG94ETyAllRCFEuidircAzoKkvLWOzdZlSHhic4uob3Do4eXZj59p3%2FlTl17UDn3QNchdLl1f99jrL2z5Dr%2FOxzeAg6NpOV%2Brj34vw4WAZ5q%2Fi577fDmyar1UqRyLD6Vq12LBrSO3y%2BabOo6EEeGARR3e6vclo%2Bxzn%2BuzelJz8jZClSIx1PZ9mBfuA%2F0QUfQwnv6Jnc1qQEnU7Wznf3opwgtOT8N%2FUmk2Te3ambtuW2TZoieGYjyY0LbvJCobEujX9tewKgREuqHa4ohJ2MrBsf5g5D31ZlrZ8aqwx3cjqiGUjL2whb6sRCApqa5PYbgozOZthD7Lp3mKvh%2FIYIpc6xcjoITPSRwDRbTKF4YyOxFdEhUDOB0SLskA7ijQEivOT%2F60xUQgySVS5cXq5yrV545eRusqX64g8a9vzeOwwyCMo2wG5WJMWBJJ62NTj2gm03canyWsqkwcLuRKcvyCqHPP6FPKW1S5mkQYUv3QB5foMoKLUl38g7KAyT4W422H%2FH8XJHMf61ZxVivZTr%2FW9zwqJhNPnxv%2F4m%2B3ukA14HPfIn7xHoz%2BDyb7n9GvSNaVXeH8pZ%2BIiUwmpqhhtwueuc1B0qc9TEmrQWC1ii8FbhXseZg%2FSZ09EmxMx45QHSkr1acQsroBiBjnsh7MOLyjdkGOqUBAbKS98WeciptZoj4RWty1489PvAoRcPI9vZHO62cIfziEgFeuSG7xDuFj0%2FdCmsiKU7lIZfycXtcjXEJ3cYjk1yIo1rDDlkbgoUtBWYQmJrRlaSqIfSPclz1btwSGOldpdJ1fw%2BjY8V%2B4YfLVMKiBbVAT3veNXzZVs4J0el12%2F4BKmr%2FQCC15z%2BPSZPzTk8CDY5TaBwXg%2B28eyNqE6BrNZWchBEW&X-Amz-Signature=84d68a4a1fa545b045291e15f551809a407969ab9a3a0a5e66127c041bf7bd49&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0f9748844d9f3c65&x-notion-source=api)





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







