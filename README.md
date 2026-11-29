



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665NAWD5MJ%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T060744Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDEaCXVzLXdlc3QtMiJHMEUCIQCi%2Frkkl4Wf8mgLLPnzlpYERKD6K7VDWZXXjnZJZJkNTwIgXzTeJIPW1soHHmlQ6t2%2FwcptJu85FL53a7sd21wQEQAqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCrF%2BeYK3bYVksLkwCrcA2%2BFaG%2BUBMNRFON4ocKNXq7GRNq%2BUS4DSNbOmBK%2Fzln3lp%2FnE0%2Fa2Q4N9iCY8Wwv%2B7X8pDXM2fkszAZVIhni5of0UyC6DZQvinK%2FvzMlpQixOmnNER8ti0bYyhIXeNOGhWH6tPwE%2BMc7hAgz8hR0oROmunWjU5RQnD8mPFt9QyALhJxSv2mywIKfGa1f%2BWrwCqG3vSGZ3Iotruj%2Fbn3AnIwUq4AnlzS7vGrpR9DB8k4RZrQYddpA87rD%2BFNNFCZRCXhYstmevCJ8k3%2Bd0sKiHipdoPDwL9RidsU19U07gkdg%2BXW4wo%2BUbJ1g0wWt0yoXmqY3j%2B6IXIH4I8wgZIqLG5dmfSHg9R76qr5WDUq1%2FaXA%2FEw82kL%2Br3tn7G3Deh9r8mpZmwR1GB17tzEOGoGjX6xb2pMAae5hUOweUT7hZfrQy1jGKACoSbtyVLK3vDDQ9lM%2FBjvZS5hiTRNPSX7wWom86WLFG30gOKo9XRRDfsTCl7zLSWnPNOyCK8Q0uZU2QYx1s7DFka5SrcLz%2F1TQmnGynWq4mgn%2BzRRNOok4M2jIfdCHJZ0wR9PhtH511fPVY%2B01gUpqpja8804TxWdpzGIoLdMvO3QIOYFvDtHYVxxYaMSXeT8EnFrqQTfKMJjurdgGOqUBb5Zo6ttv5viNlQ%2Bms3BOVv1%2FTIXgGlf4c9KJ0tYWYozydVcziEJlO6eV84xTeuWi4LYAHh36NqbMhYxyqA72ItacDtX6pOq0etfP%2BqyXYrTTBTk8Lait0whBvf7Hz8Nve%2FbRaNBo9eYcLf4O83HaAS3y4nTHEqSxHtJtX0D2cqU1eda%2BrEffCzj5y8ilmoKZPlgzSqsZQavVNB%2B%2BaLWwmKA5xL%2Ft&X-Amz-Signature=7b2f7f2380e34655a4c3bbd1c2c023d770a85e5824082948983ef884cc7e9221&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665NAWD5MJ%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T060744Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDEaCXVzLXdlc3QtMiJHMEUCIQCi%2Frkkl4Wf8mgLLPnzlpYERKD6K7VDWZXXjnZJZJkNTwIgXzTeJIPW1soHHmlQ6t2%2FwcptJu85FL53a7sd21wQEQAqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCrF%2BeYK3bYVksLkwCrcA2%2BFaG%2BUBMNRFON4ocKNXq7GRNq%2BUS4DSNbOmBK%2Fzln3lp%2FnE0%2Fa2Q4N9iCY8Wwv%2B7X8pDXM2fkszAZVIhni5of0UyC6DZQvinK%2FvzMlpQixOmnNER8ti0bYyhIXeNOGhWH6tPwE%2BMc7hAgz8hR0oROmunWjU5RQnD8mPFt9QyALhJxSv2mywIKfGa1f%2BWrwCqG3vSGZ3Iotruj%2Fbn3AnIwUq4AnlzS7vGrpR9DB8k4RZrQYddpA87rD%2BFNNFCZRCXhYstmevCJ8k3%2Bd0sKiHipdoPDwL9RidsU19U07gkdg%2BXW4wo%2BUbJ1g0wWt0yoXmqY3j%2B6IXIH4I8wgZIqLG5dmfSHg9R76qr5WDUq1%2FaXA%2FEw82kL%2Br3tn7G3Deh9r8mpZmwR1GB17tzEOGoGjX6xb2pMAae5hUOweUT7hZfrQy1jGKACoSbtyVLK3vDDQ9lM%2FBjvZS5hiTRNPSX7wWom86WLFG30gOKo9XRRDfsTCl7zLSWnPNOyCK8Q0uZU2QYx1s7DFka5SrcLz%2F1TQmnGynWq4mgn%2BzRRNOok4M2jIfdCHJZ0wR9PhtH511fPVY%2B01gUpqpja8804TxWdpzGIoLdMvO3QIOYFvDtHYVxxYaMSXeT8EnFrqQTfKMJjurdgGOqUBb5Zo6ttv5viNlQ%2Bms3BOVv1%2FTIXgGlf4c9KJ0tYWYozydVcziEJlO6eV84xTeuWi4LYAHh36NqbMhYxyqA72ItacDtX6pOq0etfP%2BqyXYrTTBTk8Lait0whBvf7Hz8Nve%2FbRaNBo9eYcLf4O83HaAS3y4nTHEqSxHtJtX0D2cqU1eda%2BrEffCzj5y8ilmoKZPlgzSqsZQavVNB%2B%2BaLWwmKA5xL%2Ft&X-Amz-Signature=8b92efa2cbcbeb60054ae07234ef87763633e4a90be7bb4a9f9554a8147eadac&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







