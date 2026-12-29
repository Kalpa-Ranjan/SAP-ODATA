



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663FDNX4ZB%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T120611Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAcaCXVzLXdlc3QtMiJHMEUCIQDYcPFdVpXiPkwi%2FJxZbPm%2BXtjQmH1JKAEKyf7ambOoqQIgKxQYcunYanayC9pJ9bFH6p3r8jWIurcYWHUTCvjnZ1sqlwQIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI3VOKAXYjKlVYFB%2BSrrA%2FJbDj8idRW%2BUBo1ew3LZUmXGDQ0CX18UwwQv1z9llZBKglULrBZYEXm2pl91M2Am7Bwij2OJlyoS1zKh0u4m3uu6BwrSv7P2kAo5MuBiToorlvjpa0pbqC%2BQU97wa6ch4tt9oI%2BUNPxVE8IVX3FfGADsm20u0He%2BpCx06TRp6iDYb6N1GQHf8znjv%2FX332i5C%2BnmFaHkce3OrtviYckREU%2BIFmBrspps7oFkhRuRDr2N1a65g0lGV2Vh5Ysw2NhmbvkAbhfM%2BuOfwb8rXEiHKSMcB0ky0aREvo4vyRN15W0PP4WLuUyRew2VxiWz9EpGiLJnR4huceHJJeZyUY7JcoM55n9xJL%2B5e7d602SlqdUkSmEbLwz3fdJkGz6ouobQ0aJfr2Xgsaf7KzWRfUQ5RShjos%2FPJmYP%2BJev89SewVwUm5uP81NRg5r5KrF9mEoYecll%2FVse1M31Nk1oOepSzgtlGXoEgHi%2BGjz15xl3CwAmEqkdFOudbNv4arLQu9ZS4n4PwvQ%2FBAvShGHDBL8487qNL%2B8wmx5xzWLJppAugmafSn9CfRGtQDKWCtoBuxkhAhUY9ixk9xMlS0sH1IQm1xNfMjxx5ZQL3BNnZwyh8BqSLugZLJXwLJ28aqmB8ZzwQJDQHihkc%2F48A2WMOOrzdkGOpYB7lfkT1AzFXw9tpelpEvqwc6%2BY19OVh38C7kdAWhfr2oEywtjaLvz3Dbm%2BeqpushwAGQKIf6Oqdy%2FagJvgiz1U8YWR1%2FCKnLqidDqV52WVv0xvpns1Ic8jKZvWoKDzSMFlBn1arpnXX1jrTORvih%2FKDIR87DRi8fhfVAWkEbtxWQjIACBewMKRfPaPaWw2hvjbMnRRsr%2F&X-Amz-Signature=29c6c92797d985cc0453fb2be05c4ecc44bad0a9bff7bdb459a3c00bde0feeb6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b97d3649845b32ce&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663FDNX4ZB%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T120611Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAcaCXVzLXdlc3QtMiJHMEUCIQDYcPFdVpXiPkwi%2FJxZbPm%2BXtjQmH1JKAEKyf7ambOoqQIgKxQYcunYanayC9pJ9bFH6p3r8jWIurcYWHUTCvjnZ1sqlwQIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI3VOKAXYjKlVYFB%2BSrrA%2FJbDj8idRW%2BUBo1ew3LZUmXGDQ0CX18UwwQv1z9llZBKglULrBZYEXm2pl91M2Am7Bwij2OJlyoS1zKh0u4m3uu6BwrSv7P2kAo5MuBiToorlvjpa0pbqC%2BQU97wa6ch4tt9oI%2BUNPxVE8IVX3FfGADsm20u0He%2BpCx06TRp6iDYb6N1GQHf8znjv%2FX332i5C%2BnmFaHkce3OrtviYckREU%2BIFmBrspps7oFkhRuRDr2N1a65g0lGV2Vh5Ysw2NhmbvkAbhfM%2BuOfwb8rXEiHKSMcB0ky0aREvo4vyRN15W0PP4WLuUyRew2VxiWz9EpGiLJnR4huceHJJeZyUY7JcoM55n9xJL%2B5e7d602SlqdUkSmEbLwz3fdJkGz6ouobQ0aJfr2Xgsaf7KzWRfUQ5RShjos%2FPJmYP%2BJev89SewVwUm5uP81NRg5r5KrF9mEoYecll%2FVse1M31Nk1oOepSzgtlGXoEgHi%2BGjz15xl3CwAmEqkdFOudbNv4arLQu9ZS4n4PwvQ%2FBAvShGHDBL8487qNL%2B8wmx5xzWLJppAugmafSn9CfRGtQDKWCtoBuxkhAhUY9ixk9xMlS0sH1IQm1xNfMjxx5ZQL3BNnZwyh8BqSLugZLJXwLJ28aqmB8ZzwQJDQHihkc%2F48A2WMOOrzdkGOpYB7lfkT1AzFXw9tpelpEvqwc6%2BY19OVh38C7kdAWhfr2oEywtjaLvz3Dbm%2BeqpushwAGQKIf6Oqdy%2FagJvgiz1U8YWR1%2FCKnLqidDqV52WVv0xvpns1Ic8jKZvWoKDzSMFlBn1arpnXX1jrTORvih%2FKDIR87DRi8fhfVAWkEbtxWQjIACBewMKRfPaPaWw2hvjbMnRRsr%2F&X-Amz-Signature=92c4eab0d693ab08a23582391a53754b59daa97fddcd17df8cfd706d1227b5e4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f6149e8309173127&x-notion-source=api)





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







