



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46642RYQZ5T%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCAup3JEXJoZBIJQHKL7S7BwINgg5goHV3qFIy0vGdPSgIhAOjEduC3zWQasCTpTy5dtx9CC67ICsxbMvTRhMOdGbT4KogECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwsVLReJqK%2F%2Byw%2BPGsq3AOljzKthkVSj%2FffcTiddQRALAM2GPe8%2FK9ytoVoQKkT8RIGWXvuanU68vzb86wyCRgwgNZHgQ2zrpO0dbn%2BUz%2FVYEtOrZOGc5BAxnCiTZ8uFYNCjzYbmAABXRjSoU%2BQIJzLqCQMmRWy9up5bmqqRqMnXWz7knBFDBRPZDTIr2K7jeYLkRFlmPn3RVuYfxqTG1wje3Zl4uplOunks1KjmsHJflKa%2BhBT9T96NDXBEW5tOM%2F1A3HSAxMEKRa886p%2B5yj1rzrijfyZV5jZBP0XLTpaBP%2BhsI5EMrsqtlu%2FZCUfdZxB5%2F6PZ0LkEfqGI1ZslHpJ50xC5ywI8LJBoiZLv2ZKIjnX0GBZCPHm%2BZtNg%2Fq3rhIZwS2gbitW2i54dwevqsKsXdsdz2A8F%2FqMLt07iwOexPX6u%2BTVYL5LuRrZsJrqEfp%2FvX25I42%2F9OqS7CLQ3Dp7UXHRrsK5IUr7ReqJqyytouw1tksZ8OKXnT0dOhwlYnwKPnMFoi5B4g5X3Fhfeiy%2F5NCDfRUpQy8MLqUc3taoPGEv9PuLEVkwZcPOYqc8w7rY8D6WDnleHgWeKxzmSGOVq0BorhVqc49Wf1caWgDqm3ul5triVwWTLsUZGtY9RuVgNUvkPvGWcIt03DDp947ZBjqkAVL3ygSf7O2bH0KWgjaTYPxz9EXQdRmdU7d2a%2FYQ03cFynW5XrslMIW5%2FVWes4xBKPf4HHdWR7rR%2BwVhLfkhhckcpETE1hZi100H72ouBTiLROMTTp4fuiQsWrUp0R4QZqVLzi%2FgIFI1mudv8OLMEOMfX4C%2B7483Y3NX4fILwwNtaP5AZ%2BCBLCAoZylRdWfZrK6bEf0pJIDula9u8WLRTzUenQ03&X-Amz-Signature=6aad3bb93a8e8574a0f03a6306c9cbafb94425c432b7cfcc34ca1a5464d5ad2a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b05d9d4b9bc9fb2c&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46642RYQZ5T%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCAup3JEXJoZBIJQHKL7S7BwINgg5goHV3qFIy0vGdPSgIhAOjEduC3zWQasCTpTy5dtx9CC67ICsxbMvTRhMOdGbT4KogECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwsVLReJqK%2F%2Byw%2BPGsq3AOljzKthkVSj%2FffcTiddQRALAM2GPe8%2FK9ytoVoQKkT8RIGWXvuanU68vzb86wyCRgwgNZHgQ2zrpO0dbn%2BUz%2FVYEtOrZOGc5BAxnCiTZ8uFYNCjzYbmAABXRjSoU%2BQIJzLqCQMmRWy9up5bmqqRqMnXWz7knBFDBRPZDTIr2K7jeYLkRFlmPn3RVuYfxqTG1wje3Zl4uplOunks1KjmsHJflKa%2BhBT9T96NDXBEW5tOM%2F1A3HSAxMEKRa886p%2B5yj1rzrijfyZV5jZBP0XLTpaBP%2BhsI5EMrsqtlu%2FZCUfdZxB5%2F6PZ0LkEfqGI1ZslHpJ50xC5ywI8LJBoiZLv2ZKIjnX0GBZCPHm%2BZtNg%2Fq3rhIZwS2gbitW2i54dwevqsKsXdsdz2A8F%2FqMLt07iwOexPX6u%2BTVYL5LuRrZsJrqEfp%2FvX25I42%2F9OqS7CLQ3Dp7UXHRrsK5IUr7ReqJqyytouw1tksZ8OKXnT0dOhwlYnwKPnMFoi5B4g5X3Fhfeiy%2F5NCDfRUpQy8MLqUc3taoPGEv9PuLEVkwZcPOYqc8w7rY8D6WDnleHgWeKxzmSGOVq0BorhVqc49Wf1caWgDqm3ul5triVwWTLsUZGtY9RuVgNUvkPvGWcIt03DDp947ZBjqkAVL3ygSf7O2bH0KWgjaTYPxz9EXQdRmdU7d2a%2FYQ03cFynW5XrslMIW5%2FVWes4xBKPf4HHdWR7rR%2BwVhLfkhhckcpETE1hZi100H72ouBTiLROMTTp4fuiQsWrUp0R4QZqVLzi%2FgIFI1mudv8OLMEOMfX4C%2B7483Y3NX4fILwwNtaP5AZ%2BCBLCAoZylRdWfZrK6bEf0pJIDula9u8WLRTzUenQ03&X-Amz-Signature=45592e8d64f7937387e05b6e67295fed98ee0b45a4e60f3649e10231377a8d50&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=98b79a00fe1e3089&x-notion-source=api)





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







