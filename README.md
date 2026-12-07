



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


![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/de3257b0-99da-4a97-9108-71d731170890/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S3U5EJN4%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T120654Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCUpwy5NAfYfA7Wo05jR0nb2LZl%2ByA0QjDODs%2BzAtBBZQIhAPvT7YVJHtPMh8a61annfhDx5W1MZWO%2FYnITI%2BA%2BsBEWKogECML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igyif4X%2B9mUMY3WvqMwq3AOUXJDR3kNKCL86a%2FG8RRwzOjl5XPOuOoDLiVA2KnMGmPKbnqsyxB5%2F1tLttA3KdCMZFvst5wZ6LVRuVTi409I8QO1uOFsJOKOauXRpgI87wAJpqtqOCrCDsubp%2B17GaJUM8UXGKxlvDJkI8VOcP0aStyMb3g3L%2FRmMCU%2B5q%2F683EAnLyeIv2J54OP6GahWgTULdKLddhxUW2tBBPOnjzawBVc4qhUmtZeeiYqsjOz8I0l4vaxTUZBE4RQnzTmLdTuZAFIiEhrS2jBsJO4dqGRJhO%2BfslGWaj45O7YcFTYJf%2FM27u2AspOL3OhI15OGUznOeaAVWaAiCGewTBNcvbdraEjmdyxqeD5BjoO4QyBHubi5ayoxXaZW%2BaSPt47AHouMIl1YRmMezF%2BlTdoimPhmyQ6dGcArjz3biJsLFoFz5zrKEco6WzkfZh0ImUNOC0KlNuwbrdBvPPSKsFlyVAjkMkNa7IKR02z%2FWIVUfBGcHf5O07hXkOhh6IZFPtrNIYMyQiy8b6sU5FguhYe71kK9jv3%2F2s6%2FPOYFT1Ha6BJHNT2RUSU%2FsVH63waP%2Fsn8ryU2RIayNjnChNLbqJ8o%2FzM7upRW6bWjmNCiA50LFxtsbVs99OiyG5OqTFGfuDDQiNrYBjqkARfPa54qFhNmWJcUQiKne9HBFhhLOdjcanlmyBnsPVP17J95DTbHX1Fl%2FCCXprZut3ICdXh2WqOQ7ghX6GKWFoQ5GmuzCcBflWePCU74jq1XhjNqLKsV1tDT2QEEF0CNy8XLSUY8aG3TSurCncSOYe7BUG2WwRNg1Vz%2Bb%2B2LIVpC%2Bme0H6tTLGe4qrSpJSJ1aSeoBZ10a08GRcsg%2BORM0DcTqKcz&X-Amz-Signature=ed8d76c28f052e651aeba3ec3b6696bdd3c7c7021c9b2b836581890329b7c0a5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



Port 443: HTTPS

HTTP method: GET



![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/957548da-634d-4c7f-b0aa-dd4d7a9da4c5/dc56f68d-8daf-4b31-bc04-5bd2547ffac9/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S3U5EJN4%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T120654Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCUpwy5NAfYfA7Wo05jR0nb2LZl%2ByA0QjDODs%2BzAtBBZQIhAPvT7YVJHtPMh8a61annfhDx5W1MZWO%2FYnITI%2BA%2BsBEWKogECML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igyif4X%2B9mUMY3WvqMwq3AOUXJDR3kNKCL86a%2FG8RRwzOjl5XPOuOoDLiVA2KnMGmPKbnqsyxB5%2F1tLttA3KdCMZFvst5wZ6LVRuVTi409I8QO1uOFsJOKOauXRpgI87wAJpqtqOCrCDsubp%2B17GaJUM8UXGKxlvDJkI8VOcP0aStyMb3g3L%2FRmMCU%2B5q%2F683EAnLyeIv2J54OP6GahWgTULdKLddhxUW2tBBPOnjzawBVc4qhUmtZeeiYqsjOz8I0l4vaxTUZBE4RQnzTmLdTuZAFIiEhrS2jBsJO4dqGRJhO%2BfslGWaj45O7YcFTYJf%2FM27u2AspOL3OhI15OGUznOeaAVWaAiCGewTBNcvbdraEjmdyxqeD5BjoO4QyBHubi5ayoxXaZW%2BaSPt47AHouMIl1YRmMezF%2BlTdoimPhmyQ6dGcArjz3biJsLFoFz5zrKEco6WzkfZh0ImUNOC0KlNuwbrdBvPPSKsFlyVAjkMkNa7IKR02z%2FWIVUfBGcHf5O07hXkOhh6IZFPtrNIYMyQiy8b6sU5FguhYe71kK9jv3%2F2s6%2FPOYFT1Ha6BJHNT2RUSU%2FsVH63waP%2Fsn8ryU2RIayNjnChNLbqJ8o%2FzM7upRW6bWjmNCiA50LFxtsbVs99OiyG5OqTFGfuDDQiNrYBjqkARfPa54qFhNmWJcUQiKne9HBFhhLOdjcanlmyBnsPVP17J95DTbHX1Fl%2FCCXprZut3ICdXh2WqOQ7ghX6GKWFoQ5GmuzCcBflWePCU74jq1XhjNqLKsV1tDT2QEEF0CNy8XLSUY8aG3TSurCncSOYe7BUG2WwRNg1Vz%2Bb%2B2LIVpC%2Bme0H6tTLGe4qrSpJSJ1aSeoBZ10a08GRcsg%2BORM0DcTqKcz&X-Amz-Signature=6378e27eff19c14427f8d6e590673d647120ee2c9daf4d5251711e2ce2f0c670&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)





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







