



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652CO5VMM%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T120548Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGkaCXVzLXdlc3QtMiJGMEQCIA1DROlPrCQmuQNIwZ82BhHwHS3LjpbaxRHrwpaLaL7sAiBcGulV7%2BrFLRaojagjEjLICmyeNmmsWJVL%2BsD8F9V53iqOBAgxEAAaDDYzNzQyMzE4MzgwNSIMx82a0Vd32hEL1TxQKusDGqqND0LFbL03J8q%2FVd8MQM4ALQi3f6YwkbWaY2McJjJKb5u6plgX83E7pa2tEXOlMrJh5FGrDfBjKFK3XsAKjBN1ioS77MJDQWj%2F0vkeLXOIkFbBhfWPeLCNUS1sXzXsTU%2BNVBfVV1z8Ef%2FcOXsZuSd5jPMlVoxV9kUbjAOEx8qmkcS0hM1jo6%2Fvter%2FhAoRrZKpR82qnxPgFs9B3vPmOWkk7s6%2B9%2F3BXYFc2RfM4VTrCvgcqmJnq8nwNeMyzrVI%2BVi5tQK7OVBuriow78bDvM1Ru4l1uuwrosJOs95W1G2%2BMaqLMaQC8nauUi0G9nYrxY1i3w9X9TWM8r0q1UlvAPvaNXLuM%2B2oYpV3wRbFihR%2BkkEETQKcz9CTCj5C5qqAf5seQGawpLcvR3rmrCbmCN058uXe394S7OnxxdPT63u33%2BRPKM0Nbo3awLMKbnNaaEcRo%2BOwIikLM62HY3DC3H7a9pEoXlz5PVgJU8UxnWgwlyDkccov1JlnlJEjGpGjz6GGDbQdjSjCK3igVFHAAzDt5FX2nQYb19chQUuCVVONHrevGnuFjxeXq%2BiwjuJYWPAWnwS6mHysT6Xfkl%2Bh0Cr46HEN5SR%2BctmQVM4MWIsaD06TZH2FFV1kSByTlAmML86rtU25v3j9cIcwjPji2QY6lwHjssnf%2F1UNoQWguvtzgs7KTgKp82grpCmFB8fONLOwI9qLHZ8hkYr6mZn8w5up2FHZ23wg0HPheYLKjzQysIcMUe9nmPaCTBFw2fT2cd0BkNH3ydxUw9pTwx1jPLQr%2FOAB7ztfqzCzlDCMUwX9DduEse8U3OG8MiyvofzRB2MxxhzgKWbqTTjP8TfQ5Ik1r1j3qEpSZ%2FxW&X-Amz-Signature=819846c4d70d2450e67c1e67a2a77b8e5c03470eac2f83f874a2d9806f45c8ef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ccda00437565300b&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652CO5VMM%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T120548Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGkaCXVzLXdlc3QtMiJGMEQCIA1DROlPrCQmuQNIwZ82BhHwHS3LjpbaxRHrwpaLaL7sAiBcGulV7%2BrFLRaojagjEjLICmyeNmmsWJVL%2BsD8F9V53iqOBAgxEAAaDDYzNzQyMzE4MzgwNSIMx82a0Vd32hEL1TxQKusDGqqND0LFbL03J8q%2FVd8MQM4ALQi3f6YwkbWaY2McJjJKb5u6plgX83E7pa2tEXOlMrJh5FGrDfBjKFK3XsAKjBN1ioS77MJDQWj%2F0vkeLXOIkFbBhfWPeLCNUS1sXzXsTU%2BNVBfVV1z8Ef%2FcOXsZuSd5jPMlVoxV9kUbjAOEx8qmkcS0hM1jo6%2Fvter%2FhAoRrZKpR82qnxPgFs9B3vPmOWkk7s6%2B9%2F3BXYFc2RfM4VTrCvgcqmJnq8nwNeMyzrVI%2BVi5tQK7OVBuriow78bDvM1Ru4l1uuwrosJOs95W1G2%2BMaqLMaQC8nauUi0G9nYrxY1i3w9X9TWM8r0q1UlvAPvaNXLuM%2B2oYpV3wRbFihR%2BkkEETQKcz9CTCj5C5qqAf5seQGawpLcvR3rmrCbmCN058uXe394S7OnxxdPT63u33%2BRPKM0Nbo3awLMKbnNaaEcRo%2BOwIikLM62HY3DC3H7a9pEoXlz5PVgJU8UxnWgwlyDkccov1JlnlJEjGpGjz6GGDbQdjSjCK3igVFHAAzDt5FX2nQYb19chQUuCVVONHrevGnuFjxeXq%2BiwjuJYWPAWnwS6mHysT6Xfkl%2Bh0Cr46HEN5SR%2BctmQVM4MWIsaD06TZH2FFV1kSByTlAmML86rtU25v3j9cIcwjPji2QY6lwHjssnf%2F1UNoQWguvtzgs7KTgKp82grpCmFB8fONLOwI9qLHZ8hkYr6mZn8w5up2FHZ23wg0HPheYLKjzQysIcMUe9nmPaCTBFw2fT2cd0BkNH3ydxUw9pTwx1jPLQr%2FOAB7ztfqzCzlDCMUwX9DduEse8U3OG8MiyvofzRB2MxxhzgKWbqTTjP8TfQ5Ik1r1j3qEpSZ%2FxW&X-Amz-Signature=e72ab909b1e47b5012bb57234d0484fa862f7bd4378117e2e93a2509bd220230&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=936a7f72556c33f9&x-notion-source=api)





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







