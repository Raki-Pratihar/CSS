# 0. Introduction To CSS

## `1` **How Website Works**

### 1️⃣ Client vs Server

`Client:` A client is a device, application, or web browser that sends requests to a server to access data or services.

`Server:` A server is a computer or software system that receives requests from clients, processes those requests, and sends back the required data or services over a network. 

### 2️⃣ Interaction of client and server 
1. We go to Chrome to search todays temperature.
2. Here Google Chrome is client.
3. When we search today's temperature the client makes a request.
4. After that the client send the request to the backend server by an API.
5. Then the API handed the request to the server.
6. The backend server verify the user and search users request in database (temperature).
7. After that the server send the respond data (temperature) to the client by API.
8. When the client receives respond data it displays it on the website for the user.

### 3️⃣ Building blocks of websites
`i. HTML` Provides the structure and content of a webpage.
`ii. CSS` Styles and designs the appearance of the webpage.
`iii. JavaScript` Adds interactivity and dynamic behavior to the webpage. 

## `2` **What is CSS**
**Cascading Style Sheets** known as CSS is a stylesheet language used to describe the look and presentation of document written in HTML or XML. It define how elements are displayed on a web page.

### Code example of CSS
```css
h1{
    color: red;
    font-size: 32px;
}
```

## `3` **Creators & maintenance of CSS**
* CSS was created by a group of individual known as the **World Wide Web Consortium** (W3C).
* Primary contributors include **Hakon Wium Lie** and **Bert Bos**.
* CSS standards and specifications are maintained by the W3C.
* A community of web developers, designers, and browser vendors also 
contribute to its evolution.
* Regular updates and new versions ensure CSS remains relevant and 
adaptable to changing web design needs.

## `4` **CSS history (version)**

```
            ├── CSS1(1996)
            │    Limited properties & selectors
            │
CSS ────────├──CSS2(1998)
            │    CSS 1 was released and work on CSS 3 began
            │
            └──CSS2.1(2011)    
                CSS 2.1 was released , which fixed the errors found in css 2            
```