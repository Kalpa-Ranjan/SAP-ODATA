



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VX42NGSH%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T001048Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCIQD2RDiEngoN%2BCIO3qoAXnxSc7umv7emXkvIVjbnzsrAsQIgUi%2BqQgRSnBB3KZMlJmtXvCadvEd9bH9fZsuBRmRdj7YqjgQIJhAAGgw2Mzc0MjMxODM4MDUiDGivTa6Fs2wN%2Bvd82SrrAwnTsh%2Fhm%2F1yeoD51xfGj8%2BweSCBTocX5R2OyvtqK7%2FwA7yX4wL4QmhUszxdxQgqE5B7asOLKHVkDeQeiAdswMbHtaoK5UPLsKPD5dC5gygmeJt01ERCsiLZUBrR88XNDY2ZsFTkAss2bWS0KYomjbLvi0E5wdsGeFw39kkVvnA2f6m9pcvyZEvwlQzskLHtA5WWCxeIhBsRYVXch7Srb7%2FGZZwf1NGuvhmsO9lTmiD72hu%2FQG%2BCesG36O49qKidkOSbYW5cvYoQT81uYMXArbNFwhCSsJ%2BxKGpEORxrcF0gRwSM4zMfyBJdKliEUd3qq%2BwIT5zkS4ib7YPEoWmx4TxzEIrvMP3hzOnNzgqiLBwUikSqdgmfElJVbFvvOa5ZDTXFSxzxQbEx%2BVVrnuIo%2FfTjfrm7P%2BnThtPGM6WyuhSEaFyRb%2BkSe%2FnWZPTj7YpyisuazH0he8CuICBjjTaBo7bf%2BsLfe8xLhf%2FWrahpjXCBM2OTsmuEtW6KEdVdVM1ukIyXvSV%2BNA3zGuGzZd99r3XcjZJdOEVcXAC78JSbnRZLZaC3mWpGsW%2BeDQMF%2F8pmZZmkF5%2BgiGCLcy6HM30jMeTl5DQ8SAJ5f7j7H5VHGHUlinZ3V7hDNPpcO18RqiE2kXQkVdq%2F1K7Bi8o6MJyv4NkGOpYBxKvkFx2mAxqC1HSJg8%2BbKICn2f2QetaUjN4JlqrUrIbg6arxUtDCnovqFAMINTggYwPBNEoppmgieJxEoFXYRboWcvRT0uaSi0BfglM3KNaUATO%2FWFz9STtHBAzGAAtG8ZQq2qhCJQxNmt6Tt3u4958nGiRGYYHgPgsrEjFSw04UfpS7Gmsym2IPy%2FEjINi8AWm0tVX%2B&X-Amz-Signature=81b3b685fb0629e1dcd2ef09b3c4242ad1592bce2920a1e7a872b11ed69c95ef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=df5a1e57fa88ae2f&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VX42NGSH%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T001048Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCIQD2RDiEngoN%2BCIO3qoAXnxSc7umv7emXkvIVjbnzsrAsQIgUi%2BqQgRSnBB3KZMlJmtXvCadvEd9bH9fZsuBRmRdj7YqjgQIJhAAGgw2Mzc0MjMxODM4MDUiDGivTa6Fs2wN%2Bvd82SrrAwnTsh%2Fhm%2F1yeoD51xfGj8%2BweSCBTocX5R2OyvtqK7%2FwA7yX4wL4QmhUszxdxQgqE5B7asOLKHVkDeQeiAdswMbHtaoK5UPLsKPD5dC5gygmeJt01ERCsiLZUBrR88XNDY2ZsFTkAss2bWS0KYomjbLvi0E5wdsGeFw39kkVvnA2f6m9pcvyZEvwlQzskLHtA5WWCxeIhBsRYVXch7Srb7%2FGZZwf1NGuvhmsO9lTmiD72hu%2FQG%2BCesG36O49qKidkOSbYW5cvYoQT81uYMXArbNFwhCSsJ%2BxKGpEORxrcF0gRwSM4zMfyBJdKliEUd3qq%2BwIT5zkS4ib7YPEoWmx4TxzEIrvMP3hzOnNzgqiLBwUikSqdgmfElJVbFvvOa5ZDTXFSxzxQbEx%2BVVrnuIo%2FfTjfrm7P%2BnThtPGM6WyuhSEaFyRb%2BkSe%2FnWZPTj7YpyisuazH0he8CuICBjjTaBo7bf%2BsLfe8xLhf%2FWrahpjXCBM2OTsmuEtW6KEdVdVM1ukIyXvSV%2BNA3zGuGzZd99r3XcjZJdOEVcXAC78JSbnRZLZaC3mWpGsW%2BeDQMF%2F8pmZZmkF5%2BgiGCLcy6HM30jMeTl5DQ8SAJ5f7j7H5VHGHUlinZ3V7hDNPpcO18RqiE2kXQkVdq%2F1K7Bi8o6MJyv4NkGOpYBxKvkFx2mAxqC1HSJg8%2BbKICn2f2QetaUjN4JlqrUrIbg6arxUtDCnovqFAMINTggYwPBNEoppmgieJxEoFXYRboWcvRT0uaSi0BfglM3KNaUATO%2FWFz9STtHBAzGAAtG8ZQq2qhCJQxNmt6Tt3u4958nGiRGYYHgPgsrEjFSw04UfpS7Gmsym2IPy%2FEjINi8AWm0tVX%2B&X-Amz-Signature=42714996f25c67d58b1b6d084b45a87e6a979bfc9922078c0a0014d0785644e1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=78c7822f7b78d8bf&x-notion-source=api)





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







