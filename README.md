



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666ENLMVDY%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T120536Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIC6%2FXo3mNHgeiBTzy95VH6L0K1fMI2QSyxvuYWEOhfkKAiAuXA19aIchzFZI1X9FCzKJGchqqPRVUjtY6rvAb62xtyqXBAj5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM9e%2Fy2pQW4PjIeVZsKusD%2FKNq142Go9AhMK7nL2oMX%2FJlLvyQtcOfYCAGNAGOeWNo6j1v%2BBiGRpb8PDKw54PS0VeMPq79NV44Hz%2FZyknjiljStXS1NWyL1F9Fg4uklOc38n6enZ8DBVdnRH0oibAkF4CkZB%2Bb%2FtpqR3mfK5oBV4bHV%2FgsqNPUdKA3zLjjwgQLC6soFO2AjnCYpQw4pOrPwqO8WkxTkLgD%2FHSVmgm7Etx2NNGFxnbi33%2FQ5WAW16y4aoDgCnL7b2YPFUgvZyK9694g8RmWDnthYlUpELVLzbyFg2EUWkAozBX58PSkPdfwZsR3bBHvxIJG96pQbyyQm%2B5WEBGk1cjZ8ULBoojOXmnaAtQoTZYXkj%2BdifLzrUKPY%2FUDrD2DOTx9wAsz6ha3mBeac5aESz9hdUlkwF5a2H%2FOolFIBxdaPd6%2FZXhFv3%2F%2F9yEf43ab9SxLp1eAXBdVsJc4%2FX5cSSbXV%2B6qGDh4CxBFwKGUzOPtyz%2FwVBGnuppH8b21KaM0epprYE8ds2oICwr4tR6vITBI%2B2R1wPkJpUUYOCFxbK5YxNhI%2FK%2FF%2FFRzYsvnA4OSj%2BF0C01X0g6LGQFs%2Fi7lAKT5cVE233dWnf32BQAz%2FIN0N3ocnhon3HiRpDfBz1CI8Tim78Qrsf33kvmwVUT02Rf%2BSlUwi4ye2QY6lwEp6eDSw9swVLbIqCLLsjb4IGep9VOZnNJQvUGGcEUOBdo40NCJz4od12tthw64OqJSn6AcD9%2BCE8ha1Avb1GVnHMrYagoQvXiZVQYZ%2F8TQTi2pkYhPB37Uu0scO%2B2hWqZAcDRu%2B%2Bod1B7E2BKaAGr49wDSBm%2FiBY6ExRGrcNpJ8F0WY%2FcJjSbd0gWLn4cAsYTdVkFLZmwA&X-Amz-Signature=ea586a653c89e363d0c44701484337bc2ac8b48a13f4bc91809cf88e33604142&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=522f9bd15626cced&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666ENLMVDY%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T120536Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIC6%2FXo3mNHgeiBTzy95VH6L0K1fMI2QSyxvuYWEOhfkKAiAuXA19aIchzFZI1X9FCzKJGchqqPRVUjtY6rvAb62xtyqXBAj5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM9e%2Fy2pQW4PjIeVZsKusD%2FKNq142Go9AhMK7nL2oMX%2FJlLvyQtcOfYCAGNAGOeWNo6j1v%2BBiGRpb8PDKw54PS0VeMPq79NV44Hz%2FZyknjiljStXS1NWyL1F9Fg4uklOc38n6enZ8DBVdnRH0oibAkF4CkZB%2Bb%2FtpqR3mfK5oBV4bHV%2FgsqNPUdKA3zLjjwgQLC6soFO2AjnCYpQw4pOrPwqO8WkxTkLgD%2FHSVmgm7Etx2NNGFxnbi33%2FQ5WAW16y4aoDgCnL7b2YPFUgvZyK9694g8RmWDnthYlUpELVLzbyFg2EUWkAozBX58PSkPdfwZsR3bBHvxIJG96pQbyyQm%2B5WEBGk1cjZ8ULBoojOXmnaAtQoTZYXkj%2BdifLzrUKPY%2FUDrD2DOTx9wAsz6ha3mBeac5aESz9hdUlkwF5a2H%2FOolFIBxdaPd6%2FZXhFv3%2F%2F9yEf43ab9SxLp1eAXBdVsJc4%2FX5cSSbXV%2B6qGDh4CxBFwKGUzOPtyz%2FwVBGnuppH8b21KaM0epprYE8ds2oICwr4tR6vITBI%2B2R1wPkJpUUYOCFxbK5YxNhI%2FK%2FF%2FFRzYsvnA4OSj%2BF0C01X0g6LGQFs%2Fi7lAKT5cVE233dWnf32BQAz%2FIN0N3ocnhon3HiRpDfBz1CI8Tim78Qrsf33kvmwVUT02Rf%2BSlUwi4ye2QY6lwEp6eDSw9swVLbIqCLLsjb4IGep9VOZnNJQvUGGcEUOBdo40NCJz4od12tthw64OqJSn6AcD9%2BCE8ha1Avb1GVnHMrYagoQvXiZVQYZ%2F8TQTi2pkYhPB37Uu0scO%2B2hWqZAcDRu%2B%2Bod1B7E2BKaAGr49wDSBm%2FiBY6ExRGrcNpJ8F0WY%2FcJjSbd0gWLn4cAsYTdVkFLZmwA&X-Amz-Signature=bc2b3d24f9daed82d8f62c5769414e4b2a1a237439b9d9f4368dff0b5c2826e6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=274da33b497e5a1d&x-notion-source=api)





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







