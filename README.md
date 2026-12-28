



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664FS4QMEN%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T120629Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDMXBqd46QUbdAAM6gs2IZXQPxQqmbHwbU5GXkbiTY5UAIgRoLRCLRvjSfRpYjtHB%2BIK2DS8Ijl4OhCvx4oOxLnUCAqlwQIuf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPyZ57E5ljL8POXUnyrrA6uJfXWv3BvQ2b%2BVK78it2V3wXQI3ddhK%2FZPQ0IJvYGaCB3oh5wIdYiH%2B0wWxi1srScGDgRgBWz3qrfJYldWhg8%2Fl3XB%2BHZz1kcHnKlhXzuSVBRmt80fy0%2FoXycvBrJ0qsBLnJKoqNUW41TBGq0nFPek1xU3PNKho6I82Eyl1BW9G8RsEE19hjbV%2FafilP1f0IFhnMk62KjO80K0iBKP%2FGzjCOqkuphbnhH08DTBrdSaeDcx%2B%2F9frgrlXJyMBrl19Md9IZbEs5y8nLb9Rq4ST3OUUiY%2BUuZHjQ%2BMrYoPFm%2FYnSyDdjH2ef2Rm9XuZrSm64ckLnL%2Fu2fI%2BdOcCbw2tEEE%2Fyc%2F8mipbH7qfo56YAKKcc3jzIGGQ%2FbYzDSJSsYfNXaHvAMfD8wiRpunlaY47HL%2BZ7A5EKPXpIr%2FxpcXaSzqqw6InxKcdRE9cfAhtnJPNhsTBgusYuGDno285a0sWc82hw8LEfFiD6B4gflpr1GJg7RaXSQY%2FNW%2BwUXMEiirr26WRAvHAoJXm9vrRep3gqGzL6C6b5dtSHu4EUsRFmgb9oC%2BIAHlXtjL8mtVkaHYvl7fk0tra156MY5q0QOLssrqNDi5WJZ2aU0w9WzfE%2F7UmT58AM2bwavMNTY70rBGMod1ZCgQYQk%2FdZtLMJCkyNkGOpYB9IJWLUQFZpiCRapq0LcVUwY%2BGenWrrfy0vvrBVDthP67KJfhlUgzO9BtFEBtUOsGHwq1NFElrq6%2B7VgiBDGi2ntyOovDCzsh0yPGSkLRE07yG1LhumV4gGJ1Y43agMqAkiTK6b1GmF7iD6htvP495CcAfdjh5G6hHDlEBzwcs%2F03cwTLY7wFTEAJ0dledF7OQ2dJlrmH&X-Amz-Signature=fc4e505b1cb6feefbc20d5b5532280036d5589424ecfb6c8bc11e159c2aac985&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=068cc180ff5faf38&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664FS4QMEN%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T120629Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDMXBqd46QUbdAAM6gs2IZXQPxQqmbHwbU5GXkbiTY5UAIgRoLRCLRvjSfRpYjtHB%2BIK2DS8Ijl4OhCvx4oOxLnUCAqlwQIuf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPyZ57E5ljL8POXUnyrrA6uJfXWv3BvQ2b%2BVK78it2V3wXQI3ddhK%2FZPQ0IJvYGaCB3oh5wIdYiH%2B0wWxi1srScGDgRgBWz3qrfJYldWhg8%2Fl3XB%2BHZz1kcHnKlhXzuSVBRmt80fy0%2FoXycvBrJ0qsBLnJKoqNUW41TBGq0nFPek1xU3PNKho6I82Eyl1BW9G8RsEE19hjbV%2FafilP1f0IFhnMk62KjO80K0iBKP%2FGzjCOqkuphbnhH08DTBrdSaeDcx%2B%2F9frgrlXJyMBrl19Md9IZbEs5y8nLb9Rq4ST3OUUiY%2BUuZHjQ%2BMrYoPFm%2FYnSyDdjH2ef2Rm9XuZrSm64ckLnL%2Fu2fI%2BdOcCbw2tEEE%2Fyc%2F8mipbH7qfo56YAKKcc3jzIGGQ%2FbYzDSJSsYfNXaHvAMfD8wiRpunlaY47HL%2BZ7A5EKPXpIr%2FxpcXaSzqqw6InxKcdRE9cfAhtnJPNhsTBgusYuGDno285a0sWc82hw8LEfFiD6B4gflpr1GJg7RaXSQY%2FNW%2BwUXMEiirr26WRAvHAoJXm9vrRep3gqGzL6C6b5dtSHu4EUsRFmgb9oC%2BIAHlXtjL8mtVkaHYvl7fk0tra156MY5q0QOLssrqNDi5WJZ2aU0w9WzfE%2F7UmT58AM2bwavMNTY70rBGMod1ZCgQYQk%2FdZtLMJCkyNkGOpYB9IJWLUQFZpiCRapq0LcVUwY%2BGenWrrfy0vvrBVDthP67KJfhlUgzO9BtFEBtUOsGHwq1NFElrq6%2B7VgiBDGi2ntyOovDCzsh0yPGSkLRE07yG1LhumV4gGJ1Y43agMqAkiTK6b1GmF7iD6htvP495CcAfdjh5G6hHDlEBzwcs%2F03cwTLY7wFTEAJ0dledF7OQ2dJlrmH&X-Amz-Signature=eb126c2bc39e501e6630052473c6a763f716ffa1fb56588ece3bba3986eb3368&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9c135ab96924832e&x-notion-source=api)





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







