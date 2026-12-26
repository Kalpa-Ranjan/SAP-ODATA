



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TU3HHJXW%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T180438Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCRQ0cXsFBlabFr2ccYtMGO%2BUr6nwiCWOBr1xNbwFNxRgIhAKBtqrIE%2FF9uwSbfNeiGzVzf1GMNN27U1f8WbdKyiXLWKpcECJD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxmkymmQYELK7xygJYq6wPGDuOdukdTeHal25ePYt%2FlxEx4wzT%2B00f9K0E1HAx931VzgjfLeUqeeRg%2Fo8L61%2BBAvKDm7Oi4YKAtTskwFivu6QNN9rAHGCRLoLTOcDN%2BENNZ9khBdDglwHjmwb%2F0gktM2jvgcNlwyQKhSRRhSaXXD2lw4gWURjfbd04wjwm8Ns4KvnnghpkkesMuV%2FzeO61UmZwJbXAZfezFogtIJgu5WMbcywmcE6IZSj%2BcnwIRpiROrD5mdPVbXR0HHrr5ceOhAAulvjLgstibq1MIU9jO0zrodSI9987bqaRDyekPFROOGKKGA7Xaz7q7NKCPBf4312K3q95wCj4fFlBNwnxJDQL8cPe4QfpWmZnSQfh7zStZyv9ipiehAlhALcFkaZj%2FQW7JH5H%2BdTZ8N0mqJnrVDehQmf26r6twsgR5x1QnlNsBOJ6e52Qr4%2Byde86sIke0ClLOa%2BwimvitUNeZ%2FF2jej7Iz7xWCwZM04CZVg2lbLyWTAUWkYmiZJkLFbNw86gtqhTD%2FGmlWUkyd6xEEXyVQbRkz4Zv%2B26hsqmKL830o9ke9HZTD1cbpOpQWpIp90bgL9YBRpLPi81kUNHUo9QWiLC3w%2BIY%2FFREChTL1OtG25wyDKbvg%2FegbAiNCKgYeEXpFnj9qM3W%2FvURETCpwr%2FZBjqVAU%2FrNt4fFstYUAcg%2Fp5sX4g3R%2Bsaz4R351ofdvlH5n%2BW0ROBwFFpeES3J5XgXWpDB95tYR7pYx9xUGuDLogvp0p5lKEOUf3msgBuCaZMnLJ62n4nHHfUMQLsSMtA7XWC4m0LjO2HEn7Je2KMEQZqsHobDvk4Qa24O%2BRWDkNug4oHZFvH0wsUJGdP1xtrUAoyimWIWhqI&X-Amz-Signature=c2cc19496493e630161f7b386920b9cb4aee2c1dbc027b8af1a70a5595f7a844&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c1b331656702ac90&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TU3HHJXW%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T180438Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCRQ0cXsFBlabFr2ccYtMGO%2BUr6nwiCWOBr1xNbwFNxRgIhAKBtqrIE%2FF9uwSbfNeiGzVzf1GMNN27U1f8WbdKyiXLWKpcECJD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxmkymmQYELK7xygJYq6wPGDuOdukdTeHal25ePYt%2FlxEx4wzT%2B00f9K0E1HAx931VzgjfLeUqeeRg%2Fo8L61%2BBAvKDm7Oi4YKAtTskwFivu6QNN9rAHGCRLoLTOcDN%2BENNZ9khBdDglwHjmwb%2F0gktM2jvgcNlwyQKhSRRhSaXXD2lw4gWURjfbd04wjwm8Ns4KvnnghpkkesMuV%2FzeO61UmZwJbXAZfezFogtIJgu5WMbcywmcE6IZSj%2BcnwIRpiROrD5mdPVbXR0HHrr5ceOhAAulvjLgstibq1MIU9jO0zrodSI9987bqaRDyekPFROOGKKGA7Xaz7q7NKCPBf4312K3q95wCj4fFlBNwnxJDQL8cPe4QfpWmZnSQfh7zStZyv9ipiehAlhALcFkaZj%2FQW7JH5H%2BdTZ8N0mqJnrVDehQmf26r6twsgR5x1QnlNsBOJ6e52Qr4%2Byde86sIke0ClLOa%2BwimvitUNeZ%2FF2jej7Iz7xWCwZM04CZVg2lbLyWTAUWkYmiZJkLFbNw86gtqhTD%2FGmlWUkyd6xEEXyVQbRkz4Zv%2B26hsqmKL830o9ke9HZTD1cbpOpQWpIp90bgL9YBRpLPi81kUNHUo9QWiLC3w%2BIY%2FFREChTL1OtG25wyDKbvg%2FegbAiNCKgYeEXpFnj9qM3W%2FvURETCpwr%2FZBjqVAU%2FrNt4fFstYUAcg%2Fp5sX4g3R%2Bsaz4R351ofdvlH5n%2BW0ROBwFFpeES3J5XgXWpDB95tYR7pYx9xUGuDLogvp0p5lKEOUf3msgBuCaZMnLJ62n4nHHfUMQLsSMtA7XWC4m0LjO2HEn7Je2KMEQZqsHobDvk4Qa24O%2BRWDkNug4oHZFvH0wsUJGdP1xtrUAoyimWIWhqI&X-Amz-Signature=6a136ecfd5801288a23c4307563d387b10d3aed4fa12ee3f850e463a5452519c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2dacb0f82eabac4b&x-notion-source=api)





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







