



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSSXJFUL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T120749Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQCUqIBW9SHua9vD5RrgFOoRLblGPgxT5hHb6LvkqSxDmAIgZ2TCRlROkxfMJEFGgyy80a%2Buzhj47qqpBeIfiqglPaQq%2FwMIPBAAGgw2Mzc0MjMxODM4MDUiDH1AC01aSxxTh3TsmircA3b3TjIqbf4A7WIuN%2FtJ%2FIlYHQd6Wq6pShlFRjqm6lIacqyJJjPDBTI5fNTB1glrG1EaaEyy13Ef1AK2kq%2Br1%2B94K4YESZY04ovv3%2FtcFB%2BkABv9xWWIRtDzkwsPSejlakyz2pj3%2BgeZKFUcRSyhW5%2F5JQyACnEbkDDCX22g9PNJCcKGw7GGZdUrzbl7LzC8D10%2FElUKsBnL0qx7BMjt6PnOgMkpX5mJK6xJMclky9%2BwT8L1YjdCaBHM3XkHJhS%2F7Fs0nF8aI3V4eVN97vf9ajH1cTyvEJxDP3QfdoEGvhp%2BlWzqkAkPgWb5TApY%2BcrQqcCtHJwQY%2BbtDqJWgVfUO4UGgew1Th2onfNhyeyVYrkR5TSiZ%2FREbfIOzFwayZfw74OSWHpBapRzljy4fOmf7ge0xyQd0MPLvtTnSsclfXH5Yap2t6C2%2FujmOie%2FmfYBZB2uzsPU3fqHxSrffR4J44OBExU664sF3xDPbYnLUXfbRoKgDddsOUd%2FPlCLr%2BDMwNO5Avg6P9funGbYEb8ntXR%2BCrZleNHaQIji57piScmfSO959F%2BrtONh3eYmjhOdvPbATVE4dveCKdYGvhEY2yw6wnkJ4aYainw1dBeIxCXs%2FGXLxfHtIjaoCvWMMPzn9NgGOqUBJAXUz42Pe6YHEcJn%2BLmRzYIRrmToFDLAgu5ydhRPrNrcQxKI8TZqAwDsiz8hdXjBY7iz4fXtJTGDUZ2JlbEoSZqn2PuALN89F5KruDzTKirQM4JbCbMBYjLxSGKr5NPx3B6ZEvA1TuTr78VFH%2BzVQ3R0KaKs269UCwYaG42zYZpJlijZIS65OZ%2BNWe6NYzjpdOalzCTbfNqh9nIEkFTgM6Bd7wB%2B&X-Amz-Signature=217da145e54ce2ed7d81f0a2cedac9a28cde458c2efea818edf3798d1161be75&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9b3fca394a6ae6be&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSSXJFUL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T120749Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQCUqIBW9SHua9vD5RrgFOoRLblGPgxT5hHb6LvkqSxDmAIgZ2TCRlROkxfMJEFGgyy80a%2Buzhj47qqpBeIfiqglPaQq%2FwMIPBAAGgw2Mzc0MjMxODM4MDUiDH1AC01aSxxTh3TsmircA3b3TjIqbf4A7WIuN%2FtJ%2FIlYHQd6Wq6pShlFRjqm6lIacqyJJjPDBTI5fNTB1glrG1EaaEyy13Ef1AK2kq%2Br1%2B94K4YESZY04ovv3%2FtcFB%2BkABv9xWWIRtDzkwsPSejlakyz2pj3%2BgeZKFUcRSyhW5%2F5JQyACnEbkDDCX22g9PNJCcKGw7GGZdUrzbl7LzC8D10%2FElUKsBnL0qx7BMjt6PnOgMkpX5mJK6xJMclky9%2BwT8L1YjdCaBHM3XkHJhS%2F7Fs0nF8aI3V4eVN97vf9ajH1cTyvEJxDP3QfdoEGvhp%2BlWzqkAkPgWb5TApY%2BcrQqcCtHJwQY%2BbtDqJWgVfUO4UGgew1Th2onfNhyeyVYrkR5TSiZ%2FREbfIOzFwayZfw74OSWHpBapRzljy4fOmf7ge0xyQd0MPLvtTnSsclfXH5Yap2t6C2%2FujmOie%2FmfYBZB2uzsPU3fqHxSrffR4J44OBExU664sF3xDPbYnLUXfbRoKgDddsOUd%2FPlCLr%2BDMwNO5Avg6P9funGbYEb8ntXR%2BCrZleNHaQIji57piScmfSO959F%2BrtONh3eYmjhOdvPbATVE4dveCKdYGvhEY2yw6wnkJ4aYainw1dBeIxCXs%2FGXLxfHtIjaoCvWMMPzn9NgGOqUBJAXUz42Pe6YHEcJn%2BLmRzYIRrmToFDLAgu5ydhRPrNrcQxKI8TZqAwDsiz8hdXjBY7iz4fXtJTGDUZ2JlbEoSZqn2PuALN89F5KruDzTKirQM4JbCbMBYjLxSGKr5NPx3B6ZEvA1TuTr78VFH%2BzVQ3R0KaKs269UCwYaG42zYZpJlijZIS65OZ%2BNWe6NYzjpdOalzCTbfNqh9nIEkFTgM6Bd7wB%2B&X-Amz-Signature=b179536ed94aec89a136c877cc8a074b311999e78e03c074fb2e6821acc3745d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=506a76979e0f05cd&x-notion-source=api)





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







