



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665SELUQ5M%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T001044Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJIMEYCIQCPikDm4AltkhKENkmUwVd6uV7ymz13h9Lo%2B9r8NreWfgIhAN77xIHdPkM5rzmYbr784heCv5KAVY7JtsQXiAPNfYpPKpcECNn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igz%2FAN3WztBoKG41r8Iq6wNPiiQFh6KMqT1sLkds7ufAa9nn6YLxkcQKneyraTKRAk%2FPfURSEUcgxQk5xwThQBelNYyMWto1vOReQcTsaueez1ayr%2BzBayGs0FLAhZpDgSHkiX9dgZgtOSTFrbQxi1Gch8Yj93BfzZGslHXkUGsu3Q0qKMhXPt4kGzC7IOexsJJ2IzalMgX6euAR74epHXZqLHmrKlgDCaX99QY3RV95J9uZ5gzjQaZ6Sa2qWhBta3g54D4xPNxe0HUIPNRozd0AQE2pDOsMODlrGq4vYcYNJwBIL6MIbnicV180FhDKxIbpaQ6IsYqdg%2BDU%2FSQzOoH6r15ZtFaU5VFBTT3HphalWdtyiH2FdFq6ZY%2BDcZFH%2BGswoNZbGNh1pexlihY6zmpcjYZroWnWHMfWAQSoxWOC93x4tnyHobB%2BQ1nKKVxwqL%2Bi5Rh3l8S46NMEUjN7YrWs9wHYwKGUh%2BUx9Azjwb8wgsUVRs5%2B2H3tNnWtrhs3BCR%2BiM1ALyE3Ohr7wsrbfwxDh1OQ9Vi9C8pWuEVWIfRqeiIQYvpdBZHFJBahSnJhzerKOPZxMA1Akyz5ZNHR9X0haHpYOcgD9z0xEK6XrbJfm5ToESE0u%2BORORrsJ9D00O%2BnleoDuyarNvS942wPkXz%2Blpzbqz7h%2BJqk9TDWjJfZBjqVAWgwv%2FnBASwbb%2FkjKO1YJEDJxXo%2Bb40AEdqlDvNxAjLXH4DyEmzswG3UCscgVCegmz5Ha8dOCaulUzLRezFJnNExPIWNB3vh7awbueY%2BK9SM0aJN0CnJSCxJtm9u2326wkMDg9CAZ09SnPCus109jg4dDQbeoW%2BzeCxeF9yQOBOfmApmO%2B0rCjgxX4CByVo0SqgDIxB7&X-Amz-Signature=913e03714a1da698de12d2d18e0d0f3b6065ed0e2f7ad66cacc31b7063a92cf3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e2af0a2ff6e35ae5&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665SELUQ5M%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T001044Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJIMEYCIQCPikDm4AltkhKENkmUwVd6uV7ymz13h9Lo%2B9r8NreWfgIhAN77xIHdPkM5rzmYbr784heCv5KAVY7JtsQXiAPNfYpPKpcECNn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igz%2FAN3WztBoKG41r8Iq6wNPiiQFh6KMqT1sLkds7ufAa9nn6YLxkcQKneyraTKRAk%2FPfURSEUcgxQk5xwThQBelNYyMWto1vOReQcTsaueez1ayr%2BzBayGs0FLAhZpDgSHkiX9dgZgtOSTFrbQxi1Gch8Yj93BfzZGslHXkUGsu3Q0qKMhXPt4kGzC7IOexsJJ2IzalMgX6euAR74epHXZqLHmrKlgDCaX99QY3RV95J9uZ5gzjQaZ6Sa2qWhBta3g54D4xPNxe0HUIPNRozd0AQE2pDOsMODlrGq4vYcYNJwBIL6MIbnicV180FhDKxIbpaQ6IsYqdg%2BDU%2FSQzOoH6r15ZtFaU5VFBTT3HphalWdtyiH2FdFq6ZY%2BDcZFH%2BGswoNZbGNh1pexlihY6zmpcjYZroWnWHMfWAQSoxWOC93x4tnyHobB%2BQ1nKKVxwqL%2Bi5Rh3l8S46NMEUjN7YrWs9wHYwKGUh%2BUx9Azjwb8wgsUVRs5%2B2H3tNnWtrhs3BCR%2BiM1ALyE3Ohr7wsrbfwxDh1OQ9Vi9C8pWuEVWIfRqeiIQYvpdBZHFJBahSnJhzerKOPZxMA1Akyz5ZNHR9X0haHpYOcgD9z0xEK6XrbJfm5ToESE0u%2BORORrsJ9D00O%2BnleoDuyarNvS942wPkXz%2Blpzbqz7h%2BJqk9TDWjJfZBjqVAWgwv%2FnBASwbb%2FkjKO1YJEDJxXo%2Bb40AEdqlDvNxAjLXH4DyEmzswG3UCscgVCegmz5Ha8dOCaulUzLRezFJnNExPIWNB3vh7awbueY%2BK9SM0aJN0CnJSCxJtm9u2326wkMDg9CAZ09SnPCus109jg4dDQbeoW%2BzeCxeF9yQOBOfmApmO%2B0rCjgxX4CByVo0SqgDIxB7&X-Amz-Signature=569dcc7b437b54fe1ba92cdac0f883cd5f72671584bce40078f590b9df95186c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=97c4eb97964bc4fa&x-notion-source=api)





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







