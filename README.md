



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664HXGXY6T%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T061030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIQCB5KD6aNlCEku6i%2FVl9knqBb1l9UZEvlmVNSqu%2FuHppgIgNX9kRASTcp%2BdNuiDN1jxj8w7ciJ3hR8LSXqGWMGmehQqjgQIDRAAGgw2Mzc0MjMxODM4MDUiDMWvhcLaHOnS2EGAQirrA39bPoO%2BVNlSr83JhhcZiB22e4YpJWT7ODpEWXxp7uVmacty4fiWeWrJysYHEGBuXlgFHWsqneDP6wLDuSa8Eo2Jv9zd5qwhV0XMC1WI9RjlQTC5XW8EFD22tR4tAvzjoSzJM2%2FY1ydoNudkHw6CoqzCIbHiuZ%2BL96t7aVwIBtkzePjMcRd2oEdrK43410Np%2FpWbgKXlkhd93gzV3WqXRujHDvb%2B4upMAUlRQR%2Be6X77TPOI%2BVrEX03x%2FX%2B5ERpbVDMw9YUT4c8%2F%2F%2FVKLzB8iRph1Mm2l77m07NqItYmdlht1bn2GtkeJHD25k1eJc7ZxsMVLegXL8a5p%2FNEeULebMB934bbT9Q4l6CiYvQjkm%2BEE4zeLMEVWXatmu6j8ydw2jvgWJ%2F%2Bqs2pARawDF9gaDMMmOkeKM0kfhLm9WCXINlLFK%2FyVXaWIzjXxuFS7i%2Fu4zTC9lmuhq6ElKRZ2J0YOqBGdaOYaGDoHo3fY8Nsk0ePjsBIgN%2FkMZa%2BMxpMoWfvqXF4KHeeupWSUbOHkBRndhMWlMtf8N7Wu1VIUfb1Lb6DTLeYxI8AVmaP0xbji0GNm%2Fepgt21s7PCxpLPhMmsT%2BFZ2zV2rsZv%2BeoHFRCQDpVjA4Q4MlsiNdIWgjX5Z35bwUMwbHcrbZLTVaM1MIfHotkGOpYBF%2BHMTnHOSvSFVGys9iYQCwHF3JKAYt4XB4ptMCOg0eK%2BdyL%2Blc98dPVYr0C4l5hyk22JNfsav%2FQSoUw8j5TOYKmWEi0L5U6QUUKm0rDZ07i0MKKLqkr13rRn2MEHrKjktd9kS%2FUzNJTFJbwkGiqLt3NFTS5CZC88%2F4mtBgwbYzpbS%2B34AYfpCOGeYvoJdb8FQ7r5m5Gl&X-Amz-Signature=1e5a80f8e468aca62c3e8bdb4dc6ba29a59e26d3ccd3413870f832be8b75b8d6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3db996209c307413&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664HXGXY6T%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T061030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIQCB5KD6aNlCEku6i%2FVl9knqBb1l9UZEvlmVNSqu%2FuHppgIgNX9kRASTcp%2BdNuiDN1jxj8w7ciJ3hR8LSXqGWMGmehQqjgQIDRAAGgw2Mzc0MjMxODM4MDUiDMWvhcLaHOnS2EGAQirrA39bPoO%2BVNlSr83JhhcZiB22e4YpJWT7ODpEWXxp7uVmacty4fiWeWrJysYHEGBuXlgFHWsqneDP6wLDuSa8Eo2Jv9zd5qwhV0XMC1WI9RjlQTC5XW8EFD22tR4tAvzjoSzJM2%2FY1ydoNudkHw6CoqzCIbHiuZ%2BL96t7aVwIBtkzePjMcRd2oEdrK43410Np%2FpWbgKXlkhd93gzV3WqXRujHDvb%2B4upMAUlRQR%2Be6X77TPOI%2BVrEX03x%2FX%2B5ERpbVDMw9YUT4c8%2F%2F%2FVKLzB8iRph1Mm2l77m07NqItYmdlht1bn2GtkeJHD25k1eJc7ZxsMVLegXL8a5p%2FNEeULebMB934bbT9Q4l6CiYvQjkm%2BEE4zeLMEVWXatmu6j8ydw2jvgWJ%2F%2Bqs2pARawDF9gaDMMmOkeKM0kfhLm9WCXINlLFK%2FyVXaWIzjXxuFS7i%2Fu4zTC9lmuhq6ElKRZ2J0YOqBGdaOYaGDoHo3fY8Nsk0ePjsBIgN%2FkMZa%2BMxpMoWfvqXF4KHeeupWSUbOHkBRndhMWlMtf8N7Wu1VIUfb1Lb6DTLeYxI8AVmaP0xbji0GNm%2Fepgt21s7PCxpLPhMmsT%2BFZ2zV2rsZv%2BeoHFRCQDpVjA4Q4MlsiNdIWgjX5Z35bwUMwbHcrbZLTVaM1MIfHotkGOpYBF%2BHMTnHOSvSFVGys9iYQCwHF3JKAYt4XB4ptMCOg0eK%2BdyL%2Blc98dPVYr0C4l5hyk22JNfsav%2FQSoUw8j5TOYKmWEi0L5U6QUUKm0rDZ07i0MKKLqkr13rRn2MEHrKjktd9kS%2FUzNJTFJbwkGiqLt3NFTS5CZC88%2F4mtBgwbYzpbS%2B34AYfpCOGeYvoJdb8FQ7r5m5Gl&X-Amz-Signature=9cbac621865485357ba9120becf11fc17b916b0bbea5dee778302dec3fb3c226&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=da53f244e9cf37c2&x-notion-source=api)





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







