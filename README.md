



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665HX233OZ%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T180520Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIH6WZdLsPgWYsr5fnCo%2BYXiL0XsdCStmocBW6g%2F0jBIPAiEAwwTpGuR5aMbV0L%2BcObyAZTiZ1%2FXn2%2B7dE4kxYG2w5iYq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDEHOO0%2FdJVQ5ybjxIircA%2Bh1h4uIV%2Fdu3SU%2FApAAZbo4UOBXUfaap2k24miQEqLMh%2BI%2FdPqbExeB6UVvuXVYy5qlU%2Fs1VNqaOnxffrxGx5sD%2B%2FyfJ68H2%2BNHnGUW8PWiGbHnmQSX3f%2FZGKDiygDSeHXX4xXngCjCFh9YatEV2HUgBq3Qv1X%2B7P4XrUD3WwsDV47KHIJQO72eM7nm2Lp%2B3RQZ%2FwD7tZfhp0MFwRWGfnmF7ZUxln7Ong0%2Bb%2B6uM0SE5pizVkC3zDbBrw7ipC%2Fh59Bhj9XGJxQmSR33B0ZvYzSvnHS%2FS2%2FtRnFdKrSgcts%2BS4UZ0bkq%2FPVEvpUop1ElnNklxeJ%2F9si0KyTvKkQ9ajsKDxdHTc7rpcWmT1PloTrwNdF6gGkmlEQJ5V32N3abalfb32hh4KFP9Wt2kxhh5M9I8w%2FlO9Gmbu4YBZxnO%2FpIFu3lCqAXouLKJbN7779qTvotcgbZ3WCXst%2BE3v27UjpPx2CXGE91rb3HLW7l8FPxqoUfJwU2eJDkN59Mn%2FYzY0qD%2BtxWCfhH8PVWEjgu9nqfFdUOIDc0WQ2azsEa8pB7SmVR1KJw4uLDXM8R%2B8vXY8cfw4v0aGksrZa4qeyG1DsPpkXRLSjeAsaiWzyFLjCy6tbcaxB0td5Oyiy%2BMN3QsdgGOqUB65QIVTTP3VhCDAVfRI1RFcI4S0rw4%2FyK%2B1%2F8chX4Q21hTdXxHx6tgK%2Bua9ONE6rh48mfo5PbQjwRi8sLDEvDcYufo1uzf%2Ft2ntVxbDJHaGySVzi4ua3Du4apVlzQdEuipq76On0dSr%2BQnGTvx%2F8Nek%2FvVTZG7JCRoErWXrPVg%2FULfGfmKAkTZZvYGeJsFycW8623r4aVmTGN1HxcELBuvAH3lTWw&X-Amz-Signature=58108c3612a031e23f0ead55e6d3c29df8fe9b3e3c9eb6c1e84e576549ad4722&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665HX233OZ%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T180520Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIH6WZdLsPgWYsr5fnCo%2BYXiL0XsdCStmocBW6g%2F0jBIPAiEAwwTpGuR5aMbV0L%2BcObyAZTiZ1%2FXn2%2B7dE4kxYG2w5iYq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDEHOO0%2FdJVQ5ybjxIircA%2Bh1h4uIV%2Fdu3SU%2FApAAZbo4UOBXUfaap2k24miQEqLMh%2BI%2FdPqbExeB6UVvuXVYy5qlU%2Fs1VNqaOnxffrxGx5sD%2B%2FyfJ68H2%2BNHnGUW8PWiGbHnmQSX3f%2FZGKDiygDSeHXX4xXngCjCFh9YatEV2HUgBq3Qv1X%2B7P4XrUD3WwsDV47KHIJQO72eM7nm2Lp%2B3RQZ%2FwD7tZfhp0MFwRWGfnmF7ZUxln7Ong0%2Bb%2B6uM0SE5pizVkC3zDbBrw7ipC%2Fh59Bhj9XGJxQmSR33B0ZvYzSvnHS%2FS2%2FtRnFdKrSgcts%2BS4UZ0bkq%2FPVEvpUop1ElnNklxeJ%2F9si0KyTvKkQ9ajsKDxdHTc7rpcWmT1PloTrwNdF6gGkmlEQJ5V32N3abalfb32hh4KFP9Wt2kxhh5M9I8w%2FlO9Gmbu4YBZxnO%2FpIFu3lCqAXouLKJbN7779qTvotcgbZ3WCXst%2BE3v27UjpPx2CXGE91rb3HLW7l8FPxqoUfJwU2eJDkN59Mn%2FYzY0qD%2BtxWCfhH8PVWEjgu9nqfFdUOIDc0WQ2azsEa8pB7SmVR1KJw4uLDXM8R%2B8vXY8cfw4v0aGksrZa4qeyG1DsPpkXRLSjeAsaiWzyFLjCy6tbcaxB0td5Oyiy%2BMN3QsdgGOqUB65QIVTTP3VhCDAVfRI1RFcI4S0rw4%2FyK%2B1%2F8chX4Q21hTdXxHx6tgK%2Bua9ONE6rh48mfo5PbQjwRi8sLDEvDcYufo1uzf%2Ft2ntVxbDJHaGySVzi4ua3Du4apVlzQdEuipq76On0dSr%2BQnGTvx%2F8Nek%2FvVTZG7JCRoErWXrPVg%2FULfGfmKAkTZZvYGeJsFycW8623r4aVmTGN1HxcELBuvAH3lTWw&X-Amz-Signature=97f33dad6ce2359a8b01a8a8d65397da335c95299ee0a1c45a239b31146b434d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







