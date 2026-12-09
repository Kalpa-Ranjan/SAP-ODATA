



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666EZAWGVM%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T060959Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECYaCXVzLXdlc3QtMiJHMEUCIGqgErsi5sNcB3I%2BvfNDsdaG76tNhu1qT1vRxta7MaDSAiEAo0X22riVwx9QT4AbfQVDvenNq9%2FUNlB5deS6BjondhIqiAQI7v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI5ujXiC5cekrf4uXyrcA7XZqKbwnWZVLQ8RBD6XqyciJhLjUO6qNYpcvZ7%2FwPv0HLhrNXKosA5epAiWhLf%2FAva405CtWHijUDiyAn8qo%2Fu2Lvj7bq1zmHXWuBUw7VaLJOA7RN%2FpRxGnY7M2qPwFu7L9iXQHnwGxvkH9BlkzmxudLFxsnTuegpUwM30qcxEjdGUC4oN3GgFRFQhv7vHu9bAsYgisJfO0AEML9woZPAV2RUcrbJqQ2t6djWLML4ZZCvPYc1KH8rKjXsrkVETAC7HlYjjuiuMtg3lii2Vg3nBtBZatNZ%2BRJaV2B3%2BGG%2FNvW2UylepqcX5fmQP6F1Q4x4%2FcEli6Oj7yw6o3lKkzIH1ojxKknzE%2FGmFG8pprMDwsOnxHsbX3SLIZzH2srXqVJVymd1G5KfzfPOG1RZTrMdUdt1aiYDHVOBeMfsFNOdGC%2FX7hqWVgbcDR%2BZRZjWh7497qiWJTKF0%2B2J0E18Dtuz3%2BjLzFh%2FCpujDcOJudhzcpXc8%2BuC%2FzqxOTs9GLC0ZKQTOZ2K7bLHzo9DHJtILYSKHxd%2B5fW0YDvVsuprKoNwDtVS6vm0sUMTIusTMKqo2FxU%2BxF1AB1cYxvm9EdHuFB6ppGsHZ9WVZ67M3OGJD2140sJ%2FIq1smJTMuvqMDMKzQ49gGOqUBBqAD%2FJPoVQIVJWN5vc1pUq8YhchMsR0Ygq91mSQlylCZcUumCyGZhgEpZfEoSGoiUzg5TsDwRH5VEBvsXCCWyCbo6pUEOU6VFYgmuzX5McKgpDyTspFYa8p4RwILMnFe82Q55zbczth0h0QDuERLtHkHvN7H4fNHYUps3%2BMDfVCRFcu9E370xdjVfBUzxKWX4grPsYhzC7NBm33JIFsxzyyxNJl6&X-Amz-Signature=7f9c9c888fab4d85f17c8c16ada1976c7c61d96a6b5b221228021198c0af2212&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666EZAWGVM%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T060959Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECYaCXVzLXdlc3QtMiJHMEUCIGqgErsi5sNcB3I%2BvfNDsdaG76tNhu1qT1vRxta7MaDSAiEAo0X22riVwx9QT4AbfQVDvenNq9%2FUNlB5deS6BjondhIqiAQI7v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI5ujXiC5cekrf4uXyrcA7XZqKbwnWZVLQ8RBD6XqyciJhLjUO6qNYpcvZ7%2FwPv0HLhrNXKosA5epAiWhLf%2FAva405CtWHijUDiyAn8qo%2Fu2Lvj7bq1zmHXWuBUw7VaLJOA7RN%2FpRxGnY7M2qPwFu7L9iXQHnwGxvkH9BlkzmxudLFxsnTuegpUwM30qcxEjdGUC4oN3GgFRFQhv7vHu9bAsYgisJfO0AEML9woZPAV2RUcrbJqQ2t6djWLML4ZZCvPYc1KH8rKjXsrkVETAC7HlYjjuiuMtg3lii2Vg3nBtBZatNZ%2BRJaV2B3%2BGG%2FNvW2UylepqcX5fmQP6F1Q4x4%2FcEli6Oj7yw6o3lKkzIH1ojxKknzE%2FGmFG8pprMDwsOnxHsbX3SLIZzH2srXqVJVymd1G5KfzfPOG1RZTrMdUdt1aiYDHVOBeMfsFNOdGC%2FX7hqWVgbcDR%2BZRZjWh7497qiWJTKF0%2B2J0E18Dtuz3%2BjLzFh%2FCpujDcOJudhzcpXc8%2BuC%2FzqxOTs9GLC0ZKQTOZ2K7bLHzo9DHJtILYSKHxd%2B5fW0YDvVsuprKoNwDtVS6vm0sUMTIusTMKqo2FxU%2BxF1AB1cYxvm9EdHuFB6ppGsHZ9WVZ67M3OGJD2140sJ%2FIq1smJTMuvqMDMKzQ49gGOqUBBqAD%2FJPoVQIVJWN5vc1pUq8YhchMsR0Ygq91mSQlylCZcUumCyGZhgEpZfEoSGoiUzg5TsDwRH5VEBvsXCCWyCbo6pUEOU6VFYgmuzX5McKgpDyTspFYa8p4RwILMnFe82Q55zbczth0h0QDuERLtHkHvN7H4fNHYUps3%2BMDfVCRFcu9E370xdjVfBUzxKWX4grPsYhzC7NBm33JIFsxzyyxNJl6&X-Amz-Signature=944f4bcd674ad0d42432b3a949516cd4e7508fa76137c45e1bd9eaf0b1029e8e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







