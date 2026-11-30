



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T33HYP3R%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T001422Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEgaCXVzLXdlc3QtMiJIMEYCIQD6ySm7digRUBT0xldex7pK7gD318%2BfihKSSE7%2F%2BUy%2BywIhAPGErSm%2B9ggFeWRY8yfxzjik1XuvCji0UhNa%2FlcwtOU3Kv8DCBAQABoMNjM3NDIzMTgzODA1IgxiBLojF7%2B8YvvF0pcq3APFY9tgrpECfwYHw%2F0fdcFtnRkOM7K%2BDfh34mp3MZXzBBh3QoZpeqxhm16MJGskFPuYLMqfadmOQlGb3stueLVq3vORgPTl8Y8F7DyF7wYhLbYKmwZ1UVZqnh%2FXj3qtmOdVSaLVLcx7DLnq0gi%2BXL1avIFyKI9e2GtcVDPxM7cNfno7uK%2FIHxOHsJGG1pzjAwxFYV2hfzyitaNSzoo2koxqpvAYVMb%2BdAVh%2FsbJUdvGeR1Ltx9NKDSNzhqFF%2BsqugC5VcDV5EV%2BO97GDvHRspmmXZ9Wsfi4yKgW9cge8Z3TpQT8kLGdz9Z3mi4hu11UG1d%2BE3OuzaU4FoQECL7h8ADKvONhJP%2BBNiWp%2FZs39q1clujLgYEF%2B83yNKzKbBaui7LB%2FjDWPaVVDLfNzO7nPe%2BQoTKxgE44oWPmVKpyAOqiSsSvuNCULt5g2DHCGPjdzqRCTn4f2Gvruq6nvHFvF4Ygy2hl3wJsXNJUNwZrRYjB%2FhJNHMPYEjzjQRjtTM9bIX8xHKDkASwYG3x2h2Rbt620wzweWxn6BitLCw7sz%2F5qBpZfKa%2BmIfYdvRp6vKK3cDG8sbKYv96D0AUjjNwlGGAKWWgeJwy68fLtXtSj4Ook9vHbliYOzcownZtaWjCA8rLYBjqkAc4Xd2PGA76I%2BbDjAaP4ZDob7Nl%2FZUIm1qJXLAanqhttAes7rZTXTobbbiy1lXHs3VGml%2BpQaTFWqysl8CM1qNgUupoTAEfFLIOaTAICPVuCyQpwiVo8TqooW2kNG%2BzpvQR0oU6ztQvOCgjm8MUL9iDk8ObMwf6CyhReErEh8epkcM8f9cPcXYZs5yKwA86OXa36TwVXPXvhJcHPjHNhK5J%2BxPt0&X-Amz-Signature=dc2b5655b71998c31b3e4f903268c1711b2834228beb25fc835a8ad23c1951db&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T33HYP3R%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T001422Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEgaCXVzLXdlc3QtMiJIMEYCIQD6ySm7digRUBT0xldex7pK7gD318%2BfihKSSE7%2F%2BUy%2BywIhAPGErSm%2B9ggFeWRY8yfxzjik1XuvCji0UhNa%2FlcwtOU3Kv8DCBAQABoMNjM3NDIzMTgzODA1IgxiBLojF7%2B8YvvF0pcq3APFY9tgrpECfwYHw%2F0fdcFtnRkOM7K%2BDfh34mp3MZXzBBh3QoZpeqxhm16MJGskFPuYLMqfadmOQlGb3stueLVq3vORgPTl8Y8F7DyF7wYhLbYKmwZ1UVZqnh%2FXj3qtmOdVSaLVLcx7DLnq0gi%2BXL1avIFyKI9e2GtcVDPxM7cNfno7uK%2FIHxOHsJGG1pzjAwxFYV2hfzyitaNSzoo2koxqpvAYVMb%2BdAVh%2FsbJUdvGeR1Ltx9NKDSNzhqFF%2BsqugC5VcDV5EV%2BO97GDvHRspmmXZ9Wsfi4yKgW9cge8Z3TpQT8kLGdz9Z3mi4hu11UG1d%2BE3OuzaU4FoQECL7h8ADKvONhJP%2BBNiWp%2FZs39q1clujLgYEF%2B83yNKzKbBaui7LB%2FjDWPaVVDLfNzO7nPe%2BQoTKxgE44oWPmVKpyAOqiSsSvuNCULt5g2DHCGPjdzqRCTn4f2Gvruq6nvHFvF4Ygy2hl3wJsXNJUNwZrRYjB%2FhJNHMPYEjzjQRjtTM9bIX8xHKDkASwYG3x2h2Rbt620wzweWxn6BitLCw7sz%2F5qBpZfKa%2BmIfYdvRp6vKK3cDG8sbKYv96D0AUjjNwlGGAKWWgeJwy68fLtXtSj4Ook9vHbliYOzcownZtaWjCA8rLYBjqkAc4Xd2PGA76I%2BbDjAaP4ZDob7Nl%2FZUIm1qJXLAanqhttAes7rZTXTobbbiy1lXHs3VGml%2BpQaTFWqysl8CM1qNgUupoTAEfFLIOaTAICPVuCyQpwiVo8TqooW2kNG%2BzpvQR0oU6ztQvOCgjm8MUL9iDk8ObMwf6CyhReErEh8epkcM8f9cPcXYZs5yKwA86OXa36TwVXPXvhJcHPjHNhK5J%2BxPt0&X-Amz-Signature=e5b7ad5084068e7557f056aaa9cccb965e64b20372e694fd8b4b0c238008702b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







