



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QZXOSJ5F%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T060743Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJHMEUCIByiF4syMahMnfxnDCGZ7t1W%2BWr7GSdn3vaZTq9cw5DsAiEAmiIkHk%2FZdWzYRgNpNCwpGZpEwg7wJgoEyyQHZdhn4LgqlwQI%2Ff%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDTYMa%2FtohODrYMgsyrrA7GUcEuY%2FoG6x8%2BlcFfSXs6TEBXg9dUbs8uwKVOWMATgtrFPkgj%2FHdzogY92IOHhRkEGJE%2FlcdzrtMLxz1LmzKu9KbpQnWgZUtDkPPTVs5uG5ZoquAZB7RHUMqmYa2n1eI5FFFZNC5Jcp02wRzzj%2BL67%2BaEXsYZuJ2wp2cffqUSOUjDgRMcT5acDqGCtRLRgysABOov0gBEtjJWKZ2dEyNKO8TPYSUAIRR24cgfMMxZnut4aRZlcycZNeEgxtwLuVRZnCkF7XENacVXIWM56wF%2Ffmhnumf0IWiVkS1zaqo4h%2BSOGWnanHaSSH7PW0cDGjhhZOaUHpqVUaKJN1R%2BiI0zgbjp9e60P3yh%2BbmLaOtET7kUbs7Hr5MK2Pw50Gt%2BbKOo8f69Md0jfEHZbqA190Zl0nHdwx9a%2Bi4LZbps93fFrg6bk3VLIqH%2F1pBoBtUHO%2BMyzWMne1j98IlRRoGMky4A52WfdR4jYyYk9unsUZ3HGTkIPzjNENbmh9FsKzgAYPLR0F%2F8fv41%2FefbdWxRHjEZwA8ANPXJg%2FVwHOGriDVa3j0Lc72zsl3xh8o8bozl3JzIVra%2B4kPZnWS%2BrDXH7hxKvG1XW%2F8nR2NenXmBfCxRagozxsT2glZO%2BOwlPNRKaowssdhVqVSTKGSLFMOu719kGOpYBgWHI7EGy%2FpvV71o0IRx%2BHh6vJIe%2FXf5K4KWJKPa9K16vp7MvF2GUaLsffo2qk73rUrlxAYWNG3YPaBlLTo8iGv4QYdn738D1WYEmM9vSpQd9w5sayyXQsmehfqAFGSHP40AmLuDrIVU6%2FVQUIPqTMY%2BusjYnR6zUxD7ANw%2B60bDzS66M5N756s4HiWA2owkcaBZlKsAp&X-Amz-Signature=8c5f7b01e8ebec441252aed57be980b4ced73f2a22d4d304bf074df1f88ac31c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=16f01b3c7f632b6d&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QZXOSJ5F%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T060743Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJHMEUCIByiF4syMahMnfxnDCGZ7t1W%2BWr7GSdn3vaZTq9cw5DsAiEAmiIkHk%2FZdWzYRgNpNCwpGZpEwg7wJgoEyyQHZdhn4LgqlwQI%2Ff%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDTYMa%2FtohODrYMgsyrrA7GUcEuY%2FoG6x8%2BlcFfSXs6TEBXg9dUbs8uwKVOWMATgtrFPkgj%2FHdzogY92IOHhRkEGJE%2FlcdzrtMLxz1LmzKu9KbpQnWgZUtDkPPTVs5uG5ZoquAZB7RHUMqmYa2n1eI5FFFZNC5Jcp02wRzzj%2BL67%2BaEXsYZuJ2wp2cffqUSOUjDgRMcT5acDqGCtRLRgysABOov0gBEtjJWKZ2dEyNKO8TPYSUAIRR24cgfMMxZnut4aRZlcycZNeEgxtwLuVRZnCkF7XENacVXIWM56wF%2Ffmhnumf0IWiVkS1zaqo4h%2BSOGWnanHaSSH7PW0cDGjhhZOaUHpqVUaKJN1R%2BiI0zgbjp9e60P3yh%2BbmLaOtET7kUbs7Hr5MK2Pw50Gt%2BbKOo8f69Md0jfEHZbqA190Zl0nHdwx9a%2Bi4LZbps93fFrg6bk3VLIqH%2F1pBoBtUHO%2BMyzWMne1j98IlRRoGMky4A52WfdR4jYyYk9unsUZ3HGTkIPzjNENbmh9FsKzgAYPLR0F%2F8fv41%2FefbdWxRHjEZwA8ANPXJg%2FVwHOGriDVa3j0Lc72zsl3xh8o8bozl3JzIVra%2B4kPZnWS%2BrDXH7hxKvG1XW%2F8nR2NenXmBfCxRagozxsT2glZO%2BOwlPNRKaowssdhVqVSTKGSLFMOu719kGOpYBgWHI7EGy%2FpvV71o0IRx%2BHh6vJIe%2FXf5K4KWJKPa9K16vp7MvF2GUaLsffo2qk73rUrlxAYWNG3YPaBlLTo8iGv4QYdn738D1WYEmM9vSpQd9w5sayyXQsmehfqAFGSHP40AmLuDrIVU6%2FVQUIPqTMY%2BusjYnR6zUxD7ANw%2B60bDzS66M5N756s4HiWA2owkcaBZlKsAp&X-Amz-Signature=cadf0bacb0bae8e0c621cbf687196d8c46b5a31bd9f391b72d6a27829b35966a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fd2b574ccd3f07dc&x-notion-source=api)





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







