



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WMHU62BS%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T001644Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH60R1L58iZcQ2EkBttO1j86XmEGTRAQJIYAvouqHL2kAiEAnrfMx8ZyngqWfIkXnI8PY3UdvkVeTbvtKPwZwwH5sbIq%2FwMIbxAAGgw2Mzc0MjMxODM4MDUiDGxjp2WhgGKSbecGFircA6c4uIkNhdLNQQ7G3sz8ahWp23%2FHgxSvjMl3s6jY5HRkLLxb45agPjRJDxmzNxSIa1WWPWgdlwvg6LR4n0mj%2FZjuZmYmcxE4P0sAJz9OO%2BDcUU%2FIr0WmGIlnLoqu%2Be3%2BcvOcqM570RUXzUWMepVpSE%2BQ2Dis9hxkQUvLmA%2FIX6Fy7TG926H%2F1OEXPfHDV8o6z8nCRlfK8cTkMGKLf3cB4WR1vYC8mtgaOG%2BxwmKwyMiAtpy0qgJO2RKITzUHQkKy8F4uGBB5g5dIJb0qOvrbUTee%2BgnCoEQ%2FDwGlkORxvdkPaDWomnoEYWTLMipqP39PuRaIdcaV3scttugfeQboaoWCmSGAZTBlpbuzlEFA2yIO5yTeXxvTctEl2ffl9NCmpjZvoH8TUhLPS1TqiDR6ROBKyf5uUmUy%2FGjbYSW4E1%2FIMzdtEo7406kIniVS7nikJ9mV3bN%2BGcW008EJOl275HLgGr7UqqmbWCuXppVbJWR8Lt0ho3hjpcRnV8AkyN%2FHihV00FJVgSl2JE8AlDCoGcZKsEhU60yizjslL3lNv46ILpv%2Fjb1ycnlQmuxPNZAy%2FQOWYcuIX33FyWe8MYX8N76FDGhOsvz9snGE1mRPRNMtdVszxfo1LMXlS4jnMM7lx9gGOqUBCCYdVZKpxS9MtwqWR8VzwqOhnYFiI6dM%2BxYmpwkt3DzfA4A1QgQdnyAwJsYMhaJNIKR3k7yfz1nHtMjz%2BkWs81r%2FSJn3jXKCdSmBevxCUPAjCm7ocWZqrrtbj8yBQZ%2B2i%2BVLHk0Nv%2FdcdOjAgNKq3VQh5M1uGYAf%2FGoetvXoYQc7QpbehY9PEqZ7%2FealG2fslk%2F8xRev%2FYAqaoBZInu%2FJsabY8EB&X-Amz-Signature=1ad9d063082068b4648abb940b8fc42f0ca04baf7c3e826a88bd64009121de48&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WMHU62BS%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T001644Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH60R1L58iZcQ2EkBttO1j86XmEGTRAQJIYAvouqHL2kAiEAnrfMx8ZyngqWfIkXnI8PY3UdvkVeTbvtKPwZwwH5sbIq%2FwMIbxAAGgw2Mzc0MjMxODM4MDUiDGxjp2WhgGKSbecGFircA6c4uIkNhdLNQQ7G3sz8ahWp23%2FHgxSvjMl3s6jY5HRkLLxb45agPjRJDxmzNxSIa1WWPWgdlwvg6LR4n0mj%2FZjuZmYmcxE4P0sAJz9OO%2BDcUU%2FIr0WmGIlnLoqu%2Be3%2BcvOcqM570RUXzUWMepVpSE%2BQ2Dis9hxkQUvLmA%2FIX6Fy7TG926H%2F1OEXPfHDV8o6z8nCRlfK8cTkMGKLf3cB4WR1vYC8mtgaOG%2BxwmKwyMiAtpy0qgJO2RKITzUHQkKy8F4uGBB5g5dIJb0qOvrbUTee%2BgnCoEQ%2FDwGlkORxvdkPaDWomnoEYWTLMipqP39PuRaIdcaV3scttugfeQboaoWCmSGAZTBlpbuzlEFA2yIO5yTeXxvTctEl2ffl9NCmpjZvoH8TUhLPS1TqiDR6ROBKyf5uUmUy%2FGjbYSW4E1%2FIMzdtEo7406kIniVS7nikJ9mV3bN%2BGcW008EJOl275HLgGr7UqqmbWCuXppVbJWR8Lt0ho3hjpcRnV8AkyN%2FHihV00FJVgSl2JE8AlDCoGcZKsEhU60yizjslL3lNv46ILpv%2Fjb1ycnlQmuxPNZAy%2FQOWYcuIX33FyWe8MYX8N76FDGhOsvz9snGE1mRPRNMtdVszxfo1LMXlS4jnMM7lx9gGOqUBCCYdVZKpxS9MtwqWR8VzwqOhnYFiI6dM%2BxYmpwkt3DzfA4A1QgQdnyAwJsYMhaJNIKR3k7yfz1nHtMjz%2BkWs81r%2FSJn3jXKCdSmBevxCUPAjCm7ocWZqrrtbj8yBQZ%2B2i%2BVLHk0Nv%2FdcdOjAgNKq3VQh5M1uGYAf%2FGoetvXoYQc7QpbehY9PEqZ7%2FealG2fslk%2F8xRev%2FYAqaoBZInu%2FJsabY8EB&X-Amz-Signature=3a181fbe83592ac5bdb0c2b8fc6cb7d14b6406bce54952aaf6cf8ffa3f0bebbf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







