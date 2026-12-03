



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YMBMAWJQ%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T061109Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDO%2B0qa%2BU%2FsAfnpn6q41AVGw3ucBljMYqxrrbaZHktPTgIgMzfMCVxdpl7m3yCasvFoUKSJJO8P81WYJMcm2UUa6y4q%2FwMIXhAAGgw2Mzc0MjMxODM4MDUiDErEMzMddKqHiSKWLSrcAzRGS%2BXW1rbZDz1ENOBCp3cytWXxq4Svp6r0Wy%2FzkCe7Eb2%2B00QLauPU4N1Qmu785Fzly%2FV0ZBtDrqv7%2BYz0nEY4Xe68rTIrAN9XnKosyAv9%2FmeF40AGqrhUvIWz9NJFh4qqFRpuyF20cvNYn5m6M0p3Ia3uwhjkvk6kBDqvM%2BBAJgtznaoVcKxJMdPlf4sUnevWjo2Ou7f1PADzTlJ1%2BfHlPXOoHzhjoGz%2BlCfoAtfB3XkKJ45JVk1K%2Fr6VHE3yATiMqlyExA61C0uFlIRDA9ahe2RLtwMHPENFyUxn3dnNTfi924eXu98gS%2FLuumhri8XtagCY7hVGKP5Yg2x0Dcqa4hqU3RQVBVPEC%2FD5QeWosJfsXQh7WJEmh2EKRjZIJ1I9t3xM2EAMAU1633AUE4vBHpSXadWG4zS4a2D4FnaIb24YcDxfCKZ%2Bh5aDqA%2Bf0GIARoejB7af3FoRmKx6XqbNI6cNEdvnEYmd%2B0Z3E4sz0MWBiu2LUrDtaFPUOisQKBOMC6SuEKSTZny%2FRlunj0AaJUNcWJk2JFjI1BtNL43s4EYq5nvg5dT405riZhI9A11P433meb0t2LyoVRHPE2xktT43M37dB0Uz0Ea23yTvKw9mreL%2BAWyXZIqOMJDuw9gGOqUBUVAZBjGpEvMpdlHVD0gnSoXBNvFAc%2BlFsiTjNcNGm44zZlTNQ3XJC0ZmIgShI%2Fm7odj5s9GC88X14ihJ3AURM0VEmXdOFOX8AdZrXrQQZ1qSm%2FndB57xxYhNgGRHB6XZ6sHm%2BjItO3wazIIqmfxMMfTNc7A%2BzDbfdP076z0rpVyVP8QdpG6srROAhhHckDKDvPjaQ73EwRYloxDDHT9oBl6nSGOS&X-Amz-Signature=f53b4526e6b1c21c5659a6d806d5461e68f1bbb66fab3dec040f4d3b2436669d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YMBMAWJQ%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T061109Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDO%2B0qa%2BU%2FsAfnpn6q41AVGw3ucBljMYqxrrbaZHktPTgIgMzfMCVxdpl7m3yCasvFoUKSJJO8P81WYJMcm2UUa6y4q%2FwMIXhAAGgw2Mzc0MjMxODM4MDUiDErEMzMddKqHiSKWLSrcAzRGS%2BXW1rbZDz1ENOBCp3cytWXxq4Svp6r0Wy%2FzkCe7Eb2%2B00QLauPU4N1Qmu785Fzly%2FV0ZBtDrqv7%2BYz0nEY4Xe68rTIrAN9XnKosyAv9%2FmeF40AGqrhUvIWz9NJFh4qqFRpuyF20cvNYn5m6M0p3Ia3uwhjkvk6kBDqvM%2BBAJgtznaoVcKxJMdPlf4sUnevWjo2Ou7f1PADzTlJ1%2BfHlPXOoHzhjoGz%2BlCfoAtfB3XkKJ45JVk1K%2Fr6VHE3yATiMqlyExA61C0uFlIRDA9ahe2RLtwMHPENFyUxn3dnNTfi924eXu98gS%2FLuumhri8XtagCY7hVGKP5Yg2x0Dcqa4hqU3RQVBVPEC%2FD5QeWosJfsXQh7WJEmh2EKRjZIJ1I9t3xM2EAMAU1633AUE4vBHpSXadWG4zS4a2D4FnaIb24YcDxfCKZ%2Bh5aDqA%2Bf0GIARoejB7af3FoRmKx6XqbNI6cNEdvnEYmd%2B0Z3E4sz0MWBiu2LUrDtaFPUOisQKBOMC6SuEKSTZny%2FRlunj0AaJUNcWJk2JFjI1BtNL43s4EYq5nvg5dT405riZhI9A11P433meb0t2LyoVRHPE2xktT43M37dB0Uz0Ea23yTvKw9mreL%2BAWyXZIqOMJDuw9gGOqUBUVAZBjGpEvMpdlHVD0gnSoXBNvFAc%2BlFsiTjNcNGm44zZlTNQ3XJC0ZmIgShI%2Fm7odj5s9GC88X14ihJ3AURM0VEmXdOFOX8AdZrXrQQZ1qSm%2FndB57xxYhNgGRHB6XZ6sHm%2BjItO3wazIIqmfxMMfTNc7A%2BzDbfdP076z0rpVyVP8QdpG6srROAhhHckDKDvPjaQ73EwRYloxDDHT9oBl6nSGOS&X-Amz-Signature=c041d524db5a58225bd77a8f58dd7d71a7a28ca6d02e97f7d1e3a3c4a97f6a78&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







