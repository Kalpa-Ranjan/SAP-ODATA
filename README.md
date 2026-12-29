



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QTLXCOBQ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T060742Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAEaCXVzLXdlc3QtMiJIMEYCIQDdH835W3c4vR8BhDLj2E9DuqvvmI%2FNgSs4G9yKc%2BwI9wIhAKCtjvoGStYzefSbEasMjySX3js4OnaNgzJXa7aDqycHKpcECMr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwmZd8eWTL26oLZTvQq6wODmTjXwLA%2Ff3MonyCGMle0JAxO%2BMOkVWc6rXTSTTE%2FCMc4FU%2BFux4YcQjOTMk%2BRJdUIb67N%2BntbYJCxcMBteR%2BU%2BN%2BtQ5qDWr4O7xPBkdvFPNe6ZhccnUkRs8vRLhK4UgWUmvUHKnIG1v7Q6H1HEZjtSoEBiiNDlqtg1%2Fy5uknsNOGi3qOlvq%2FElqXJsoyK2Kqa244S5VrHsN8rb3Z8rhGvoPNBrqrQAxcEdIQ4Z9WyAppmUxaZ2%2FA1IkeUaa1pYpPwCG9965HcOBVx29kAVA%2FIHATdH2CUbEA9w0uoUX4rR7MH3d8qFHSTJj8iHCGSW42SVKIsZNQyV7hKjIoT73RkD%2FG358%2FXzxeH4l%2BvRYc2gl8P6OMbW%2BIXA3XXU9eNyFRd6gK0EUlJnn5fXZAa%2FxqYFfxmJ3W0HbFLpZQhwqqA56zzKCXXiYLMiaY9%2BaOkGolJ5sSIPf%2FZzAFoRVeMMnxShKPbjMEbgDgEBiUsr7DRJcir6rQmc0LSfqFurPLtDdjxyZHyMOFqHoNaM3FuRKDBKivODZWlhJJa2tLNPBRRr3hsZTSgZj6lojJSCq8OouwCCENUbdVn2PTrrjDEOjLYJljBIyt%2BlCD4Py9nNxeRGyxXfO14Yrv%2F8%2BsXqfmSTYVi03bqzr%2FdGoHsjCziczZBjqVAdpaiovu%2FsBvP8KHy5Bsv%2B7Ay57JxW4PW5BlFmNdMIAuBJEqF%2Fu3nkMq1S%2FNd8XV7p7ffX6Ky8us1156Tve4U0QDu0ZJTVwuXcUcVJWNEDXIU29a9F6tvRdZ4xI%2FtQqxV1QgGt30jbsbQIeFvKjaaG8rZ%2BtTN0bkRtAR%2BiCwPyz1LnYQYP3GGn6y2ULetetX1C9nmxJP&X-Amz-Signature=0dcad2dd53930f67a3965cd3b2982e149cf94219ecfbac5c4558af0d0dcea12c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b1824f94bc368d47&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QTLXCOBQ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T060742Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAEaCXVzLXdlc3QtMiJIMEYCIQDdH835W3c4vR8BhDLj2E9DuqvvmI%2FNgSs4G9yKc%2BwI9wIhAKCtjvoGStYzefSbEasMjySX3js4OnaNgzJXa7aDqycHKpcECMr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwmZd8eWTL26oLZTvQq6wODmTjXwLA%2Ff3MonyCGMle0JAxO%2BMOkVWc6rXTSTTE%2FCMc4FU%2BFux4YcQjOTMk%2BRJdUIb67N%2BntbYJCxcMBteR%2BU%2BN%2BtQ5qDWr4O7xPBkdvFPNe6ZhccnUkRs8vRLhK4UgWUmvUHKnIG1v7Q6H1HEZjtSoEBiiNDlqtg1%2Fy5uknsNOGi3qOlvq%2FElqXJsoyK2Kqa244S5VrHsN8rb3Z8rhGvoPNBrqrQAxcEdIQ4Z9WyAppmUxaZ2%2FA1IkeUaa1pYpPwCG9965HcOBVx29kAVA%2FIHATdH2CUbEA9w0uoUX4rR7MH3d8qFHSTJj8iHCGSW42SVKIsZNQyV7hKjIoT73RkD%2FG358%2FXzxeH4l%2BvRYc2gl8P6OMbW%2BIXA3XXU9eNyFRd6gK0EUlJnn5fXZAa%2FxqYFfxmJ3W0HbFLpZQhwqqA56zzKCXXiYLMiaY9%2BaOkGolJ5sSIPf%2FZzAFoRVeMMnxShKPbjMEbgDgEBiUsr7DRJcir6rQmc0LSfqFurPLtDdjxyZHyMOFqHoNaM3FuRKDBKivODZWlhJJa2tLNPBRRr3hsZTSgZj6lojJSCq8OouwCCENUbdVn2PTrrjDEOjLYJljBIyt%2BlCD4Py9nNxeRGyxXfO14Yrv%2F8%2BsXqfmSTYVi03bqzr%2FdGoHsjCziczZBjqVAdpaiovu%2FsBvP8KHy5Bsv%2B7Ay57JxW4PW5BlFmNdMIAuBJEqF%2Fu3nkMq1S%2FNd8XV7p7ffX6Ky8us1156Tve4U0QDu0ZJTVwuXcUcVJWNEDXIU29a9F6tvRdZ4xI%2FtQqxV1QgGt30jbsbQIeFvKjaaG8rZ%2BtTN0bkRtAR%2BiCwPyz1LnYQYP3GGn6y2ULetetX1C9nmxJP&X-Amz-Signature=e415a7ee9192698d8e67c7d72c595841769daed720b86739cbe76541b99148d2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=638a7222cc1d5f54&x-notion-source=api)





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







