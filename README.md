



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666I2FAEN5%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T001213Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCxqD3F%2B0ai95Qv8qjVM9DF%2BVQpKLYMj%2Bem2OP%2FVHe0OwIhAI%2BA%2F8%2B9A3nzDFOyJ9Ho9PRg7lfsn5941qnwMlriqcmYKogECIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzsQWtM5G9zuE3G6l8q3AP%2B56M2qvROZOssM5IzLXyvE%2BaHjqcLNXUv42%2F1iHuk40%2Bv6KZnQTNOqtQnjkE3Vmugv0rIJIb3sKA%2FJ05TI7llWUrslbHbzTOtIvcvvDK5PBw91rdWqAm32Y8vYkXQGFPzGLXsnlPMdWSG%2BP49lscttAXIXwk%2BoB%2BY0oizUWE8LSwe%2B34usE7iWPKFLWAitt1YEQrqAC%2FY%2Fcpaov7L52dnuwFqlTlXV4Z3yB9fWrhCG6Abt3PVmCiazj4Raerxw1M7kCVU6X4NGZy0jjAB6wzhAPymZ%2BELuc21Swr7hCoMY9dBB60IY8QY8A1pOh5K3Zrov%2FCxrDVS%2B%2FKW9cNKGJX6kc9Ursh5%2Bqo0isstkKvYVXekOCZGSGvW3EaoNk9d9CFEzn0h81e09a306K6RJqL8gXZcUWlwWePTFl2PIxSisa9PLEI6hPsmGDg1AuulDnNnCsQBZuRxSJcZctVyXbcWpvj0wihYO%2BH6B9LojcBrAPciIHya2l9E%2BMK4xRIdZ8Vlwb65hfEz35bP0iUoM23jbgQpfn4EdqXZMIcwLLIcE%2BTShRWKSPPrJAN413LfRz2%2FNzM6c%2FHB8v2acbOKeBHKoI9HyQ88zBUFsUoVJjPNDVHoZttEFoHUDKqwqjC1ic3YBjqkAS6v1VPm6GG%2FGlpuGd9nDidhW0kqGrX%2BiFkAed7%2BkuH64P36dQI7tJ0qsPUJw4tXevK7hOgV%2BJTBrblDFkwPWQE%2Fp6qCLwiiMLe34BYsSzv%2B5RqptFvrI57oQKS27bL7x23CV9SXoZon9kCMQgCIE0KiF3i1ZkPcLyGfAAo5AxwpvUJ%2BKUbW%2F2TZyRX5dEkaSBm2o7qNdPVHw%2FQwsYOVTumZOJVs&X-Amz-Signature=767966842ec009973aaac092824eceb38dbb646d87cf33d8426feb38ba9539db&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666I2FAEN5%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T001214Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCxqD3F%2B0ai95Qv8qjVM9DF%2BVQpKLYMj%2Bem2OP%2FVHe0OwIhAI%2BA%2F8%2B9A3nzDFOyJ9Ho9PRg7lfsn5941qnwMlriqcmYKogECIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzsQWtM5G9zuE3G6l8q3AP%2B56M2qvROZOssM5IzLXyvE%2BaHjqcLNXUv42%2F1iHuk40%2Bv6KZnQTNOqtQnjkE3Vmugv0rIJIb3sKA%2FJ05TI7llWUrslbHbzTOtIvcvvDK5PBw91rdWqAm32Y8vYkXQGFPzGLXsnlPMdWSG%2BP49lscttAXIXwk%2BoB%2BY0oizUWE8LSwe%2B34usE7iWPKFLWAitt1YEQrqAC%2FY%2Fcpaov7L52dnuwFqlTlXV4Z3yB9fWrhCG6Abt3PVmCiazj4Raerxw1M7kCVU6X4NGZy0jjAB6wzhAPymZ%2BELuc21Swr7hCoMY9dBB60IY8QY8A1pOh5K3Zrov%2FCxrDVS%2B%2FKW9cNKGJX6kc9Ursh5%2Bqo0isstkKvYVXekOCZGSGvW3EaoNk9d9CFEzn0h81e09a306K6RJqL8gXZcUWlwWePTFl2PIxSisa9PLEI6hPsmGDg1AuulDnNnCsQBZuRxSJcZctVyXbcWpvj0wihYO%2BH6B9LojcBrAPciIHya2l9E%2BMK4xRIdZ8Vlwb65hfEz35bP0iUoM23jbgQpfn4EdqXZMIcwLLIcE%2BTShRWKSPPrJAN413LfRz2%2FNzM6c%2FHB8v2acbOKeBHKoI9HyQ88zBUFsUoVJjPNDVHoZttEFoHUDKqwqjC1ic3YBjqkAS6v1VPm6GG%2FGlpuGd9nDidhW0kqGrX%2BiFkAed7%2BkuH64P36dQI7tJ0qsPUJw4tXevK7hOgV%2BJTBrblDFkwPWQE%2Fp6qCLwiiMLe34BYsSzv%2B5RqptFvrI57oQKS27bL7x23CV9SXoZon9kCMQgCIE0KiF3i1ZkPcLyGfAAo5AxwpvUJ%2BKUbW%2F2TZyRX5dEkaSBm2o7qNdPVHw%2FQwsYOVTumZOJVs&X-Amz-Signature=e9098a0a942d2b9216ab0a6c8ca93f4c7b60443ae597e17ec721dee9b4123361&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







