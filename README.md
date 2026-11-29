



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46664XXVQOU%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T001414Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIQCWcM1QLImwNjOxwLb5XuPdZs%2BedqKTachVLwRAFqrgEAIgDJzEYiM9jHp1LHu4pN3vz3E%2Bs%2FJh6WKrLzazNJqugVYqiAQI9P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDH%2BecwpKz9aWaab9XCrcA9NcB7ndw9jFd3o2vhYQnyySQqiyZCyhEuRkxIkvSZ2xWxNPogPZlvnpmBtzeORig5AaezLY9Byzap6WvBp50%2BKu2tZmheBj7bYUnlsDk20AC6zBgoh907E4NbY3OFJmbKXvQljh6U5DtkeFg8cydHW1Md%2BA%2FycMacKCLnGRcDRg1EMtMDa5xj6kVHh3Jg2JKCNP6zQ0z6r%2FPWj7x6V%2FWRvUiVuoyWLRk8QkOFoPPkowszcqV8A%2BNcc7h2B68woK6vlK0JauwljlS9BEg8NQCmoeIJf1HAe%2BDovMUe0YWliWR3yFSsgDZR5GfEYgMDh64uLkazTAPCdPABOs%2FlbVKZkjqNoCB%2BPqPy9xg42E32OIllvS7m4ue7OrzZqA%2BxACDe7uB2Zl5lJ4VwFzbspyda3yMsplaPfWGtDvif1Cw2JZoicWrXZq9%2FSwtXhHYxeXIeOyCXXgiYYu0v0O%2BqbEWYzanLD7mvo%2FINn5U67CPYkRmWj%2FMSklvn46D6qEi64Q9pTJEurQ7xzEvomuzx4aZDRqTj1tJOjCu7b4Rjsf94OUpSU9G1aIEvzAEdMX4%2FTjx%2B3yMyREkD28Odf9FXY9m%2BFE0c29lRfgFNTiOk8J0un8iJgW3wQXOlzRnLHgMPTIrNgGOqUBzDArKzasoRYVY%2BlEYNHNIVkhgEtKdPTVfXUNmOkqjE9lVHI8ApyaCy6240gHFzWSasyF01%2FYT6LLly7VjvJYWgBGry8TuAe2ILnj19Wh7zDJRHqhDeomXDq7wHcPrAHiXMoHRfpAtq03dZH6d%2Bwh6k21pVCWJ6AxDNJ46BKCVQS8VtqrrFewbMGBu3c8ax3E3NUAfyxSePLCahnuhgl3cuSwE0nJ&X-Amz-Signature=cc9ac366116c569fa4b6ee95f908175bd0b3ca2554100ade14c4337325f36d55&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46664XXVQOU%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T001414Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIQCWcM1QLImwNjOxwLb5XuPdZs%2BedqKTachVLwRAFqrgEAIgDJzEYiM9jHp1LHu4pN3vz3E%2Bs%2FJh6WKrLzazNJqugVYqiAQI9P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDH%2BecwpKz9aWaab9XCrcA9NcB7ndw9jFd3o2vhYQnyySQqiyZCyhEuRkxIkvSZ2xWxNPogPZlvnpmBtzeORig5AaezLY9Byzap6WvBp50%2BKu2tZmheBj7bYUnlsDk20AC6zBgoh907E4NbY3OFJmbKXvQljh6U5DtkeFg8cydHW1Md%2BA%2FycMacKCLnGRcDRg1EMtMDa5xj6kVHh3Jg2JKCNP6zQ0z6r%2FPWj7x6V%2FWRvUiVuoyWLRk8QkOFoPPkowszcqV8A%2BNcc7h2B68woK6vlK0JauwljlS9BEg8NQCmoeIJf1HAe%2BDovMUe0YWliWR3yFSsgDZR5GfEYgMDh64uLkazTAPCdPABOs%2FlbVKZkjqNoCB%2BPqPy9xg42E32OIllvS7m4ue7OrzZqA%2BxACDe7uB2Zl5lJ4VwFzbspyda3yMsplaPfWGtDvif1Cw2JZoicWrXZq9%2FSwtXhHYxeXIeOyCXXgiYYu0v0O%2BqbEWYzanLD7mvo%2FINn5U67CPYkRmWj%2FMSklvn46D6qEi64Q9pTJEurQ7xzEvomuzx4aZDRqTj1tJOjCu7b4Rjsf94OUpSU9G1aIEvzAEdMX4%2FTjx%2B3yMyREkD28Odf9FXY9m%2BFE0c29lRfgFNTiOk8J0un8iJgW3wQXOlzRnLHgMPTIrNgGOqUBzDArKzasoRYVY%2BlEYNHNIVkhgEtKdPTVfXUNmOkqjE9lVHI8ApyaCy6240gHFzWSasyF01%2FYT6LLly7VjvJYWgBGry8TuAe2ILnj19Wh7zDJRHqhDeomXDq7wHcPrAHiXMoHRfpAtq03dZH6d%2Bwh6k21pVCWJ6AxDNJ46BKCVQS8VtqrrFewbMGBu3c8ax3E3NUAfyxSePLCahnuhgl3cuSwE0nJ&X-Amz-Signature=592dbf5a82f249e70c1498bfad6e1e94aaa11dc396191ccc6d11f56a23ca5c16&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







