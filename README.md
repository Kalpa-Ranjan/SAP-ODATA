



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666MU6Y4KV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T001228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCaIP3chgb%2FXtX%2FBN1GdDZoqk85V6iZLbdWH0%2FZpzJPhwIgQzneNWm8txjrjjvTVgtjKbFXt6jBW463BO62OrlrjZQqlwQIlv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKN5%2FtA7nABo4J52%2FCrrA07GY8SxsjnMIo13%2FBXh8cGnFtNs7UvZRCLtJ%2FA0PKJzNsA5a1HlhaJZIJJCOa8JKh7Uz9ccv9PksOCxtkyRA57Se4WEbEnbX4UOIjhegTv%2BjAAZejuxOBHw7usljyeqL271KJD2jOs1%2FoJqzCCxrQFqeAi44ZG%2B2vHLTIVqEp9dsXv3WtPHhvvarP46xrzx%2Bm6I1O80U4n5nazmK1E2%2B6HLJtQbi30jror6FnYyKIJjlhKf8b66SIRIuZFicxo1VRWs%2BD%2FsVTtgPUK7yNSCrWmNJ%2BHEQTkoZZXEcIcDtM63w%2B%2F5e%2BLKBfVa8k%2FX07icdnPxMncnbcJDO8X1Oao56Pw9rjeH1r7pMHFvDPjNjcuqhIDqJ0%2FhJ7OYTRQpOmPHF%2BNN%2F0zcfHOqdwcTnxmyEl2tboUmtIIsiMSpg%2Ft%2BIyZQuH8lNS8TovU4PqjRCk2NENd99SHtQpaKKrAm0RhqctRItHtXbVs9PPoFti6A%2B3Yu3L3eOHaXUJ6xKc36P656o8oMCjg41cCAHcfHFs6izeWuLc8%2BsFfo1nzsGQ8HbKmh040DPpLFocS4%2FkNj0Ph%2B3DKz%2B9ftIB6Kkg4U7pNdDZ8MCHNmD%2FlF71x%2BhF4z0m3Skmvql5KCNnKUww8%2BMg48FVa7f6bBw994bVOIMKPYwNkGOpYBsITyWSb18YovQtVmI84toNyk1kfrxZMbte7%2BkVwtFppfWgA%2B7AcfpDK5wRH94sHC74yp8BygFcT8hSfAhJOWSf6gz0Vo4m0AXoDUbXoJ95oHMvV51ycDBUWWz4xvVAHM1Uvc33HsQgqNzVyFDUpZXHP9KWb%2Bb5BfevTRdultX33KtVEOpry%2B6Nzl%2F72oN9QygODAvtIj&X-Amz-Signature=edbcf947f178fe04740ccda258e949b33e80e41afe18fdbb314580ffd02e7fa2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=01d08894f2853f2d&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666MU6Y4KV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T001228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCaIP3chgb%2FXtX%2FBN1GdDZoqk85V6iZLbdWH0%2FZpzJPhwIgQzneNWm8txjrjjvTVgtjKbFXt6jBW463BO62OrlrjZQqlwQIlv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKN5%2FtA7nABo4J52%2FCrrA07GY8SxsjnMIo13%2FBXh8cGnFtNs7UvZRCLtJ%2FA0PKJzNsA5a1HlhaJZIJJCOa8JKh7Uz9ccv9PksOCxtkyRA57Se4WEbEnbX4UOIjhegTv%2BjAAZejuxOBHw7usljyeqL271KJD2jOs1%2FoJqzCCxrQFqeAi44ZG%2B2vHLTIVqEp9dsXv3WtPHhvvarP46xrzx%2Bm6I1O80U4n5nazmK1E2%2B6HLJtQbi30jror6FnYyKIJjlhKf8b66SIRIuZFicxo1VRWs%2BD%2FsVTtgPUK7yNSCrWmNJ%2BHEQTkoZZXEcIcDtM63w%2B%2F5e%2BLKBfVa8k%2FX07icdnPxMncnbcJDO8X1Oao56Pw9rjeH1r7pMHFvDPjNjcuqhIDqJ0%2FhJ7OYTRQpOmPHF%2BNN%2F0zcfHOqdwcTnxmyEl2tboUmtIIsiMSpg%2Ft%2BIyZQuH8lNS8TovU4PqjRCk2NENd99SHtQpaKKrAm0RhqctRItHtXbVs9PPoFti6A%2B3Yu3L3eOHaXUJ6xKc36P656o8oMCjg41cCAHcfHFs6izeWuLc8%2BsFfo1nzsGQ8HbKmh040DPpLFocS4%2FkNj0Ph%2B3DKz%2B9ftIB6Kkg4U7pNdDZ8MCHNmD%2FlF71x%2BhF4z0m3Skmvql5KCNnKUww8%2BMg48FVa7f6bBw994bVOIMKPYwNkGOpYBsITyWSb18YovQtVmI84toNyk1kfrxZMbte7%2BkVwtFppfWgA%2B7AcfpDK5wRH94sHC74yp8BygFcT8hSfAhJOWSf6gz0Vo4m0AXoDUbXoJ95oHMvV51ycDBUWWz4xvVAHM1Uvc33HsQgqNzVyFDUpZXHP9KWb%2Bb5BfevTRdultX33KtVEOpry%2B6Nzl%2F72oN9QygODAvtIj&X-Amz-Signature=c4b1765028ad21e49ca7cde8b7608c6872387a3af0d5d39bab06a36fda31f98e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b46aa35421d760fa&x-notion-source=api)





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







