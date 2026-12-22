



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UKPPEPLZ%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T001140Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCICmI4dKGuFRdn%2BspSrkZBset77PhbZeeVGP4CPOeG8y%2BAiEAofzSLc%2B3EY3WEypXBti5c6gi7tjtsqNb7C8MGuRWSicqjgQIIBAAGgw2Mzc0MjMxODM4MDUiDNR7mwksO%2Frgno80lirrA3bOlsrNOUofdfWxJPn1i2IixkwXVK2z9IsF8L3gNcJXGRffBi5TKvNPgQXBMNKs4DexHfn3A9U9eYlk0s%2B7iublJ4mH4P5uEDPOZP9cyE7%2FkvjGLVHc%2BNl2OIO1zdQLR3rFaY%2BHVJ4IanxfFfzsQYTUWEUkhJZ0NcPU3hK51kcm6mlh47SCjyq%2FTkYe0GADAvrJrKyjGZ0gRHHMm85EVpoBeq9YelrMdlA8Ww6TtLJYkyft5j5y7sQijOvTs2L6sjX8sSWbf3ZWsfHh4cxuwt7yEXl2BKJpXaRzZ6W9SnfykJpHX0ajNASaeml001Lz7DrVPjnkmc9e2T6mQA1LOuQnpyp1ab7aFVMt2wcdpIHyykMAI508Un9GzlSYvsequwQfVCZjfAkyI4momvok5vm8keoo%2B4niWA%2BtkoTwYwMaOW7b4t27t0K%2BH5k3fmkh75eLZhewGVru8tp33EsSui2oIPq57z8ViS8IzRbZmn%2BjxVJwZu%2FChe37RC1S1cdVqJsIxL1SbodsSBow4eGuzSaA7rxQcTK2%2F2Nmk4yvT4Nu3zoY2WDg%2F0K69gk%2BRzQibVaw2dZRuCd7HpKjyajAxX6c%2BSrEhpw%2BMD0TSAtHxaeSxiwc3o79ZBdiE7YKhhk1Z0KqTlGWM2%2BuseULMKTmptkGOpYBCXhhN8gsYqILtIx0rb6jG25JmMuQCcOr94ePLWvu94yVYmGfhyeuAe%2FabMnG8NvP1kIv9cbCPMbYP5oZR41Nr1eesZPiLJaT9Wz3RH3HZYqqC%2F9Zk%2FYvWVziRh3jrJUROZUE3w0l30EM0hKdzLdhj1aMGAeEuiTI%2BG3rN9OaI7dDPbKIhJh%2BA344TmF57%2BneX2mCqOKW&X-Amz-Signature=d1919f077cffb9696c22619c91f88c967a4d2ee3f4497f1d15135411f61f2fd0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c0f15a51823c3b4b&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UKPPEPLZ%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T001140Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCICmI4dKGuFRdn%2BspSrkZBset77PhbZeeVGP4CPOeG8y%2BAiEAofzSLc%2B3EY3WEypXBti5c6gi7tjtsqNb7C8MGuRWSicqjgQIIBAAGgw2Mzc0MjMxODM4MDUiDNR7mwksO%2Frgno80lirrA3bOlsrNOUofdfWxJPn1i2IixkwXVK2z9IsF8L3gNcJXGRffBi5TKvNPgQXBMNKs4DexHfn3A9U9eYlk0s%2B7iublJ4mH4P5uEDPOZP9cyE7%2FkvjGLVHc%2BNl2OIO1zdQLR3rFaY%2BHVJ4IanxfFfzsQYTUWEUkhJZ0NcPU3hK51kcm6mlh47SCjyq%2FTkYe0GADAvrJrKyjGZ0gRHHMm85EVpoBeq9YelrMdlA8Ww6TtLJYkyft5j5y7sQijOvTs2L6sjX8sSWbf3ZWsfHh4cxuwt7yEXl2BKJpXaRzZ6W9SnfykJpHX0ajNASaeml001Lz7DrVPjnkmc9e2T6mQA1LOuQnpyp1ab7aFVMt2wcdpIHyykMAI508Un9GzlSYvsequwQfVCZjfAkyI4momvok5vm8keoo%2B4niWA%2BtkoTwYwMaOW7b4t27t0K%2BH5k3fmkh75eLZhewGVru8tp33EsSui2oIPq57z8ViS8IzRbZmn%2BjxVJwZu%2FChe37RC1S1cdVqJsIxL1SbodsSBow4eGuzSaA7rxQcTK2%2F2Nmk4yvT4Nu3zoY2WDg%2F0K69gk%2BRzQibVaw2dZRuCd7HpKjyajAxX6c%2BSrEhpw%2BMD0TSAtHxaeSxiwc3o79ZBdiE7YKhhk1Z0KqTlGWM2%2BuseULMKTmptkGOpYBCXhhN8gsYqILtIx0rb6jG25JmMuQCcOr94ePLWvu94yVYmGfhyeuAe%2FabMnG8NvP1kIv9cbCPMbYP5oZR41Nr1eesZPiLJaT9Wz3RH3HZYqqC%2F9Zk%2FYvWVziRh3jrJUROZUE3w0l30EM0hKdzLdhj1aMGAeEuiTI%2BG3rN9OaI7dDPbKIhJh%2BA344TmF57%2BneX2mCqOKW&X-Amz-Signature=f0628d11dc72f3f4e04947cac9565b4681e0bcb9a71e92a2bef5dbcfba64dc0c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=39cb0b1021acca29&x-notion-source=api)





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







