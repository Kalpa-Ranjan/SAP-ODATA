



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WPLKXDEZ%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T060637Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBUaCXVzLXdlc3QtMiJGMEQCIDQuqUcRXQufOmereH2NeQ%2Fv3ix4qF0tMjcihFW7GwYGAiADXjc%2BD8H%2BeHUb29RXcZ326i7RsSyxFDKO2kzR67GDMiqXBAjd%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHExAcbl00fFT%2BwFPKusDZ4ztrXPB0z9VO5WTYWFxMZXaHv8%2FC3wZylwg0XbtaKKjXSvCL5L75GW3go%2Bi9i9mpXZ8qy6dYZ2DMa0o2g0%2BhmLR5auNHbGwaRJk87kIQXMpFGDKpwUt5u3GWQUdJgqWk8Y1oRljC95MScaISf4doC%2Fld%2Bafp3bkSw0r5NahgkZVZr%2FS7G7TVcarWozljF8W7L5fvLRRYaZQ437g7RkCYv2IEVIKOgBuV2MAfsd0Ah5w1q6HnoS%2FZWuKH7zMl2XCguB21wmBIc%2FoarpvRZAZh6rnC1KjE7sfUGSgLyBzClfWGiQFbCswr4XaanCXZxoUjX5f2Y%2FhkpIntMQ9m9V2Mtnhl%2BxdlI%2BP8KI01RYmN6OmRGzZ%2BVpNX6dvXMU3Jiv8jx8%2Bo%2Bg%2BE7XZujL6aGDkNS46Ok4qX%2Fbclg7oV8%2BLyBmSDmODZQq1fXX3J0ibD5KZJOMQJtBL4n%2BVC0n7poVMp23kNjfwh1nHJPC4YUrnZAE2lh3nbUiJlhkS2trEljfwyMXDpsvfkVK7LlkpAQt9h42C2KQ8FfejDoeLDzn0DibaUAMtpCV4Ue%2BWDTdseSbqQPj5SYZMBoGy%2BoPKn6OXoIfiJum%2B0QkQPUozdPts2FlcYU%2B47QG4jaIAzKI1NiKMwf1va2%2Fs3zlT7I4w0p%2BY2QY6lwHisVYkrFgRRyZjO81HeQ8z7pjF8vpEYY79yXs2z222Hu6IvWMfkW2abw0yO%2BJnm3dentcfx5DGt9fiXD95i76s7fmdZZQ1F9ShE9epliXm6NpD9uNjIq4bic5auFKYga55sOjGYgApGFdYMYZSbXGBsCCOXeuDP9NCt4p1tpw5YESzD02GDY4oZe%2BC05cVAWqpY17cPzVx&X-Amz-Signature=8d9787d331ff8a73f9e18a2eeee265af365d260e313fdc82d723c91ce8d3920c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=dbd2f0146833c096&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WPLKXDEZ%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T060637Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBUaCXVzLXdlc3QtMiJGMEQCIDQuqUcRXQufOmereH2NeQ%2Fv3ix4qF0tMjcihFW7GwYGAiADXjc%2BD8H%2BeHUb29RXcZ326i7RsSyxFDKO2kzR67GDMiqXBAjd%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHExAcbl00fFT%2BwFPKusDZ4ztrXPB0z9VO5WTYWFxMZXaHv8%2FC3wZylwg0XbtaKKjXSvCL5L75GW3go%2Bi9i9mpXZ8qy6dYZ2DMa0o2g0%2BhmLR5auNHbGwaRJk87kIQXMpFGDKpwUt5u3GWQUdJgqWk8Y1oRljC95MScaISf4doC%2Fld%2Bafp3bkSw0r5NahgkZVZr%2FS7G7TVcarWozljF8W7L5fvLRRYaZQ437g7RkCYv2IEVIKOgBuV2MAfsd0Ah5w1q6HnoS%2FZWuKH7zMl2XCguB21wmBIc%2FoarpvRZAZh6rnC1KjE7sfUGSgLyBzClfWGiQFbCswr4XaanCXZxoUjX5f2Y%2FhkpIntMQ9m9V2Mtnhl%2BxdlI%2BP8KI01RYmN6OmRGzZ%2BVpNX6dvXMU3Jiv8jx8%2Bo%2Bg%2BE7XZujL6aGDkNS46Ok4qX%2Fbclg7oV8%2BLyBmSDmODZQq1fXX3J0ibD5KZJOMQJtBL4n%2BVC0n7poVMp23kNjfwh1nHJPC4YUrnZAE2lh3nbUiJlhkS2trEljfwyMXDpsvfkVK7LlkpAQt9h42C2KQ8FfejDoeLDzn0DibaUAMtpCV4Ue%2BWDTdseSbqQPj5SYZMBoGy%2BoPKn6OXoIfiJum%2B0QkQPUozdPts2FlcYU%2B47QG4jaIAzKI1NiKMwf1va2%2Fs3zlT7I4w0p%2BY2QY6lwHisVYkrFgRRyZjO81HeQ8z7pjF8vpEYY79yXs2z222Hu6IvWMfkW2abw0yO%2BJnm3dentcfx5DGt9fiXD95i76s7fmdZZQ1F9ShE9epliXm6NpD9uNjIq4bic5auFKYga55sOjGYgApGFdYMYZSbXGBsCCOXeuDP9NCt4p1tpw5YESzD02GDY4oZe%2BC05cVAWqpY17cPzVx&X-Amz-Signature=29ef962c75c73b71650af2dec29b64b435815359a872afdbbda7d25b086ad338&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c809d63c466e333c&x-notion-source=api)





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







