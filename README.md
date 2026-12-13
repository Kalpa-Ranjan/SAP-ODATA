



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YYNGEA5Y%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T180558Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAuEGOfhmp39Wi%2FN2vX5XqC%2F3tgXzp%2F3%2Fj0lAeCVLubKAiA9AlBAGgGuU6XNWz5IjYM%2BvXrt2UkIl1vUFz4%2F4X5P1Cr%2FAwhaEAAaDDYzNzQyMzE4MzgwNSIM4%2FniIzlavs9oG7DwKtwD0jlKZIdF7siPIi6F9P2Z%2FNcjpZU%2BZoZu0BXbzh6CDYhLZsh%2FBB%2FmZBlJw4QJwz60OUHt1fERqwqmi%2BxK1CjpdDOGwS6DcKUDfZGG3%2FgNRrQl2IxklL6K%2FhdaTJQ7Ep0uBrR1Mkda0mk%2BdJjq1BzjzKlAGEffMozq5kgtcbW6IrTvAmW0IYMBbgvL2Di4W6wvXFLYBubEFwQ%2B1%2FkEmmijPrxCy2yhPk1VZnAS0fjBIfOJRxFRH0U7374YJWGtIc7y2%2Bx4wwbgEs9A%2BRqPGloeabKUzXxRgI5SVUeSwLLDTB7dSxtLRjiQmiU%2BdhroY3xzgr4fAXYJeErt%2FEs4oRoVUs3qqzovscs9wY6YZk%2FYRdMv%2FK4lFK1hKIfxG0PMb75EHjkNc9IUVFq8xupqyz8ARVLeyiCoYVW6aNutspIibrmaSJfv83GLuLrI34UqBoD6D2nm0HtXH1fNLQd5KFBpZQGujGLiwh77cMVNfSO%2Fk%2FwiqcQP%2Fk4HV0KFlFhDzqeJ7NfNFXYVfPUA77olo7viK%2FDwAimM0YIkPvdnGXvJ7ZVm%2BOlZYq09%2BIbSyGsugp0lgIlBJhpUaC%2BIfgdb7O8o7SPrAiA0sPX7L0mcboRfGjCCXo0BYRwfuJ8gZHow2bv72AY6pgGcjb0MiUlSfoL4sV84w4wlX81k0CdKALpaWqm6yFYSIdWL67YbG6Wdem%2BGBVySlvAUTXdpaqZR6et8TIgwNMFd1TvQLgxTPC7cMDaIuukuDntmVh3rDZEoDYdiZFTo%2FtiBN0DGyur5YdVZq0DRc7szVXYYwVl9WrpHq8DBY%2B64k8BgLJ6%2BPm191PUHkvYGjqj3yv1M14NkVPeULEQONmnFBZvsLtBn&X-Amz-Signature=fca90d356c645b5359f67e85023cc0e68db4f24c392caf49f22b9889d338dd87&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4ae0d13257bd4e40&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YYNGEA5Y%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T180559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAuEGOfhmp39Wi%2FN2vX5XqC%2F3tgXzp%2F3%2Fj0lAeCVLubKAiA9AlBAGgGuU6XNWz5IjYM%2BvXrt2UkIl1vUFz4%2F4X5P1Cr%2FAwhaEAAaDDYzNzQyMzE4MzgwNSIM4%2FniIzlavs9oG7DwKtwD0jlKZIdF7siPIi6F9P2Z%2FNcjpZU%2BZoZu0BXbzh6CDYhLZsh%2FBB%2FmZBlJw4QJwz60OUHt1fERqwqmi%2BxK1CjpdDOGwS6DcKUDfZGG3%2FgNRrQl2IxklL6K%2FhdaTJQ7Ep0uBrR1Mkda0mk%2BdJjq1BzjzKlAGEffMozq5kgtcbW6IrTvAmW0IYMBbgvL2Di4W6wvXFLYBubEFwQ%2B1%2FkEmmijPrxCy2yhPk1VZnAS0fjBIfOJRxFRH0U7374YJWGtIc7y2%2Bx4wwbgEs9A%2BRqPGloeabKUzXxRgI5SVUeSwLLDTB7dSxtLRjiQmiU%2BdhroY3xzgr4fAXYJeErt%2FEs4oRoVUs3qqzovscs9wY6YZk%2FYRdMv%2FK4lFK1hKIfxG0PMb75EHjkNc9IUVFq8xupqyz8ARVLeyiCoYVW6aNutspIibrmaSJfv83GLuLrI34UqBoD6D2nm0HtXH1fNLQd5KFBpZQGujGLiwh77cMVNfSO%2Fk%2FwiqcQP%2Fk4HV0KFlFhDzqeJ7NfNFXYVfPUA77olo7viK%2FDwAimM0YIkPvdnGXvJ7ZVm%2BOlZYq09%2BIbSyGsugp0lgIlBJhpUaC%2BIfgdb7O8o7SPrAiA0sPX7L0mcboRfGjCCXo0BYRwfuJ8gZHow2bv72AY6pgGcjb0MiUlSfoL4sV84w4wlX81k0CdKALpaWqm6yFYSIdWL67YbG6Wdem%2BGBVySlvAUTXdpaqZR6et8TIgwNMFd1TvQLgxTPC7cMDaIuukuDntmVh3rDZEoDYdiZFTo%2FtiBN0DGyur5YdVZq0DRc7szVXYYwVl9WrpHq8DBY%2B64k8BgLJ6%2BPm191PUHkvYGjqj3yv1M14NkVPeULEQONmnFBZvsLtBn&X-Amz-Signature=e355a437e0d735f04bb9f783843d9b38f2484532855f6134c84d957859196e20&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=351b7055857957ef&x-notion-source=api)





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







