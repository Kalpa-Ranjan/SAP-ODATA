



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WJYFBBHD%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T180507Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJIMEYCIQDA%2Bl%2BnTmnTyiV3x%2BdAoHzE12XuJauI3yEvuHgotkHBMAIhAIoEm8w5PkqNEEUON9oQ54cHSmhMmCbtGO8QNmzsy4UdKogECO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igzw0xui9IecYLUHvbsq3ANwLAkkSDCZSiU1b7fei30WjdgNv6gb3I%2BTBaXZU41eqOcf3%2FFOut%2FDCGOGRw7vJl2Y8quLpSZVzCkveeHx%2BHuZsw%2BbbV%2BqO1qAZC%2FV3APsLyFfEAlFWo%2FvP%2BnpA9ftPVCF7gqXO7%2BLYaPaGXP65fQtdeM9ydus576kkMW0uDQmkrwKKtrQ7OJatIi92O5z4YnfsSjZocLyvVgqctfQQoOx9Mi38J9Xy4Bu2peC0EZsEzcFB%2BI7pvwT7Jx%2BS%2FW%2B9iUrIwaOtoHWjRztkQGNSVdOYltBP4XqW3U7mUFumw9fLuMUE6L2LOvQjwRvAvh49AaHyoeYhPqYIAL%2FB4ZQp66%2Bq17CfXIRRTqQ17AzhGfBDY38xQYGaQRkyfqq3O%2F15BquASySzNnFPDycR8rQ3epcb217ldqOlfbjRXeDkvYbY7BYvHfVu8yv5NBx3UDgRY9p8jnspP1d4NqH43luhqqP%2Ftk0%2Bcz3vwtbyDqPYNvLOsqFxn1yJchgOlRXmcmAwrwDiKVaN9c4bTa%2FO0YRIuKkN8o7KDe8eAZe7pDNeJjAqBMflunFGiulHYY%2FwL0z%2BPoeviWFQNuF90bRVyjdp04dGkrrGFwLtdPNQ8ShbGv1Bsn3HGGSINckeyLJojDzmKvYBjqkAQFzUsox6YGcgOTJh3Hwbpy9IQflRBR7pn%2BqAzNBjIxpW81%2FnXMI68JqjE3xlPqkdjo5TZBOQMB%2BbD5Sz0tpkM5yeO25gIJ%2BNK7mvM1AlMetfF3Rpno7RL6RNQTbAZEc8zx2YucBJHP6M8Gh%2B12%2Fe8Qnoz5%2F%2F4JAEBdnP8uiG4NZm2TygVG%2B2hekRoCjYbe8yO0wu8wKE%2BFSxjaVK2xgLzJkw%2B73&X-Amz-Signature=16da6fa7367a9b274c35fe0f14ea501ee5cd74c00291f566fae31c5e601186a5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WJYFBBHD%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T180507Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJIMEYCIQDA%2Bl%2BnTmnTyiV3x%2BdAoHzE12XuJauI3yEvuHgotkHBMAIhAIoEm8w5PkqNEEUON9oQ54cHSmhMmCbtGO8QNmzsy4UdKogECO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igzw0xui9IecYLUHvbsq3ANwLAkkSDCZSiU1b7fei30WjdgNv6gb3I%2BTBaXZU41eqOcf3%2FFOut%2FDCGOGRw7vJl2Y8quLpSZVzCkveeHx%2BHuZsw%2BbbV%2BqO1qAZC%2FV3APsLyFfEAlFWo%2FvP%2BnpA9ftPVCF7gqXO7%2BLYaPaGXP65fQtdeM9ydus576kkMW0uDQmkrwKKtrQ7OJatIi92O5z4YnfsSjZocLyvVgqctfQQoOx9Mi38J9Xy4Bu2peC0EZsEzcFB%2BI7pvwT7Jx%2BS%2FW%2B9iUrIwaOtoHWjRztkQGNSVdOYltBP4XqW3U7mUFumw9fLuMUE6L2LOvQjwRvAvh49AaHyoeYhPqYIAL%2FB4ZQp66%2Bq17CfXIRRTqQ17AzhGfBDY38xQYGaQRkyfqq3O%2F15BquASySzNnFPDycR8rQ3epcb217ldqOlfbjRXeDkvYbY7BYvHfVu8yv5NBx3UDgRY9p8jnspP1d4NqH43luhqqP%2Ftk0%2Bcz3vwtbyDqPYNvLOsqFxn1yJchgOlRXmcmAwrwDiKVaN9c4bTa%2FO0YRIuKkN8o7KDe8eAZe7pDNeJjAqBMflunFGiulHYY%2FwL0z%2BPoeviWFQNuF90bRVyjdp04dGkrrGFwLtdPNQ8ShbGv1Bsn3HGGSINckeyLJojDzmKvYBjqkAQFzUsox6YGcgOTJh3Hwbpy9IQflRBR7pn%2BqAzNBjIxpW81%2FnXMI68JqjE3xlPqkdjo5TZBOQMB%2BbD5Sz0tpkM5yeO25gIJ%2BNK7mvM1AlMetfF3Rpno7RL6RNQTbAZEc8zx2YucBJHP6M8Gh%2B12%2Fe8Qnoz5%2F%2F4JAEBdnP8uiG4NZm2TygVG%2B2hekRoCjYbe8yO0wu8wKE%2BFSxjaVK2xgLzJkw%2B73&X-Amz-Signature=3e6afb5aabba169b2fd390325a33bea5e060c67d914d7caac3c59f948fab71da&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







