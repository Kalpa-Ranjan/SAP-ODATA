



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667VOZRSQQ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T120642Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGXDpfVcqRiQez38W4VEbkHlLLMl%2FHE0Ek4OQUomMH0iAiEA3sTrZWZSRmLrGLpAicJGy5CWJLnTBFx6pS%2Fs0nEhpO8qiAQIlP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIIbiIfadcufAH8%2BAyrcA9Bp3%2FaH71S1wZi9Hc%2BTaMJE7FDmznGc6JkJqG3jL0Pvb%2FjmeJJvJHKtGBZEAg0iePPgs24qIrA%2FW0bCnqZn5yHM%2B7nuwwVChrU47ckhLtBBvfk3pnzMcl1GiTJiVvwsxBlD%2BdHfnyI7dlg%2FBIkdGQZWrFfUNUOGPO%2BGIzplSFnb2IZNQ%2Bfvey9h%2Ftf9Z2ahdD1BfKQUjbLQR6YMo0Q3zCu8V5XXiIMvTjEgOK%2F%2FC3xTqYAdsl3ujppxxmGRx%2BmUsdTOyHFYuyDmWZshUvT5mKpfsx5UPc2nwHkCyPFOQrmnxoHsrH1MCUE1t%2FISri3WNgLXmIW9EEbr%2BdfjNm%2BSIKM23mr7eIuZPdV0CehwBcmFLuJR1oKMdosc3NxSojUWYFnT23VtAEDvFQEtjVzFA25Q2%2BP%2BGPr8fS5vdv15hN4741ACQ5oKhb%2FktYTM5nDHG6%2FL0VrvNb3Do66rKNQzjB9BVq8wogopG9fL6lgyNl1at5kldevQKBF2QaQS9rtBk%2B5XKbmNfBuM%2Bn3W3LYSCh63NJZ3fwkFquLhY7%2FP5nJ7wPj4Uh2ZJlU8uhhBwpL%2FUcdhZphMDh77NX%2FhD0ExgLLlCvWgDR2W6xyP6Nbwer%2F2Aq0uNWs5IJejyRkuML3Rz9gGOqUBA8C94NuLQEfvioune091s91PSOHuhtegDX%2F889V9EEI3Sz06H49aO0PpGzejTLT8vgbNIYwFIABrHO%2Ftszt4j7AqCuA5uUMo2j3h74qNmTvnBVeJByF5uKVbhhO2TOPZkxeoYKfxM9mmUaHAC8BwDcfAbNEVH3gRfomQ6W%2FEb6gnCcTh3oDRPTfz2blFdu%2FSN5mhR0nalDo0odIPAKpjlN2D8p%2FD&X-Amz-Signature=6559a4fe33b0fd63b65c1b2862bb11f9d39821b55e13af6a0377a96b6d9ba909&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667VOZRSQQ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T120642Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGXDpfVcqRiQez38W4VEbkHlLLMl%2FHE0Ek4OQUomMH0iAiEA3sTrZWZSRmLrGLpAicJGy5CWJLnTBFx6pS%2Fs0nEhpO8qiAQIlP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIIbiIfadcufAH8%2BAyrcA9Bp3%2FaH71S1wZi9Hc%2BTaMJE7FDmznGc6JkJqG3jL0Pvb%2FjmeJJvJHKtGBZEAg0iePPgs24qIrA%2FW0bCnqZn5yHM%2B7nuwwVChrU47ckhLtBBvfk3pnzMcl1GiTJiVvwsxBlD%2BdHfnyI7dlg%2FBIkdGQZWrFfUNUOGPO%2BGIzplSFnb2IZNQ%2Bfvey9h%2Ftf9Z2ahdD1BfKQUjbLQR6YMo0Q3zCu8V5XXiIMvTjEgOK%2F%2FC3xTqYAdsl3ujppxxmGRx%2BmUsdTOyHFYuyDmWZshUvT5mKpfsx5UPc2nwHkCyPFOQrmnxoHsrH1MCUE1t%2FISri3WNgLXmIW9EEbr%2BdfjNm%2BSIKM23mr7eIuZPdV0CehwBcmFLuJR1oKMdosc3NxSojUWYFnT23VtAEDvFQEtjVzFA25Q2%2BP%2BGPr8fS5vdv15hN4741ACQ5oKhb%2FktYTM5nDHG6%2FL0VrvNb3Do66rKNQzjB9BVq8wogopG9fL6lgyNl1at5kldevQKBF2QaQS9rtBk%2B5XKbmNfBuM%2Bn3W3LYSCh63NJZ3fwkFquLhY7%2FP5nJ7wPj4Uh2ZJlU8uhhBwpL%2FUcdhZphMDh77NX%2FhD0ExgLLlCvWgDR2W6xyP6Nbwer%2F2Aq0uNWs5IJejyRkuML3Rz9gGOqUBA8C94NuLQEfvioune091s91PSOHuhtegDX%2F889V9EEI3Sz06H49aO0PpGzejTLT8vgbNIYwFIABrHO%2Ftszt4j7AqCuA5uUMo2j3h74qNmTvnBVeJByF5uKVbhhO2TOPZkxeoYKfxM9mmUaHAC8BwDcfAbNEVH3gRfomQ6W%2FEb6gnCcTh3oDRPTfz2blFdu%2FSN5mhR0nalDo0odIPAKpjlN2D8p%2FD&X-Amz-Signature=5a68bcd535ba6d27b8b5df50f839fbf1c1d2405f6c78d6f32ff890d0c7e1258b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







