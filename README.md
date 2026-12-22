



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667BOXZUIP%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T180527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGoaCXVzLXdlc3QtMiJGMEQCIFzXIpKMtPc9chUG26uDaJj4deS4KAAJogg04L3CNpZUAiArpK%2Bw9PUmD17fF1o1ONI9J3KKKg09QfCf2ONltILjTyqOBAgzEAAaDDYzNzQyMzE4MzgwNSIMP75p2V%2FHbVrW1uRuKusDzs3C%2Fjxxpc%2FRRPA1oIv8NWYepvZCEP6F1cgvW9B5GDhHE0n0tKMYGF66djxZlAMEW4jwGVG%2FWXG%2BBtCz3mgDPKpfEuA9Hm%2BDUbJyDRYf1cw3fpt8OdvPsjJA1NNMzYT2EM%2BLD9Zh0SYj%2BJFY2MECH0U2%2FIxwCKx3RNEYBPCSEaKswIjb5rL25Cd%2FKwMcwy6M9dh4EiA%2BldCzfB83jtaMjH1L%2F7fIqHteh3r1FRgoABwV2GzQtNBbERxOXENRFEplXT6jKnBEXK2AZWdeLup8NXnkyCg2MuyV2aKa7j4Hlv0Q3MgfnQF6cnVgXcbessXLra3gQQ36HarRuo0C%2Fca14upKDoS%2BjgB36R%2BaQ5ihTqBU%2FDrCib%2FUH%2FDur8%2FYZlvUyN97GBtc9QVJ%2BnpRsvBy%2FDUYTM3H72skjU7biEVTALPEJdCFYYjAgVW13nBtC%2F0ppWh4xgW4dnuLJrbGHDFzxEOnKsdVGxj5rzgjgDcsVJIdEYzOx9o2UajfxcYPT4iabtY%2F3wnb83sPFmS4XoMYZ%2BP3WfzfA33ZJJ0P%2BHOQTT9%2B33uBI27ExjZ03vBiwXU5XUOCrU90H5eMx2HJ%2BZ7nyVs8YLtNszE9%2B1h2AyMuObQRK%2FnsAQRLOpkWBGiFnjqABbwejqUrF3TAoQ8wg%2Faq2QY6lwGF4rMU95zpOWfESZJM1cBTTqXlx4CAd2Scij33Tt%2Ff4OZpzMkk%2FmOVshmgi8Fah%2BTrL1apsjXlBQybFRPsFQFX3kVxZfwtOjptiYsqtr4fweA07AEmsQNjI10XZS6csDRHRSSxVFTNgiyH4gC0CfPk8b%2BRGXJNvaIyJ5o79JoW61EkIxnkhOYyEwURnInTCA6A3Kb1WVix&X-Amz-Signature=c71522686551c3a192195c7287703cffe6d62e20499b1499ce6555a33653237b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d95af484fb53c3f0&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667BOXZUIP%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T180527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGoaCXVzLXdlc3QtMiJGMEQCIFzXIpKMtPc9chUG26uDaJj4deS4KAAJogg04L3CNpZUAiArpK%2Bw9PUmD17fF1o1ONI9J3KKKg09QfCf2ONltILjTyqOBAgzEAAaDDYzNzQyMzE4MzgwNSIMP75p2V%2FHbVrW1uRuKusDzs3C%2Fjxxpc%2FRRPA1oIv8NWYepvZCEP6F1cgvW9B5GDhHE0n0tKMYGF66djxZlAMEW4jwGVG%2FWXG%2BBtCz3mgDPKpfEuA9Hm%2BDUbJyDRYf1cw3fpt8OdvPsjJA1NNMzYT2EM%2BLD9Zh0SYj%2BJFY2MECH0U2%2FIxwCKx3RNEYBPCSEaKswIjb5rL25Cd%2FKwMcwy6M9dh4EiA%2BldCzfB83jtaMjH1L%2F7fIqHteh3r1FRgoABwV2GzQtNBbERxOXENRFEplXT6jKnBEXK2AZWdeLup8NXnkyCg2MuyV2aKa7j4Hlv0Q3MgfnQF6cnVgXcbessXLra3gQQ36HarRuo0C%2Fca14upKDoS%2BjgB36R%2BaQ5ihTqBU%2FDrCib%2FUH%2FDur8%2FYZlvUyN97GBtc9QVJ%2BnpRsvBy%2FDUYTM3H72skjU7biEVTALPEJdCFYYjAgVW13nBtC%2F0ppWh4xgW4dnuLJrbGHDFzxEOnKsdVGxj5rzgjgDcsVJIdEYzOx9o2UajfxcYPT4iabtY%2F3wnb83sPFmS4XoMYZ%2BP3WfzfA33ZJJ0P%2BHOQTT9%2B33uBI27ExjZ03vBiwXU5XUOCrU90H5eMx2HJ%2BZ7nyVs8YLtNszE9%2B1h2AyMuObQRK%2FnsAQRLOpkWBGiFnjqABbwejqUrF3TAoQ8wg%2Faq2QY6lwGF4rMU95zpOWfESZJM1cBTTqXlx4CAd2Scij33Tt%2Ff4OZpzMkk%2FmOVshmgi8Fah%2BTrL1apsjXlBQybFRPsFQFX3kVxZfwtOjptiYsqtr4fweA07AEmsQNjI10XZS6csDRHRSSxVFTNgiyH4gC0CfPk8b%2BRGXJNvaIyJ5o79JoW61EkIxnkhOYyEwURnInTCA6A3Kb1WVix&X-Amz-Signature=b9d18c8096e09025082f327a5e9e38a6ac025e2826ac9ba114e6f0e01f592ae0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=55bde4de562bc0b3&x-notion-source=api)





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







