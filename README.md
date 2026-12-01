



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667HLAEBCG%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T061139Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGUaCXVzLXdlc3QtMiJIMEYCIQDUL4GhD3Z49T2%2B3mowfcetmhKU4NS6Pyv0dghhN9wiBwIhAJEaVhSf%2FSooLXcJ5G2fDLvczzg%2BSLNOJaNt1H5Fx%2F9bKv8DCC4QABoMNjM3NDIzMTgzODA1Igwo6ziOU7PaoWe6nmAq3AMZ51y28FF%2BwiS1N6qdmD1rn5e5PxbqmKpGNO5yrDOd0xtoRyYHq35A00ZUT%2FKzOK52IPcyZlgm4RhEUZ9UkeADut362n3XI1LYJGZeL5nq6K5wHEXtyn8cVQPpAL%2FlzlGuGT7G7NrKtf7lvolnunxHTO%2Fc44NPAbwlzjSW%2BOgBaXFafyz5R1upDY%2BmWn4o9aJv%2Bnss5oHlh72AyBtvW3ouRdbAbJVCcv6SwbX1PQztIsRc2kjYLEemRQchgHjiQIghOHyZQycdFFbDSBH3kErp2b3paWryLjfyKXPZx1vltxuTY%2Bwv8lepu9Qw%2FIYJbqyF4QvVGA%2Fx3kEar4dv7s%2B95NzFfYV5Zcn90Yw1VYMSWMatpPHte5LHLYDuWzlUFfWTu6HVfpaTlDY65OrMrMXntFrqc%2BBTNs8Qz6jkVu2x7QnTlu7l6l2tNmjsjZfJUjFnRPHLZUSLl3HsMrWbbc7tRFnPaUwOuoDl0g%2B7eldF6CRS9m2qhMm8d180pnde0Q8EX10urQnsQ%2BGVcow9x540GFBJeuKCRTPggA0hgJgrMOD2YVCSkWfFuw0h%2F7x%2F3N769r2Vjg4tejfvkz9IwrBKRb%2FeFDrJS7KRIlsYl2wDSlLC1L6b0XkXEmLOojCtsLnYBjqkAejFXnEo2R9GD9D%2F3VorgVnjDYX4VW1N%2B%2BdcUjLu8%2F0Gn5tiav9WQnwy8TJGAx2vnZI41KHOwH1MI9JwvlW0lm%2FpkKBL1uy49fGCDvnQf5iKu3WARGYcHrtrm6pZ8GVcJuy6zNFvgvuWAhe%2FMTftGScH6OnzOJebRKrQvzRR4f6E5dMdAUxCf%2F2YMctvNOiMLNrmLkxHlmce%2Bk3%2FosmeeQv6%2BZdO&X-Amz-Signature=12f30435cd60738dc4b8fc9a7257211ece793f919e1d9fdecdf6f6c4d6582938&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667HLAEBCG%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T061139Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGUaCXVzLXdlc3QtMiJIMEYCIQDUL4GhD3Z49T2%2B3mowfcetmhKU4NS6Pyv0dghhN9wiBwIhAJEaVhSf%2FSooLXcJ5G2fDLvczzg%2BSLNOJaNt1H5Fx%2F9bKv8DCC4QABoMNjM3NDIzMTgzODA1Igwo6ziOU7PaoWe6nmAq3AMZ51y28FF%2BwiS1N6qdmD1rn5e5PxbqmKpGNO5yrDOd0xtoRyYHq35A00ZUT%2FKzOK52IPcyZlgm4RhEUZ9UkeADut362n3XI1LYJGZeL5nq6K5wHEXtyn8cVQPpAL%2FlzlGuGT7G7NrKtf7lvolnunxHTO%2Fc44NPAbwlzjSW%2BOgBaXFafyz5R1upDY%2BmWn4o9aJv%2Bnss5oHlh72AyBtvW3ouRdbAbJVCcv6SwbX1PQztIsRc2kjYLEemRQchgHjiQIghOHyZQycdFFbDSBH3kErp2b3paWryLjfyKXPZx1vltxuTY%2Bwv8lepu9Qw%2FIYJbqyF4QvVGA%2Fx3kEar4dv7s%2B95NzFfYV5Zcn90Yw1VYMSWMatpPHte5LHLYDuWzlUFfWTu6HVfpaTlDY65OrMrMXntFrqc%2BBTNs8Qz6jkVu2x7QnTlu7l6l2tNmjsjZfJUjFnRPHLZUSLl3HsMrWbbc7tRFnPaUwOuoDl0g%2B7eldF6CRS9m2qhMm8d180pnde0Q8EX10urQnsQ%2BGVcow9x540GFBJeuKCRTPggA0hgJgrMOD2YVCSkWfFuw0h%2F7x%2F3N769r2Vjg4tejfvkz9IwrBKRb%2FeFDrJS7KRIlsYl2wDSlLC1L6b0XkXEmLOojCtsLnYBjqkAejFXnEo2R9GD9D%2F3VorgVnjDYX4VW1N%2B%2BdcUjLu8%2F0Gn5tiav9WQnwy8TJGAx2vnZI41KHOwH1MI9JwvlW0lm%2FpkKBL1uy49fGCDvnQf5iKu3WARGYcHrtrm6pZ8GVcJuy6zNFvgvuWAhe%2FMTftGScH6OnzOJebRKrQvzRR4f6E5dMdAUxCf%2F2YMctvNOiMLNrmLkxHlmce%2Bk3%2FosmeeQv6%2BZdO&X-Amz-Signature=379dfd37ac04ebf824040ba3f3d540c5edce32683a15499fb8b2671262438683&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







