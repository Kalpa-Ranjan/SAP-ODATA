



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WOBKMX56%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T180736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHAaCXVzLXdlc3QtMiJIMEYCIQDhMtmyRIBCkpcC7nCGdyzkyK6iCnA1VTV1jay5gMK8EgIhAK6f%2BgglQYfdb0r%2FqEgWl9FikI4tFXPA14Aup%2BQ9YeWyKv8DCDgQABoMNjM3NDIzMTgzODA1IgxzfOEUBDinqnEq6f4q3AO8Dg3fYuNDUsfJogNhkmZ542uqHtOUaSEE6uzAb0LQ9gUx%2FFB0jHthdTkK%2B0H%2B6ilk4jdh%2BPtJohNAmpQT3iOMM23EEOJwnO8vbclLVLf4VIq4wmXwKK18MO%2BlxpPQyypHNkrTxyqcapC6NpLLfTOTHgy%2FFcRpKthOdvkGEfbOTn0XYBEjYr8UGlQeWy96FhdJ9PbbzgxtylFmVgeIPHgVbe84LvYB1%2BlRCS0kgv6ikaJ94%2FthG1qZTgP532oSyfdKySMCclWaUIFxzDvUt60kB8Q2%2FTJV5XM6Uajp5Y8QbXvDRmn%2FINFwa%2FPwPC6bRDtM2jzhyeyPJEOlKiL4LdbN2rsAROfP2rzlBT2nu8inbCy5OzoPQBAFnSEZtR0RaRWtUVR7NcBjDKLaq%2FyZyyHI38NeeRpodLosDrgWLsV2Kyzcbfwj4V9O2Ucynr77Gajtyfj5XwmX2EX4l6NEGPhTa5CXlzg6eX%2Fz%2BXmRzGilrab2YXi2dTZhU%2BKcRpgbRiA36K%2FVWzOlhqf51d1foUIbfb83MtoAmgMf%2FzU%2FcwlhR5Pw1GjDnbfVXqROSVnZka6XfUsmhGuYrtPN2jY4854qZTZ60Fg5UXoMG10PdbRXf6qCMRmn0ybwCy%2FvvzCo3rvYBjqkAYUmREGeiK7j4Lsra%2Bkz0qnnxF8nDX%2Bm1tyDI9XprGkCmNtTWnwXpdbncA07Cti1A9EneAdkO0YDdARStNaThm6Z%2F5%2BZoTpntB3pTlkqwn41JMZDZnxwkZWjwhhVu%2BcuVLjJy3s7TQOOV%2BrYChaMZ3f9X2wF%2Bv2zWXXbGJVzqknqzeETtTyecuKrLNe0u1cjXIh7%2Fkqh5twlkNtR6HJACLGC%2BZVh&X-Amz-Signature=8656e7b8f6ee747bbeb1a3b2988e9992c0ba03f58b4b6b94baba8f68332555f2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WOBKMX56%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T180736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHAaCXVzLXdlc3QtMiJIMEYCIQDhMtmyRIBCkpcC7nCGdyzkyK6iCnA1VTV1jay5gMK8EgIhAK6f%2BgglQYfdb0r%2FqEgWl9FikI4tFXPA14Aup%2BQ9YeWyKv8DCDgQABoMNjM3NDIzMTgzODA1IgxzfOEUBDinqnEq6f4q3AO8Dg3fYuNDUsfJogNhkmZ542uqHtOUaSEE6uzAb0LQ9gUx%2FFB0jHthdTkK%2B0H%2B6ilk4jdh%2BPtJohNAmpQT3iOMM23EEOJwnO8vbclLVLf4VIq4wmXwKK18MO%2BlxpPQyypHNkrTxyqcapC6NpLLfTOTHgy%2FFcRpKthOdvkGEfbOTn0XYBEjYr8UGlQeWy96FhdJ9PbbzgxtylFmVgeIPHgVbe84LvYB1%2BlRCS0kgv6ikaJ94%2FthG1qZTgP532oSyfdKySMCclWaUIFxzDvUt60kB8Q2%2FTJV5XM6Uajp5Y8QbXvDRmn%2FINFwa%2FPwPC6bRDtM2jzhyeyPJEOlKiL4LdbN2rsAROfP2rzlBT2nu8inbCy5OzoPQBAFnSEZtR0RaRWtUVR7NcBjDKLaq%2FyZyyHI38NeeRpodLosDrgWLsV2Kyzcbfwj4V9O2Ucynr77Gajtyfj5XwmX2EX4l6NEGPhTa5CXlzg6eX%2Fz%2BXmRzGilrab2YXi2dTZhU%2BKcRpgbRiA36K%2FVWzOlhqf51d1foUIbfb83MtoAmgMf%2FzU%2FcwlhR5Pw1GjDnbfVXqROSVnZka6XfUsmhGuYrtPN2jY4854qZTZ60Fg5UXoMG10PdbRXf6qCMRmn0ybwCy%2FvvzCo3rvYBjqkAYUmREGeiK7j4Lsra%2Bkz0qnnxF8nDX%2Bm1tyDI9XprGkCmNtTWnwXpdbncA07Cti1A9EneAdkO0YDdARStNaThm6Z%2F5%2BZoTpntB3pTlkqwn41JMZDZnxwkZWjwhhVu%2BcuVLjJy3s7TQOOV%2BrYChaMZ3f9X2wF%2Bv2zWXXbGJVzqknqzeETtTyecuKrLNe0u1cjXIh7%2Fkqh5twlkNtR6HJACLGC%2BZVh&X-Amz-Signature=c59bd221500845375f8c25fe867aefb5b1727938337fd53438f4a18f0d8a74fc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







