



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667HINOGN2%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T180521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIQDePeoFEdrYVO8MGvhYvRe8j14NXBMiFoDUVWrZ5mcclAIgO79ACnqgkf%2Bp6hT1ttqvZCCpxd043GU4%2FhTCgEwCwAkqjgQIGRAAGgw2Mzc0MjMxODM4MDUiDI2e1sT%2BsKQvD0U%2FiirrA2wVKjOrOfXtakaeuie%2B943MAh91AoiKryYiS0%2F000TC5m8sFql9ErADvoeO5u0XuvEI3IcyqeoF0P%2FKtdV%2B%2B2%2FSThB%2BFUyaEAXiTALg8Q%2B8DbjfE25QI1BUQb48mNPDlb9MEpNW8DXnHN4pbKrYlbPwlZO6PEKc%2BCylQeeO18ZsZirJ2KRWcaLcro75MBhh5%2F3VmV4utaURs449u4vLMTWcvFusNuI77RuriVy3XsrolvvRvnVmhbE8iHO2IOn8erHLig7bBMmU08fuIeBELXV2df9bMYS3FmZMRpOkVL09ruyDbiEhAtGWbqsdINfe1kCFZbYe42TnNM7JH9Zz1KoAQStx%2B3IwRiTqoz%2BgPqzXVDzk%2BB%2BT3MpqdZVqyRMqmI5HvKQy2XcW9uJMN0k82gTr3qGEa2qbKpIP3MoswMm0N6LFgWIgfnfHEcdRLvnjIl90SGuMld9yZ%2BYoIlvjxRhwEwWoIzSrXlpR6HqH5C0vuuL2Y9WJ4%2F%2FfCjnPUSUhMs%2B59Rfo7NkatQJY1VMzZXp6UU0WXmDqCg5RqQRnQ0Q2BsLlnGceZaMJE1CDDfPknRq%2BjLmtQKnraviDbabxPpC82zJN%2BUZnk%2BdLiyKQdcfmwFOiMvZh%2FBjOHhJLFKeUXZDE9oxO4XY28b86MJGopdkGOpYB38hzkAfGwa11JXZ%2FcaLAdonQs4l24h%2BPaLMB%2BxIXePYIHftxKd%2BC3RvHtUihk0NcTAJFFPDkmJ04IKyM4eT35Qfs0nd4o4duk6wffZSLMS2D%2FQXumT%2FItk1d7u6zTr%2FD09ql9CDsJaCfG6dAIEAptNPes%2F%2BsyJberpWcVJXCbizshWi62owGQ1xWKgSkfTa%2Bv3uA%2BU9t&X-Amz-Signature=b820cc880f3f0b68e21d7752122511f12638381a2c645028db35697affec47b5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=81da27474136dfa4&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667HINOGN2%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T180521Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIQDePeoFEdrYVO8MGvhYvRe8j14NXBMiFoDUVWrZ5mcclAIgO79ACnqgkf%2Bp6hT1ttqvZCCpxd043GU4%2FhTCgEwCwAkqjgQIGRAAGgw2Mzc0MjMxODM4MDUiDI2e1sT%2BsKQvD0U%2FiirrA2wVKjOrOfXtakaeuie%2B943MAh91AoiKryYiS0%2F000TC5m8sFql9ErADvoeO5u0XuvEI3IcyqeoF0P%2FKtdV%2B%2B2%2FSThB%2BFUyaEAXiTALg8Q%2B8DbjfE25QI1BUQb48mNPDlb9MEpNW8DXnHN4pbKrYlbPwlZO6PEKc%2BCylQeeO18ZsZirJ2KRWcaLcro75MBhh5%2F3VmV4utaURs449u4vLMTWcvFusNuI77RuriVy3XsrolvvRvnVmhbE8iHO2IOn8erHLig7bBMmU08fuIeBELXV2df9bMYS3FmZMRpOkVL09ruyDbiEhAtGWbqsdINfe1kCFZbYe42TnNM7JH9Zz1KoAQStx%2B3IwRiTqoz%2BgPqzXVDzk%2BB%2BT3MpqdZVqyRMqmI5HvKQy2XcW9uJMN0k82gTr3qGEa2qbKpIP3MoswMm0N6LFgWIgfnfHEcdRLvnjIl90SGuMld9yZ%2BYoIlvjxRhwEwWoIzSrXlpR6HqH5C0vuuL2Y9WJ4%2F%2FfCjnPUSUhMs%2B59Rfo7NkatQJY1VMzZXp6UU0WXmDqCg5RqQRnQ0Q2BsLlnGceZaMJE1CDDfPknRq%2BjLmtQKnraviDbabxPpC82zJN%2BUZnk%2BdLiyKQdcfmwFOiMvZh%2FBjOHhJLFKeUXZDE9oxO4XY28b86MJGopdkGOpYB38hzkAfGwa11JXZ%2FcaLAdonQs4l24h%2BPaLMB%2BxIXePYIHftxKd%2BC3RvHtUihk0NcTAJFFPDkmJ04IKyM4eT35Qfs0nd4o4duk6wffZSLMS2D%2FQXumT%2FItk1d7u6zTr%2FD09ql9CDsJaCfG6dAIEAptNPes%2F%2BsyJberpWcVJXCbizshWi62owGQ1xWKgSkfTa%2Bv3uA%2BU9t&X-Amz-Signature=920618b64c3474f887c415d8ef9d5d09c4ac7dfbac71086ed8641362b670c538&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1718604be53fa60e&x-notion-source=api)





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







