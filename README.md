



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V2BVT5G%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T120658Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBMaCXVzLXdlc3QtMiJHMEUCIB32yiaCI3l%2BvoWOi6Bu817GYXxAmBxJlkirzyPUcBdxAiEAtN3SpoJKYYo1dcSvwZ3uPIHcy4z0drLaZ4bkw6dywBoqiAQI3P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG3pmaqkbwoBl2rBECrcAyi9b9HEhzmhsz4IVvb6HCHncl6ql5HRZ%2F28m1%2FFSXARaEJwSdP27SDhtHr7d%2Bmm6Wp6hDj4L%2FN%2FojvoZMt1btqnKfA%2BkQbkX3ZH66cpq2CVqdozkF6Sh%2FanPT07dmIIod%2B8TG0sikdy94xGD8yz9INepoepFed2Umxbvnhavlm%2Bx0HhMAcFrq1fcHtuXR2NXtX88EZzCSNK3oSFI%2FCzO8uJvSITMX1ekZxnNmH6%2F4Cm12MJ3rTghX43rzHyxwRR%2BC68hF%2FQ18B2y%2BsfidrwR67VCTlndQAxxfAKMZNLGZm%2FItHADloPXmpba9Jcp7jVZ%2F5dXcnI7iqRvIYJ6CosY%2BnqcOikvxSM0gxGHpO3Owm2%2FSAb2LLCOReh3pV7QWKHxBI9AdlfTcFZYrkB9nFdTTXR%2BK77zTlwFFMn%2FfWaH9RZ7DGGPnheaRVEmVabX1EREgNfy1%2F7PWgSgQlGBjr%2BHdaEZDozFIeQEuteI6wjyCXlWYVyZxwbC615%2FJRFp6dZfUGN6LV95R47ddJsNVBClz%2FJlvGXDSdKjA6MfSxslAtyE3Zg90VXz9PbrLubblEIy3lp1cPoGKvnbwC9glU6p80wQc1JjG70RGgYor5tdiKQFpaGuOvsGyl223wdMJHM39gGOqUBPCjgcQZPZZaP5OFyrGhy0%2F3q%2B1ZNLyu2rbrLiwu8J%2BUU61oKZoAGpB4EgMm%2Fk8HGffmzhTxI17sEnQaO0zz8LXnbbi77OKB3XEMlDaiuaKB43gGZ1T75AaEHosCrkiCpZ9Pdh%2BPN%2BNPmVkc7o06R1g99TLnwIyZuj%2BZ63bnfwLcVHtqtZJqElj%2BehgalOnxiL6UcC%2Bmimbo5ZlQsuK2L7YjcN3WE&X-Amz-Signature=11b2fdb5bf067c994d8b7af743e853d72d751e3e56f641f9a0b12614f6370e71&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V2BVT5G%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T120658Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBMaCXVzLXdlc3QtMiJHMEUCIB32yiaCI3l%2BvoWOi6Bu817GYXxAmBxJlkirzyPUcBdxAiEAtN3SpoJKYYo1dcSvwZ3uPIHcy4z0drLaZ4bkw6dywBoqiAQI3P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG3pmaqkbwoBl2rBECrcAyi9b9HEhzmhsz4IVvb6HCHncl6ql5HRZ%2F28m1%2FFSXARaEJwSdP27SDhtHr7d%2Bmm6Wp6hDj4L%2FN%2FojvoZMt1btqnKfA%2BkQbkX3ZH66cpq2CVqdozkF6Sh%2FanPT07dmIIod%2B8TG0sikdy94xGD8yz9INepoepFed2Umxbvnhavlm%2Bx0HhMAcFrq1fcHtuXR2NXtX88EZzCSNK3oSFI%2FCzO8uJvSITMX1ekZxnNmH6%2F4Cm12MJ3rTghX43rzHyxwRR%2BC68hF%2FQ18B2y%2BsfidrwR67VCTlndQAxxfAKMZNLGZm%2FItHADloPXmpba9Jcp7jVZ%2F5dXcnI7iqRvIYJ6CosY%2BnqcOikvxSM0gxGHpO3Owm2%2FSAb2LLCOReh3pV7QWKHxBI9AdlfTcFZYrkB9nFdTTXR%2BK77zTlwFFMn%2FfWaH9RZ7DGGPnheaRVEmVabX1EREgNfy1%2F7PWgSgQlGBjr%2BHdaEZDozFIeQEuteI6wjyCXlWYVyZxwbC615%2FJRFp6dZfUGN6LV95R47ddJsNVBClz%2FJlvGXDSdKjA6MfSxslAtyE3Zg90VXz9PbrLubblEIy3lp1cPoGKvnbwC9glU6p80wQc1JjG70RGgYor5tdiKQFpaGuOvsGyl223wdMJHM39gGOqUBPCjgcQZPZZaP5OFyrGhy0%2F3q%2B1ZNLyu2rbrLiwu8J%2BUU61oKZoAGpB4EgMm%2Fk8HGffmzhTxI17sEnQaO0zz8LXnbbi77OKB3XEMlDaiuaKB43gGZ1T75AaEHosCrkiCpZ9Pdh%2BPN%2BNPmVkc7o06R1g99TLnwIyZuj%2BZ63bnfwLcVHtqtZJqElj%2BehgalOnxiL6UcC%2Bmimbo5ZlQsuK2L7YjcN3WE&X-Amz-Signature=8994831cb24e2ebd4cb8e15c5f82b01427c57053e11f1eb4433e6b6b97fd059e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







