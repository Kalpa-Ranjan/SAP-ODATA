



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TP4BOXJJ%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T001121Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHAaCXVzLXdlc3QtMiJGMEQCIEhoaK5oS%2Bja0ZsOcduQAQdPlDMhvRJTI5gomehCcuVYAiBjn3zwJfMAHuzpEd6g%2FyjpKCCcE0bSo%2F5GjGEoS6s15SqOBAg4EAAaDDYzNzQyMzE4MzgwNSIMhk7CP61gJQZVWXlHKusD4jlLeSek%2F9zsQvykdDPjolDS89epNyEnDcFM9tC%2FvMk8rmZQPYJV%2FudkdBuxbifWbkx4YjGT7UlKypRatC8vDlcHqUzO0UvFEhwDWj19VQBry2naCfMeMte5WctawCFb600T2wBCQTFFQVc%2FriPYDHWzWX%2BQG3xg8CxVIGQz4PTvekgwCm5jPqC3tQvxx5f2mQs1sxWMmpbq05YWy8El5LElhYZiJM1AkmhnFUUyc1UyWxGmBhDH703lzcgLEQN3umKW%2FzHebp%2BJ7YtHjEp0%2Fu5YfXOlkxvrPyYLjngJY5iqUlP1QnIEeCWzVez59MiRA0paP3y0xhLhXvpSzXC0freKjVzPlWaeQl1HRJtaIaELLwDP4fELRpHYxwdY8E%2ByCMzby9qsD6l7Lnoxuf0hFM4YqJCKWKcysubvr7ujAwAvNgmyGAFWkPwlfbthydj0uM0%2Bl6jGp9GwpON2FkJuOGEd1I2pWjDKj4KQdV0ax016duvCovKj8P66GlIA6KL9rTSmieTS28N8Xn7EDMkqAv8G5dT4rDN9w%2FwBFaavl03E%2BC%2Fpc8%2FUch6RTPuCiv5wjOnglhw0x3bWHIs5jWlwqlDhrQv%2FrRuliZ8hByFTzqzZz7x%2Bfabd7DnOg5LMb9A%2F%2BFRhYtwtwdIOqCIwvI%2Bs2QY6lwGyff%2FWafqO0bvCKq8vw2i60dN49L9XAa5WTNnd3oGcnmPp22B%2BYP47IhjLenlMjEeTuHnnoPwpsv6ekaNdTpGOqReyJgqqvCRGMT6qQDROV85n75o1%2FVlQEwU4al9djVVegH%2BXL%2Bwlaq6FHhF6krBX2gQUb7dBhihl1tpLGAHkW6E7xu2iHyriOBGUUkwk6dnnZz7Px9O4&X-Amz-Signature=5eb67bbf0f5e536b7c0d0321093607929a2e29f9cb8ea0d85bd3625a07668fe6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7fa82c14ff273dfc&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TP4BOXJJ%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T001121Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHAaCXVzLXdlc3QtMiJGMEQCIEhoaK5oS%2Bja0ZsOcduQAQdPlDMhvRJTI5gomehCcuVYAiBjn3zwJfMAHuzpEd6g%2FyjpKCCcE0bSo%2F5GjGEoS6s15SqOBAg4EAAaDDYzNzQyMzE4MzgwNSIMhk7CP61gJQZVWXlHKusD4jlLeSek%2F9zsQvykdDPjolDS89epNyEnDcFM9tC%2FvMk8rmZQPYJV%2FudkdBuxbifWbkx4YjGT7UlKypRatC8vDlcHqUzO0UvFEhwDWj19VQBry2naCfMeMte5WctawCFb600T2wBCQTFFQVc%2FriPYDHWzWX%2BQG3xg8CxVIGQz4PTvekgwCm5jPqC3tQvxx5f2mQs1sxWMmpbq05YWy8El5LElhYZiJM1AkmhnFUUyc1UyWxGmBhDH703lzcgLEQN3umKW%2FzHebp%2BJ7YtHjEp0%2Fu5YfXOlkxvrPyYLjngJY5iqUlP1QnIEeCWzVez59MiRA0paP3y0xhLhXvpSzXC0freKjVzPlWaeQl1HRJtaIaELLwDP4fELRpHYxwdY8E%2ByCMzby9qsD6l7Lnoxuf0hFM4YqJCKWKcysubvr7ujAwAvNgmyGAFWkPwlfbthydj0uM0%2Bl6jGp9GwpON2FkJuOGEd1I2pWjDKj4KQdV0ax016duvCovKj8P66GlIA6KL9rTSmieTS28N8Xn7EDMkqAv8G5dT4rDN9w%2FwBFaavl03E%2BC%2Fpc8%2FUch6RTPuCiv5wjOnglhw0x3bWHIs5jWlwqlDhrQv%2FrRuliZ8hByFTzqzZz7x%2Bfabd7DnOg5LMb9A%2F%2BFRhYtwtwdIOqCIwvI%2Bs2QY6lwGyff%2FWafqO0bvCKq8vw2i60dN49L9XAa5WTNnd3oGcnmPp22B%2BYP47IhjLenlMjEeTuHnnoPwpsv6ekaNdTpGOqReyJgqqvCRGMT6qQDROV85n75o1%2FVlQEwU4al9djVVegH%2BXL%2Bwlaq6FHhF6krBX2gQUb7dBhihl1tpLGAHkW6E7xu2iHyriOBGUUkwk6dnnZz7Px9O4&X-Amz-Signature=24696e787f1c4032d60e59a2141a4dc9c1ac872b769005579e8ce11f4ae8be19&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=98d95ef8c641ebe1&x-notion-source=api)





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







