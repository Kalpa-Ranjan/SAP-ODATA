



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SLKYWJTJ%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T120605Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJGMEQCIAvlbi9RUph7sGqZyKGcJ3olMHro3sfggZuh0FJt%2BmecAiBtryIOLo5LVeSK8kBYzTINfTgEczq2ur57O%2BN%2BQcGbTiqOBAgUEAAaDDYzNzQyMzE4MzgwNSIMl0cw72ne%2Bi16SKbkKusDSon0pQ%2BWNJaw5v7xOwUPtLxBS%2FRXrfL6lprHf%2FYw1fbAHenXQ64MA2yCkoSQ5Fhakbk%2FQUy6vhotanUyOZvoKT%2FuJwBtsjtw9R%2FfQ920X6bEGQElRIcpZw9WI1qLtrTCNewRjHS22c60AgoiAVTKUjzXfWMXtJHxJh8ZBKxr1lLY2tOekAknCSw8%2BZocydseSgu7aYuLVEiaJuajYKZ71O8AGCH0b%2Bz1yf2KdRRRmGYjgUaIqpusXHm9nfu2k2l%2BrutJlVHjZFFZ%2Fh6c2%2Bd7cd%2BVL5BDe3VBUFdK7fZxkxSC%2FtG15BaaDqWRNVcAW0mIfYQta087LZhOOEOyc4mWrHhdpNjCAlRNKJLzZfcO%2FafI%2B1a8ygZ8tpuFi04FHTaoFxkE7FonfUwzESPtUwUhOZCmf6huPXCdqEcPoq%2FR5prcsNCC55LibvF33KRb3navd%2BuuQHG160PVF29rGrMiHlqmSHrt2TVCaaj1qQf6a3%2FvyAOd5EmGI138gsISOKQOczw7TXJVcRCHqqh2Y1OPmQSoumguo5zuFKCLJ1fqPFo%2Bc4sIubmevfZDmWX%2BNPIfHTr90g4dhPWdSrlbBhz0xcrA1HTyd2K1C6BYOKH%2BcrSNXzQPZ%2B%2B0RI%2B9wSdrLiC0VlvrBFb4XRMpDmcw5KSk2QY6lwHu3NOZiDqtTRDZU8JcxvLMdWHG8IbOT47qMRVVsc0bZ46NOmZw9Mxi6V3XqIgT3LTavUSQVZn1YOeMlOSGhimiViNiiLmH1%2FEcNakrvdr6OMTho7HT%2F5qnx5DpCypaDKW6sMKjRaO7jC39bxpM%2BdLi%2FrqvsXoHw4sPiva44YTrKIn5aZ7INnahIRF6askW1dn10GKEau6F&X-Amz-Signature=d97da0325653adeb594ab345d8d7e11f3e9407d10cb688ff592094c1dcf99212&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cc3505b5bfcd0600&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SLKYWJTJ%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T120605Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJGMEQCIAvlbi9RUph7sGqZyKGcJ3olMHro3sfggZuh0FJt%2BmecAiBtryIOLo5LVeSK8kBYzTINfTgEczq2ur57O%2BN%2BQcGbTiqOBAgUEAAaDDYzNzQyMzE4MzgwNSIMl0cw72ne%2Bi16SKbkKusDSon0pQ%2BWNJaw5v7xOwUPtLxBS%2FRXrfL6lprHf%2FYw1fbAHenXQ64MA2yCkoSQ5Fhakbk%2FQUy6vhotanUyOZvoKT%2FuJwBtsjtw9R%2FfQ920X6bEGQElRIcpZw9WI1qLtrTCNewRjHS22c60AgoiAVTKUjzXfWMXtJHxJh8ZBKxr1lLY2tOekAknCSw8%2BZocydseSgu7aYuLVEiaJuajYKZ71O8AGCH0b%2Bz1yf2KdRRRmGYjgUaIqpusXHm9nfu2k2l%2BrutJlVHjZFFZ%2Fh6c2%2Bd7cd%2BVL5BDe3VBUFdK7fZxkxSC%2FtG15BaaDqWRNVcAW0mIfYQta087LZhOOEOyc4mWrHhdpNjCAlRNKJLzZfcO%2FafI%2B1a8ygZ8tpuFi04FHTaoFxkE7FonfUwzESPtUwUhOZCmf6huPXCdqEcPoq%2FR5prcsNCC55LibvF33KRb3navd%2BuuQHG160PVF29rGrMiHlqmSHrt2TVCaaj1qQf6a3%2FvyAOd5EmGI138gsISOKQOczw7TXJVcRCHqqh2Y1OPmQSoumguo5zuFKCLJ1fqPFo%2Bc4sIubmevfZDmWX%2BNPIfHTr90g4dhPWdSrlbBhz0xcrA1HTyd2K1C6BYOKH%2BcrSNXzQPZ%2B%2B0RI%2B9wSdrLiC0VlvrBFb4XRMpDmcw5KSk2QY6lwHu3NOZiDqtTRDZU8JcxvLMdWHG8IbOT47qMRVVsc0bZ46NOmZw9Mxi6V3XqIgT3LTavUSQVZn1YOeMlOSGhimiViNiiLmH1%2FEcNakrvdr6OMTho7HT%2F5qnx5DpCypaDKW6sMKjRaO7jC39bxpM%2BdLi%2FrqvsXoHw4sPiva44YTrKIn5aZ7INnahIRF6askW1dn10GKEau6F&X-Amz-Signature=5726439b6b01ab14f4b73f9cdb482e8f5e5f5066154eeee546afca80f84e5328&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=260884469cd70218&x-notion-source=api)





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







