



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UF3QRO7F%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T180514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAgaCXVzLXdlc3QtMiJHMEUCIQCSWarxfWAYPsu9kP6C2ZC5wjAZ%2B%2F7NFHsKvoIOTI4q5gIgdnYxuOlA88imVLDaxqCTlawUDhoGa%2BuTW5mGnKs6j3sqiAQI0P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDK6iNNEw4sI8mSFEYircAwHBwXLn4lSTOtZ9s25ZWOx47CsqAOMl%2BMxvjZnusFglpFW0%2Boa7sch5vU2miMY2GVeylNTgR7m8q7InrQxlYhO0qsICZTasEwYcO%2BbwffSlrMkJPMTstq3cPWC1oOPTM7rVedd3Mh%2BUVpmFx3odcZ1qqnfBPQOOuR6nlU3gTz%2BEp%2FRjTvpTPYlsIusIw5pZswyZ7iLxgK5ScSRu7%2Ffw%2Bc4MXUUB1DMBx5Zh0FgiV5qusFDBSv4F1vfI4wfpgeiVBfLlKLGsEJm1QS3IECZ2sqaJUNyfMx3L0tFLm8s7KyzsryqOSgZjQQJ%2BAYq6nPt9b2wLhgVnjY8fj3NCDMpWFVcjS5LNT8S23BHedRoxSR5adtmBKxdmS%2F74IarTktZejaNsKYGp%2FzsHATdEMwTfj4q9PtKtxeuHvnjUlKnrBP81pya%2BIFGbKLAAJNtA8Tyf37S6tbPTZ%2FWoYpN%2BsK%2BVLMg2vPTNXiQiVFSBPGGmYVcihRLkG5tVzy4RmD4golgoUHaWZ4F%2BujMerGSHLyDqFpiy8Sz9mi6hvoermF5KclQDSf7Z4EKDhy6xJENVhQ0Jw1U1q0G3lUjxfO6TJ6DQrbqGkxLiWVT7ZHvOpYw25BRWdqN8DHbKTHzGi%2BtdMJqpldkGOqUBhgs8lK48oS8H3lIuMLMEPchn0wEtDQGoGqshJpK31kTW7e5SigBbrWAMePX1GLCn1h%2BTW1yEo2HNMhTYkcc57MQg6ZzKaR2ecNUcRmVRy%2FYX%2BAcs0lgiAeJHFDdK%2BcSC4Va0GwwOmgelta5mggyn2ZH%2BfBvZStaZ8LWybvr3pZHCDkj%2BM0DiZpB8%2BfO5OsrSvhkVJ%2FzfnOhNYqvt27%2BNSdJ4saxo&X-Amz-Signature=6a8d6d150b261c897183b9d2c7555e4644c9706113f6ccf8299b010194bfe354&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1b7e7443735b976f&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UF3QRO7F%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T180514Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAgaCXVzLXdlc3QtMiJHMEUCIQCSWarxfWAYPsu9kP6C2ZC5wjAZ%2B%2F7NFHsKvoIOTI4q5gIgdnYxuOlA88imVLDaxqCTlawUDhoGa%2BuTW5mGnKs6j3sqiAQI0P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDK6iNNEw4sI8mSFEYircAwHBwXLn4lSTOtZ9s25ZWOx47CsqAOMl%2BMxvjZnusFglpFW0%2Boa7sch5vU2miMY2GVeylNTgR7m8q7InrQxlYhO0qsICZTasEwYcO%2BbwffSlrMkJPMTstq3cPWC1oOPTM7rVedd3Mh%2BUVpmFx3odcZ1qqnfBPQOOuR6nlU3gTz%2BEp%2FRjTvpTPYlsIusIw5pZswyZ7iLxgK5ScSRu7%2Ffw%2Bc4MXUUB1DMBx5Zh0FgiV5qusFDBSv4F1vfI4wfpgeiVBfLlKLGsEJm1QS3IECZ2sqaJUNyfMx3L0tFLm8s7KyzsryqOSgZjQQJ%2BAYq6nPt9b2wLhgVnjY8fj3NCDMpWFVcjS5LNT8S23BHedRoxSR5adtmBKxdmS%2F74IarTktZejaNsKYGp%2FzsHATdEMwTfj4q9PtKtxeuHvnjUlKnrBP81pya%2BIFGbKLAAJNtA8Tyf37S6tbPTZ%2FWoYpN%2BsK%2BVLMg2vPTNXiQiVFSBPGGmYVcihRLkG5tVzy4RmD4golgoUHaWZ4F%2BujMerGSHLyDqFpiy8Sz9mi6hvoermF5KclQDSf7Z4EKDhy6xJENVhQ0Jw1U1q0G3lUjxfO6TJ6DQrbqGkxLiWVT7ZHvOpYw25BRWdqN8DHbKTHzGi%2BtdMJqpldkGOqUBhgs8lK48oS8H3lIuMLMEPchn0wEtDQGoGqshJpK31kTW7e5SigBbrWAMePX1GLCn1h%2BTW1yEo2HNMhTYkcc57MQg6ZzKaR2ecNUcRmVRy%2FYX%2BAcs0lgiAeJHFDdK%2BcSC4Va0GwwOmgelta5mggyn2ZH%2BfBvZStaZ8LWybvr3pZHCDkj%2BM0DiZpB8%2BfO5OsrSvhkVJ%2FzfnOhNYqvt27%2BNSdJ4saxo&X-Amz-Signature=440ce38af337b6666d24a8fee222422f413acd11f3108048304da5f43f6326a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e69af02932d64b8c&x-notion-source=api)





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







