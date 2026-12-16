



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664JKABTNF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T180518Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDassBuS5H6J1aAbgjXeqlns%2FdDNDG%2F8shAuB%2FrnGru%2FwIhAP3FQoJMfXRhdwWOx4uTo1vNSmguXNl4bBisFNp351wIKogECKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyJ5zF8RMoV56Djo7kq3AOhModxi6QqrSG47DdGrOsDZ6qCCKPwNmXoGJsO%2BLugWCDkG%2BDKia2fvJ6h%2FXZcwkZYyxbJkx0%2B%2F23KOyJuu7%2B%2BRyGaIw2WlUo0eF1cUn6mxSm3vZeQLs6EMdomaCySgf6kZR3Ncac3E0101KeNSRUtEeHDFr8JbS%2F8xw%2Bg1TlXMG%2FnQm0DuWe0Z7mmeFgEvck1%2FcbFZ%2FL1T8W7Rgv72dzJEzb5En5%2FJtA5Oc0Jtf%2FJ1vBR3I9WvdfTNagj75rlj3fnXqCR2pM4C57%2ByGvFPChgRJK%2F34RkjImpMjBhWBv8MqeGYAOnjp5CuRxd9tCUrbnpQQnQ7CKXaNIvzjrfDx02qImIToV6Sb6jHwkWZlLuwU4MsPZB3AgLjNWapUna6JBq8dxQN376B6dIwNT38WuXo0DFVL3kSnb%2BIZwTlCFz0Cp6Urv2%2B6EUYyJfn94jp112O9H1HzeRQdmjnNqAWudrFd0T83ZRTG3iUaWgXUWpMlIeV94gYiq6XxnZ2fm%2Brzw%2Bi7%2BDzxfiqYY%2F%2BHrLnj2DCyyMQrcp6aZDqZj%2FeQQjEvaN1cAG3csvhyBzqEdpOoTVvInFnd7kmhSHthsecSYx8ZkFx3Pgry9vA7cG9h8kwwcK%2BBFshhy8rQeLhTDviYvZBjqkAXqXgmMmKcrsh8bBzy2gvZ7n2mp6pl7XXL9JMPwazpK9ghJKHnUxkYLKdXsZDdkg2rqDSu56KYKrYPnt7uS8KPnE5RhMxWyNjt2zdn9DtVRks7FCr%2FIUywxISdyDd%2FkBYKCF9AbnN%2BJy6z4GFQBtI1YFPslWo2Nfj6II3E%2BrmNiNtIeABsk3ES9JFaBbx1QE362ECOuekgRaX1setVCrrmdTk54Y&X-Amz-Signature=92506277815ef4ded1463dfec5959176b9a5dc6c6485f595741008d5d3ad38b0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=272039222c9dbe86&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664JKABTNF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T180518Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDassBuS5H6J1aAbgjXeqlns%2FdDNDG%2F8shAuB%2FrnGru%2FwIhAP3FQoJMfXRhdwWOx4uTo1vNSmguXNl4bBisFNp351wIKogECKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyJ5zF8RMoV56Djo7kq3AOhModxi6QqrSG47DdGrOsDZ6qCCKPwNmXoGJsO%2BLugWCDkG%2BDKia2fvJ6h%2FXZcwkZYyxbJkx0%2B%2F23KOyJuu7%2B%2BRyGaIw2WlUo0eF1cUn6mxSm3vZeQLs6EMdomaCySgf6kZR3Ncac3E0101KeNSRUtEeHDFr8JbS%2F8xw%2Bg1TlXMG%2FnQm0DuWe0Z7mmeFgEvck1%2FcbFZ%2FL1T8W7Rgv72dzJEzb5En5%2FJtA5Oc0Jtf%2FJ1vBR3I9WvdfTNagj75rlj3fnXqCR2pM4C57%2ByGvFPChgRJK%2F34RkjImpMjBhWBv8MqeGYAOnjp5CuRxd9tCUrbnpQQnQ7CKXaNIvzjrfDx02qImIToV6Sb6jHwkWZlLuwU4MsPZB3AgLjNWapUna6JBq8dxQN376B6dIwNT38WuXo0DFVL3kSnb%2BIZwTlCFz0Cp6Urv2%2B6EUYyJfn94jp112O9H1HzeRQdmjnNqAWudrFd0T83ZRTG3iUaWgXUWpMlIeV94gYiq6XxnZ2fm%2Brzw%2Bi7%2BDzxfiqYY%2F%2BHrLnj2DCyyMQrcp6aZDqZj%2FeQQjEvaN1cAG3csvhyBzqEdpOoTVvInFnd7kmhSHthsecSYx8ZkFx3Pgry9vA7cG9h8kwwcK%2BBFshhy8rQeLhTDviYvZBjqkAXqXgmMmKcrsh8bBzy2gvZ7n2mp6pl7XXL9JMPwazpK9ghJKHnUxkYLKdXsZDdkg2rqDSu56KYKrYPnt7uS8KPnE5RhMxWyNjt2zdn9DtVRks7FCr%2FIUywxISdyDd%2FkBYKCF9AbnN%2BJy6z4GFQBtI1YFPslWo2Nfj6II3E%2BrmNiNtIeABsk3ES9JFaBbx1QE362ECOuekgRaX1setVCrrmdTk54Y&X-Amz-Signature=7fc0c521343f851aae120388162bb61c72f6d6cc45da737a1c7aa9a31a17e892&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ba41058650ea81eb&x-notion-source=api)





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







