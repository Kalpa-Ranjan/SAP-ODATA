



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TU7C36W4%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T001541Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEVGUfwUXobzEyTckmIg%2BEpQEg%2F29n1rINsWP76A6NIPAiBVr5Pvjnc8KGa8w%2Fk%2FYR%2B9samm3irRhhgrzGljp7Fu9yr%2FAwhgEAAaDDYzNzQyMzE4MzgwNSIMoYAgZPdTVrXP0G%2BSKtwDuQeC5WYr0%2Fp0fA6R1DqGhBZl5ZAWazzJ6mScHSOoDYNFJvbeBU4VLhWFVPFmjMagol3dxOVTCDVu%2FoiIHMJQI49xb0cHTC7y9yFQVb4iPOFB2tUvGizNr0u32FNw%2B9miFO3CyKRVXGm21r%2FCSTNPD1hm%2FcQgqfXmzm4UZ%2B64Xpzr2BgKdJExoW5Z9y0ddpeLmjwHgrgBHdJqdhDr0j4LxLCf9AavPxu5ch6e4iNWlEqKBfv5Qtu7BgBxjc0G4936rZnoprV5oZ%2Bgw8JJSRYsNJyC9bQPy1aVYr56dLlEgvbC887hyx5%2FpJ75pbJvCDwGRr2c87HUjSKxqCrKL9lU5gjWqdFROeYzHCW9TU9mKPGDcg7%2B3NYSJSODGz8jBqKA6cIQsUVYxm8zjPsqWt8SkolS7A2dwHgGAEGX7ds6GXL73RfVMRTs8Kbp6RN0nK4PKmPgI3dTXdmvX%2B5ThusyjVpoPOpStcPqVarlT7F0e5BsgI2AO8%2Bj5ujLKlqq1KMJ8qfC3Ts14gOBZr9%2FwXfP9zd7KFq87lL1M0zoX5U2DgAh7glJRjPTiCUJir5e2Mld%2FltZYuTkiBV8phW8oyYDXH%2Bi2ThPxsZVTGc8SOxiAXBKDXwTII4X7a9iqsUw8tL82AY6pgFvk9AW8R44wKFhRUmgx0w1ob4DIxMIYRo28LA4pw8S9RvSMMESE2qj8QDbcqAvS9NAgNipgEiydK%2Fo5MSrhVXSeZuffqMpRpuL6eFTBUVbcypzFTDjzAQ12phrzIMBcxsmIbEfl5jwW6tbJEeaXNnsrcspnEnzpy8U02EOgLjAMokkQylKF6ME0aY%2FbrdYQm%2BRwHrI%2BpU%2BpAH9tF03FU6XxglgTe%2F9&X-Amz-Signature=5cf4d4b5f533714d2daf4872dff753a287fcfe570f2e1b72f6ebea9d91a440b4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c024dd443e8b7144&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TU7C36W4%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T001541Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEVGUfwUXobzEyTckmIg%2BEpQEg%2F29n1rINsWP76A6NIPAiBVr5Pvjnc8KGa8w%2Fk%2FYR%2B9samm3irRhhgrzGljp7Fu9yr%2FAwhgEAAaDDYzNzQyMzE4MzgwNSIMoYAgZPdTVrXP0G%2BSKtwDuQeC5WYr0%2Fp0fA6R1DqGhBZl5ZAWazzJ6mScHSOoDYNFJvbeBU4VLhWFVPFmjMagol3dxOVTCDVu%2FoiIHMJQI49xb0cHTC7y9yFQVb4iPOFB2tUvGizNr0u32FNw%2B9miFO3CyKRVXGm21r%2FCSTNPD1hm%2FcQgqfXmzm4UZ%2B64Xpzr2BgKdJExoW5Z9y0ddpeLmjwHgrgBHdJqdhDr0j4LxLCf9AavPxu5ch6e4iNWlEqKBfv5Qtu7BgBxjc0G4936rZnoprV5oZ%2Bgw8JJSRYsNJyC9bQPy1aVYr56dLlEgvbC887hyx5%2FpJ75pbJvCDwGRr2c87HUjSKxqCrKL9lU5gjWqdFROeYzHCW9TU9mKPGDcg7%2B3NYSJSODGz8jBqKA6cIQsUVYxm8zjPsqWt8SkolS7A2dwHgGAEGX7ds6GXL73RfVMRTs8Kbp6RN0nK4PKmPgI3dTXdmvX%2B5ThusyjVpoPOpStcPqVarlT7F0e5BsgI2AO8%2Bj5ujLKlqq1KMJ8qfC3Ts14gOBZr9%2FwXfP9zd7KFq87lL1M0zoX5U2DgAh7glJRjPTiCUJir5e2Mld%2FltZYuTkiBV8phW8oyYDXH%2Bi2ThPxsZVTGc8SOxiAXBKDXwTII4X7a9iqsUw8tL82AY6pgFvk9AW8R44wKFhRUmgx0w1ob4DIxMIYRo28LA4pw8S9RvSMMESE2qj8QDbcqAvS9NAgNipgEiydK%2Fo5MSrhVXSeZuffqMpRpuL6eFTBUVbcypzFTDjzAQ12phrzIMBcxsmIbEfl5jwW6tbJEeaXNnsrcspnEnzpy8U02EOgLjAMokkQylKF6ME0aY%2FbrdYQm%2BRwHrI%2BpU%2BpAH9tF03FU6XxglgTe%2F9&X-Amz-Signature=8a32abec7a89410cbf1226e6282e4dfe2a90ef44a2ce8dc36f8cad864d3c53ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=71a6adf2473d4113&x-notion-source=api)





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







