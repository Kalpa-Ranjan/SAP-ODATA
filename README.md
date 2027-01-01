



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665TE2NFLQ%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T180508Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCIQDGR7xjjUXECjeOlYFaaPcEH%2Fy6pgngDL8AZj83H7TviQIgMfEuCw3I0yKXW2PZbPymwdlc3yBCTLb0oG2RqxHWjTsqjgQIIBAAGgw2Mzc0MjMxODM4MDUiDNPIN1yeruaGS19S8yrrA3nXEKMVcksb4fI4IZZJi9ruRH9a8iKDITqi180iJdHYJvnsxR%2F6AcbeV74kiHWZPH5HKWfx0yg5SRzWPy7L4dBRJOGw0T0m%2B589pQAlGx%2FRGQ96q%2BgPw88iKksrqctr%2Bgsqk%2F3rSG95%2B3Y0gGZrm8aKgjUqaRSJ3CEzgLZyWk3gOy5JiQV%2BHx11ADPQ2Ae7vTgqgurcYqB1G3BbWW5WZrIyJGBsrA8Of%2FSOArDbP8JwCsuXOpUPlEfxHw1w6NPx7CkAycOf%2BupZziShBuOY3GIMVLur0a2ETYIDHP6cg3IzJA%2F7TJGc3rPwIacAqekYI1IE55kx22uoabxg7qj6bbC%2BMAuNAk%2ButADUYyEXx0ff31AJyfkR%2B0H2Fx7lzJ1ewX2zO0FBgbR6MkNb%2BFQQUjCHtg76WXj2NsMcCjVUSZZBG5cna9azfP2icqk2AXwslbEMGNsa4R6bh22Nqyxd1OrfVDfrvIzSkbyIYV16WDJpyPPMpLFjttiMs%2B55hgnHe4hAibFo1Pf88AomKn%2B3yV4JBZ4MMD1IVrQlvQZ6pqVR21ArAjl4nw1%2B1P4%2BQsgZt7uI%2F81bcyqGkQP0vzpfmugKpTWR%2BcXibRcAAXmM7zGWnezNDNfnYruv92K5a52wtm6PbQnC3%2B3x6NWCMJaD39kGOpYBgQZdkYY58Paj50Uggrzis01ms80VLPM9V7uofGEQCQ0rTft5pZLGGEHN1H0gbjUS%2BPQehpMmuUnSehAtMPSNhfKhlJHlyKusIP0FHvzu2LEEbxtKRJcAo%2FG13O%2F64N32yARBAqL9GrEaPpEc%2Ff0OV%2B3vPTTN4s9Wst8ehRXFh7rWXGl0c49EzQCRj9d4xJkq%2Fs7%2Fa3D9&X-Amz-Signature=18e9a79cff1f3749ceaba659d4d4b812e3722a45e5a76f0586a35e841b9fb7e1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=50b588fd93840900&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665TE2NFLQ%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T180508Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCIQDGR7xjjUXECjeOlYFaaPcEH%2Fy6pgngDL8AZj83H7TviQIgMfEuCw3I0yKXW2PZbPymwdlc3yBCTLb0oG2RqxHWjTsqjgQIIBAAGgw2Mzc0MjMxODM4MDUiDNPIN1yeruaGS19S8yrrA3nXEKMVcksb4fI4IZZJi9ruRH9a8iKDITqi180iJdHYJvnsxR%2F6AcbeV74kiHWZPH5HKWfx0yg5SRzWPy7L4dBRJOGw0T0m%2B589pQAlGx%2FRGQ96q%2BgPw88iKksrqctr%2Bgsqk%2F3rSG95%2B3Y0gGZrm8aKgjUqaRSJ3CEzgLZyWk3gOy5JiQV%2BHx11ADPQ2Ae7vTgqgurcYqB1G3BbWW5WZrIyJGBsrA8Of%2FSOArDbP8JwCsuXOpUPlEfxHw1w6NPx7CkAycOf%2BupZziShBuOY3GIMVLur0a2ETYIDHP6cg3IzJA%2F7TJGc3rPwIacAqekYI1IE55kx22uoabxg7qj6bbC%2BMAuNAk%2ButADUYyEXx0ff31AJyfkR%2B0H2Fx7lzJ1ewX2zO0FBgbR6MkNb%2BFQQUjCHtg76WXj2NsMcCjVUSZZBG5cna9azfP2icqk2AXwslbEMGNsa4R6bh22Nqyxd1OrfVDfrvIzSkbyIYV16WDJpyPPMpLFjttiMs%2B55hgnHe4hAibFo1Pf88AomKn%2B3yV4JBZ4MMD1IVrQlvQZ6pqVR21ArAjl4nw1%2B1P4%2BQsgZt7uI%2F81bcyqGkQP0vzpfmugKpTWR%2BcXibRcAAXmM7zGWnezNDNfnYruv92K5a52wtm6PbQnC3%2B3x6NWCMJaD39kGOpYBgQZdkYY58Paj50Uggrzis01ms80VLPM9V7uofGEQCQ0rTft5pZLGGEHN1H0gbjUS%2BPQehpMmuUnSehAtMPSNhfKhlJHlyKusIP0FHvzu2LEEbxtKRJcAo%2FG13O%2F64N32yARBAqL9GrEaPpEc%2Ff0OV%2B3vPTTN4s9Wst8ehRXFh7rWXGl0c49EzQCRj9d4xJkq%2Fs7%2Fa3D9&X-Amz-Signature=b1ca4ad820c47b13a03a26681c53dd5badfc3ed28206f6e7fd1aa27a050f44a0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7adcc30abb22562a&x-notion-source=api)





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







