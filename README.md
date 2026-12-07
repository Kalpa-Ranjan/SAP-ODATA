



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SKBAHNUV%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T061148Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC1AAWhWLof6%2FX2KNZgNfLUoCJlY2oiRc%2FiHdHEdgCPfgIgUsTeyYyMkq2zG94wapmquHx1JsHcMaNnrFTOeOELQC4qiAQIvv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAiCQ1v4FOHTbKTipCrcA9e%2BjKrIVVMZIWyyivRxjuEER6nRkipCxAYSzXbENUYPAiOQjIhTBw4g8B56P%2B%2BX8IaMgoW%2BYhQgl0DsI0MCH1GJ84bgMAXqpkKMxftYFpvOx2WWp5WGQUkIFqVabuSttqb5VvqKH3lqokZYw7op5vqqyoQMLefQllOuU00Eq0XqUAgyVZATpDOuj3LcHiH4QRdVDBtOBWdFV%2FmG5jy359SAdDzSdRWArWEpq128%2F7b%2BCR3LKXrdqtHgogJ9TlbnZ%2B9DtZFKlUVr%2FUGHa60c7M6zDtxs2fUVcBP5XE4GdmhjGx8ON9PzSJsULo4wMmAl96UkD9rzzsfM1fQBy9BIxwcnM%2F%2FysVrSLsgf9TNu6wtGi6OspVgxIZRojAntN36c5fhvg00Tc0fj%2BibRTb9gaiI%2Bk7ZcPL4cOnsxMAVi7DWDzdhHbwiKP08Znvb1FZmTj5q5h4WUYWMVBOaTX2sAP1sCP%2FKa8ufY3o%2B9EiU3ewnSfj1tcYz%2FjDoO8IivxQJ5YZKlFUxNcmi5fY095yujyeMhiOxB%2FYyd0JZkqVJcB8FlvTV4pc8VhxDPIGv0Jn9J%2FJvo9ChED2A9iI1j5fmrXOL7yRbCllh%2BvNoN%2FK8plNwTPpsUwIpFiQ4EZOm9MOCW2dgGOqUBhak61Zkv%2BvVzmIHu1fbSN%2BJDSKWv27LbBUvIe4%2B%2BNRyw6eypn9%2FyKmne1E%2FoJfZA0hrCWiFYvs7VY3jsa0euvfC3zzOzd0N4x3VGdt73LpM%2BZ7MLGX2d6BppJiKG8HdMkxPAsKRDVYExjfuMijvfGLKrcUifaTMPxQ3k7kADZH56%2F0g4bkCYvL2mcZawOSyo1yZ2iXtp8JJYjvT5VzLjPCoHSmTu&X-Amz-Signature=b6f58301705aa94ce3071571698372843b9c94574413f2982d87fbcb3b2f0924&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SKBAHNUV%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T061148Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC1AAWhWLof6%2FX2KNZgNfLUoCJlY2oiRc%2FiHdHEdgCPfgIgUsTeyYyMkq2zG94wapmquHx1JsHcMaNnrFTOeOELQC4qiAQIvv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAiCQ1v4FOHTbKTipCrcA9e%2BjKrIVVMZIWyyivRxjuEER6nRkipCxAYSzXbENUYPAiOQjIhTBw4g8B56P%2B%2BX8IaMgoW%2BYhQgl0DsI0MCH1GJ84bgMAXqpkKMxftYFpvOx2WWp5WGQUkIFqVabuSttqb5VvqKH3lqokZYw7op5vqqyoQMLefQllOuU00Eq0XqUAgyVZATpDOuj3LcHiH4QRdVDBtOBWdFV%2FmG5jy359SAdDzSdRWArWEpq128%2F7b%2BCR3LKXrdqtHgogJ9TlbnZ%2B9DtZFKlUVr%2FUGHa60c7M6zDtxs2fUVcBP5XE4GdmhjGx8ON9PzSJsULo4wMmAl96UkD9rzzsfM1fQBy9BIxwcnM%2F%2FysVrSLsgf9TNu6wtGi6OspVgxIZRojAntN36c5fhvg00Tc0fj%2BibRTb9gaiI%2Bk7ZcPL4cOnsxMAVi7DWDzdhHbwiKP08Znvb1FZmTj5q5h4WUYWMVBOaTX2sAP1sCP%2FKa8ufY3o%2B9EiU3ewnSfj1tcYz%2FjDoO8IivxQJ5YZKlFUxNcmi5fY095yujyeMhiOxB%2FYyd0JZkqVJcB8FlvTV4pc8VhxDPIGv0Jn9J%2FJvo9ChED2A9iI1j5fmrXOL7yRbCllh%2BvNoN%2FK8plNwTPpsUwIpFiQ4EZOm9MOCW2dgGOqUBhak61Zkv%2BvVzmIHu1fbSN%2BJDSKWv27LbBUvIe4%2B%2BNRyw6eypn9%2FyKmne1E%2FoJfZA0hrCWiFYvs7VY3jsa0euvfC3zzOzd0N4x3VGdt73LpM%2BZ7MLGX2d6BppJiKG8HdMkxPAsKRDVYExjfuMijvfGLKrcUifaTMPxQ3k7kADZH56%2F0g4bkCYvL2mcZawOSyo1yZ2iXtp8JJYjvT5VzLjPCoHSmTu&X-Amz-Signature=07a4884c5f6c9b295686d6a02f7f2736a52d249f83cdbdc924e373c781d08ad5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







