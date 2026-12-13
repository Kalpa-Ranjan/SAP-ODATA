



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665CPAP42B%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T060847Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTqLSb0FJzGT35ci0r1rzOzcy5I9WffSV7vcQDwg%2BI5AIgGU9vR9GAdSHW6dQpunEaVKx96arxzATnKImO1418zCMq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDBBHroRjHpYe8NIkYyrcA1ufUYnRDq0JQkVyy4T7DE6hDeULyDD5OeD28dfvPfEuVbNzUzcIN%2FXsdXenxt2F225vL1FtDKB8ktd0OKZ2i7Z0aeybjnK9NAlROXAEFojo0vYq%2FBpFoUD2zDIig8ec%2FWnaNs7tz69Zy3iT%2FDXjlmadw74fayhAom0XbLirAePVPu9ZV2gcIZAZ5Yl4ngYuW5F7%2BqLzECfSCjbMeNKYxFskHzCR%2BtlEu3Pw%2BfgZRdV7KuAXLckpbl9yNwr0T3Z%2Bi03vJ5pXi4LjNffpncUIhhW%2Biv1tP%2Fzzgk9yA6FoYs2r3LKuvIpYqEAESIAwlIJSplOyNy8XzSdczgZCv9I43GXriCTaraCLhLEkAKko4Z5z4i9Q0GDKoRsAuE8J4%2FSe9%2FKw8orn%2FacwkxJtLAqouaydlDRhTos1jmnuYvgy%2F6tnTJJOiFYkwbwMS3toWP6hN9dxTWf4ebKNJhhjTRzCKjDlQp%2FE9zmupPdIOGDYZT9HhKCVEYw%2BtxNafyAy7Z0cfmEDosKzGuRYt96ENY5qULu3HFOTy4aQZV1ngT8XHRz1Me0mitt0wsRfA%2ByrEDcFumel3YzJCCrNVxzh7VDju7fOH7%2FOjeileQ4Hj9G5dOUmPOdD3JTLQ2DOlMnfMIWG%2BNgGOqUBSwRjQbQisbUiHdHkE98%2FsrrNziT7JoWpGmliugIu0O3IAICSwEHRXF3uQ1XzlTvppNJcTc%2BrCGUl51i%2Byak%2Fgvh0PQEItFRmq%2BaNltwChPf61ciQfk0nsI2j0YsqiqFU4NaeeVSpRV7TDCS9OQgIt8wzDlKajtmcudFL8CkSGIwSUm7OUW4nVh5yy%2FG60s703v5LTyBXGG4TZUxebKQwZbUENP0W&X-Amz-Signature=383089250fbf08350aba03a57f30e15ce87efcd73e989991e07203c0248ba1b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ae57315f686043ea&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665CPAP42B%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T060847Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTqLSb0FJzGT35ci0r1rzOzcy5I9WffSV7vcQDwg%2BI5AIgGU9vR9GAdSHW6dQpunEaVKx96arxzATnKImO1418zCMq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDBBHroRjHpYe8NIkYyrcA1ufUYnRDq0JQkVyy4T7DE6hDeULyDD5OeD28dfvPfEuVbNzUzcIN%2FXsdXenxt2F225vL1FtDKB8ktd0OKZ2i7Z0aeybjnK9NAlROXAEFojo0vYq%2FBpFoUD2zDIig8ec%2FWnaNs7tz69Zy3iT%2FDXjlmadw74fayhAom0XbLirAePVPu9ZV2gcIZAZ5Yl4ngYuW5F7%2BqLzECfSCjbMeNKYxFskHzCR%2BtlEu3Pw%2BfgZRdV7KuAXLckpbl9yNwr0T3Z%2Bi03vJ5pXi4LjNffpncUIhhW%2Biv1tP%2Fzzgk9yA6FoYs2r3LKuvIpYqEAESIAwlIJSplOyNy8XzSdczgZCv9I43GXriCTaraCLhLEkAKko4Z5z4i9Q0GDKoRsAuE8J4%2FSe9%2FKw8orn%2FacwkxJtLAqouaydlDRhTos1jmnuYvgy%2F6tnTJJOiFYkwbwMS3toWP6hN9dxTWf4ebKNJhhjTRzCKjDlQp%2FE9zmupPdIOGDYZT9HhKCVEYw%2BtxNafyAy7Z0cfmEDosKzGuRYt96ENY5qULu3HFOTy4aQZV1ngT8XHRz1Me0mitt0wsRfA%2ByrEDcFumel3YzJCCrNVxzh7VDju7fOH7%2FOjeileQ4Hj9G5dOUmPOdD3JTLQ2DOlMnfMIWG%2BNgGOqUBSwRjQbQisbUiHdHkE98%2FsrrNziT7JoWpGmliugIu0O3IAICSwEHRXF3uQ1XzlTvppNJcTc%2BrCGUl51i%2Byak%2Fgvh0PQEItFRmq%2BaNltwChPf61ciQfk0nsI2j0YsqiqFU4NaeeVSpRV7TDCS9OQgIt8wzDlKajtmcudFL8CkSGIwSUm7OUW4nVh5yy%2FG60s703v5LTyBXGG4TZUxebKQwZbUENP0W&X-Amz-Signature=4d782bfcf58be4da084e738cb306d3a15bbc875e197f17cda3ed5d4b05400e96&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=90ed2714e5ea4434&x-notion-source=api)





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







