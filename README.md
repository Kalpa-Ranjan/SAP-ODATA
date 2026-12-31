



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XJBUMNXV%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T001115Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIGKdoJ0we0fhLqUQ5iTQu%2FNnyehGCjCOozsL3pOpO4PeAiBKhgfLXGJ694ZvOkcgXdFgD%2BISaPo7I2QiJjBjDwZwfSqXBAj5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2F7WLOxo8gnG6sd%2BuKusDhjpCYePED%2FMONswHgc5xnb5gcGGxKz7T4mjw8IyyA%2BfRSUB25gquhaHZPmoVClFAFUxxzATvpMjPcMdC2OTWmALykw26QoNQF2cCgyM7WhfDqYZcJxSa%2BzRO%2FgX04zTzJQ%2BhxNXC6lmX%2FCAnZ4BRfdu6ARUxqHeNL%2FJ4ZcJYgS3Wj6XGFKVLB0XeMnWNIZhXhMVZaQe2%2F5J1XcawvixI4Abbly%2F4mYax%2FV7eblmgi7DH0wT%2FCk644%2Bk0KcuHktXn%2BSgxXkqzubY%2FZeNurhHWvtBbefkMhpwsY%2B%2FNM%2BQ1JujmtNOtPI0GvohvNR7G0Yr1xw6NMCca7fKLtedjPXVe6j6WblKVatWhidLBuLug7gBTlMuvmy3qzA%2FJI3cdtU07swlAPwiJI4zyEeshY455Z8bfIV1r%2BGYiXt1ERdfe4n61sdst83w2cnSop6u7mJZKORxXc0tLX0IoI34%2FhDzADsTEQWc%2BpAsSGDcZyo1BdULFUptXJ%2F6l7nvz4v%2B%2FtJ8%2B5JCGxe9p0DFPLjvEkjxYyHTJhfbHqfzluVHLCzjN%2BeUa9hxoDuv6M%2Fi9D2%2F5HeLgNQyPiHOFWNq9Tw9ZpzYn1ZKDA8ClW4BR5gU3t9%2BPfZaf07P42ml3ITg93bf7%2Blw0Iuvi2lNfapJpgxkw3LLW2QY6lwEujuSJldihwsOBVuunC6HtVqly9VfUcJ72aKaNauZUK2UKPd0Zwx77EjOQz4jY2j1yFD2GdKUwX52Fcoz3QhKLvffkDecEaNt3VBVwJHvzoYMLWPsaR81pRv86S8MPiYlEK1po253jQt1I1o4f3MRwczuxdEB%2FMGps%2FDRUN0mBlQJG0HzHUUautWO8Cm0GZrRCPPW%2B5qsy&X-Amz-Signature=0987054c4419ad6eaa007621fc23a5344faaed4d8f0ea098ab058612f8d4f10e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1d401149157c3d8d&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XJBUMNXV%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T001115Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIGKdoJ0we0fhLqUQ5iTQu%2FNnyehGCjCOozsL3pOpO4PeAiBKhgfLXGJ694ZvOkcgXdFgD%2BISaPo7I2QiJjBjDwZwfSqXBAj5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2F7WLOxo8gnG6sd%2BuKusDhjpCYePED%2FMONswHgc5xnb5gcGGxKz7T4mjw8IyyA%2BfRSUB25gquhaHZPmoVClFAFUxxzATvpMjPcMdC2OTWmALykw26QoNQF2cCgyM7WhfDqYZcJxSa%2BzRO%2FgX04zTzJQ%2BhxNXC6lmX%2FCAnZ4BRfdu6ARUxqHeNL%2FJ4ZcJYgS3Wj6XGFKVLB0XeMnWNIZhXhMVZaQe2%2F5J1XcawvixI4Abbly%2F4mYax%2FV7eblmgi7DH0wT%2FCk644%2Bk0KcuHktXn%2BSgxXkqzubY%2FZeNurhHWvtBbefkMhpwsY%2B%2FNM%2BQ1JujmtNOtPI0GvohvNR7G0Yr1xw6NMCca7fKLtedjPXVe6j6WblKVatWhidLBuLug7gBTlMuvmy3qzA%2FJI3cdtU07swlAPwiJI4zyEeshY455Z8bfIV1r%2BGYiXt1ERdfe4n61sdst83w2cnSop6u7mJZKORxXc0tLX0IoI34%2FhDzADsTEQWc%2BpAsSGDcZyo1BdULFUptXJ%2F6l7nvz4v%2B%2FtJ8%2B5JCGxe9p0DFPLjvEkjxYyHTJhfbHqfzluVHLCzjN%2BeUa9hxoDuv6M%2Fi9D2%2F5HeLgNQyPiHOFWNq9Tw9ZpzYn1ZKDA8ClW4BR5gU3t9%2BPfZaf07P42ml3ITg93bf7%2Blw0Iuvi2lNfapJpgxkw3LLW2QY6lwEujuSJldihwsOBVuunC6HtVqly9VfUcJ72aKaNauZUK2UKPd0Zwx77EjOQz4jY2j1yFD2GdKUwX52Fcoz3QhKLvffkDecEaNt3VBVwJHvzoYMLWPsaR81pRv86S8MPiYlEK1po253jQt1I1o4f3MRwczuxdEB%2FMGps%2FDRUN0mBlQJG0HzHUUautWO8Cm0GZrRCPPW%2B5qsy&X-Amz-Signature=c621ecf64b3cd794711eecb81f15f569f9f623855f1407b6ef1e541a077bd477&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6d1ea7904cc600b8&x-notion-source=api)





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







