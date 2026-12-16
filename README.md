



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QHKSG7XY%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T001321Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCPysCw6T6VKPx3mMm14o3GBWRNpmYtpu0%2FDpmyaOU8twIgEWoP%2FIqPtAxEDwXv2j3YppVEg0ks%2FZ7OQlDJbGpdsAQqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAlPm%2Bv3pDP1m6JKXSrcA2OBcFqirr333QFtNN2P3wZLKuIe8PO%2BZMjXLiZ5CLgnasSg7tT7kI2hi5deZSD3%2BXicmw5lzSs27UW8CyHJMAiccwFgnboRX1eG5CQnLPPHVaFqtACPnCrvssAe%2FF2YWE3lratsr5nrZaz%2Bq9kbbSZ8PkDubPcdDd7%2BMed6zJsvPP%2BBkdnknBVBi9eL9Y8qUp6IkjOuZpKsraViNjvlmsyToNtBSa91z2xo2Dwe%2FelqcOrTHYvaFoSmWu7YfF0ParidBAFyzNA86ZmHEja3ZqPloqZiPNV0sval9mnDtwWA4tEDmWFeQ1vmbiArlTT%2BcHpZelrZQqvve0KsEcP90JyMtPuDIibpsoDFsXO%2BLb1XCaC6ztWNb%2F12AB4vJyxeVCdSX4g24O9%2Be%2FPzRYSHEkcwjfKXfDsYat1HQ8dv5XopZrWaklBO45%2B%2BU3mG3oqIiL3QLhAgKI%2B7NQvETLmYc5VP3SbzpkXiziHEvjNeA5bU8i6va6UrO5TFKmuYQNdlQHn5DAIbV4mLnX4Mkud78PAscJ%2BYC7hdupbc79%2BRZ%2BAKvjxQgD%2B4tlNTRqHvZjaxYS3utX8QnRTMIW8escvMqdUw3jLlrfv%2FoXXjOy4UzpoBwaKbqwk3oc3ozbkgMKbYhtkGOqUB6%2FaURQoqew7ex15fp3rTezzEMoeiCAFtJjHjk%2BIfrkoPF8rLrcCwskw%2B5fW4dfOOzJdeUUZReX4WYymk2lskeLszvNzeAqZqJhXG8VK3%2BxDnh7BDJ4AainSQdI512lnEoBL6DxxMVYKr1czyh50oiqhGi6rRmt%2FAIW6h%2FwNap7aRQZpKPX1a14F%2FV6rNVPAd4rnXMT64kW9sf26rp9hw6e8LQ7pI&X-Amz-Signature=6eb17be6f6241a35262a469775fd25037bc6e7116a465b81a044a5b76ad53c78&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0391ac780cd0d77e&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QHKSG7XY%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T001321Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCPysCw6T6VKPx3mMm14o3GBWRNpmYtpu0%2FDpmyaOU8twIgEWoP%2FIqPtAxEDwXv2j3YppVEg0ks%2FZ7OQlDJbGpdsAQqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAlPm%2Bv3pDP1m6JKXSrcA2OBcFqirr333QFtNN2P3wZLKuIe8PO%2BZMjXLiZ5CLgnasSg7tT7kI2hi5deZSD3%2BXicmw5lzSs27UW8CyHJMAiccwFgnboRX1eG5CQnLPPHVaFqtACPnCrvssAe%2FF2YWE3lratsr5nrZaz%2Bq9kbbSZ8PkDubPcdDd7%2BMed6zJsvPP%2BBkdnknBVBi9eL9Y8qUp6IkjOuZpKsraViNjvlmsyToNtBSa91z2xo2Dwe%2FelqcOrTHYvaFoSmWu7YfF0ParidBAFyzNA86ZmHEja3ZqPloqZiPNV0sval9mnDtwWA4tEDmWFeQ1vmbiArlTT%2BcHpZelrZQqvve0KsEcP90JyMtPuDIibpsoDFsXO%2BLb1XCaC6ztWNb%2F12AB4vJyxeVCdSX4g24O9%2Be%2FPzRYSHEkcwjfKXfDsYat1HQ8dv5XopZrWaklBO45%2B%2BU3mG3oqIiL3QLhAgKI%2B7NQvETLmYc5VP3SbzpkXiziHEvjNeA5bU8i6va6UrO5TFKmuYQNdlQHn5DAIbV4mLnX4Mkud78PAscJ%2BYC7hdupbc79%2BRZ%2BAKvjxQgD%2B4tlNTRqHvZjaxYS3utX8QnRTMIW8escvMqdUw3jLlrfv%2FoXXjOy4UzpoBwaKbqwk3oc3ozbkgMKbYhtkGOqUB6%2FaURQoqew7ex15fp3rTezzEMoeiCAFtJjHjk%2BIfrkoPF8rLrcCwskw%2B5fW4dfOOzJdeUUZReX4WYymk2lskeLszvNzeAqZqJhXG8VK3%2BxDnh7BDJ4AainSQdI512lnEoBL6DxxMVYKr1czyh50oiqhGi6rRmt%2FAIW6h%2FwNap7aRQZpKPX1a14F%2FV6rNVPAd4rnXMT64kW9sf26rp9hw6e8LQ7pI&X-Amz-Signature=daf87d69df06ef9fd649505b9cba504476835f3404aeeeed9edc165a3c1780c5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cdfbbe8c3d881ea2&x-notion-source=api)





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







