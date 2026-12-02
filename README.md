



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QH5ZB4BQ%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T001529Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHcaCXVzLXdlc3QtMiJIMEYCIQC%2F8gad60Xi9uIKNknBxUI9pYE24MdSKfqisqsg6zkKTAIhANMaAFCZBR3sMb6v8%2FfiWN5BsuYweodotlKZYG2n8Bu1Kv8DCEAQABoMNjM3NDIzMTgzODA1IgxOsfHSWcTcDMPssiQq3AM4knC0Muvh0qzKKXQuda3S7QMe3JoHXflqFAeXXgbceIphMEe5e3iVOMBwRc%2BP0uDJvpdtQEQ6ucqmCWMD25WurrqYDRa%2FxzhfMOmHyGaWNkcfjQ2Ov3fdKdKGZDgyZEpv2Y7Qp%2F8%2FhXc5NsNhkIspGIbT8V18lM3I0wzD0AzT48KcRuJl2zJ2HyBcDWeRxtjxPibQ0PLbFJ4IRBqAEJA685JgNimz3MR7DNtrsa1ewAQzpjyGGOfPOLT9ofo0C54zI3ablOEQSmTnzsg8NV%2BGmZTjZh73yS8DjwMo9CExETcF9G%2FIqF1ABZF3UP4XDDTz2lH%2Fa0O74uklD76NzSbUOhBc4snf95Vyno4c2Tg9KPATrpJ%2BfmnYlZJ4%2F673iyFUFFZXMSV0iXlvJPCYD8kwcyhili6pAD7VHguxSzqg0zXR6lp65B%2BinoQaIG4ef2%2FgfF7Xt%2BPi%2BhuMBK23M9wWVt9nBwzdfBKX5UAMZuiULCIFo8azvfla83XHB3Qmw089tYcwwDXy1%2BZ%2F8WHKMNO6o6c6jgdS8vm8qVEd2mZxpDBvlXMuVlQ0%2BXzup%2FX6Z4JOnjnPKQ0Fo2b8bA64aHAtziFkiKvAsMEEMu2QFyNhjpqrDxHBVRtwxQHsRDD9kb3YBjqkAcSW569kI0Dkzr7SeHdgU5UOd8mUpOqZAoA9KKt5sE7c1SMAsLE2bQMEaD6rR4hBEXDQ8KHSzppwSfBP%2BeaOOpimED%2BuvUeTwxZW%2BTVLrhXI%2BcIsWPg0V5e85pAnsdC1pEmn7DrBPB2c6b4dD3kJnx8jAIaP07iIaXuCJ7s7ZIZalkKtVKxPUE%2FTiVi92UE09GT5Ri%2FoJMgnXjzjCWLIHdkc7vEJ&X-Amz-Signature=34db8ef749d33e24c9957500e83f3e5a4e772ff963af587009fae8405b6381a1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QH5ZB4BQ%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T001529Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHcaCXVzLXdlc3QtMiJIMEYCIQC%2F8gad60Xi9uIKNknBxUI9pYE24MdSKfqisqsg6zkKTAIhANMaAFCZBR3sMb6v8%2FfiWN5BsuYweodotlKZYG2n8Bu1Kv8DCEAQABoMNjM3NDIzMTgzODA1IgxOsfHSWcTcDMPssiQq3AM4knC0Muvh0qzKKXQuda3S7QMe3JoHXflqFAeXXgbceIphMEe5e3iVOMBwRc%2BP0uDJvpdtQEQ6ucqmCWMD25WurrqYDRa%2FxzhfMOmHyGaWNkcfjQ2Ov3fdKdKGZDgyZEpv2Y7Qp%2F8%2FhXc5NsNhkIspGIbT8V18lM3I0wzD0AzT48KcRuJl2zJ2HyBcDWeRxtjxPibQ0PLbFJ4IRBqAEJA685JgNimz3MR7DNtrsa1ewAQzpjyGGOfPOLT9ofo0C54zI3ablOEQSmTnzsg8NV%2BGmZTjZh73yS8DjwMo9CExETcF9G%2FIqF1ABZF3UP4XDDTz2lH%2Fa0O74uklD76NzSbUOhBc4snf95Vyno4c2Tg9KPATrpJ%2BfmnYlZJ4%2F673iyFUFFZXMSV0iXlvJPCYD8kwcyhili6pAD7VHguxSzqg0zXR6lp65B%2BinoQaIG4ef2%2FgfF7Xt%2BPi%2BhuMBK23M9wWVt9nBwzdfBKX5UAMZuiULCIFo8azvfla83XHB3Qmw089tYcwwDXy1%2BZ%2F8WHKMNO6o6c6jgdS8vm8qVEd2mZxpDBvlXMuVlQ0%2BXzup%2FX6Z4JOnjnPKQ0Fo2b8bA64aHAtziFkiKvAsMEEMu2QFyNhjpqrDxHBVRtwxQHsRDD9kb3YBjqkAcSW569kI0Dkzr7SeHdgU5UOd8mUpOqZAoA9KKt5sE7c1SMAsLE2bQMEaD6rR4hBEXDQ8KHSzppwSfBP%2BeaOOpimED%2BuvUeTwxZW%2BTVLrhXI%2BcIsWPg0V5e85pAnsdC1pEmn7DrBPB2c6b4dD3kJnx8jAIaP07iIaXuCJ7s7ZIZalkKtVKxPUE%2FTiVi92UE09GT5Ri%2FoJMgnXjzjCWLIHdkc7vEJ&X-Amz-Signature=35faf3753855597a2e7f6dbf93d03e505cd630c4da815c67e72b01509a442927&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







