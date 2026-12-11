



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662FD6V3RD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T120749Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCIQDMCtMUuF1%2BBE6vlN6Unc7MgTzaS5XtLI%2FlEKyGXItCgAIgFCpjkJIxnzqkXKtm68BMQVGg55nsJkX0tVLuEKvSpP0q%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDDEP2BuLju%2BmEQWcUircA1X1PhFZwS5B7D%2BuIHwu2L0lO97P5XonsrHqd6uGgqVdE4JF1xFhoMJeSGrFWvIm8yzeEyosGKOiUoESbSUbK7ZRocZ1P7%2Bzo5XJVLyH6x9H6NH5GagF2FZl5olZR6d8OCtPiedR%2Bo71ymsEOP0jh1OtemMKNS4S1aBGLlLsVMTpFS5FbLyZBePEMOTdaZY3V46KJaXav7xN2dF025AnQ19ZTQSUhHp7%2B4QueYJLI4aZVx5gUsZfl4sreJaRVcWY%2FdF3r3hLe7c1%2F5IqAuzpBPsEmoU%2BNV3sSpOkJGKG2dDcIi1sFR5iw87%2FsQGUjnfwxMhtQNIPbaUq7REurdIeWIRohu%2Flog9KfhC3Ft6hlUSv%2BWT%2FnoWYl1UpaB9K1FDXiomaifqoGpS3wxzHncA5hX70%2Bx699ddY9G0cJOJfN3xMNe04I0nOJuep4Ojm3YgO8FS1dx8uJgTCgb8bZ8CUp2NoUOX0n5zpMiZbh5Ee%2BwMDVPfmScdQNLN27K3AmM77fWPEMO%2FulEi%2B0GP5M6Al5YqyCPye7VrOsurARfizPvBPXfqGwI%2FiDsC7LDoMYQEvtSpM1CioAGRkKnCxGKhZDncdFmVBkJqx6mhO6vW6TvLjjWM6JdoCFrE1LwCuMLTE79gGOqUBLdPs0R1UJKH5tlxRaFhLW69fkFSd8dwRnqSAsO2XA3eWu3k%2FWDRvllRIRg%2BMM6NK5qx2yBkH1jJtW%2Fyy%2BTdDMLc3vYpGpFZtjEYjyKP%2BC8UjDAhesOLnLPQT9vNOD2UOVsqvqZkK%2Fuca8fjUj4UAm1vGhwgqvMMH4hlmv1TYetddRK4lRP3VtOQuofm83Y%2FODdu5IaJox7V2l%2BIPdBpKy3eXzp7a&X-Amz-Signature=7ba9e696f45a53d9173ebd4b34cac19388c6aef762fb49dffebd3bbdf158cf3f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8172fe6d98b007b7&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662FD6V3RD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T120749Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCIQDMCtMUuF1%2BBE6vlN6Unc7MgTzaS5XtLI%2FlEKyGXItCgAIgFCpjkJIxnzqkXKtm68BMQVGg55nsJkX0tVLuEKvSpP0q%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDDEP2BuLju%2BmEQWcUircA1X1PhFZwS5B7D%2BuIHwu2L0lO97P5XonsrHqd6uGgqVdE4JF1xFhoMJeSGrFWvIm8yzeEyosGKOiUoESbSUbK7ZRocZ1P7%2Bzo5XJVLyH6x9H6NH5GagF2FZl5olZR6d8OCtPiedR%2Bo71ymsEOP0jh1OtemMKNS4S1aBGLlLsVMTpFS5FbLyZBePEMOTdaZY3V46KJaXav7xN2dF025AnQ19ZTQSUhHp7%2B4QueYJLI4aZVx5gUsZfl4sreJaRVcWY%2FdF3r3hLe7c1%2F5IqAuzpBPsEmoU%2BNV3sSpOkJGKG2dDcIi1sFR5iw87%2FsQGUjnfwxMhtQNIPbaUq7REurdIeWIRohu%2Flog9KfhC3Ft6hlUSv%2BWT%2FnoWYl1UpaB9K1FDXiomaifqoGpS3wxzHncA5hX70%2Bx699ddY9G0cJOJfN3xMNe04I0nOJuep4Ojm3YgO8FS1dx8uJgTCgb8bZ8CUp2NoUOX0n5zpMiZbh5Ee%2BwMDVPfmScdQNLN27K3AmM77fWPEMO%2FulEi%2B0GP5M6Al5YqyCPye7VrOsurARfizPvBPXfqGwI%2FiDsC7LDoMYQEvtSpM1CioAGRkKnCxGKhZDncdFmVBkJqx6mhO6vW6TvLjjWM6JdoCFrE1LwCuMLTE79gGOqUBLdPs0R1UJKH5tlxRaFhLW69fkFSd8dwRnqSAsO2XA3eWu3k%2FWDRvllRIRg%2BMM6NK5qx2yBkH1jJtW%2Fyy%2BTdDMLc3vYpGpFZtjEYjyKP%2BC8UjDAhesOLnLPQT9vNOD2UOVsqvqZkK%2Fuca8fjUj4UAm1vGhwgqvMMH4hlmv1TYetddRK4lRP3VtOQuofm83Y%2FODdu5IaJox7V2l%2BIPdBpKy3eXzp7a&X-Amz-Signature=ead2412cca187a99674cc304666c3884544dd7932aefc83be0506d7a07e3101c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9de44d1c0636ed20&x-notion-source=api)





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







