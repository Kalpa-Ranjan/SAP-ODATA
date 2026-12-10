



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZECD7V23%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T001427Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJHMEUCIQDxSRjRnKS15F8GNxk6eLgHNBs2jWU62wTOZFKCbDtDQQIgOZjQDpKlm3kXkE%2BHalAJ72eklcpG5BDoUn1BJZzkrwMqiAQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOZX3iNQ1oVHusFzqSrcA4FyJR6NLXaiCkitRyLi%2BBvCt2ifknK0YcWEmbm%2BLQzV%2BUFlPWEQo%2BQ8vNfgAz92cL8CL%2BGiy%2FRGaT3kdOwPcuJzmyY2SwCicWb6sZK2BdKRi0bkQiXyOmT4rWAiuypaIVdAHzTKIGTKoRK2abUjkX0Cka4MC92hy%2BMDe%2BEJtZXpHnx4fxjsMcum%2BhY4coYkwVmanF76VR0w9bggCMV8pV9V7IPH5D%2BxFXqfvJ9hGgHnkxf%2ByWWOpG1S2RWVxxwUjlGLx63tkK35Cfeq%2F51Y%2Bl%2Bgww676Vias80pkbQNR29ghYy0zIeYVzpC5YP72lGCN3vQvwZLmoYJjEoVnHqn3u%2Brk5F%2FBg9qJjtBSDiMS1XrVLSY%2FyIrCVoaXGQSDGpVowul9is3OLXkFB0zcFVCV1wxvX30anQqPpoWHtSdhvyJWv2PCumGj50KjQaDj08QUgt7oYs5%2FbCrDDbM1nRjEGsXDeSJRaQ2X384iyyVSO%2Br0WTPWoBlZRV%2BRPY%2BgmZeKflKoGfUHH8Si3ZO5MfnSgZeO%2B4jo2TnSAE68%2BhGXejB3gb5ARGBzKgXyz9sbvkibrUXuWnMOzRd%2FINJDNvQB7lLlbmWNS0wVDSN6RV%2FpsjIw%2Buv55OWg9J46WckMPmk59gGOqUB1ufgHpqCViZw9Divg%2B5aPcj5654q4emDuVtG5kQ%2BPbYXv59MsgrS7xd44X2jk42BZKaFmwmrQsxxIEXCOc4JqS9aQesACh77GxdB5TZm5ZADXsa4DzmvWM9Wh8p%2BLXid%2FBVWJwTnu0b2X0sdH051YZ5RTkGESy3Cgr20ZPAzAqaQN2QsBqrQCvo1mwgc8zXFSZm759Zd%2F%2BnUiMM%2BlKuWFGyquSel&X-Amz-Signature=283c5cd6e3f192abf2fc69ed8712c593b241d5107807b226bf046871e9ec6cc2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZECD7V23%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T001427Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDYaCXVzLXdlc3QtMiJHMEUCIQDxSRjRnKS15F8GNxk6eLgHNBs2jWU62wTOZFKCbDtDQQIgOZjQDpKlm3kXkE%2BHalAJ72eklcpG5BDoUn1BJZzkrwMqiAQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOZX3iNQ1oVHusFzqSrcA4FyJR6NLXaiCkitRyLi%2BBvCt2ifknK0YcWEmbm%2BLQzV%2BUFlPWEQo%2BQ8vNfgAz92cL8CL%2BGiy%2FRGaT3kdOwPcuJzmyY2SwCicWb6sZK2BdKRi0bkQiXyOmT4rWAiuypaIVdAHzTKIGTKoRK2abUjkX0Cka4MC92hy%2BMDe%2BEJtZXpHnx4fxjsMcum%2BhY4coYkwVmanF76VR0w9bggCMV8pV9V7IPH5D%2BxFXqfvJ9hGgHnkxf%2ByWWOpG1S2RWVxxwUjlGLx63tkK35Cfeq%2F51Y%2Bl%2Bgww676Vias80pkbQNR29ghYy0zIeYVzpC5YP72lGCN3vQvwZLmoYJjEoVnHqn3u%2Brk5F%2FBg9qJjtBSDiMS1XrVLSY%2FyIrCVoaXGQSDGpVowul9is3OLXkFB0zcFVCV1wxvX30anQqPpoWHtSdhvyJWv2PCumGj50KjQaDj08QUgt7oYs5%2FbCrDDbM1nRjEGsXDeSJRaQ2X384iyyVSO%2Br0WTPWoBlZRV%2BRPY%2BgmZeKflKoGfUHH8Si3ZO5MfnSgZeO%2B4jo2TnSAE68%2BhGXejB3gb5ARGBzKgXyz9sbvkibrUXuWnMOzRd%2FINJDNvQB7lLlbmWNS0wVDSN6RV%2FpsjIw%2Buv55OWg9J46WckMPmk59gGOqUB1ufgHpqCViZw9Divg%2B5aPcj5654q4emDuVtG5kQ%2BPbYXv59MsgrS7xd44X2jk42BZKaFmwmrQsxxIEXCOc4JqS9aQesACh77GxdB5TZm5ZADXsa4DzmvWM9Wh8p%2BLXid%2FBVWJwTnu0b2X0sdH051YZ5RTkGESy3Cgr20ZPAzAqaQN2QsBqrQCvo1mwgc8zXFSZm759Zd%2F%2BnUiMM%2BlKuWFGyquSel&X-Amz-Signature=a9bd09ed4f233f8257f023d8f2551e9103448e28f9e292ff23b763fd0fd363de&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







