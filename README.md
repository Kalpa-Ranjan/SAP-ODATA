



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QE5WLIGC%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T060657Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDw3mcTB9Lt%2FBpR9QqWlbmne9F%2BzceZjODIAGzHxEAoAgIhAJtwLgXrnZNaORfNJn0RCHpugzNe7IYbsbWip08UM34oKpcECIT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw2%2B%2Fq9Pt7p1oyRbUoq6wNEe8LIzqwUGwfpsWVnAHzg6lPYGvQFMuCBwVY6YtSD4xdDt%2BnNwGss%2Ft%2FhaKlHrygGKEY9gNtY0hlInnz8Yhou6vp1EmGb%2FNb3hp1CIgo3Zo2WJerZmXHedzHORSBHoxKVDxGTdqOmduN4MLoAKrJuFv6eOEss8sRKR54mkHP15ClbJgKD%2BYzRQRPyn%2BIFrAbuIOSIs4exnfHaNiYGsg3TVfBD5cF4rvjSvIjIg4b5B2HUgCZBq25duOa2lUYJaf%2FS6utHYiy9uQDm4bkdDgupqs3zXq%2FW%2B6YrjJGQ4V7TJ4GrohvlEu4qQ1CkD5rZ0COqD60M5E11H%2F9mBXFToAxMsdAJjNjVP%2BXrwbX02WzJWft%2FgDFzr3whno7TkCldBC4WzJxf0v0fdTWwff4WZpMHfzmU0PNfWkN9fXNrRCrc%2FjtCDhEvQ%2BhS684KqUR%2BXsGPO3PhbLmgvyDfmmUiJXyCzuZ2Ts0KbjbK5SW1o%2FyUw%2BAAndTxJtSYB7IfqFc0n8OsOa8dsL61H8n4EGSZWP37wlGFcxaw3oKRzrlhB9dWqdLrQ00YrX943TaxTNv5i7k03fgD6dfQuRpkQlQZf7NPPGJVb7ht1iPrH2bq44FvA7uH9I2xDHSOFxIsBB5861xPJHN4JSYUF0nFpjDy9LzZBjqVAQnopLnC0%2Btc3klnkpTkI9jpmT4ey72Dxp0AKkJWtsotdM1pB8rcGPi6IZbNK8mRB%2FjSeukV5bDq07zCVbR%2F6Pfn%2B1%2FKwd972AjdHf4CvCakY8%2FMpF0s5s9JUm9BHJIqJBP5KFWxJ9yZnJJB%2FzWxRLVoYPXehuudOmyxWR9SQHgRjIcrgJkk%2Fzy2lQ0sU%2B96qG3R5hUZ&X-Amz-Signature=b5e59c70a99420c0b9179c0b3f182e9c00e047b6709617fc3b2bf32cc67f5539&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=be5d6e911de637db&x-notion-source=api)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QE5WLIGC%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T060657Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDw3mcTB9Lt%2FBpR9QqWlbmne9F%2BzceZjODIAGzHxEAoAgIhAJtwLgXrnZNaORfNJn0RCHpugzNe7IYbsbWip08UM34oKpcECIT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw2%2B%2Fq9Pt7p1oyRbUoq6wNEe8LIzqwUGwfpsWVnAHzg6lPYGvQFMuCBwVY6YtSD4xdDt%2BnNwGss%2Ft%2FhaKlHrygGKEY9gNtY0hlInnz8Yhou6vp1EmGb%2FNb3hp1CIgo3Zo2WJerZmXHedzHORSBHoxKVDxGTdqOmduN4MLoAKrJuFv6eOEss8sRKR54mkHP15ClbJgKD%2BYzRQRPyn%2BIFrAbuIOSIs4exnfHaNiYGsg3TVfBD5cF4rvjSvIjIg4b5B2HUgCZBq25duOa2lUYJaf%2FS6utHYiy9uQDm4bkdDgupqs3zXq%2FW%2B6YrjJGQ4V7TJ4GrohvlEu4qQ1CkD5rZ0COqD60M5E11H%2F9mBXFToAxMsdAJjNjVP%2BXrwbX02WzJWft%2FgDFzr3whno7TkCldBC4WzJxf0v0fdTWwff4WZpMHfzmU0PNfWkN9fXNrRCrc%2FjtCDhEvQ%2BhS684KqUR%2BXsGPO3PhbLmgvyDfmmUiJXyCzuZ2Ts0KbjbK5SW1o%2FyUw%2BAAndTxJtSYB7IfqFc0n8OsOa8dsL61H8n4EGSZWP37wlGFcxaw3oKRzrlhB9dWqdLrQ00YrX943TaxTNv5i7k03fgD6dfQuRpkQlQZf7NPPGJVb7ht1iPrH2bq44FvA7uH9I2xDHSOFxIsBB5861xPJHN4JSYUF0nFpjDy9LzZBjqVAQnopLnC0%2Btc3klnkpTkI9jpmT4ey72Dxp0AKkJWtsotdM1pB8rcGPi6IZbNK8mRB%2FjSeukV5bDq07zCVbR%2F6Pfn%2B1%2FKwd972AjdHf4CvCakY8%2FMpF0s5s9JUm9BHJIqJBP5KFWxJ9yZnJJB%2FzWxRLVoYPXehuudOmyxWR9SQHgRjIcrgJkk%2Fzy2lQ0sU%2B96qG3R5hUZ&X-Amz-Signature=25d291b15251beb4b6f2e7e529e7caa5a2fcf9d8f4504accb1d9f746d0cd05f7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4ba5015861220a7d&x-notion-source=api)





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







