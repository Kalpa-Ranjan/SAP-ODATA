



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGFPJJRN%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T120612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHwaCXVzLXdlc3QtMiJHMEUCIHvNYVSJ0%2BgN8h6YZMqbAPj3m0IE6aCm47vOVntl2mWcAiEA03viW5S8vpwXy6mT0U05V5Bf%2FmmdpWBaY4VZvmOtFoUqjgQIRRAAGgw2Mzc0MjMxODM4MDUiDHk0cP3xhIfN%2FaXetyrrA2eZ3viozRzpjL7C24UkRwMCMs%2FaBJn14MlpbJ%2F4o4r42UwfrZOtfMVtzVuKlTvUKx9KgirBGk3JxZFSmsG1KbSH%2B%2B042T6TxyoSXwvt2p2ct3qS%2Bt%2BHKBHGD82yL7OBVNbgybc%2FbJy9b6cHD4%2BfqmeL28EWHBpVZjOQFgfq1qyOLnKyHvhvuM7P1kRcCNEDZW8Pg0r9RUZ27hlBLsEV46d08eAcpsb0%2BXJY%2BeHuZRmeNvR9AvKKuMaLMRcVY16R%2FraKgRrJkmdRTgqp5yCRbszK8mNFcZyW3JqzNXpv7sn8i8KwRUCPq5zIV4PTq8dVOKCcPGmHmeFnNK%2B2F%2B3t0pZDxWtBT6yXEKJ1SEvdLqKvlupIa5uwuHAdoqCxfyrS8Wi4kzdOJolVECHBPc%2BdND%2BBIlsb1DxtEdI0FD%2FXWhZ2%2BRYI6YEoz%2Fxj0IaU6ONC7APrgy%2FtxPP5y689F7C%2FkaGvUsa003bru7fFI%2FmnbObiga4RhQTEd%2Bey1WRbR%2Bfh0UaXaA8nHsAhd87MctVjeanbYt6YLzgfTvuhTqoJlUOEbOYG%2F6MC2futBwPo2ZpTrejMBU2PB6OZcOYbTdkBDSk2wQW8VRBfSwrA8Hf%2FaHj6mmCj9pT0F%2BE6C8D9vK5JevLByK%2B%2FHYUyK0WhMPbvrtkGOpYB4i6A%2FaV1EoaEYSoeDFysL1oeX8gVy6OS%2BKLXwZiDQUhua8Jkb5JIKQMLbpVBZbLUsmOoRKEdV1ttX0yJcBcQV2Z8l%2Fo3wSe4VEfKDHoroFyoBqeunUZKk7yToVYo52qc%2FXVpuW%2BzgRrcvHMK5BnVWYaZF%2BU3ga5f2H3Jhd6pGecGY9S1tWPEtHaFt4sGzxnf7euFIouH&X-Amz-Signature=6c4e1861a91c6b121e4c240e59db347a585d37533b77334e7558447464cd79d7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3b32ad519160102b&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGFPJJRN%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T120612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHwaCXVzLXdlc3QtMiJHMEUCIHvNYVSJ0%2BgN8h6YZMqbAPj3m0IE6aCm47vOVntl2mWcAiEA03viW5S8vpwXy6mT0U05V5Bf%2FmmdpWBaY4VZvmOtFoUqjgQIRRAAGgw2Mzc0MjMxODM4MDUiDHk0cP3xhIfN%2FaXetyrrA2eZ3viozRzpjL7C24UkRwMCMs%2FaBJn14MlpbJ%2F4o4r42UwfrZOtfMVtzVuKlTvUKx9KgirBGk3JxZFSmsG1KbSH%2B%2B042T6TxyoSXwvt2p2ct3qS%2Bt%2BHKBHGD82yL7OBVNbgybc%2FbJy9b6cHD4%2BfqmeL28EWHBpVZjOQFgfq1qyOLnKyHvhvuM7P1kRcCNEDZW8Pg0r9RUZ27hlBLsEV46d08eAcpsb0%2BXJY%2BeHuZRmeNvR9AvKKuMaLMRcVY16R%2FraKgRrJkmdRTgqp5yCRbszK8mNFcZyW3JqzNXpv7sn8i8KwRUCPq5zIV4PTq8dVOKCcPGmHmeFnNK%2B2F%2B3t0pZDxWtBT6yXEKJ1SEvdLqKvlupIa5uwuHAdoqCxfyrS8Wi4kzdOJolVECHBPc%2BdND%2BBIlsb1DxtEdI0FD%2FXWhZ2%2BRYI6YEoz%2Fxj0IaU6ONC7APrgy%2FtxPP5y689F7C%2FkaGvUsa003bru7fFI%2FmnbObiga4RhQTEd%2Bey1WRbR%2Bfh0UaXaA8nHsAhd87MctVjeanbYt6YLzgfTvuhTqoJlUOEbOYG%2F6MC2futBwPo2ZpTrejMBU2PB6OZcOYbTdkBDSk2wQW8VRBfSwrA8Hf%2FaHj6mmCj9pT0F%2BE6C8D9vK5JevLByK%2B%2FHYUyK0WhMPbvrtkGOpYB4i6A%2FaV1EoaEYSoeDFysL1oeX8gVy6OS%2BKLXwZiDQUhua8Jkb5JIKQMLbpVBZbLUsmOoRKEdV1ttX0yJcBcQV2Z8l%2Fo3wSe4VEfKDHoroFyoBqeunUZKk7yToVYo52qc%2FXVpuW%2BzgRrcvHMK5BnVWYaZF%2BU3ga5f2H3Jhd6pGecGY9S1tWPEtHaFt4sGzxnf7euFIouH&X-Amz-Signature=aef02d8ef0c63f158161035c9f15b41f8023e82ec455751b209701467ac36436&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=325359eadf088cb5&x-notion-source=api)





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







