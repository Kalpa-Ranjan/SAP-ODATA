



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662KVSXDZY%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T060709Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC9YSw1m%2FIg%2B9%2BDlbakQeUGHYtIFfddTKd16wzb0FGdSAIhAPbVuZWQ2WSaRRLJB52a0XcVQngMIhT45dB%2BSMT1zDjUKogECJT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxRlS6kY7IbNMWmekAq3AOk%2FBy0P%2BjG7OHCyTIqlA99MSyYmnOy6f1qeDJo%2Fl5ANTW7vGJpGy9A6PJj7z6xqRj7lQB1KvjY41hU3e6f%2BDSa4Fd%2BXYzBMROGgU6RiXXKlwGXL%2F34HSfSS6uezu2UvZFS0Y4Ida2ECfMVx8dLWRB0VJc0yTUYjJzbC1%2Bgkax16nTOZPnuYAq%2F8ZgEyQOiu7aat0VcJUT935rgxTSlsJcwQDx4NhnqI8Vc6WKcxeIQbI3Ag%2BqTPSOU2Z23aOO2Ft9%2FVDx8lF3KXTG55RhFwDGPnmPN4iwOvQrpmE9Ztw6x0hYbuaih4pqHHkImqx4bvwdrT%2BDqsvTyKrE1idQTbCb%2FtG8mHZjZH0R26P2U%2B2w3EyPJdD8NzoARlSfZzmQMrc0sRZtugxOO%2FxIsjduQBEAuR%2BMtvF60v%2BiuNxxqaPene4wXGI9BfzEC7cc4OqUcUPEQbvdw3V6laIINS36XtIQTBte6R%2FVF7%2Fb%2FkVlyvBhwoiHoC6lu2%2BOCXEIW5MJPxYUlE6x7PmBdkMSSIpco5WlXR0b0G%2F3bufzf0omDfIB4qeNk9Bs8zV6U8TG5eM7VIc4Ay%2F9EbfTDxLGwD%2FbVxCJh8%2FG6aHWAeZ7%2FfMm58fZTN45dJczzYYwm%2BLcaoTDE%2F4fZBjqkAXlgWNZo2fM2yB5P6PS8b%2FW2mK4MEE%2F1snwPwtmsJHsa%2FXNZK3lopCHrSo33Z3ErMAEgkDqlXLUJ%2Bj4q27%2B9o9Z1JcRSxTabV8e78BbnHt%2BftFMlu9%2FVr87nLXPfKJdVL1KKV6GMLrRLXiRtMkAIEf18AKPRWWvbcDS%2BsIOO%2Br0UVFe4kv5zTfMz%2F6e3Gl7osV3eovxPSa9jQAMWFI92Ec1s0TdV&X-Amz-Signature=a01a9395ee4049700cc441936393afa3c187a010381a139e8255b88ab9606b07&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=072dc1e6934dc047&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662KVSXDZY%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T060709Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC9YSw1m%2FIg%2B9%2BDlbakQeUGHYtIFfddTKd16wzb0FGdSAIhAPbVuZWQ2WSaRRLJB52a0XcVQngMIhT45dB%2BSMT1zDjUKogECJT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxRlS6kY7IbNMWmekAq3AOk%2FBy0P%2BjG7OHCyTIqlA99MSyYmnOy6f1qeDJo%2Fl5ANTW7vGJpGy9A6PJj7z6xqRj7lQB1KvjY41hU3e6f%2BDSa4Fd%2BXYzBMROGgU6RiXXKlwGXL%2F34HSfSS6uezu2UvZFS0Y4Ida2ECfMVx8dLWRB0VJc0yTUYjJzbC1%2Bgkax16nTOZPnuYAq%2F8ZgEyQOiu7aat0VcJUT935rgxTSlsJcwQDx4NhnqI8Vc6WKcxeIQbI3Ag%2BqTPSOU2Z23aOO2Ft9%2FVDx8lF3KXTG55RhFwDGPnmPN4iwOvQrpmE9Ztw6x0hYbuaih4pqHHkImqx4bvwdrT%2BDqsvTyKrE1idQTbCb%2FtG8mHZjZH0R26P2U%2B2w3EyPJdD8NzoARlSfZzmQMrc0sRZtugxOO%2FxIsjduQBEAuR%2BMtvF60v%2BiuNxxqaPene4wXGI9BfzEC7cc4OqUcUPEQbvdw3V6laIINS36XtIQTBte6R%2FVF7%2Fb%2FkVlyvBhwoiHoC6lu2%2BOCXEIW5MJPxYUlE6x7PmBdkMSSIpco5WlXR0b0G%2F3bufzf0omDfIB4qeNk9Bs8zV6U8TG5eM7VIc4Ay%2F9EbfTDxLGwD%2FbVxCJh8%2FG6aHWAeZ7%2FfMm58fZTN45dJczzYYwm%2BLcaoTDE%2F4fZBjqkAXlgWNZo2fM2yB5P6PS8b%2FW2mK4MEE%2F1snwPwtmsJHsa%2FXNZK3lopCHrSo33Z3ErMAEgkDqlXLUJ%2Bj4q27%2B9o9Z1JcRSxTabV8e78BbnHt%2BftFMlu9%2FVr87nLXPfKJdVL1KKV6GMLrRLXiRtMkAIEf18AKPRWWvbcDS%2BsIOO%2Br0UVFe4kv5zTfMz%2F6e3Gl7osV3eovxPSa9jQAMWFI92Ec1s0TdV&X-Amz-Signature=b5c9dfcf93cbcb0f7d97038dae385dd69b73e43516fefaf82aa84821f0329d7e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ebd9f30db3bdf3fe&x-notion-source=api)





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







