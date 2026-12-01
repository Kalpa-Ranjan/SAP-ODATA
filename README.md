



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UZJK2U2T%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T001748Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF8aCXVzLXdlc3QtMiJIMEYCIQCC4HjlmYYqb5Z2RKUlHMUvqecWfgvuOWL9hIZqq27MMgIhAKAL8rkuHSArvDtdtmEwgL23itSN7waJTyAyUw0qRvddKv8DCCcQABoMNjM3NDIzMTgzODA1IgyD4FK75FWGBUtiPC8q3APhVKldNTjnpSet7z%2FSAp7nUM%2BJgY5Vnphj9RhvD1xQa0WZC7zEWeS%2BJkTbDRQzzbkDeIhaD42Imb3dhLrKNDXZXOJ%2B5f4uI27Du3xzpGEGTXUwhJEHJmnO%2BlOs0TQPDVC8YVJ68wq0CsFvZpJDpxzAluwMJMVErnsGg%2BwGyzuk9sC3Py4wIWvczjPxk%2BaqlISsfwa3c2fxh8zsG%2BmJD6M5nZLC97rOP6cvXPhoSpt9VwsL5p9nlnFtV4PAsysZAlXijk%2FjHudMVSt9M%2FPVodrBOeDzTcNdg7ichN%2BUwQtoymGfF90SygN%2FA8eCPk5QPFzwVDyfe4zjimyKinPYRqQdgKo%2Flzx4jRFMT91CdVp4dGTnDt0ByT3sg7XoLOZUSjqxVrR8tEdt2BKWkYWjZSERrGHL6bPsax8Dh6OwQkpAG6Rl0MuA9dv2HVToYg%2F0qUiB3hsRmRBtCqkUY7dAjHu5aLLhqvEfoS4JVmaxxQYlvELckHCHxE2fcHdwMpNuMLzx0ISzuxYtsLUsEUUIk2%2FbWvEf%2Bt2Wy%2FL%2FnPWmL7RB61n9mfjHvAxGP0980L1r%2B%2BjdYtFOnxuLLhbXiDdPWJ15YzvGlWbpIXKEq3br2gVHgPI%2FnhZkAv9sn8IQqDCc9bfYBjqkAQUQRiJaveZqGP9k962SalWD%2F0Xwmd3Ip5excaHneoG2ydoqYevEGpSMiVLJnct81h9c5XC7wGioCnL3K06INk9QqqplZuNWK2bsBDPrvjupfdd15bFnpR6VWMpeSBUDvxy6b7nYIWY53fw%2BZUUOPNq%2BFStt%2F7WBVrsO7GG4yUW3w2BL28zDpf0NHc3Jt6iWsfqbPHDNuMS4YTJn0Bc%2BqLdfWU1P&X-Amz-Signature=3e51a6e80b1286a77cafd8acf9d4a16a11bc38b2d42f437e511e7589d1e7f5b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UZJK2U2T%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T001748Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF8aCXVzLXdlc3QtMiJIMEYCIQCC4HjlmYYqb5Z2RKUlHMUvqecWfgvuOWL9hIZqq27MMgIhAKAL8rkuHSArvDtdtmEwgL23itSN7waJTyAyUw0qRvddKv8DCCcQABoMNjM3NDIzMTgzODA1IgyD4FK75FWGBUtiPC8q3APhVKldNTjnpSet7z%2FSAp7nUM%2BJgY5Vnphj9RhvD1xQa0WZC7zEWeS%2BJkTbDRQzzbkDeIhaD42Imb3dhLrKNDXZXOJ%2B5f4uI27Du3xzpGEGTXUwhJEHJmnO%2BlOs0TQPDVC8YVJ68wq0CsFvZpJDpxzAluwMJMVErnsGg%2BwGyzuk9sC3Py4wIWvczjPxk%2BaqlISsfwa3c2fxh8zsG%2BmJD6M5nZLC97rOP6cvXPhoSpt9VwsL5p9nlnFtV4PAsysZAlXijk%2FjHudMVSt9M%2FPVodrBOeDzTcNdg7ichN%2BUwQtoymGfF90SygN%2FA8eCPk5QPFzwVDyfe4zjimyKinPYRqQdgKo%2Flzx4jRFMT91CdVp4dGTnDt0ByT3sg7XoLOZUSjqxVrR8tEdt2BKWkYWjZSERrGHL6bPsax8Dh6OwQkpAG6Rl0MuA9dv2HVToYg%2F0qUiB3hsRmRBtCqkUY7dAjHu5aLLhqvEfoS4JVmaxxQYlvELckHCHxE2fcHdwMpNuMLzx0ISzuxYtsLUsEUUIk2%2FbWvEf%2Bt2Wy%2FL%2FnPWmL7RB61n9mfjHvAxGP0980L1r%2B%2BjdYtFOnxuLLhbXiDdPWJ15YzvGlWbpIXKEq3br2gVHgPI%2FnhZkAv9sn8IQqDCc9bfYBjqkAQUQRiJaveZqGP9k962SalWD%2F0Xwmd3Ip5excaHneoG2ydoqYevEGpSMiVLJnct81h9c5XC7wGioCnL3K06INk9QqqplZuNWK2bsBDPrvjupfdd15bFnpR6VWMpeSBUDvxy6b7nYIWY53fw%2BZUUOPNq%2BFStt%2F7WBVrsO7GG4yUW3w2BL28zDpf0NHc3Jt6iWsfqbPHDNuMS4YTJn0Bc%2BqLdfWU1P&X-Amz-Signature=23c0af47fd253ad9ee25d48aa0ea96df6b80983b98cf4e9dade56867284947d3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







