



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46622HUWZID%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T001736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEI7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCHcSPsM1fZenF7KKdWJC%2FL1%2BIG%2B%2B%2Bz1t1cMM%2Bit3uB2gIgO568IdN0wypWds0RQalqmqVar62MILmrz7uZzqA1wp8q%2FwMIVxAAGgw2Mzc0MjMxODM4MDUiDGOOL36wvrXdh6SmOyrcAx1tHaYClttbIY194H1%2BQ7Q3gl74huaSDspcyo0cFHVi17euNGLtg8%2Fi6BLqVb0AKOWKFJsHjW%2FvdhIQ1svTXfFTI6I91whzbEzcLfelzSKXDYzNpx%2FeGdA27vDrwKZ7Z%2BKSgghz54GIwVIVeIY%2B4CdHlucgOvou29UzcBYm0sJBHyDcdoUW3kJAWfbEClMWE909vJznTXwueWZjQ21WgBgz1gapz3P2sNiWoGD3O6ULK7uXUudGbn4QBgCwsfAg2R8loTSG2NVKUdodTi0sM8KX0DOTDyIZaobY8%2FvfnIDNIObi%2BETBTThVSk2nQO5lEiiwTObK7hgfF3wtH4ZfsC9NtcewkgunrUOchRhI2YTl4qWkYO9QA947WSeE5bKrnTJEcB8DX2CRobLXCdmq7P4qKhlV7eRiYNOEU61ZMCfl1HQaGBziEsB%2FE0EP9DTNU3BqNacd%2BJZ%2ByXUgl5kse0y1Zo0nkusvVJ9TzE5z6hkB%2FjP06N7uNyzYtf3HIyTLVRHe%2Fnxnf6%2BBSwIO8MFFL42U%2BjAWYASKBcuWCwtheGtkq5zIPs6fO0q3xNXisMBJm6mJ%2BDtB%2BCvxhzy9ZQBWLKeyfkGAuP4wYkqLfg%2F%2BvaNS16VpK0RS3Ut7g8EqMN%2BvwtgGOqUBlJG639F%2FX6pBqddqQTv6ODGSAmTaXtByG5jZab5UFxhg2pU7YdkfHIGe9mkImwvYH7TliusgNxfQmps5dNqnFMK%2B715b1a308rQNg12fy4A8SrJWjebSR18%2FE675pnw5ZUmB9CwF%2BsdVOYJa%2FaWLXeeaP%2FKfHhVCLcOHCoJ1kIHKfXkeWDEM905DaxgwxBtYGH9ud3adr8nh9%2F7Z61W5Zm2uvRyp&X-Amz-Signature=b6b01e38736d493758001f49dbaf3447db4476957cebea961650f5990a20e75a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46622HUWZID%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T001736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEI7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCHcSPsM1fZenF7KKdWJC%2FL1%2BIG%2B%2B%2Bz1t1cMM%2Bit3uB2gIgO568IdN0wypWds0RQalqmqVar62MILmrz7uZzqA1wp8q%2FwMIVxAAGgw2Mzc0MjMxODM4MDUiDGOOL36wvrXdh6SmOyrcAx1tHaYClttbIY194H1%2BQ7Q3gl74huaSDspcyo0cFHVi17euNGLtg8%2Fi6BLqVb0AKOWKFJsHjW%2FvdhIQ1svTXfFTI6I91whzbEzcLfelzSKXDYzNpx%2FeGdA27vDrwKZ7Z%2BKSgghz54GIwVIVeIY%2B4CdHlucgOvou29UzcBYm0sJBHyDcdoUW3kJAWfbEClMWE909vJznTXwueWZjQ21WgBgz1gapz3P2sNiWoGD3O6ULK7uXUudGbn4QBgCwsfAg2R8loTSG2NVKUdodTi0sM8KX0DOTDyIZaobY8%2FvfnIDNIObi%2BETBTThVSk2nQO5lEiiwTObK7hgfF3wtH4ZfsC9NtcewkgunrUOchRhI2YTl4qWkYO9QA947WSeE5bKrnTJEcB8DX2CRobLXCdmq7P4qKhlV7eRiYNOEU61ZMCfl1HQaGBziEsB%2FE0EP9DTNU3BqNacd%2BJZ%2ByXUgl5kse0y1Zo0nkusvVJ9TzE5z6hkB%2FjP06N7uNyzYtf3HIyTLVRHe%2Fnxnf6%2BBSwIO8MFFL42U%2BjAWYASKBcuWCwtheGtkq5zIPs6fO0q3xNXisMBJm6mJ%2BDtB%2BCvxhzy9ZQBWLKeyfkGAuP4wYkqLfg%2F%2BvaNS16VpK0RS3Ut7g8EqMN%2BvwtgGOqUBlJG639F%2FX6pBqddqQTv6ODGSAmTaXtByG5jZab5UFxhg2pU7YdkfHIGe9mkImwvYH7TliusgNxfQmps5dNqnFMK%2B715b1a308rQNg12fy4A8SrJWjebSR18%2FE675pnw5ZUmB9CwF%2BsdVOYJa%2FaWLXeeaP%2FKfHhVCLcOHCoJ1kIHKfXkeWDEM905DaxgwxBtYGH9ud3adr8nh9%2F7Z61W5Zm2uvRyp&X-Amz-Signature=a37c9190a25fd57276e07b9e2b4fcc98edc15a01e19c3600bb887adedce85bef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







