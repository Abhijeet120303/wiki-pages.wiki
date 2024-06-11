## Web Server

### Definition
A web server is a server that handles HTTP requests from clients (typically web browsers) and serves static content like HTML, CSS, JavaScript, images, and videos.

### Key Functions
<b>Static Content Serving:</b> Delivers static files to the client's browser.
<b>HTTP Request Handling:</b> Manages HTTP requests and responses.
<b>Load Balancing:</b> Distributes incoming traffic to different servers to ensure no single server is overwhelmed.
<b>Security:</b> Provides basic security features such as SSL/TLS for encrypted communication.

### Common Web Servers

<b>Apache HTTP Server:</b> An open-source and widely used web server.
<b>Nginx:</b> Known for its high performance and stability.
<b>Microsoft IIS:</b> A web server developed by Microsoft.

### Example Usage

- A user accesses a URL in their web browser.
- The web server receives the HTTP request.
- The server locates the requested static file (e.g., index.html).
- The server sends the file back to the user's browser as an HTTP response.


## Application Server

### Definition
An application server hosts and exposes business logic and dynamic content of an application. It is designed to support the development and execution of complex applications, typically web applications.

### Key Functions
<b>Business Logic Execution:</b> Manages and executes the business logic of the application.
<b>Dynamic Content Generation:</b> Generates dynamic content based on user interactions and data processing.
<b>Transaction Management:</b> Ensures the ACID properties of transactions in applications.
<b>Resource Pooling:</b> Manages resources such as database connections and thread pools efficiently.

### Common Application Servers

<b>Apache Tomcat:</b> An open-source application server for running Java applications.
<b>JBoss/WildFly:</b> A Java EE-based application server.
<b>Microsoft .NET Framework:</b> A platform for building and running applications on Windows.

### Example Usage

- A user submits a form on a web page.
- The web server forwards the request to the application server.
- The application server processes the form data, executes business logic, and interacts with databases.
- The application server generates a dynamic response (e.g., a confirmation page) and sends it back to the web server.
- The web server then delivers the response to the user's browser.


