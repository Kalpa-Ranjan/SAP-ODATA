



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q76BSA22%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T060640Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJIMEYCIQCoxezG%2FQH55tmC3MTFmqFUwKJn6ZkT5KWom%2Bhrm4LA8AIhAOrXAq3dciwgg1L%2BgrF8SWU8MZQ0qc%2FUmYLMlMyGGB8FKo4ECCwQABoMNjM3NDIzMTgzODA1Igx10ERUzA2jAk%2Bxkpwq6wOEj6XhVWcR5KIiusNR2bMigC%2F5SWB7vom9%2BV7fiwT5UMl8s0czrX0Jkz0GYE0oTQ4cwbF8zZUmwPAiu8iKsa7Ltqg%2FPO7BT7ReEuUWdvndaZbxjlAaWrpy8ghyZso0DhPbUu58HzdV%2Be4QBkH3w2OQj24eq69yfcYuW1tYKNYY2VgF4HWVUKxaLA%2Fk5nqMMu0fT0HXeSmiBGO2HPDoS0eXzneO1guTbeurYd7oPql9og6yCHd78VeyjQpiktgZ5hCVJw1C2YOJePGIzGcvi0c24GJ1eegZ%2BmiJsyphfQpznFN0LUFzDsXnQjjogsAau98ryn%2BaPFbeUPizTWqg%2FTb927GDjtMKzk61S4U4TUttSj4NUHgOP1oLSXgAYg1Z1H7PKYtOjSo8P1vJfMfsGrVy4Ny5Rrdg8UuHWB2AQmBZTe4bV8JHQlqZNpAIZxP9LcMgRkOiPar%2Fe7hlkLnc3eEXUG%2Ft1eYDonVg0aeQ%2Fp%2BxOZivORKD06rlOWeJxQwo4%2FAkhFoUQqqndFuBOKsj8WbG0RX1Cm2QjxVgQ2m2S7lX0dP6%2FiZ1hSDhcrbOa6OVt0IuQRrEl7nOnfAEHWSBdEbjoPlnBwgTY24fhQdGPvNpSgJu2qhChw1kXmANrMHq4qbXTpWLdcQNIVsYuDCzy%2BHZBjqVAdVyX0ujunGbWUr1uxW9SGOklaQcYJHm8YR8wKDLx9YvLBKbuZ7dWWqq6R8A8Xaux0yVZywXY9CstbiyMs0XJmZqqPVqsSOUh8fjs3YvsVA0CIR7fdl1xrnoh8cBhT8WoDo%2BArQWUjSx48ztJsYlyjLcOVZ2tj4tR40qmt5ejYjAlGjyfh4Y44%2F5456iZssi83cuNOTR&X-Amz-Signature=ad890eb9987b2488d352e12332d8326bfdcdd1d16d70d0bd76e0ce975e3ef8cd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c49f1cce2b60df47&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q76BSA22%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T060640Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJIMEYCIQCoxezG%2FQH55tmC3MTFmqFUwKJn6ZkT5KWom%2Bhrm4LA8AIhAOrXAq3dciwgg1L%2BgrF8SWU8MZQ0qc%2FUmYLMlMyGGB8FKo4ECCwQABoMNjM3NDIzMTgzODA1Igx10ERUzA2jAk%2Bxkpwq6wOEj6XhVWcR5KIiusNR2bMigC%2F5SWB7vom9%2BV7fiwT5UMl8s0czrX0Jkz0GYE0oTQ4cwbF8zZUmwPAiu8iKsa7Ltqg%2FPO7BT7ReEuUWdvndaZbxjlAaWrpy8ghyZso0DhPbUu58HzdV%2Be4QBkH3w2OQj24eq69yfcYuW1tYKNYY2VgF4HWVUKxaLA%2Fk5nqMMu0fT0HXeSmiBGO2HPDoS0eXzneO1guTbeurYd7oPql9og6yCHd78VeyjQpiktgZ5hCVJw1C2YOJePGIzGcvi0c24GJ1eegZ%2BmiJsyphfQpznFN0LUFzDsXnQjjogsAau98ryn%2BaPFbeUPizTWqg%2FTb927GDjtMKzk61S4U4TUttSj4NUHgOP1oLSXgAYg1Z1H7PKYtOjSo8P1vJfMfsGrVy4Ny5Rrdg8UuHWB2AQmBZTe4bV8JHQlqZNpAIZxP9LcMgRkOiPar%2Fe7hlkLnc3eEXUG%2Ft1eYDonVg0aeQ%2Fp%2BxOZivORKD06rlOWeJxQwo4%2FAkhFoUQqqndFuBOKsj8WbG0RX1Cm2QjxVgQ2m2S7lX0dP6%2FiZ1hSDhcrbOa6OVt0IuQRrEl7nOnfAEHWSBdEbjoPlnBwgTY24fhQdGPvNpSgJu2qhChw1kXmANrMHq4qbXTpWLdcQNIVsYuDCzy%2BHZBjqVAdVyX0ujunGbWUr1uxW9SGOklaQcYJHm8YR8wKDLx9YvLBKbuZ7dWWqq6R8A8Xaux0yVZywXY9CstbiyMs0XJmZqqPVqsSOUh8fjs3YvsVA0CIR7fdl1xrnoh8cBhT8WoDo%2BArQWUjSx48ztJsYlyjLcOVZ2tj4tR40qmt5ejYjAlGjyfh4Y44%2F5456iZssi83cuNOTR&X-Amz-Signature=213a0a09923817847c1ccf88d9ad7f31f61354a460f572a45046beda532dd34a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c70abcfc5eb4f7d4&x-notion-source=api)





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







