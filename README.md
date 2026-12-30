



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QHOOBHFM%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T120557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB4aCXVzLXdlc3QtMiJHMEUCIGTrEJrmh8HU120O0nOduBpOHzwCyjTzD4EfXlp99Dx%2BAiEAsFRsr%2Fzm6UpDauLP37iJk%2FOnoVrfTcKwUVEx3zY0cjAqlwQI5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAbfzCg%2BqiH8je6YUyrrA42wIsbkBqYwGoU4vPiEnUuHCQA3%2FFOJ5f%2FAqHcdtN5zrADKvPiuLXcnG7k4mcJNPzg4yNNgPZHYiPn9RAqVRBaJ635m%2BpRxWbSPsYy9TDq7Zxg1tIEmtL6UBQIaKBXFdt6QOMPzW8YnZVRfC7hg1vP9ib1y8NP5HDK1s8WScbIJj2NEfbhPOPMrjldpdh1EdvOWD9NMjEntxg8CDuzYuHN8w6l4kfRQgX4ygecvN%2FIkMz4vdzsnu%2BwCgQxiZMHGVDSXsuGFUX%2FMvBTTQg4e8QnyZmP%2FJoXXdSh9n4U7NcdNiNRANPdH9IZcetH28ntBaO0WcVKmJIPbo0Odk2RGwnfFnO43ZSWkTY8ix0oiERUJNf0YNys56AXXvErF4OWT6XT3qmrfZmK%2Fuev4Ka%2Fu1fSq6anQO%2FSbLPVgoBtDfUuPHuux3xEvr50AtRJ8zLE70e41DKfmUo8SVdphlteB9ABGkivzPnWeiX04Ki9v8bx9e8uOP3zmNf9qK2ZusRKdf6XSzyLRxUi474P%2FQBquQTVs8mo70dwdBug5%2FyM2Yyd9K3Un0CjUdE83eR5pjcWxMLUAbO%2FD3jNuzBiebbB0g64CsQsyvFeqB8kggCDs7BRuxN28VGLqswQTDt2Q9z9ijGVgJAgAFGQQ1oB7MNbB0tkGOpYBgJ8Ia%2BxTuC%2BZLOWkdTM4CBePjJDMVxgK2orgIrYvueFX1AXR3dfSy9lK9hidXj4N0ev0w0BnXGO8FC5vpPku1wHh2GkbdqrkqlwKCY%2F87iksi9RWqgu3ShpRFgbrFx60YDy%2BVyh%2F81m4mi9%2F%2FjzEDFai1GBs5TyM3%2BpqL1kjf5nkGQUjfOIqZtp0%2BYLBiyxmeoo%2F9BE9&X-Amz-Signature=91a9566fffeac11c5aec8e7840d5895b94e92fd369eb79055e0a9639a96551ba&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=12e78afc7403eb97&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QHOOBHFM%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T120557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB4aCXVzLXdlc3QtMiJHMEUCIGTrEJrmh8HU120O0nOduBpOHzwCyjTzD4EfXlp99Dx%2BAiEAsFRsr%2Fzm6UpDauLP37iJk%2FOnoVrfTcKwUVEx3zY0cjAqlwQI5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAbfzCg%2BqiH8je6YUyrrA42wIsbkBqYwGoU4vPiEnUuHCQA3%2FFOJ5f%2FAqHcdtN5zrADKvPiuLXcnG7k4mcJNPzg4yNNgPZHYiPn9RAqVRBaJ635m%2BpRxWbSPsYy9TDq7Zxg1tIEmtL6UBQIaKBXFdt6QOMPzW8YnZVRfC7hg1vP9ib1y8NP5HDK1s8WScbIJj2NEfbhPOPMrjldpdh1EdvOWD9NMjEntxg8CDuzYuHN8w6l4kfRQgX4ygecvN%2FIkMz4vdzsnu%2BwCgQxiZMHGVDSXsuGFUX%2FMvBTTQg4e8QnyZmP%2FJoXXdSh9n4U7NcdNiNRANPdH9IZcetH28ntBaO0WcVKmJIPbo0Odk2RGwnfFnO43ZSWkTY8ix0oiERUJNf0YNys56AXXvErF4OWT6XT3qmrfZmK%2Fuev4Ka%2Fu1fSq6anQO%2FSbLPVgoBtDfUuPHuux3xEvr50AtRJ8zLE70e41DKfmUo8SVdphlteB9ABGkivzPnWeiX04Ki9v8bx9e8uOP3zmNf9qK2ZusRKdf6XSzyLRxUi474P%2FQBquQTVs8mo70dwdBug5%2FyM2Yyd9K3Un0CjUdE83eR5pjcWxMLUAbO%2FD3jNuzBiebbB0g64CsQsyvFeqB8kggCDs7BRuxN28VGLqswQTDt2Q9z9ijGVgJAgAFGQQ1oB7MNbB0tkGOpYBgJ8Ia%2BxTuC%2BZLOWkdTM4CBePjJDMVxgK2orgIrYvueFX1AXR3dfSy9lK9hidXj4N0ev0w0BnXGO8FC5vpPku1wHh2GkbdqrkqlwKCY%2F87iksi9RWqgu3ShpRFgbrFx60YDy%2BVyh%2F81m4mi9%2F%2FjzEDFai1GBs5TyM3%2BpqL1kjf5nkGQUjfOIqZtp0%2BYLBiyxmeoo%2F9BE9&X-Amz-Signature=53db2e73a09ba837f6c93bf60c3375a48df6878b6671e670813995692733f724&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=00b30a09da05c860&x-notion-source=api)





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







