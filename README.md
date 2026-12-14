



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3B4DVKU%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T061343Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC5tGAY9sZSZZquixAXN2hE7sFcHms7aafM%2Btbr1X1nhAiEA2K9mUbNrA9vBZUbnGi4SWhu0wVXxjye6ZIaKAhvSGxwq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDOX1tNx9m%2F8yh%2Fe2OyrcA%2Bk97lMXdaa3Ctdt8nOtT%2B4iWhg4uxH3wbpegxkn7YVRdPL72FVOZEL62uNSqiSaW3t7G5NgSUJw7iDq%2F1zdZ25CjqtOzbUfbGmib0DWdqYSSP8u3uGl9ni1DUim%2B1LUGILXu%2BSzlCh%2BpJ3m87QZbAiGppjvj%2Fg11C0Bqj9Zl6JLPCmctfAdhh%2B1O2AVWLlz9VrH5j5Yr4mPHOICxRhjMnlQeaCsPM94%2FewD48whKYC3EYWTJQHCt%2F%2FxBXzrn%2Fv8gAh6uBDiFOe2qgik8Jq8UVmXhMKVeLK6%2BfSNg5xZ7FxXER4FQiZreDl%2BBNjXh0lh6nlxD%2FhMnkxybR82K1%2FkHyNCj4E1fP3UnWSrah2vS97TpB93zZ16AlXd7Se4VlYsVfxKZgY6HIwxHV38xi4%2BoYudsO8A%2FPZ68TUWmXVWgbqTy4T9cGaiweeor5CfNDBGcQmP9LYxU3Poa6atzZO3Y3ga%2BSY%2FXqwg2PeeOvIcQWZpuCJmz49pvb7NtSpWX62gnwXJcGh6EtyS7ZRwd%2BSJS6IBKqZ9jgUfk9MP9kjK11rczs48drDCKO4wCzaepmLCGQRbOP%2Fmd86N%2BZPpkCXovFDbzzJlx5rvcECtZsYuv5gNu9JI6CK2kjhiWMGRML3w%2FdgGOqUBlmgaXskm0itYrOKUH5vOCuiwN%2FFX6vX%2BrsIWIvBs%2FUSxRPAjwX8gK%2BtB1ByiS3pgG01A6wZsx3MzlMao0A6w9zARSh5oz%2FfNypyyUsKUhB%2B9KCWTl8kuYnKup1zfKuYydWWJG1xaprjdGLkhfQYNywrcfrZbL8p7bPLXCyJgIvz%2F72eFAWVsY5y2EirpYrXsFcf%2Bn27qjQobl%2BGXusQHB0lhCbSE&X-Amz-Signature=ae3a4025ca4ed86ea9794a19cca24aa8eb78f90e9b498c0ee23207200ee15220&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=948465a2bc029737&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3B4DVKU%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T061343Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC5tGAY9sZSZZquixAXN2hE7sFcHms7aafM%2Btbr1X1nhAiEA2K9mUbNrA9vBZUbnGi4SWhu0wVXxjye6ZIaKAhvSGxwq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDOX1tNx9m%2F8yh%2Fe2OyrcA%2Bk97lMXdaa3Ctdt8nOtT%2B4iWhg4uxH3wbpegxkn7YVRdPL72FVOZEL62uNSqiSaW3t7G5NgSUJw7iDq%2F1zdZ25CjqtOzbUfbGmib0DWdqYSSP8u3uGl9ni1DUim%2B1LUGILXu%2BSzlCh%2BpJ3m87QZbAiGppjvj%2Fg11C0Bqj9Zl6JLPCmctfAdhh%2B1O2AVWLlz9VrH5j5Yr4mPHOICxRhjMnlQeaCsPM94%2FewD48whKYC3EYWTJQHCt%2F%2FxBXzrn%2Fv8gAh6uBDiFOe2qgik8Jq8UVmXhMKVeLK6%2BfSNg5xZ7FxXER4FQiZreDl%2BBNjXh0lh6nlxD%2FhMnkxybR82K1%2FkHyNCj4E1fP3UnWSrah2vS97TpB93zZ16AlXd7Se4VlYsVfxKZgY6HIwxHV38xi4%2BoYudsO8A%2FPZ68TUWmXVWgbqTy4T9cGaiweeor5CfNDBGcQmP9LYxU3Poa6atzZO3Y3ga%2BSY%2FXqwg2PeeOvIcQWZpuCJmz49pvb7NtSpWX62gnwXJcGh6EtyS7ZRwd%2BSJS6IBKqZ9jgUfk9MP9kjK11rczs48drDCKO4wCzaepmLCGQRbOP%2Fmd86N%2BZPpkCXovFDbzzJlx5rvcECtZsYuv5gNu9JI6CK2kjhiWMGRML3w%2FdgGOqUBlmgaXskm0itYrOKUH5vOCuiwN%2FFX6vX%2BrsIWIvBs%2FUSxRPAjwX8gK%2BtB1ByiS3pgG01A6wZsx3MzlMao0A6w9zARSh5oz%2FfNypyyUsKUhB%2B9KCWTl8kuYnKup1zfKuYydWWJG1xaprjdGLkhfQYNywrcfrZbL8p7bPLXCyJgIvz%2F72eFAWVsY5y2EirpYrXsFcf%2Bn27qjQobl%2BGXusQHB0lhCbSE&X-Amz-Signature=0b7e2256becb9fa37bde160b26bfad87240e65aa5586f3e665f16c3d8e114700&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=86a76f91949ff733&x-notion-source=api)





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







