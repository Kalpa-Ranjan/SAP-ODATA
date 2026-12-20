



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YFZK52YR%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T001130Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECcaCXVzLXdlc3QtMiJHMEUCIQD%2FiT5Opml299mC2oafS4CQUS52neVuewgBg4LY8TNGnQIgJ2SsDdciz0bF07veL6rKkGj9XfqtRGzd4XdSNMWy8i0qlwQI8P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKorXogHOnWyfapw2SrrA6y2n%2B1K56bVX57LkokHet7DfN6lvLFizuqzUkF2h4%2Bp%2FkklU0jUDfoST%2BLJ8z4hrPDtO4lbhgmZkORI1uWG8lyeDP8Oc4zFgosRuyk%2BY4JdLdUCgYbgNIBNRDlbwhQdDlXuq6kqZE1RGgEOioVFKmZ9laeaCx5kUZWsELy4MdCWkGK6mjdJsWsUqPbBqe0ywUfTF0gABu4Wt0O%2B%2Bx5kOA7asnZB%2FtwrTj7W%2BqxtDliCFoY8sym4MCMOv9gQNhD5q9aHvRzXVsb%2FGjVvzrNkJX0sZYBhVeoZT0vKnwsycMeeH0Nb6RNMtggY7Ww3SsFkDC52hrZrYHWrl%2Bn9BdQNdA69U7AA%2FOfMXV0RSwTdaF6yZmScj9V%2BoZ7VEN%2BdKQWK%2BQHyPfV2%2FmyVGq3ysIo4y3ekInI2qb6IGBc7ZBeZqtmH8P62ZAmSX3bZ9cFhPheQ5nNiGbmGyMFJIEFbAFf%2Bt9Zy6v5kjgHuGZYzOrGjFe1M1sLDufCdlSSimJtRxPPA1uQ55jj7RQOt6Ioi1x2%2Fmh88WUBXscrK%2Bkz%2BEotY%2BKLFiUyjUotO5h6xN7goZrBfM0JAlWFQqdwkglcqOTFI9QDVzad8IHI7bCEFPojK2A69zoOQL0xw1srGARnirmDhUDFdYRaLxOw6NiREMMabnNkGOpYBWFgFX8WyzjG8tPAvWLNKI5IcF%2F2RjCQUCcp656BDT93Q5sV0zYSzIOn9XZNkuUE%2B0IT04BaPB4%2By23yHFm3h7zNfPE2Ay9yYkM3z%2BzyQjBjl9Kym1BFRCd9DhpYVYKjA3nk9XGcStLo9FHtFUs%2FU8FCY24Metn4cEN%2F2oM3UW3NXAmW%2B0H3VBJeGmcm%2ByxkmX05D8IaL&X-Amz-Signature=47a711e2b6c426797bc42e87255d46589ea262e66c8cb5dd031b142582298640&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=baa4853d98018c2f&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YFZK52YR%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T001130Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECcaCXVzLXdlc3QtMiJHMEUCIQD%2FiT5Opml299mC2oafS4CQUS52neVuewgBg4LY8TNGnQIgJ2SsDdciz0bF07veL6rKkGj9XfqtRGzd4XdSNMWy8i0qlwQI8P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKorXogHOnWyfapw2SrrA6y2n%2B1K56bVX57LkokHet7DfN6lvLFizuqzUkF2h4%2Bp%2FkklU0jUDfoST%2BLJ8z4hrPDtO4lbhgmZkORI1uWG8lyeDP8Oc4zFgosRuyk%2BY4JdLdUCgYbgNIBNRDlbwhQdDlXuq6kqZE1RGgEOioVFKmZ9laeaCx5kUZWsELy4MdCWkGK6mjdJsWsUqPbBqe0ywUfTF0gABu4Wt0O%2B%2Bx5kOA7asnZB%2FtwrTj7W%2BqxtDliCFoY8sym4MCMOv9gQNhD5q9aHvRzXVsb%2FGjVvzrNkJX0sZYBhVeoZT0vKnwsycMeeH0Nb6RNMtggY7Ww3SsFkDC52hrZrYHWrl%2Bn9BdQNdA69U7AA%2FOfMXV0RSwTdaF6yZmScj9V%2BoZ7VEN%2BdKQWK%2BQHyPfV2%2FmyVGq3ysIo4y3ekInI2qb6IGBc7ZBeZqtmH8P62ZAmSX3bZ9cFhPheQ5nNiGbmGyMFJIEFbAFf%2Bt9Zy6v5kjgHuGZYzOrGjFe1M1sLDufCdlSSimJtRxPPA1uQ55jj7RQOt6Ioi1x2%2Fmh88WUBXscrK%2Bkz%2BEotY%2BKLFiUyjUotO5h6xN7goZrBfM0JAlWFQqdwkglcqOTFI9QDVzad8IHI7bCEFPojK2A69zoOQL0xw1srGARnirmDhUDFdYRaLxOw6NiREMMabnNkGOpYBWFgFX8WyzjG8tPAvWLNKI5IcF%2F2RjCQUCcp656BDT93Q5sV0zYSzIOn9XZNkuUE%2B0IT04BaPB4%2By23yHFm3h7zNfPE2Ay9yYkM3z%2BzyQjBjl9Kym1BFRCd9DhpYVYKjA3nk9XGcStLo9FHtFUs%2FU8FCY24Metn4cEN%2F2oM3UW3NXAmW%2B0H3VBJeGmcm%2ByxkmX05D8IaL&X-Amz-Signature=f36b8691b0e21ee43c92bd4768376eb739017d6a2cedfea879f7027f36940d50&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9e3430f4b23ad09d&x-notion-source=api)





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







