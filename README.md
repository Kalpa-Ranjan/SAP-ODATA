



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZU5FC6A5%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T001504Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE8aCXVzLXdlc3QtMiJIMEYCIQDp6tycL96mmtjgArCTssUJpsL85KBxoPsqYBV3rsscHQIhALJF%2FQyTLn2aqxdZIUUi%2BHodA1H27vVZ5hrNjIsZJh07Kv8DCBgQABoMNjM3NDIzMTgzODA1Igwd5juxXZ3RPJlziHoq3ANy3z%2F2IOjcLhabYBWY8uHuwCayIPeEyN65wgpybi8FiJIMFsK0miNWWuzeUNx0JMWhAQ2pq0dL6f2ug2a2oYaE5DeGrw3ghWqcKPfFMdLKdyunskv7MnujnT6EfDrmpHGlCURe%2BTsdIlfSqf8Rh7AWCXMXmkWEfbkEgugOc8hI%2B%2FXRqIR44l%2B3bzcVliCGRQIGzg62DuTT323VllAGyxIAhY1eDassSReIaMA6w1%2BuEu3Qj70GnS5bfskn8Gpk2%2FzkCrtHkyxCd1QA6xAiqwDZowkx9MKh1a0Ff%2FxGQK9pjFbQButwjGVpDcgMPlSZrhwfvHH6P%2F%2FmWQ9IkYZTCD3hhGU08YKvAFM2KLlUZFppMW%2F7yzi56C38Ie%2FE4DWN2S65Xs%2BWfwkzIApvuZytG5rgyC%2BEFnb4d2PUBlNvzTVN3O1pD3ZffjkuEAIYAlg85Pek7pRQkN8DNJ%2Fo5GZUUGrGnwAQHCrZiAjwBCqvPW%2BNT2afQHo1jm9vw4kbWJEg0vFp1c5ZWCis5NLWNSef%2FV8ttQAFiWovoaypBNe3GpUD1t722%2BnMs0J1%2BORxmz2pCQV9bEWOCF09z4Zj3oarqc6aZT7MfI%2FuaPWHiyTViW4D4nwpas4QyxWmwpdoPzCC3%2BzYBjqkAY6erf3cKncXoheRZfFbjD7onYFZQBEuPLw7ms5tYzdD742A%2F%2Bi0Pl9pwWIn%2FeEDfhpRrQz6CtOOWtsZZYOQbrOokXjYbISpAUjt6yYU9VjCwgOYgvCi5hh6OyFXBV1T3isO2vVG%2Bje%2BJ84%2FSDfFpKeTP8npoFsAfURSeg7P3TMg0ATn6oe8q5rArYQxUlPfCduzpTm1jf8MKfQrx46gksoQulfH&X-Amz-Signature=9e318ea8fb54f4818799983944a9d1ec199e3edd77bc3bdbd2aed32ed4553b34&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZU5FC6A5%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T001504Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE8aCXVzLXdlc3QtMiJIMEYCIQDp6tycL96mmtjgArCTssUJpsL85KBxoPsqYBV3rsscHQIhALJF%2FQyTLn2aqxdZIUUi%2BHodA1H27vVZ5hrNjIsZJh07Kv8DCBgQABoMNjM3NDIzMTgzODA1Igwd5juxXZ3RPJlziHoq3ANy3z%2F2IOjcLhabYBWY8uHuwCayIPeEyN65wgpybi8FiJIMFsK0miNWWuzeUNx0JMWhAQ2pq0dL6f2ug2a2oYaE5DeGrw3ghWqcKPfFMdLKdyunskv7MnujnT6EfDrmpHGlCURe%2BTsdIlfSqf8Rh7AWCXMXmkWEfbkEgugOc8hI%2B%2FXRqIR44l%2B3bzcVliCGRQIGzg62DuTT323VllAGyxIAhY1eDassSReIaMA6w1%2BuEu3Qj70GnS5bfskn8Gpk2%2FzkCrtHkyxCd1QA6xAiqwDZowkx9MKh1a0Ff%2FxGQK9pjFbQButwjGVpDcgMPlSZrhwfvHH6P%2F%2FmWQ9IkYZTCD3hhGU08YKvAFM2KLlUZFppMW%2F7yzi56C38Ie%2FE4DWN2S65Xs%2BWfwkzIApvuZytG5rgyC%2BEFnb4d2PUBlNvzTVN3O1pD3ZffjkuEAIYAlg85Pek7pRQkN8DNJ%2Fo5GZUUGrGnwAQHCrZiAjwBCqvPW%2BNT2afQHo1jm9vw4kbWJEg0vFp1c5ZWCis5NLWNSef%2FV8ttQAFiWovoaypBNe3GpUD1t722%2BnMs0J1%2BORxmz2pCQV9bEWOCF09z4Zj3oarqc6aZT7MfI%2FuaPWHiyTViW4D4nwpas4QyxWmwpdoPzCC3%2BzYBjqkAY6erf3cKncXoheRZfFbjD7onYFZQBEuPLw7ms5tYzdD742A%2F%2Bi0Pl9pwWIn%2FeEDfhpRrQz6CtOOWtsZZYOQbrOokXjYbISpAUjt6yYU9VjCwgOYgvCi5hh6OyFXBV1T3isO2vVG%2Bje%2BJ84%2FSDfFpKeTP8npoFsAfURSeg7P3TMg0ATn6oe8q5rArYQxUlPfCduzpTm1jf8MKfQrx46gksoQulfH&X-Amz-Signature=20a7bdd5de8dc7f5f948c8138f1e1d8453beab2392cb3411c2f810b99d52f832&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







