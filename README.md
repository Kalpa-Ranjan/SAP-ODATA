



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667PRHAFK2%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T061004Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJGMEQCIAKsnqPMGB1A3ULJ2pim3HvukSMAkwd%2BsIg6F0ZhdiftAiAysykoki0Li2VMGNqYK1fL3M6ybo2i5%2F41FBjxnNyFqSr%2FAwgaEAAaDDYzNzQyMzE4MzgwNSIM78Xg5bnkaqP4bQjuKtwDh03GTBgy8RODhxDQTxKxxXOOFfbErn0dqOw7U9U%2F3DlFtQ2uw1wgQZ1UNGlZZNh2AkrgyBuoiYAOhpTXgAdP06ZgSTGzI1Vxuzwwz5t2vDHO6gmVFikfINEEl%2B9cyi0YeCZ3SfqNgwfBHNnseOtu%2BpG7%2B2xopwxZpa3A9wuWdAL6YtvKyfrdTZXqAkZhZyqKTnVtHViCIMwnA%2BDUx0ct%2BPc8nQGINPEyw0U7ghasnKwCdR7PLavsc9WPXP%2FZfF0FCNTDQmkz2hRG1DEBRMd%2F8Vfmq76Dx3Jb%2BzwQma3ehBAExa8vD0CdrGvpJXfBM4Fgk6XI9QUBkwIt350i2krtSo3mVilly03s1TvryndUHwVtoE4vGn5yHnZ%2FO5rfP4bYI%2B5TvMSUFS%2BbkaFao8a5MP%2F222UUXF8G8W2Ri6k5vWV2qv93tv%2BAnWOPwxdvrBLRBOZ5Wz77NDKXCT7Ar6dBt%2B4WxHvctWmS%2BjZoSnneMwNeWkNKwIPry3s2YM%2FxopviLwp9O6baoH72Z1h78yjbHFXCQ095y34GuN6MV93OeGEwyj2VkzWZRH6j6phV8%2F%2FlSgTZIfCSt8IwlcD7C5JNP19JHyLodrx9d6%2B2%2BvmOy9tqGHpjKaeUHgdhZEowmJft2AY6pgETnvL83ldtuTqEGFcPcwQikyXm%2FBtuFQEKrmJzCIHWZZwSumUhJ9z5LmbFYIMHc%2BVqYv7MxooFXDlVW4TWt7a7wCItsrji0dXzejFW8olCX0QK69XX1ArKRdyyW66qOQOtIqiQe0CG1H4IW%2BmqvqU9aaT2X4COWNyDulJIttWfpxnS376UD2Aaul172Ni9lf9sYIpJ4enRif8kzn9oiIk0M9cEZ1pM&X-Amz-Signature=8cf70944919cb7461631d80d77f497fa5e6ae7918f94ff0a15e152d64903d263&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667PRHAFK2%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T061004Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJGMEQCIAKsnqPMGB1A3ULJ2pim3HvukSMAkwd%2BsIg6F0ZhdiftAiAysykoki0Li2VMGNqYK1fL3M6ybo2i5%2F41FBjxnNyFqSr%2FAwgaEAAaDDYzNzQyMzE4MzgwNSIM78Xg5bnkaqP4bQjuKtwDh03GTBgy8RODhxDQTxKxxXOOFfbErn0dqOw7U9U%2F3DlFtQ2uw1wgQZ1UNGlZZNh2AkrgyBuoiYAOhpTXgAdP06ZgSTGzI1Vxuzwwz5t2vDHO6gmVFikfINEEl%2B9cyi0YeCZ3SfqNgwfBHNnseOtu%2BpG7%2B2xopwxZpa3A9wuWdAL6YtvKyfrdTZXqAkZhZyqKTnVtHViCIMwnA%2BDUx0ct%2BPc8nQGINPEyw0U7ghasnKwCdR7PLavsc9WPXP%2FZfF0FCNTDQmkz2hRG1DEBRMd%2F8Vfmq76Dx3Jb%2BzwQma3ehBAExa8vD0CdrGvpJXfBM4Fgk6XI9QUBkwIt350i2krtSo3mVilly03s1TvryndUHwVtoE4vGn5yHnZ%2FO5rfP4bYI%2B5TvMSUFS%2BbkaFao8a5MP%2F222UUXF8G8W2Ri6k5vWV2qv93tv%2BAnWOPwxdvrBLRBOZ5Wz77NDKXCT7Ar6dBt%2B4WxHvctWmS%2BjZoSnneMwNeWkNKwIPry3s2YM%2FxopviLwp9O6baoH72Z1h78yjbHFXCQ095y34GuN6MV93OeGEwyj2VkzWZRH6j6phV8%2F%2FlSgTZIfCSt8IwlcD7C5JNP19JHyLodrx9d6%2B2%2BvmOy9tqGHpjKaeUHgdhZEowmJft2AY6pgETnvL83ldtuTqEGFcPcwQikyXm%2FBtuFQEKrmJzCIHWZZwSumUhJ9z5LmbFYIMHc%2BVqYv7MxooFXDlVW4TWt7a7wCItsrji0dXzejFW8olCX0QK69XX1ArKRdyyW66qOQOtIqiQe0CG1H4IW%2BmqvqU9aaT2X4COWNyDulJIttWfpxnS376UD2Aaul172Ni9lf9sYIpJ4enRif8kzn9oiIk0M9cEZ1pM&X-Amz-Signature=f27dcccdbf5c614d0930932aece6c1285bc5528adfb6cdb3c677140b45fdecb6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







