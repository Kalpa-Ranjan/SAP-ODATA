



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUS34HPK%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T060808Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCP%2Ble%2BinahYmI6JgFzv5nUDYeQql0884LWwgtXFgz3cwIgYN7VzJqV8gQSUSBcV7o9d%2F3vb9xz7a%2B4dML%2BQr7m2EUq%2FwMIdhAAGgw2Mzc0MjMxODM4MDUiDFMWgVU0XX%2B2XuYzhCrcAxSzTibTcfM8vjyf96W9uri8gST9EIO%2BVDwiqjAul7hb1EhIF7Tr4JTFlKf9WEOWbyNURzZm8vQ8%2Bs%2F%2FdDzWQbkS4XaCKJwBgRl4FeLEEFQPDcI2n9gwyva1O6p3avzf%2F4Y4ZEnC%2BqgqLvu6csYRLi22pS6SPWSLKjhYk9RDRqoxGmueglXhpaoUmGoE0nzu86bbFMel3mQALXDkMDf%2Fzlzefm5avV1x7jUUjtaEhVArAxqlmIff3qkHUnOxeGbR1yJIzBgCVNkCjwNQuukVt7oQ%2BcjTyQr3DmKKg4avS4W7xHUaOdOHHKppTtm6F2DjvmNQUeAuFb74LdDg%2BttzykJl%2F8p58yiCwgrO6GUB297trgGG3YG9kN37imwAjaPYh8uf5k%2FURCEAeA28NM99NlCNzwu2Thrw8ozGaLvVM8SUsyoWG7NIEH9%2F5FZmASCkILyqyroBOAZV3i3qudAR3N3KVU4icH2y0mb8xTTfHe53u4CPjoLffXD5HgdT9SCK7a71tlIBDYWxbFxe%2Fn3%2Bp9%2Fu1NwTq2fQlFbKSlU09mKSqb%2FEAretCRze4eFHaGSlm%2FIbZONw%2BoUvxlfUkclHBu6VyxlFIJNh6jeGy0XeLJLVEAWFXBsY6E%2BJQOroMKeLydgGOqUBlLbquG3E3dbrbIz9xT9388GEJ%2BPIN0P3qGNPajyu8ibSWmXbuZviOr6WTh5LXrpDUGq8Rt627YT1reblh%2FFTyM%2BdkjgprYR3dG6dLyWdry97IKiMa34WsSjcWIvra%2FQzeDzGJJ5tobRIXgrmpzb4lYP9uv72E6KKicgxVhF5Lsy4ebBwFaLVC%2FCokri%2BXUg871xfMJsTfz%2F016Bbxu3XWX82qWmu&X-Amz-Signature=cf2dac852cd5b19d2fac173d882544039211ca15ef19469f3b78c0ee300f2520&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUS34HPK%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T060808Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCP%2Ble%2BinahYmI6JgFzv5nUDYeQql0884LWwgtXFgz3cwIgYN7VzJqV8gQSUSBcV7o9d%2F3vb9xz7a%2B4dML%2BQr7m2EUq%2FwMIdhAAGgw2Mzc0MjMxODM4MDUiDFMWgVU0XX%2B2XuYzhCrcAxSzTibTcfM8vjyf96W9uri8gST9EIO%2BVDwiqjAul7hb1EhIF7Tr4JTFlKf9WEOWbyNURzZm8vQ8%2Bs%2F%2FdDzWQbkS4XaCKJwBgRl4FeLEEFQPDcI2n9gwyva1O6p3avzf%2F4Y4ZEnC%2BqgqLvu6csYRLi22pS6SPWSLKjhYk9RDRqoxGmueglXhpaoUmGoE0nzu86bbFMel3mQALXDkMDf%2Fzlzefm5avV1x7jUUjtaEhVArAxqlmIff3qkHUnOxeGbR1yJIzBgCVNkCjwNQuukVt7oQ%2BcjTyQr3DmKKg4avS4W7xHUaOdOHHKppTtm6F2DjvmNQUeAuFb74LdDg%2BttzykJl%2F8p58yiCwgrO6GUB297trgGG3YG9kN37imwAjaPYh8uf5k%2FURCEAeA28NM99NlCNzwu2Thrw8ozGaLvVM8SUsyoWG7NIEH9%2F5FZmASCkILyqyroBOAZV3i3qudAR3N3KVU4icH2y0mb8xTTfHe53u4CPjoLffXD5HgdT9SCK7a71tlIBDYWxbFxe%2Fn3%2Bp9%2Fu1NwTq2fQlFbKSlU09mKSqb%2FEAretCRze4eFHaGSlm%2FIbZONw%2BoUvxlfUkclHBu6VyxlFIJNh6jeGy0XeLJLVEAWFXBsY6E%2BJQOroMKeLydgGOqUBlLbquG3E3dbrbIz9xT9388GEJ%2BPIN0P3qGNPajyu8ibSWmXbuZviOr6WTh5LXrpDUGq8Rt627YT1reblh%2FFTyM%2BdkjgprYR3dG6dLyWdry97IKiMa34WsSjcWIvra%2FQzeDzGJJ5tobRIXgrmpzb4lYP9uv72E6KKicgxVhF5Lsy4ebBwFaLVC%2FCokri%2BXUg871xfMJsTfz%2F016Bbxu3XWX82qWmu&X-Amz-Signature=489b3333538f20dc4080fd7a67f967dd366f0d194b625f83d34a5c62262df3dc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







