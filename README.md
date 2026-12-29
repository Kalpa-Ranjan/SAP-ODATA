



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XC3NNQPN%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T001228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDsv68WnFL4lzgUC%2F6Zm4wrsWpe0JQjNX1ExGQOrRUFSAiEAtHiZi5k1o7uA1uIDvzeIGubewF8fBLGWStfRX76qve0qlwQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMcAQjfBOCp0sj4q%2FSrrA60fL6YJe011rh6%2B2QhAVLxkm6qcbZ9XO6M%2FEVl5ZQGzGwhzly5gukC9R%2BNClHByYeOhq1hIMzpfLrg8Q8QbhOIVEqiNeoQNMqF%2FsuQmQIExc6%2BcLb8Rh6Lg5XocLBQW108j6VPrE%2BLlQMBECiMuLUI4cs13pbWZA2%2BioF%2FeGHMiB6%2Bv%2Bfin%2FAm3mzra3JcOIPO4QcNKDPQS25IC5rnZvTC8RdaB4CSeyX4cZECiKyyqCeOmtneHpmPKIBGXk14hl5lswxMt8G0rk0aeYEvQl4E88ouYzFp67O1BuXkKpiTJl9FfyeOcIiSe1nrAsK1DdxG2QQJh7FmjIVECnFbvEkYvRFlOqCGPDGs47zc9cW7VQH%2BwOoMvBp0Qii%2Bq%2BrQt5EeVdPh1eoN%2F8ioahwFxGl1mW8N2HfDN1g3F%2BPU5qrer6Ei6zeebQmcdbPY89fVAcf%2FNtN68jqYL9FzBK6lKTsr0Uo87eIYmCJfb7Gfgh%2F5H6aggwsxwwfwaMR42oisVLMsMW0OOBdm7A953BSv3FGfER4%2FgVpNzj6uW3k1vkFWFPXO5dout4eOHcq03eo9PROb3MIlxB7T0FMKE9bevu31Fn64ZqD1EAEixCLfbBKJwJc2ime%2BUc9ULw%2BoynGmE5deM1ZwqUfqMPWIfMKL4ytkGOpYBmpyo8RqWMQvhLl76Wdf9eK7mtzM4Iopo6xzAhEHNMDksAzInNuXNexsOcsJSFAMCX2UmAuctNM5uulgeP3p%2FXiE0a2CyDsuR9RvxAOKK0o%2F34nKeIwmJpF9rw4591l05FPICX7lTtOLAXX5ANdm1hnDNdbBNnXOmt7B%2BhvCRo5A%2FRt3WXmOTVcxSs2u9dFL1ro73atvc&X-Amz-Signature=ea443c5662c1568e884f7bc87bbfae1a1058c735eb2f9b7a1b6ee8fac32e0b9c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a64a03e2fa6e1ddd&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XC3NNQPN%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T001228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDsv68WnFL4lzgUC%2F6Zm4wrsWpe0JQjNX1ExGQOrRUFSAiEAtHiZi5k1o7uA1uIDvzeIGubewF8fBLGWStfRX76qve0qlwQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMcAQjfBOCp0sj4q%2FSrrA60fL6YJe011rh6%2B2QhAVLxkm6qcbZ9XO6M%2FEVl5ZQGzGwhzly5gukC9R%2BNClHByYeOhq1hIMzpfLrg8Q8QbhOIVEqiNeoQNMqF%2FsuQmQIExc6%2BcLb8Rh6Lg5XocLBQW108j6VPrE%2BLlQMBECiMuLUI4cs13pbWZA2%2BioF%2FeGHMiB6%2Bv%2Bfin%2FAm3mzra3JcOIPO4QcNKDPQS25IC5rnZvTC8RdaB4CSeyX4cZECiKyyqCeOmtneHpmPKIBGXk14hl5lswxMt8G0rk0aeYEvQl4E88ouYzFp67O1BuXkKpiTJl9FfyeOcIiSe1nrAsK1DdxG2QQJh7FmjIVECnFbvEkYvRFlOqCGPDGs47zc9cW7VQH%2BwOoMvBp0Qii%2Bq%2BrQt5EeVdPh1eoN%2F8ioahwFxGl1mW8N2HfDN1g3F%2BPU5qrer6Ei6zeebQmcdbPY89fVAcf%2FNtN68jqYL9FzBK6lKTsr0Uo87eIYmCJfb7Gfgh%2F5H6aggwsxwwfwaMR42oisVLMsMW0OOBdm7A953BSv3FGfER4%2FgVpNzj6uW3k1vkFWFPXO5dout4eOHcq03eo9PROb3MIlxB7T0FMKE9bevu31Fn64ZqD1EAEixCLfbBKJwJc2ime%2BUc9ULw%2BoynGmE5deM1ZwqUfqMPWIfMKL4ytkGOpYBmpyo8RqWMQvhLl76Wdf9eK7mtzM4Iopo6xzAhEHNMDksAzInNuXNexsOcsJSFAMCX2UmAuctNM5uulgeP3p%2FXiE0a2CyDsuR9RvxAOKK0o%2F34nKeIwmJpF9rw4591l05FPICX7lTtOLAXX5ANdm1hnDNdbBNnXOmt7B%2BhvCRo5A%2FRt3WXmOTVcxSs2u9dFL1ro73atvc&X-Amz-Signature=ab1b9faaf08a4bfad9f36e817a12b76ec3a62ebb62fcb138b0567bf0a3f57f95&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3cbbc6e44e0845b4&x-notion-source=api)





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







