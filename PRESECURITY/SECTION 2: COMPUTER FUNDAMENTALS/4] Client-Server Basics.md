## **Task 1 – Pizza Delivery**

### **1. Client, Server & Service**

- **Service:** Pizza takeaway.
- **Client:** Alice (requests the pizza).
- **Server:** Luigi's Pizza (fulfils the order).
- **Bob:** Carries the request and response.

**Computer analogy:**

- Client = Browser
- Server = System hosting the website.
- Client initiates the request.

### **2. Request & Response**

- **Request:** Client asks the server for a resource (e.g., webpage).
- **Response:** Server sends the requested resource back.
- Incorrect requests or unavailable resources result in an error response.

<img width="1228" height="822" alt="image" src="https://github.com/user-attachments/assets/825b1fde-b267-4509-89df-ede5d681e9b1" />

### **3. Protocol**

A protocol defines the rules for communication between a client and server.

It specifies:

- Commands understood by client and server.
- Request structure.
- Syntax and format.
- Expected responses.
- Error responses for faulty requests.

### **4. Port**

- A port identifies a specific service running on a system.
- A server can run multiple services using different ports.
- Client must connect to the correct port to access a service.

**Analogy:** Different doors at Luigi's Pizza represent different ports for different services.

### **5. DNS (Domain Name System)**

- DNS translates domain names into IP addresses.
- Helps browsers locate the correct server.
- Similar to GPS converting a place name into its location.

**Example:**

`google.com → IP Address`

<img width="1732" height="372" alt="image" src="https://github.com/user-attachments/assets/5c3295a8-cbc8-461f-94c7-6e7b99ac1ac8" />

----------------------

## **Task 2 – Web Communication in Practice**

### **1. HTTP / HTTPS**

- **HTTP (Hypertext Transfer Protocol):** A protocol used for communication between a client (browser) and a web server.
- **HTTPS (HTTP Secure):** Secure version of HTTP that uses encryption to protect data during communication.
- HTTP is a **stateless protocol**, meaning every request is processed independently without automatically remembering previous requests.

**Example:** When you open a website, your browser sends a request to the server, and the server sends back the webpage.

<img width="1195" height="792" alt="image" src="https://github.com/user-attachments/assets/6e1da70b-94d8-44ed-bc04-fc56c9ac23f4" />

### **2. Statelessness & Sessions**

Although HTTP is stateless, websites use sessions to remember logged-in users.

**How it works:**

1. User logs in using credentials.
2. Server authenticates the user.
3. Server creates a Session ID.
4. Session ID is stored in a cookie or token.
5. Browser sends it with subsequent requests.

**Why?** Without sessions, users would need to log in again with every new request.

### **3. HTTP Methods**

HTTP defines 9 core methods that specify what action the client wants the server to perform.

| Method  | Explanation                               |
| ------- | ----------------------------------------- |
| GET     | Retrieves information from the server.    |
| POST    | Sends data to the server.                 |
| PUT     | Creates or replaces a resource.           |
| DELETE  | Deletes a resource.                       |
| PATCH   | Partially updates a resource.             |
| HEAD    | Retrieves response headers only.          |
| OPTIONS | Checks supported communication methods.   |
| CONNECT | Establishes a tunnel to the server.       |
| TRACE   | Performs diagnostic tracing of a request. |

### **4. GET Method**

- GET is used to retrieve a resource from a web server.
- When we enter a website URL in a browser, the browser automatically constructs and sends an HTTP GET request.
- The server processes the request and returns a response containing a status code and requested information.

**Example:**

```
GET https://tryhackme.com/index.php
```

This requests the TryHackMe homepage.

### **5. Practical – Inspecting a GET Request**

**Steps:**

1. Click **Start Lab Machine**.
2. Open Firefox from the Desktop.
3. Visit:

```
http://httpdemo.local:8080
```

4. Press `F12` or right-click and select **Inspect**.

<img width="931" height="532" alt="image" src="https://github.com/user-attachments/assets/d9a8d043-5ae3-4e26-8a7a-725f6d9e2cc4" />

5. Open the **Network** tab.
6. Reload the webpage using the browser's refresh button.
<img width="952" height="398" alt="image" src="https://github.com/user-attachments/assets/0f54f4b9-fc5f-4be0-941e-5772d01a48b8" />

8. Multiple GET requests will appear.
<img width="937" height="707" alt="image" src="https://github.com/user-attachments/assets/6ac33f8d-c7e5-4f9f-85c3-595c20324f11" />

9. Click the first request to inspect its details.

### **6. Understanding GET Request Fields**

| Field    | Explanation                             |
| -------- | --------------------------------------- |
| Scheme   | Protocol used (HTTP or HTTPS).          |
| Host     | Name of the server being contacted.     |
| Filename | Requested file or resource.             |
| Address  | IP address where the website is hosted. |
| Status   | Indicates the result of the request.    |

**Observed values in the lab: http://httpdemo.local:8080**

- Scheme: HTTP
- Host: httpdemo.local
- Filename: `/` (maps to the homepage, typically index.html)
- Address: `127.0.0.1`
- Status: `200 OK`

**What is 127.0.0.1?**

It is the loopback IP address, also called localhost. It refers to the same device on which the request is running.

**What is 200 OK?**

It is an HTTP status code indicating that the request was successful.

### **7. HTTP Response**

When a server receives a request, it sends back a response consisting of two main parts:

**1. Response Header**

- Contains metadata about the response.
- Includes information such as status code, content type and server details.

**2. Response Body**

- Contains the actual requested content.
- For a webpage, it may contain HTML code, text and other content.

**Practical – View Response Body:**

1. Select the first GET request in the Network tab.
2. Open the **Response** tab in the right-hand panel.
3. View the returned HTML content of the webpage.

**Important:** Browser → GET Request → Web Server → HTTP Response → Browser displays webpage.
<img width="1260" height="222" alt="image" src="https://github.com/user-attachments/assets/01992a20-a5bc-4300-a726-bf5f1d3e12cd" />
