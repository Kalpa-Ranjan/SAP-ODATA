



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TZ6VHNFM%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T061215Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJHMEUCIFU6nGhX1vS%2F2RA2atme2Ax1ll%2BIK5v5oGgvtZvZjXicAiEAsEPzsyanqOX802QNkGtBXieRfP9nK5YXa4L%2FP7ajnyIq%2FwMIFhAAGgw2Mzc0MjMxODM4MDUiDFIml7XZtWGmzvUafCrcAy4oOcsggd3FTKuf6hXbD%2FMI%2Fo4Wbktg%2FfnJ2sICnRXBWitHPQV72kZBNRBVlImgMTjScvuUj7M9g%2BoB2j0HQls2ptjn8JKQ7NmFJ7UTvbDNhq%2Boj6wLdXeiPNeNhmvTLXVGn8KbdajHxlBoAMvYz%2Bz3ZU11%2B4roWNY20IXea%2FLtLqIIbLhlD3v1BfwlhnivrjC9nShY9O1huWbvfXe6TOcULX6XYH3XHTVsbi5eW6aAULloOkwWlgo9T3Z2umKphJcMT0T6Zp4zrPvuRTjPDshBRBxBdxwmY5skRXABY%2BjGOagNA7MB1Tv3w717KDLvL03%2FvKdQJRK5L4URw2Nu1ehY%2BFavUGOE1uNLb1aW%2BLLCTwJFNYnCXzutk1iG%2BSx7iw5pA0YBSH1cArDwAvFZuomOoQ7QM3XpznMFAb10aWpV50MoQr%2BPq9Cn70ZHVtC5mtriCtfdhbNas%2F8wtW%2F5dax0zxd4zOfGQZy6NpSF4dpf0ajZ3JjBAHyP0WqdQ89OMu8a75xgIEafRJ4HKe0mowFTnbrTxqTubsgT9StCEEhJftY2UgQU%2BPBGNnV0ekFicKmGiyvh5Ez0DNH%2BfyKvXrGbmGQ9VEvbig6GmnZhiaitN9rYPKBW99acTRsHMPqRtNgGOqUBWw4Aw9jKSSTeyH8Ukg7AWPH2P%2FDtRZN%2FGeLBDdVGiFf2hC3KnrZrlOv27%2B3mhSoCcDDxkUA5%2Bv3sN4yhO053cQVT2D4Fc%2Fo3LhOG0s8MY4AurZU%2B1Tm6dIXzUEN43xN3JbzzCT9GChV9172bVHh6RTrXTU9%2FAjRGxaeNk700nVobk%2B%2F36%2B7opY6vfd5tj0ExjmDK5PW0vEm0qOR9tW1r1B5wd7Ok&X-Amz-Signature=f7c34d3aee7dc2e39c1bd166ab8f117e808b4f3db2662b100eeb86a429088570&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TZ6VHNFM%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T061215Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJHMEUCIFU6nGhX1vS%2F2RA2atme2Ax1ll%2BIK5v5oGgvtZvZjXicAiEAsEPzsyanqOX802QNkGtBXieRfP9nK5YXa4L%2FP7ajnyIq%2FwMIFhAAGgw2Mzc0MjMxODM4MDUiDFIml7XZtWGmzvUafCrcAy4oOcsggd3FTKuf6hXbD%2FMI%2Fo4Wbktg%2FfnJ2sICnRXBWitHPQV72kZBNRBVlImgMTjScvuUj7M9g%2BoB2j0HQls2ptjn8JKQ7NmFJ7UTvbDNhq%2Boj6wLdXeiPNeNhmvTLXVGn8KbdajHxlBoAMvYz%2Bz3ZU11%2B4roWNY20IXea%2FLtLqIIbLhlD3v1BfwlhnivrjC9nShY9O1huWbvfXe6TOcULX6XYH3XHTVsbi5eW6aAULloOkwWlgo9T3Z2umKphJcMT0T6Zp4zrPvuRTjPDshBRBxBdxwmY5skRXABY%2BjGOagNA7MB1Tv3w717KDLvL03%2FvKdQJRK5L4URw2Nu1ehY%2BFavUGOE1uNLb1aW%2BLLCTwJFNYnCXzutk1iG%2BSx7iw5pA0YBSH1cArDwAvFZuomOoQ7QM3XpznMFAb10aWpV50MoQr%2BPq9Cn70ZHVtC5mtriCtfdhbNas%2F8wtW%2F5dax0zxd4zOfGQZy6NpSF4dpf0ajZ3JjBAHyP0WqdQ89OMu8a75xgIEafRJ4HKe0mowFTnbrTxqTubsgT9StCEEhJftY2UgQU%2BPBGNnV0ekFicKmGiyvh5Ez0DNH%2BfyKvXrGbmGQ9VEvbig6GmnZhiaitN9rYPKBW99acTRsHMPqRtNgGOqUBWw4Aw9jKSSTeyH8Ukg7AWPH2P%2FDtRZN%2FGeLBDdVGiFf2hC3KnrZrlOv27%2B3mhSoCcDDxkUA5%2Bv3sN4yhO053cQVT2D4Fc%2Fo3LhOG0s8MY4AurZU%2B1Tm6dIXzUEN43xN3JbzzCT9GChV9172bVHh6RTrXTU9%2FAjRGxaeNk700nVobk%2B%2F36%2B7opY6vfd5tj0ExjmDK5PW0vEm0qOR9tW1r1B5wd7Ok&X-Amz-Signature=e3eca5660d04a7f93465281b56efa3cb15ac14aa86b5dadd07672a98a69cfacc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







