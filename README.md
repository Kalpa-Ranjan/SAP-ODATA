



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665IK6MGI2%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T001500Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD7klmGpSCmDV4h4IHIo2ymlpVyRj0w9HGysGxga6nYwwIhANGEY7qp9ik6gbPcJUJRA%2FwuTm5CBDmnP%2Fnu3Z6u%2FJuFKv8DCHcQABoMNjM3NDIzMTgzODA1IgzEKuZ4qWKHpEAoY9cq3APk75sBtSsahM5rPDlsamN4eu3YETvW9XR1CNB0FDtLmZ1MBHYBdOlxMvvoQH95022KdIlFGJ798gDnocDYJ4dU6%2B3RKkP9oIaNXyEm7oTY8%2BK3wYIWvdWhawKwdcRRdcjnyuEdb9%2FVPuZ74n3DKP1xWPpb38mkyYmy624qtfVfygcMA8YtsRS4DB%2FKjI7GpYXfdEEFCsibEIsm5bGJdRIgFBHYBw9belUHlyoAQKyAPEyn%2FVvGVEZIhqkjj9H90tavAAApigxJvu27Q0ikt%2BlzD4SCvukmMMk%2BEVR%2F2YKr%2FxF8oiE%2FjiUSaiCaNNPZfwfL%2FHaQV5H4uo2OX4E0z%2BkL2PYiAcdFtYu8CoXw901VmerI0nlEkyawFfMuJuYNspZYIn%2BfTvAwDMCReGwEtNlBqH795XZ6IvcxuGqcGgBy12V9OzA5YlTpz%2BDZW3VwL0eBZeuLvHrXT29%2Fn%2FPjrQj6AgJqckV56Vc2WgLGZGUKWMcuEVpomKZu9xpDc%2BeHXDshJgL%2BxGdowUEAp5NttGy%2BLfPLpscs8VFuWgBiQhNH%2B%2FDvqQiNCXLbOrix7HMpLU8LmJNM%2FQjTdcfNJGb%2Fehy2FY8V28Dv6LiwcUk51w3%2Buy%2FzVZSWFH8Frjz2lDCL2IHZBjqkARRvhVrG7bRXN8g09AtJKzG%2BsO0xhL%2F0Puye3gG3dkct5HHBFFfCVH%2FcEOMf1vRjmmffaL8ys%2BbuA7xVkR7Dm2RpHPECFSDhZ8RzmDlw2jj19lI4CzEIku0%2BP%2B1M%2FVC7dlva6sWo%2Fb498MgjbauhWXSTISNa64lcL4D7MKQN3Q9DZyZ4r90XatlBqNX3WipyTe4zwb%2F65owu7AwrTY0PcsTZ%2Btd4&X-Amz-Signature=d9a7738be35a08c5fd7ce92fe3a7e364def2e22da67ab10998115eef37d3f2f3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0cfd1e57b6ccf1d1&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665IK6MGI2%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T001500Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD7klmGpSCmDV4h4IHIo2ymlpVyRj0w9HGysGxga6nYwwIhANGEY7qp9ik6gbPcJUJRA%2FwuTm5CBDmnP%2Fnu3Z6u%2FJuFKv8DCHcQABoMNjM3NDIzMTgzODA1IgzEKuZ4qWKHpEAoY9cq3APk75sBtSsahM5rPDlsamN4eu3YETvW9XR1CNB0FDtLmZ1MBHYBdOlxMvvoQH95022KdIlFGJ798gDnocDYJ4dU6%2B3RKkP9oIaNXyEm7oTY8%2BK3wYIWvdWhawKwdcRRdcjnyuEdb9%2FVPuZ74n3DKP1xWPpb38mkyYmy624qtfVfygcMA8YtsRS4DB%2FKjI7GpYXfdEEFCsibEIsm5bGJdRIgFBHYBw9belUHlyoAQKyAPEyn%2FVvGVEZIhqkjj9H90tavAAApigxJvu27Q0ikt%2BlzD4SCvukmMMk%2BEVR%2F2YKr%2FxF8oiE%2FjiUSaiCaNNPZfwfL%2FHaQV5H4uo2OX4E0z%2BkL2PYiAcdFtYu8CoXw901VmerI0nlEkyawFfMuJuYNspZYIn%2BfTvAwDMCReGwEtNlBqH795XZ6IvcxuGqcGgBy12V9OzA5YlTpz%2BDZW3VwL0eBZeuLvHrXT29%2Fn%2FPjrQj6AgJqckV56Vc2WgLGZGUKWMcuEVpomKZu9xpDc%2BeHXDshJgL%2BxGdowUEAp5NttGy%2BLfPLpscs8VFuWgBiQhNH%2B%2FDvqQiNCXLbOrix7HMpLU8LmJNM%2FQjTdcfNJGb%2Fehy2FY8V28Dv6LiwcUk51w3%2Buy%2FzVZSWFH8Frjz2lDCL2IHZBjqkARRvhVrG7bRXN8g09AtJKzG%2BsO0xhL%2F0Puye3gG3dkct5HHBFFfCVH%2FcEOMf1vRjmmffaL8ys%2BbuA7xVkR7Dm2RpHPECFSDhZ8RzmDlw2jj19lI4CzEIku0%2BP%2B1M%2FVC7dlva6sWo%2Fb498MgjbauhWXSTISNa64lcL4D7MKQN3Q9DZyZ4r90XatlBqNX3WipyTe4zwb%2F65owu7AwrTY0PcsTZ%2Btd4&X-Amz-Signature=7ff4c8f896241e2d4f560defc883b9fd12db367e125b055534c42346d889dbd0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5bdb9adb9e71acc7&x-notion-source=api)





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







