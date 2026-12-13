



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662MT4YQET%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T120748Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDYysCw8Opwzb6Hq6zMeXKdSVMve2IudUWLoURGIP5%2BOAiAS8Q6VHWwsuPTkhJR4q9Y2HjOUHUYJXYZqL6qzZjQKnyr%2FAwhUEAAaDDYzNzQyMzE4MzgwNSIMo8F%2FT5Dj2ZsOZmDeKtwDD1m9cnL4Fg5%2BcPyYPZotdszdBDZIXfONZIt%2FMWSG5KzQsMlPViVgb2OIThijqmYncr%2Fu1tMEs8gRzCjQS6H2QcR%2F2ww%2FFB2oYouQt%2FaliHi4f%2BEZ7lXIhgOBRdXyPChrl9rFEpKlpjXRaq2%2FoGi9YmGya3T23CaMIVWNLtqKtsWVdytHM6nNb5MY4fug%2BPj8OW%2Fy%2Bf%2BMp6c3twJ7%2B%2B76ZDWCZWTp9anGd2ZJx1A3RaidFfPVXs21Trxv9gwKbqUcAmaiWxXLNeB3CCLLlrVtzl7S6a2LLh%2BJ%2BbaX03KVvjPtvI4NeFEo59MoCNsZ7uKV9CKmYQZhs%2B7q62GIb8vSm6plNRVB3GZY9InbeCI0GVXqxL2v3HCdITNGOi5ExlLcB0f6qFxO4y5SeOZte64uWBvTS%2B84HC2EZDpaXCJ4uYM153o8DJBEtVLnqdpNkFtKO4%2BAvdSOh4Ggp3nNBr7cP4J5H9lky3CEL9zn8A%2Bg%2FQFplkvvjOO5HfegDzouFglFRFALV524EtRxvCOZVxRqGUcTLlqGHVrjp1kWWEoAqH6IibQ%2FbUcA%2BYqLXtvP6CoC7%2FOla0r3R0fvD8FfTD5RnQjVJcH72SWgU3pdaMcOWiwx3OoOFojbmFeS7F0wno762AY6pgHADY%2BlTa2KdTRj29Hsr%2BfzA8i40L1V%2FdVeskbAsPqL4wlTkjtOLx1tXgwrrwU4SOVGCzQfjJmM35cvQP1dN20li0OUB48iFGr5PL1pHFvPHY9aUayo3EAAK1YP3B3iU%2BPSSVx74ulg4XuLdoe9Vzyev7MFdBvL%2BTsgziJNSO1KUdIXw%2BRbYfhCmJNlNVUWY8kJuvaNPoSzg5%2BTey6trRJY4T9HoQ1o&X-Amz-Signature=93bd02de97574ac5c49d315484e43ec1098a8dbaef87209a76080f539f28687a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6e62e0b2b604d569&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662MT4YQET%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T120748Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDYysCw8Opwzb6Hq6zMeXKdSVMve2IudUWLoURGIP5%2BOAiAS8Q6VHWwsuPTkhJR4q9Y2HjOUHUYJXYZqL6qzZjQKnyr%2FAwhUEAAaDDYzNzQyMzE4MzgwNSIMo8F%2FT5Dj2ZsOZmDeKtwDD1m9cnL4Fg5%2BcPyYPZotdszdBDZIXfONZIt%2FMWSG5KzQsMlPViVgb2OIThijqmYncr%2Fu1tMEs8gRzCjQS6H2QcR%2F2ww%2FFB2oYouQt%2FaliHi4f%2BEZ7lXIhgOBRdXyPChrl9rFEpKlpjXRaq2%2FoGi9YmGya3T23CaMIVWNLtqKtsWVdytHM6nNb5MY4fug%2BPj8OW%2Fy%2Bf%2BMp6c3twJ7%2B%2B76ZDWCZWTp9anGd2ZJx1A3RaidFfPVXs21Trxv9gwKbqUcAmaiWxXLNeB3CCLLlrVtzl7S6a2LLh%2BJ%2BbaX03KVvjPtvI4NeFEo59MoCNsZ7uKV9CKmYQZhs%2B7q62GIb8vSm6plNRVB3GZY9InbeCI0GVXqxL2v3HCdITNGOi5ExlLcB0f6qFxO4y5SeOZte64uWBvTS%2B84HC2EZDpaXCJ4uYM153o8DJBEtVLnqdpNkFtKO4%2BAvdSOh4Ggp3nNBr7cP4J5H9lky3CEL9zn8A%2Bg%2FQFplkvvjOO5HfegDzouFglFRFALV524EtRxvCOZVxRqGUcTLlqGHVrjp1kWWEoAqH6IibQ%2FbUcA%2BYqLXtvP6CoC7%2FOla0r3R0fvD8FfTD5RnQjVJcH72SWgU3pdaMcOWiwx3OoOFojbmFeS7F0wno762AY6pgHADY%2BlTa2KdTRj29Hsr%2BfzA8i40L1V%2FdVeskbAsPqL4wlTkjtOLx1tXgwrrwU4SOVGCzQfjJmM35cvQP1dN20li0OUB48iFGr5PL1pHFvPHY9aUayo3EAAK1YP3B3iU%2BPSSVx74ulg4XuLdoe9Vzyev7MFdBvL%2BTsgziJNSO1KUdIXw%2BRbYfhCmJNlNVUWY8kJuvaNPoSzg5%2BTey6trRJY4T9HoQ1o&X-Amz-Signature=0564c5d9e9f368cae060cb5e99e6e20b282f2ea05a06e1b3583431e0144b5880&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b559fc4ca9ca8314&x-notion-source=api)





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







