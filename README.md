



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667MCEG3NT%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T060741Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG8IrzWkFon8zhtmxx7j4AwOU9VF3OdexaDDsUo63m4vAiEAhTQ7Cg0BE5gAxCaAXC5PzVIq6jrEuJ442h4JXrTmt6kqjgQIbRAAGgw2Mzc0MjMxODM4MDUiDAvfd6ClKghYv%2FC6QCrrA5uGkdNeP8g1YMUbQ4IQVG2ovxjefKgs4IJ5kx1TN9OGBaBWpXxQrX3khjCV9OaUWn8OS3kjOPKsKJJgMN%2ByQv%2BqbP8Cb0WVcBh1JXZuDFz%2BnsPJllyHYqql5eYuvetyHuq5VsnKQxHDOxSYu9ua1KoNiNk%2FDNGv%2BSPcMxyBbBHLSmeuUyrcKtb5BAWMsGaeHcGqDI47I3wlnf39sox1%2FLDi%2BwvyR6NYfyXsDGngQyVQK7exZEZFmPZTwO0zD3gt9sMWV83bXQ7qVF6%2Fk9lCPSHjkwqKi9mBtBq%2FDUCU7UqVaxZDdmPRT%2Fnge7vkMKZ%2F4UIN5wRY%2BDHEUdX21jy3eVUuXSd6gx5zqRxfmBlDmWuSwUzai0%2FrWqSZEwMiWd2M%2BuJNp%2FRmmhcQnxoPaMtQvOv54201OlTDYuiJVyjPnXT06%2Bo%2FMUa%2FfddkmmoKI2uK4lEf2Q%2BI55nqbbA%2F9La7FFMXRPlcoFLTWDMUlA%2BQocokKs5w%2Fb6r6X1BetO%2BUrZTCPE2%2B8UGvgclOa4w8LZ4UBsEKtIZ5dNdXohepJKj1cfYTH7UZYad7t9b20nSXocsC94wCmAJTawRQ3%2FUXUTwCATjssG6%2FIJYPsIrGrFQQtwLjrb8SG%2FE%2BtU%2BI9Gr5gSRxNqy4IcQH7knqPQwMKHzt9kGOpYBWiUv7wtolQBkUQQYgIJbldIe85TCPGueF2QzOpt60pGnEKrFCagmrJIsKHc4DzlsCD5HPdIi6aOcPKZKUQo2x3f8HpZFygDod6roinBLko56q2FqCBu250h3ZMKrKH1M23%2FFVD22%2FirZZjM%2BwXAjWPeGUzL7mIuuXBHTaWVjoYdCxdMyBYctYHNBvFUQWTQ%2BR%2B1Ah21u&X-Amz-Signature=f10d53f53322ba116927edc278d6b24ef285b438e3cc1c1da0599aedebcd19d2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f99ce439801f048b&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667MCEG3NT%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T060741Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG8IrzWkFon8zhtmxx7j4AwOU9VF3OdexaDDsUo63m4vAiEAhTQ7Cg0BE5gAxCaAXC5PzVIq6jrEuJ442h4JXrTmt6kqjgQIbRAAGgw2Mzc0MjMxODM4MDUiDAvfd6ClKghYv%2FC6QCrrA5uGkdNeP8g1YMUbQ4IQVG2ovxjefKgs4IJ5kx1TN9OGBaBWpXxQrX3khjCV9OaUWn8OS3kjOPKsKJJgMN%2ByQv%2BqbP8Cb0WVcBh1JXZuDFz%2BnsPJllyHYqql5eYuvetyHuq5VsnKQxHDOxSYu9ua1KoNiNk%2FDNGv%2BSPcMxyBbBHLSmeuUyrcKtb5BAWMsGaeHcGqDI47I3wlnf39sox1%2FLDi%2BwvyR6NYfyXsDGngQyVQK7exZEZFmPZTwO0zD3gt9sMWV83bXQ7qVF6%2Fk9lCPSHjkwqKi9mBtBq%2FDUCU7UqVaxZDdmPRT%2Fnge7vkMKZ%2F4UIN5wRY%2BDHEUdX21jy3eVUuXSd6gx5zqRxfmBlDmWuSwUzai0%2FrWqSZEwMiWd2M%2BuJNp%2FRmmhcQnxoPaMtQvOv54201OlTDYuiJVyjPnXT06%2Bo%2FMUa%2FfddkmmoKI2uK4lEf2Q%2BI55nqbbA%2F9La7FFMXRPlcoFLTWDMUlA%2BQocokKs5w%2Fb6r6X1BetO%2BUrZTCPE2%2B8UGvgclOa4w8LZ4UBsEKtIZ5dNdXohepJKj1cfYTH7UZYad7t9b20nSXocsC94wCmAJTawRQ3%2FUXUTwCATjssG6%2FIJYPsIrGrFQQtwLjrb8SG%2FE%2BtU%2BI9Gr5gSRxNqy4IcQH7knqPQwMKHzt9kGOpYBWiUv7wtolQBkUQQYgIJbldIe85TCPGueF2QzOpt60pGnEKrFCagmrJIsKHc4DzlsCD5HPdIi6aOcPKZKUQo2x3f8HpZFygDod6roinBLko56q2FqCBu250h3ZMKrKH1M23%2FFVD22%2FirZZjM%2BwXAjWPeGUzL7mIuuXBHTaWVjoYdCxdMyBYctYHNBvFUQWTQ%2BR%2B1Ah21u&X-Amz-Signature=43ae0600fc33223544230278b8250f41ded32051f6943b5088ea4b7891566d53&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2554e324fbec2471&x-notion-source=api)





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







