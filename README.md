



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2UXC7ZA%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T001250Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDVAopGC54%2BC5g7pPVK2fuAHVxrE5ey%2BKb7dHAbKtlmRAIgG4aiA729TXHUAxD0qezUPeUIUbUUHH4%2Fehl3C1AOZ4UqlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBTU4G7pxzm1ontUvSrrAzG%2BpkvfZ8y%2F4lh9DbGkaFWaay2A%2F%2BeWqr3Zj9VbpjJZhprYR1A5xLlY3NQr2Qd9WvaJ25%2FQqL6CYQch5VW0aJ4T6gQEcRe89r7K60gTpMG56TipYIiQXxkWJuiampvNvqUSg1VnUHEquI2SILFWd%2FaagRchRKfVx1OGQuyTPjuuYfFRyQdLQwkME4dccVEGwc6w6XZcJH6%2FpWbIss7LgGZFEHYDu00EFxgkNljgrnO%2FMggh3mapeqpqbogVF4tkNqSBJ5HK2Ol5PsU2derXMWPuan1KMKJLfVDbsSkAqfxsK6y1uMYomB7ZAkcxt3ilyiFMcxQMQf5Vch0sjViZvj92dF8NvAYsGHj3%2FXX%2Ftbv09cg%2BiryFMBNx7mQLxfsl%2BCpHUMqc4GKEkxmEmzEZrFVma8Y8JbUw%2BVJgQ%2BvQIKRC3fOnNy1%2FzDCHOocyCPJ59x6zhyCGKoU78PZmYDs4zwy5u2cRbt4BDKaPnTWIM5RByg6hp5%2BdGPJNFqckZRU2cqpbs8iAipLBTMh5l3k6PAGUV7f5X3r0W5VT9AXqST1Rcz7wrTXP5sAFe3b0lDM07WEGS9NQ6jTPVLgDiqF9LOuyiYMyaH8BiJMBpHzqRseQyVwxcQ0bRCZ1IykTXYPv0k2Q0k8bCfunn41dMJLhxdkGOpYBdgFANH%2FcGDECUKEQF4yJ%2FBbdITu3Kh3V4VJl4liNJ1c4H66V88YQSnjPPxomUfpJ%2BV5reBheQrAPZLJGRa%2Badx7STeiB51l3Jf8w1dtNGZsX0rSR5I%2FeXmvIdi6es%2Bj7Ma6MZKyDr25k%2BfUbOMumBnjzuaK%2B9iWG%2BtOHuc%2BTCjsxq%2FA9GG1oqfGGPd9ur5ca2jokZPdQ&X-Amz-Signature=5d2af51b79bbb5add700fcabb9109fecf396840e2f65bf877fc470983852ad8c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f4e55ef5fcb8ce48&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2UXC7ZA%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T001250Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDVAopGC54%2BC5g7pPVK2fuAHVxrE5ey%2BKb7dHAbKtlmRAIgG4aiA729TXHUAxD0qezUPeUIUbUUHH4%2Fehl3C1AOZ4UqlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBTU4G7pxzm1ontUvSrrAzG%2BpkvfZ8y%2F4lh9DbGkaFWaay2A%2F%2BeWqr3Zj9VbpjJZhprYR1A5xLlY3NQr2Qd9WvaJ25%2FQqL6CYQch5VW0aJ4T6gQEcRe89r7K60gTpMG56TipYIiQXxkWJuiampvNvqUSg1VnUHEquI2SILFWd%2FaagRchRKfVx1OGQuyTPjuuYfFRyQdLQwkME4dccVEGwc6w6XZcJH6%2FpWbIss7LgGZFEHYDu00EFxgkNljgrnO%2FMggh3mapeqpqbogVF4tkNqSBJ5HK2Ol5PsU2derXMWPuan1KMKJLfVDbsSkAqfxsK6y1uMYomB7ZAkcxt3ilyiFMcxQMQf5Vch0sjViZvj92dF8NvAYsGHj3%2FXX%2Ftbv09cg%2BiryFMBNx7mQLxfsl%2BCpHUMqc4GKEkxmEmzEZrFVma8Y8JbUw%2BVJgQ%2BvQIKRC3fOnNy1%2FzDCHOocyCPJ59x6zhyCGKoU78PZmYDs4zwy5u2cRbt4BDKaPnTWIM5RByg6hp5%2BdGPJNFqckZRU2cqpbs8iAipLBTMh5l3k6PAGUV7f5X3r0W5VT9AXqST1Rcz7wrTXP5sAFe3b0lDM07WEGS9NQ6jTPVLgDiqF9LOuyiYMyaH8BiJMBpHzqRseQyVwxcQ0bRCZ1IykTXYPv0k2Q0k8bCfunn41dMJLhxdkGOpYBdgFANH%2FcGDECUKEQF4yJ%2FBbdITu3Kh3V4VJl4liNJ1c4H66V88YQSnjPPxomUfpJ%2BV5reBheQrAPZLJGRa%2Badx7STeiB51l3Jf8w1dtNGZsX0rSR5I%2FeXmvIdi6es%2Bj7Ma6MZKyDr25k%2BfUbOMumBnjzuaK%2B9iWG%2BtOHuc%2BTCjsxq%2FA9GG1oqfGGPd9ur5ca2jokZPdQ&X-Amz-Signature=a1be383e1e3a1f3162ad8b6da22c23984412cb0c6f686b39ce4cd420b520ec2b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a8607f0f29f52ded&x-notion-source=api)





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







