# Lesson 9. Web Development Basics: Internet, IP, DNS, HTTP

## Summary

Understanding the fundamental technologies that power the web is essential for any developer. The Internet, IP addresses, DNS, and HTTP form the backbone of modern web communication, enabling billions of devices worldwide to connect and exchange information seamlessly. This comprehensive guide covers these core technologies that make the web possible, from the physical infrastructure that connects continents to the protocols that govern data transmission.

### Plan

* Introduction
* Internet - Global network, packet switching, TCP/IP, infrastructure
* IP Addresses - IPv4 vs IPv6, public vs private, routing
* DNS - Domain name resolution, hierarchy, resolution process
* HTTP - Protocol methods, status codes, request/response structure
* Common Beginner Mistakes / Misconceptions
* Summary
* Practical Exercises
* Self-check Quiz (Quiz 9: Internet, IP, DNS and HTTP)

## Introduction

Understanding the fundamental technologies that power the web is essential for any developer. The Internet, IP addresses, DNS, and HTTP form the backbone of modern web communication, enabling billions of devices worldwide to connect and exchange information seamlessly. This comprehensive guide covers these core technologies that make the web possible, from the physical infrastructure that connects continents to the protocols that govern data transmission.

> **In simple words:** The Internet is like a giant postal system. Every device has an address (**IP address**), like a house address. **DNS** is the phone book that turns a name you can remember (`google.com`) into that address. **HTTP** is the language you use once you get there — like ordering at a restaurant: you (the client) place an order (a *request*), and the kitchen (the server) brings back a dish (a *response*) with a note saying how it went (a *status code*, e.g. `200 OK` or `404 Not Found`).

## Internet - Global network, packet switching, TCP/IP, infrastructure

### What is the Internet?

The Internet is a global network of interconnected computers that enables worldwide communication and information sharing by connecting millions of devices through a complex infrastructure of cables, routers, and data centers. This vast network has revolutionized how we communicate, work, and access information.

**Key Characteristics:**

* **Global network of interconnected computers** spans across continents and countries, creating a worldwide web of connected devices
* **Packet switching for data transmission** breaks data into small packets that travel independently and are reassembled at their destination
* **TCP/IP protocol suite as foundation** provides the standardized rules and procedures for all Internet communication
* **Physical infrastructure** includes undersea cables, routers, data centers, and satellite connections that form the backbone of the Internet
* **Enables worldwide communication** allowing instant information exchange between any two points on the planet

The Internet has grown from a small research network to become the most important communication infrastructure in human history, connecting billions of people and devices worldwide.

### Packet Switching

Data travels across networks using packet switching technology, which breaks information into small, manageable pieces that can be transmitted efficiently. Instead of sending entire messages at once, data is broken into small packets that travel independently and are reassembled at the destination.

**Key Benefits:**

* **Data broken into small packets** allows efficient transmission of large files by dividing them into manageable pieces
* **Packets travel independently** enabling different parts of a message to take different routes to reach the destination
* **Reassembled at destination** ensures that packets are put back together in the correct order to recreate the original message (this ordering is done by TCP on the receiving computer — packets may arrive out of order)
* **More efficient than circuit switching** allows multiple communications to share the same network infrastructure simultaneously
* **Enables multiple simultaneous connections** supporting millions of users and applications at the same time

Packet switching is what makes the Internet scalable and efficient, allowing it to handle the massive amount of data transmitted every second.

### TCP/IP Protocol Suite

TCP/IP is the foundation of Internet communication, consisting of multiple layers that work together to ensure reliable data transmission across networks. This protocol suite (a *protocol* is simply an agreed set of rules for communication) provides the standardized rules that all Internet-connected devices must follow.

**Key Components:**

* **Transmission Control Protocol (TCP)** ensures reliable, ordered delivery of data between applications. Before sending data it opens a *connection* (the "three-way handshake": SYN $\rightarrow$ SYN-ACK $\rightarrow$ ACK)
* **User Datagram Protocol (UDP)** is TCP's lightweight alternative: no connection, no delivery or order guarantees, but lower overhead. Used where speed matters more than perfection — DNS lookups, video calls, online games, and HTTP/3 (via QUIC)
* **Internet Protocol (IP)** handles addressing and routing of packets across networks (it does *not* guarantee delivery by itself)
* **Ports** identify a specific application on a device (e.g. 80 for HTTP, 443 for HTTPS, 53 for DNS): IP address = the building, port = the apartment number
* **Layered architecture** separates concerns into different protocol layers (link $\rightarrow$ internet/IP $\rightarrow$ transport/TCP or UDP $\rightarrow$ application/HTTP, DNS...), each handling specific aspects of communication
* **Reliable data delivery (TCP)** — lost or damaged packets are detected (using checksums and acknowledgements) and sent again (*retransmitted*)

TCP/IP is what makes the Internet work reliably, ensuring that your emails, web pages, and video calls reach their intended destinations correctly.

### Internet Infrastructure

The Internet relies on physical infrastructure to function, consisting of various components that work together to enable global connectivity. Understanding the physical components helps explain how data travels across the globe in milliseconds.

**Key Components:**

* **Undersea cables for international connections** provide high-speed data transmission between continents through fiber optic cables laid on ocean floors
* **Routers for directing traffic** act as traffic directors, determining the best path for data packets to reach their destinations
* **Data centers for hosting content** house servers that store websites, applications, and other digital content
* **Internet Service Providers (ISPs)** provide the connection between end users and the Internet backbone
* **Content Delivery Networks (CDNs)** cache content at multiple locations worldwide to reduce latency and improve performance

This physical infrastructure spans the entire globe, creating a robust and resilient network that can handle massive amounts of data traffic.

### Bandwidth and Latency

Network performance is measured by bandwidth and latency, which are crucial concepts for understanding why some connections are faster than others and how to optimize network performance.

**Key Metrics:**

* **Bandwidth** represents the data transfer rate, measured in bits per second, determining how much data can be transmitted at once
* **Latency** measures the time for data to travel from source to destination (usually in milliseconds; "ping" / RTT — round-trip time — is there and back), affecting responsiveness and user experience
* **Reliability** refers to the consistency of connection quality and the ability to maintain stable data transmission
* **Factors affecting performance** include distance, network congestion, hardware quality, and connection type
* **Optimization techniques** include compression, caching, CDN usage, and protocol improvements

Understanding these metrics helps developers optimize their applications for better performance and user experience.

## IP Addresses - IPv4 vs IPv6, public vs private, routing

### What is an IP Address?

An IP address is a numeric identifier for a device (more precisely, a network interface) on a network that allows it to send and receive data. Within one network every address must be unique. On the public Internet, however, many devices often share one public IP address: your laptop and phone at home usually have *private* addresses and reach the Internet through your router's single public address (see NAT below).

**Key Characteristics:**

* **Unique identifier within a network** ensures that each device can be distinguished from all others on that network
* **Required for network communication** as it serves as the destination address for all data packets
* **Two main versions** include IPv4 and IPv6, with IPv6 being the newer version with a vastly larger address space
* **Assigned automatically in most cases**: public addresses come from your Internet Service Provider (ISP); private addresses inside your home/office network are usually handed out by the router via DHCP
* **Can be static or dynamic** with static addresses remaining constant and dynamic addresses changing periodically

IP addresses are the foundation of Internet communication, enabling the routing of data packets to their correct destinations.

### IPv4 vs IPv6

IPv4 and IPv6 are different versions of the Internet Protocol, with IPv6 created to address the limitations of IPv4, particularly the limited number of available addresses.

**IPv4 Characteristics:**

* **32-bit addresses** provide approximately 4.3 billion possible unique addresses
* **Format** uses four numbers from 0 to 255 separated by dots (e.g., 192.168.1.1)
* **Widely supported** and currently the most commonly used version
* **Address exhaustion** has become a significant problem due to the limited number of available addresses

**IPv6 Characteristics:**

* **128-bit addresses** provide approximately 340 undecillion possible unique addresses
* **Format** uses eight groups of hexadecimal numbers separated by colons; `::` replaces one run of zero groups (e.g., 2001:0db8:85a3::8a2e:0370:7334)
* **No need for NAT** because there are enough addresses for every device; simpler packet headers help routing efficiency. (IPv6 is *not* automatically encrypted — security comes from protocols like TLS/HTTPS, just as with IPv4)
* **Growing adoption** — today it is used alongside IPv4 ("dual stack"), and a large share of Internet traffic already goes over IPv6
* **Future-proof** design that will support Internet growth for decades to come

```bash
IPv4 Examples:
192.168.1.1
10.0.0.1
172.16.0.1
8.8.8.8 (Google DNS)
127.0.0.1 (localhost — "this computer")

IPv6 Examples:
2001:0db8:85a3::8a2e:0370:7334
2001:4860:4860::8888 (Google DNS)
::1 (localhost)
```

### Public vs Private IP Addresses

IP addresses are categorized as public or private, with this distinction being important for network security and routing.

**Public IP Addresses:**

* **Visible on the Internet** and can be reached from anywhere in the world
* **Globally unique** with no two devices having the same public IP address
* **Assigned by ISPs** and registered with regional Internet registries
* **Examples** include 8.8.8.8 (Google DNS) and 1.1.1.1 (Cloudflare DNS)

**Private IP Addresses:**

* **Used within local networks** and not directly accessible from the Internet
* **Reusable** across different private networks without conflict
* **NAT (Network Address Translation)** — your router translates between private addresses and its one public address, so many devices can share it
* **Ranges** include 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16 (the `/8`, `/12`, `/16` "CIDR" suffix says how many leading bits are fixed: 192.168.0.0/16 = everything from 192.168.0.0 to 192.168.255.255)

```bash
Public IP Addresses:
8.8.8.8 (Google DNS)
1.1.1.1 (Cloudflare DNS)
142.250.191.14 (one of google.com's many addresses — they change over time)

Private IP Addresses:
192.168.1.1 (home router)
10.0.0.1 (corporate network)
172.16.0.1 (enterprise network)
```

### IP Routing

IP routing determines how packets find their destination by using routing tables to determine the best path for data packets to reach their destination.

**Key Concepts:**

* **Routers maintain routing tables** that contain information about network paths and destinations
* **Best path selection** algorithms choose the most efficient route based on factors like distance and congestion
* **Hop-by-hop forwarding** means each router makes independent decisions about where to send packets next
* **Dynamic routing protocols** automatically update routing tables based on network conditions
* **Error handling and redirection** ensure packets can find alternative routes when primary paths fail

Routing is what makes the Internet resilient and efficient, allowing data to find the best path even when parts of the network are unavailable.

## DNS - Domain name resolution, hierarchy, resolution process

### What is DNS?

DNS (Domain Name System) translates domain names to IP addresses, making the Internet user-friendly by allowing us to use memorable names instead of numerical IP addresses.

**Key Functions:**

* **Translates domain names to IP addresses** converts human-readable names like "google.com" into numerical IP addresses
* **Hierarchical naming system** organizes domain names in a tree-like structure for efficient management
* **Distributed database** spreads DNS information across thousands of servers worldwide
* **Caching for performance** stores frequently accessed information to reduce lookup times
* **Essential for web browsing** as it enables users to access websites using memorable names

DNS is what makes the Internet user-friendly, allowing people to remember website names instead of long numerical addresses.

### DNS Hierarchy

DNS uses a hierarchical structure for organizing domain names, with each level of the hierarchy serving a specific purpose in the naming system.

**Hierarchy Levels:**

* **Root domain** represented by "." is the top level of the DNS hierarchy (the full name is really `www.google.com.` — the trailing dot is usually hidden)
* **Top-level domains (TLD)** like .com, .org, .net (generic) or .de, .pl, .uk (country codes)
* **Second-level domains** like google, microsoft, amazon are the main part of domain names
* **Subdomains** like www, mail, api provide additional organization within domains
* **Right-to-left resolution** means DNS resolution starts from the rightmost part of the domain name

```bash
Domain Hierarchy Example:
www.google.com.
│   │      │  │
│   │      │  └── Root (.)
│   │      └───── TLD (.com)
│   └──────────── Second-level (google)
└──────────────── Subdomain (www)

Resolution Process (simplified):
1. Browser / OS checks its local cache (and the hosts file)
2. If not found, asks a recursive resolver (your ISP's, or a public one like 8.8.8.8 / 1.1.1.1)
3. The resolver checks its own cache; if not found it asks:
   a. a root server     -> "ask the .com TLD servers"
   b. a .com TLD server -> "ask google.com's authoritative servers"
   c. the authoritative server -> "www.google.com is 142.250.191.14"
4. The resolver returns the IP address to you and caches it for the record's TTL
```

### DNS Resolution Process

DNS resolution involves multiple steps to find the correct IP address, with the process designed to be efficient and reliable through caching at multiple levels.

**Resolution Steps:**

* **Client queries local DNS server** starts the resolution process by asking the configured DNS resolver
* **Recursive vs iterative queries** — your computer sends one *recursive* query ("find the answer for me"); the resolver then makes *iterative* queries to root, TLD and authoritative servers, each of which only points to the next step
* **Caching at multiple levels** (browser, OS, resolver) stores results to improve performance and reduce server load
* **Time-to-live (TTL) values** control how long DNS records are cached (in seconds) — this is why DNS changes can take time to "propagate"
* **Transport** — DNS queries normally use UDP port 53 (TCP for large responses); modern browsers can also use encrypted DNS (DNS over HTTPS)
* **Error handling and fallbacks** ensure resolution continues even when some servers are unavailable

**Common DNS Record Types:**

* **A** — maps a name to an IPv4 address (e.g. `example.com -> 203.0.113.10`)
* **AAAA** — maps a name to an IPv6 address
* **CNAME** — an alias pointing to another name (`www.example.com -> example.com`)
* **MX** — mail servers for the domain
* **TXT** — arbitrary text (domain verification, email security settings like SPF)
* **NS** — which servers are authoritative for the domain

```bash
# Try it yourself (Windows, macOS, Linux)
nslookup google.com

# macOS / Linux: ask for a specific record type
dig google.com A +short
dig google.com AAAA +short
dig gmail.com MX +short
```

The DNS resolution process is designed to be fast and reliable, with multiple layers of caching and redundancy to ensure consistent performance.

## HTTP - Protocol methods, status codes, request/response structure

### What is HTTP?

HTTP (HyperText Transfer Protocol) is the application-layer protocol for web communication that defines how web browsers and servers communicate, enabling the transfer of web pages and other resources.

**Key Characteristics:**

* **Application-layer protocol** operates at the highest level of the network protocol stack
* **Client-server communication** enables browsers to request resources from web servers
* **Request-response model** follows a simple pattern where clients send requests and servers send responses
* **Stateless protocol** treats each request independently without remembering previous interactions
* **Runs on top of TCP** (HTTP/1.1, HTTP/2) or QUIC over UDP (HTTP/3); default ports are 80 for `http://` and 443 for `https://` (HTTPS = HTTP encrypted with TLS, see Lesson 11)
* **Foundation of web browsing** as it's the primary protocol used for accessing websites

HTTP is what makes the web work, providing the standardized way for browsers and servers to communicate.

### HTTP Methods

HTTP defines different methods for different types of operations, with each method having a specific purpose and indicating the intended action for the requested resource.

**Common HTTP Methods:**

* **GET** retrieves data from the server without modifying it
* **POST** submits data to the server for processing (often: create a new resource)
* **PUT** replaces a resource completely with the data sent (or creates it at that URL)
* **DELETE** removes a resource from the server
* **PATCH** performs partial updates to a resource
* **HEAD** retrieves only the headers of a response
* **OPTIONS** returns information about available methods for a resource (browsers also send it automatically as a CORS "preflight" before some cross-origin requests)

**Two important properties:**

* **Safe** methods don't change anything on the server: GET, HEAD, OPTIONS
* **Idempotent** methods give the same end result whether you send them once or ten times: GET, HEAD, OPTIONS, PUT, DELETE. **POST is not idempotent** (sending it twice may create two orders), and **PATCH is not necessarily idempotent** (e.g. "increase counter by 1")

```bash
HTTP Methods Examples:

GET /users
- Retrieve list of users

POST /users
- Create a new user

PUT /users/123
- Update user with ID 123

DELETE /users/123
- Delete user with ID 123

PATCH /users/123
- Partially update user 123

HEAD /users
- Get user list headers only

OPTIONS /users
- Get available operations
```

### HTTP Status Codes

HTTP status codes indicate the result of a request, helping diagnose problems and understand server responses.

**Status Code Categories:**

* **1xx: Informational responses** indicate that the request was received and is being processed
* **2xx: Success responses** indicate that the request was successfully received, understood, and accepted
* **3xx: Redirection responses** indicate that further action needs to be taken to complete the request
* **4xx: Client error responses** indicate that the request contains bad syntax or cannot be fulfilled
* **5xx: Server error responses** indicate that the server failed to fulfill a valid request

```bash
Common HTTP Status Codes:

200 OK - Request successful
201 Created - Resource created
204 No Content - Success, but nothing to return (e.g. after DELETE)
301 Moved Permanently - URL changed for good (browsers/search engines remember it)
302 Found - Temporary redirect
304 Not Modified - Your cached copy is still valid (no body sent)
307 / 308 - Temporary / permanent redirect that keeps the same method and body
400 Bad Request - Invalid request
401 Unauthorized - Not authenticated: "who are you?" (log in / send a valid token)
403 Forbidden - Authenticated, but not allowed: "I know who you are, but no"
404 Not Found - Resource not found
409 Conflict - Request conflicts with current state (e.g. email already registered)
429 Too Many Requests - Rate limit exceeded
500 Internal Server Error - Unexpected error in the server code
502 Bad Gateway - A proxy/gateway got an invalid response from the server behind it
503 Service Unavailable - Server temporarily unavailable (overloaded or under maintenance)
```

### HTTP Request/Response Structure

HTTP messages have a specific structure with headers and body, making it easy to understand and debug web communication.

**Request Structure:**

* **Request line** contains the method, URL, and HTTP version
* **Headers** provide metadata about the request (key-value pairs like `Host`, `Accept`, `Authorization`)
* **Empty line** separates headers from the body
* **Body** contains the actual data being sent (usually for POST, PUT, PATCH requests; GET requests normally have no body)

**Response Structure:**

* **Status line** contains the HTTP version, status code, and reason phrase
* **Headers** provide metadata about the response
* **Body** contains the actual data being returned

```bash
HTTP Request:
GET /users HTTP/1.1
Host: api.example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer token123

HTTP Response:
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 81
Cache-Control: no-cache

{
  "users": [
    {"id": 1, "name": "John"},
    {"id": 2, "name": "Jane"}
  ]
}
```

### HTTP/1.1 vs HTTP/2

HTTP/2 introduced significant improvements over HTTP/1.1, providing better performance and efficiency for modern web applications.

**HTTP/1.1 Characteristics:**

* **Persistent connections (keep-alive)** let one TCP connection be reused for many requests, but only **one request at a time** per connection — the next request waits for the previous response ("head-of-line blocking"), so browsers open several ($\approx 6$) parallel connections per site
* **Text-based protocol** uses human-readable text for communication
* **No header compression** sends full headers with each request
* **No multiplexing** — you can't interleave several requests/responses on one connection

**HTTP/2 Improvements:**

* **Multiplexed requests** allow many requests and responses in parallel over a single TCP connection
* **Binary protocol** uses binary format for more efficient communication
* **Header compression (HPACK)** reduces overhead by compressing headers
* **Server push** was part of the spec but has been removed from major browsers and is considered obsolete — don't rely on it
* **Better performance and efficiency** significantly improves loading times and reduces bandwidth usage

**HTTP/3 (the newest version):**

* **Runs over QUIC, which uses UDP** instead of TCP; QUIC itself handles reliability and has TLS 1.3 encryption built in
* **Faster connection setup** and no TCP-level head-of-line blocking (one lost packet doesn't stall all other streams)
* **Supported by all major browsers** and many large sites/CDNs; the browser falls back to HTTP/2 or HTTP/1.1 automatically when needed
* **Same meaning for developers** — methods, status codes and headers are identical in all versions; only the "wire format" differs

### RESTful API Principles

REST (Representational State Transfer) defines principles for web services, providing guidelines for creating scalable and maintainable web APIs.

**REST Principles:**

* **Resource-based URLs** use nouns to represent resources rather than actions
* **HTTP methods for operations** leverage standard HTTP methods for different actions
* **Stateless communication** doesn't store client state between requests
* **Uniform interface** provides consistent API design across all resources
* **Client-server architecture** separates concerns between client and server
* **Layered system** allows for hierarchical layers of services

```bash
RESTful API Examples:

GET /api/users          - Get all users
GET /api/users/123      - Get user 123
POST /api/users         - Create new user
PUT /api/users/123      - Replace user 123
PATCH /api/users/123    - Partially update user 123
DELETE /api/users/123   - Delete user 123

Avoid "verbs in URLs" like: POST /api/createUser, GET /api/deleteUser?id=123

REST Constraints:
- Stateless: No client context stored
- Cacheable: Responses can be cached
- Uniform Interface: Consistent API design
- Client-Server: Separation of concerns
- Layered System: Hierarchical layers
```

## Common Beginner Mistakes / Misconceptions

* **"The Internet and the Web are the same thing."** The Internet is the network; the Web (websites over HTTP) is just one service running on it — email, video calls and games use it too.
* **"Every device has its own unique public IP."** Most home devices have private IPs (192.168.x.x) and share one public IP via NAT. `127.0.0.1` / `localhost` always means "this same computer".
* **"DNS loads the website."** DNS only turns a name into an IP address. The page itself is then fetched over HTTP(S).
* **"401 and 403 are the same."** 401 = we don't know who you are (not authenticated); 403 = we know who you are, but you're not allowed.
* **"POST and PUT are interchangeable."** PUT is idempotent (repeating it gives the same result); POST is not — repeating it may create duplicates.
* **"Status code 200 means everything is fine."** Some APIs return 200 with an error inside the body; always check both the status and the response content when debugging.

## Summary

Understanding Internet fundamentals is essential for web development, as these technologies form the foundation of all web communication and enable the modern web to function effectively.

**Key Concepts:**

* **Internet** provides global network infrastructure that connects billions of devices worldwide
* **IP addresses** identify devices uniquely and enable routing of data packets across networks
* **DNS** makes addresses user-friendly by translating domain names to IP addresses
* **HTTP** enables web communication through standardized request-response protocols

**Key Takeaways:**

* **Internet connects devices worldwide** through a complex infrastructure of cables, routers, and data centers
* **IP addresses identify devices uniquely** and enable precise routing of data packets
* **DNS makes addresses user-friendly** by allowing memorable domain names instead of numerical addresses
* **HTTP enables web communication** through standardized protocols that all browsers and servers understand
* **These technologies work together seamlessly** to create the modern web experience

## Practical Exercises

### Exercise 1: Create a Simple HTML Page

Build your first web page using basic HTML structure.

**Task:** Create a simple HTML page that demonstrates basic web development concepts including structure, content, and styling.

**Steps:**

1. Create an HTML file with proper structure
2. Add basic content (headings, paragraphs, links)
3. Include some basic styling
4. Test the page in a browser (double-click the file, or drag it into a browser window)

**Input Example:**

Create a new folder (e.g. `web-basics`) and inside it a file called `index.html` with the following content (use any code editor, e.g. VS Code):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Web Page</title>
    <style>
      body { font-family: Arial, sans-serif; margin: 40px; }
      h1 { color: #333; }
      .highlight { background-color: yellow; }
    </style>
  </head>
  <body>
    <h1>Welcome to My Website</h1>
    <p>This is my first web page!</p>
    <p class="highlight">This text is highlighted.</p>
    <a href="https://www.google.com">Visit Google</a>
  </body>
</html>
```

**Expected Output:**

* A browser tab titled "My First Web Page"
* A heading "Welcome to My Website"
* Two paragraphs of text, the second one with a yellow background
* A clickable link to Google

**Solution:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Web Page</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            line-height: 1.6;
        }
        h1 {
            color: #333;
            border-bottom: 2px solid #333;
            padding-bottom: 10px;
        }
        .highlight {
            background-color: yellow;
            padding: 5px;
            border-radius: 3px;
        }
        a {
            color: #0066cc;
            text-decoration: none;
        }
        a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is my first web page! I'm learning about HTML structure and basic styling.</p>
    <p class="highlight">This text is highlighted to show CSS styling in action.</p>
    <a href="https://www.google.com">Visit Google</a>
</body>
</html>
```

**What you should see:**

* Clean, well-structured HTML page
* Proper document structure with DOCTYPE, html, head, and body
* Basic CSS styling applied
* Working link to Google
* Responsive design with viewport meta tag

### Exercise 2: Add Interactive JavaScript

Make your web page interactive with JavaScript.

**Task:** Add JavaScript functionality to your HTML page to create interactive elements.

**Steps:**

1. Add a button to your HTML page
2. Write JavaScript to handle button clicks
3. Add form elements for user input
4. Display dynamic content

**Input Example:**

Create a file `interactive.html` in the same folder with this content (or replace the content of `index.html`):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Interactive Web Page</title>
    <style>
      body { font-family: Arial, sans-serif; margin: 40px; }
      button { padding: 10px 20px; margin: 10px; }
      input { padding: 8px; margin: 5px; }
      #output { margin-top: 20px; padding: 10px; background-color: #f0f0f0; }
    </style>
  </head>
  <body>
    <h1>Interactive Web Page</h1>
    <button onclick="showAlert()">Click Me!</button><br />
    <input
      type="text"
      id="nameInput"
      placeholder="Enter your name"
    />
    <button onclick="greetUser()">Greet Me</button>
    <div id="output"></div>

    <script>
      function showAlert() {
          alert('Hello from JavaScript!');
      }

      function greetUser() {
          const name = document.getElementById('nameInput').value;
          const output = document.getElementById('output');
          if (name) {
              output.innerHTML = `<p>Hello, ${name}! Welcome to my website.</p>`;
          } else {
              output.innerHTML = '<p>Please enter your name first.</p>';
          }
      }
    </script>
  </body>
</html>
```

**Expected Output:**

* A button that shows an alert when clicked
* An input field for entering a name
* A button that greets the user with their name
* Dynamic content displayed in the output div

**Solution:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Interactive Web Page</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            line-height: 1.6;
        }
        button {
            padding: 10px 20px;
            margin: 10px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background-color: #0056b3;
        }
        input {
            padding: 8px;
            margin: 5px;
            border: 1px solid #ccc;
            border-radius: 3px;
        }
        #output {
            margin-top: 20px;
            padding: 15px;
            background-color: #f0f0f0;
            border-radius: 5px;
            border-left: 4px solid #007bff;
        }
    </style>
</head>
<body>
    <h1>Interactive Web Page</h1>
    <p>This page demonstrates basic JavaScript functionality.</p>

    <button onclick="showAlert()">Click Me!</button><br><br>

    <input type="text" id="nameInput" placeholder="Enter your name">
    <button onclick="greetUser()">Greet Me</button>

    <div id="output"></div>

    <script>
        function showAlert() {
            alert('Hello from JavaScript! This is an interactive web page.');
        }

        function greetUser() {
            const name = document.getElementById('nameInput').value;
            const output = document.getElementById('output');

            if (name.trim()) {
                output.innerHTML = `<p>Hello, <strong>${name}</strong>! Welcome to my website.</p>`;
            } else {
                output.innerHTML = '<p style="color: red;">Please enter your name first.</p>';
            }
        }

        // Add some additional interactivity
        document.getElementById('nameInput').addEventListener('keypress', function(event) {
            if (event.key === 'Enter') {
                greetUser();
            }
        });
    </script>
</body>
</html>
```

**What you should see:**

* Interactive button that shows an alert
* Input field that accepts user name
* Greeting functionality with validation
* Enter key support for the input field
* Styled and responsive design

### Exercise 3: Test HTTP Requests

Learn how web browsers communicate with servers using HTTP.

**Task:** Serve your HTML page with a tiny local web server, then use browser developer tools and `curl` to inspect real HTTP requests and responses.

**Steps:**

1. Start a local web server in the folder with your HTML files
2. Open the page in a browser via `http://localhost:8080`
3. Open developer tools (F12) and go to the Network tab
4. Reload the page and observe HTTP requests
5. Repeat the request from the terminal with `curl`, and look up a domain with `nslookup`

**Input Example:**

1. In a terminal, go to your folder and run (Node.js must be installed; `npx` downloads the tool the first time):

```bash
npx http-server -p 8080 -c-1
# -p 8080  -> listen on port 8080
# -c-1     -> disable caching, so every reload makes a fresh request
```

2. Open `http://localhost:8080/index.html` in your browser
3. Press F12, click the "Network" tab, reload the page (Ctrl+R / Cmd+R or F5)
4. Click on the `index.html` request in the list
5. In a second terminal window run:

```bash
curl -i http://localhost:8080/index.html    # -i = also show response headers
curl -I https://example.com                 # -I = HEAD request, headers only
nslookup example.com                        # DNS: which IP address is behind the name?
```

**Expected Output:**

* Network tab showing an HTTP GET request for `index.html` with status 200
* Request details including method, status, request and response headers
* Response data (the "Response"/"Preview" tab) and timing information
* `curl -i` printing the status line, headers and then the HTML body
* `nslookup` printing one or more IP addresses for `example.com`

**Solution — Step-by-step instructions:**

1. **Start the server:**
   * Open a terminal in the folder containing `index.html` and run `npx http-server -p 8080 -c-1` (answer `y` if npx asks to install the package)
   * The terminal prints something like `Available on: http://127.0.0.1:8080` — leave it running (stop later with Ctrl+C)
2. **Open the page and Developer Tools:**
   * Go to `http://localhost:8080/index.html`
   * Press F12 (or Ctrl+Shift+I on Windows/Linux, Cmd+Option+I on macOS), or right-click the page and select "Inspect"
3. **Navigate to Network tab:**
   * Click on the "Network" tab in the developer tools
   * Make sure it's recording (the record button is red)
4. **Reload the page:**
   * Press Ctrl+R (or F5) to reload the page
   * Watch the requests appear in the Network tab
5. **Inspect a request:**
   * Click on the `index.html` request
   * Look at the request details in the "Headers" tab:
     * **Request URL:** `http://localhost:8080/index.html`
     * **Request Method:** GET
     * **Status Code:** 200 OK
     * **Response Headers:** e.g. `content-type: text/html; charset=UTF-8`, `content-length`
     * **Request Headers:** e.g. `Host: localhost:8080`, `User-Agent` (your browser), `Accept`
     * **Timing tab:** how long the request took
6. **Test different scenarios:**
   * Try clicking the "Click Me!" button (open `interactive.html` from Exercise 2)
   * Enter text in the input field
   * Open a page that doesn't exist, e.g. `http://localhost:8080/nope.html` $\rightarrow$ status **404**
7. **Observations & Key Takeaways:**
   * HTTP GET request for your HTML file with status code 200 (success)
   * Request headers showing browser information (`User-Agent`)
   * Response headers showing information about the content (`content-type`, `content-length`)
   * Possibly a `favicon.ico` request with status 404 — the browser asks for a tab icon automatically; it's harmless
   * No additional requests when clicking buttons (since that JavaScript runs entirely in the browser)
   * HTTP requests are made automatically when loading resources
   * Each *external* file (`<link href="style.css">`, `<script src="app.js">`, images) generates a separate request; CSS/JS written inside the HTML file does not
   * Status codes indicate success (200) or errors (404, 500)
   * Headers contain important metadata about the request/response
   * If you open the file by double-clicking it (`file:///...`), there is no web server and no real HTTP — that's why we used a local server

### Exercise 4: Create a Simple Form

Build a web form to collect user input.

**Task:** Create an HTML form with different input types and basic validation.

**Steps:**

1. Create a form with various input fields
2. Add form validation
3. Handle form submission with JavaScript
4. Display form data

**Input Example:**

Create a new HTML file called `form.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Contact Form</title>
    <style>
      body { font-family: Arial, sans-serif; margin: 40px; }
      .form-group { margin-bottom: 15px; }
      label { display: block; margin-bottom: 5px; font-weight: bold; }
      input, textarea, select { width: 100%; padding: 8px; margin-bottom: 10px; }
      button { padding: 10px 20px; background-color: #007bff; color: white; border: none; }
      .error { color: red; font-size: 12px; }
    </style>
  </head>
  <body>
    <h1>Contact Form</h1>
    <form id="contactForm">
      <div class="form-group">
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required />
      </div>

      <div class="form-group">
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required />
      </div>

      <div class="form-group">
        <label for="subject">Subject:</label>
        <select id="subject" name="subject">
          <option value="">Select a subject</option>
          <option value="general">General Inquiry</option>
          <option value="support">Technical Support</option>
          <option value="feedback">Feedback</option>
        </select>
      </div>

      <div class="form-group">
        <label for="message">Message:</label>
        <textarea id="message" name="message" rows="5" required></textarea>
      </div>

      <button type="submit">Send Message</button>
    </form>

    <div id="result"></div>

    <script>
      document.getElementById('contactForm').addEventListener('submit', function(event) {
          event.preventDefault();

          const formData = new FormData(this);
          const result = document.getElementById('result');

          result.innerHTML = '<h3>Form Submitted Successfully!</h3>';
          result.innerHTML += '<p>Name: ' + formData.get('name') + '</p>';
          result.innerHTML += '<p>Email: ' + formData.get('email') + '</p>';
          result.innerHTML += '<p>Subject: ' + formData.get('subject') + '</p>';
          result.innerHTML += '<p>Message: ' + formData.get('message') + '</p>';
      });
    </script>
  </body>
</html>
```

**Expected Output:**

* A contact form with name, email, subject, and message fields
* Form validation (required fields)
* Dropdown menu for subject selection
* Submit button that processes the form
* Display of submitted form data

**Solution:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Form</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            max-width: 600px;
            line-height: 1.6;
        }
        .form-group {
            margin-bottom: 20px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #333;
        }
        input, textarea, select {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
        }
        input:focus, textarea:focus, select:focus {
            border-color: #007bff;
            outline: none;
            box-shadow: 0 0 5px rgba(0, 123, 255, 0.3);
        }
        button {
            padding: 12px 24px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }
        button:hover {
            background-color: #0056b3;
        }
        .error {
            color: red;
            font-size: 12px;
            margin-top: 5px;
        }
        #result {
            margin-top: 20px;
            padding: 15px;
            background-color: #f8f9fa;
            border-radius: 4px;
            border-left: 4px solid #28a745;
        }
    </style>
</head>
<body>
    <h1>Contact Form</h1>
    <p>Please fill out the form below to get in touch with us.</p>

    <form id="contactForm">
        <div class="form-group">
            <label for="name">Name: *</label>
            <input type="text" id="name" name="name" required>
        </div>

        <div class="form-group">
            <label for="email">Email: *</label>
            <input type="email" id="email" name="email" required>
        </div>

        <div class="form-group">
            <label for="subject">Subject: *</label>
            <select id="subject" name="subject" required>
                <option value="">Select a subject</option>
                <option value="general">General Inquiry</option>
                <option value="support">Technical Support</option>
                <option value="feedback">Feedback</option>
                <option value="other">Other</option>
            </select>
        </div>

        <div class="form-group">
            <label for="message">Message: *</label>
            <textarea id="message" name="message" rows="5" required placeholder="Please enter your message here..."></textarea>
        </div>

        <button type="submit">Send Message</button>
    </form>

    <div id="result"></div>

    <script>
        document.getElementById('contactForm').addEventListener('submit', function(event) {
            event.preventDefault();

            // Get form data
            const formData = new FormData(this);
            const result = document.getElementById('result');

            // Validate form
            const name = formData.get('name').trim();
            const email = formData.get('email').trim();
            const subject = formData.get('subject');
            const message = formData.get('message').trim();

            if (!name || !email || !subject || !message) {
                result.innerHTML = '<p style="color: red;">Please fill in all required fields.</p>';
                return;
            }

            // Display success message
            // Build the whole HTML string first: if you add an unclosed '<div>' to innerHTML,
            // the browser closes it immediately and the <p> elements end up outside it.
            let html = '<h3 style="color: #28a745;">Form Submitted Successfully!</h3>';
            html += '<div style="background: white; padding: 15px; border-radius: 4px; margin-top: 10px;">';
            html += '<p><strong>Name:</strong> ' + name + '</p>';
            html += '<p><strong>Email:</strong> ' + email + '</p>';
            html += '<p><strong>Subject:</strong> ' + subject + '</p>';
            html += '<p><strong>Message:</strong> ' + message + '</p>';
            html += '</div>';
            result.innerHTML = html;
            // Note: putting user input into innerHTML is OK for a local exercise, but in real apps
            // it allows XSS attacks (users can inject <script>/<img onerror>). Use textContent instead.

            // Reset form
            this.reset();
        });
    </script>
</body>
</html>
```

**What you should see:**

* Professional-looking contact form
* Required field validation
* Email format validation
* Dropdown for subject selection
* Textarea for message input
* Form submission handling
* Success message with form data
* Form reset after submission

### Exercise 5: Understand Web URLs and Navigation

Learn how web addresses work and practice navigation.

**Task:** Create multiple HTML pages and link them together to understand web navigation.

**Steps:**

1. Create multiple HTML pages
2. Add navigation links between pages
3. Test different types of links
4. Understand URL structure

**Input Example:**

Create a new folder (e.g. `my-site`) with three HTML files:

**index.html:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Home Page</title>
  </head>
  <body>
    <h1>Welcome to My Website</h1>
    <nav>
      <a href="about.html">About</a> | <a href="contact.html">Contact</a> |
      <a href="https://www.google.com">Google</a>
    </nav>
    <p>This is the home page of my website.</p>
  </body>
</html>
```

**about.html:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>About Us</title>
  </head>
  <body>
    <h1>About Us</h1>
    <nav>
      <a href="index.html">Home</a> | <a href="contact.html">Contact</a>
    </nav>
    <p>Learn more about our company and mission.</p>
  </body>
</html>
```

**contact.html:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Contact Us</title>
  </head>
  <body>
    <h1>Contact Us</h1>
    <nav><a href="index.html">Home</a> | <a href="about.html">About</a></nav>
    <p>Get in touch with us!</p>
  </body>
</html>
```

**Expected Output:**

* Three linked HTML pages
* Navigation between pages
* External link to Google
* Understanding of relative vs absolute URLs

**Solution:**

**index.html:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Home Page - My Website</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; line-height: 1.6; }
        nav { margin: 20px 0; padding: 10px; background-color: #f8f9fa; }
        nav a { margin: 0 10px; text-decoration: none; color: #007bff; }
        nav a:hover { text-decoration: underline; }
        .container { max-width: 800px; margin: 0 auto; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Welcome to My Website</h1>
        <nav>
            <a href="index.html">Home</a> |
            <a href="about.html">About</a> |
            <a href="contact.html">Contact</a> |
            <a href="https://www.google.com" target="_blank">Google (External)</a>
        </nav>

        <h2>Home Page</h2>
        <p>This is the home page of my website. Here you can learn about web development basics and navigation.</p>

        <h3>What you'll learn:</h3>
        <ul>
            <li>HTML structure and elements</li>
            <li>CSS styling and layout</li>
            <li>JavaScript interactivity</li>
            <li>Web navigation and URLs</li>
        </ul>
    </div>
</body>
</html>
```

**about.html:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Us - My Website</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; line-height: 1.6; }
        nav { margin: 20px 0; padding: 10px; background-color: #f8f9fa; }
        nav a { margin: 0 10px; text-decoration: none; color: #007bff; }
        nav a:hover { text-decoration: underline; }
        .container { max-width: 800px; margin: 0 auto; }
    </style>
</head>
<body>
    <div class="container">
        <h1>About Us</h1>
        <nav>
            <a href="index.html">Home</a> |
            <a href="about.html">About</a> |
            <a href="contact.html">Contact</a>
        </nav>

        <h2>Our Mission</h2>
        <p>We are dedicated to teaching web development fundamentals to beginners. Our goal is to make web development accessible and understandable for everyone.</p>

        <h3>What We Do</h3>
        <ul>
            <li>Teach HTML, CSS, and JavaScript basics</li>
            <li>Explain web technologies and protocols</li>
            <li>Provide hands-on exercises and examples</li>
            <li>Help students build their first websites</li>
        </ul>

        <h3>Why Learn Web Development?</h3>
        <p>Web development is a valuable skill that opens up many career opportunities. It's also a creative field where you can build amazing things that people around the world can use.</p>
    </div>
</body>
</html>
```

**contact.html:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us - My Website</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; line-height: 1.6; }
        nav { margin: 20px 0; padding: 10px; background-color: #f8f9fa; }
        nav a { margin: 0 10px; text-decoration: none; color: #007bff; }
        nav a:hover { text-decoration: underline; }
        .container { max-width: 800px; margin: 0 auto; }
        .contact-info { background-color: #f8f9fa; padding: 20px; border-radius: 5px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Contact Us</h1>
        <nav>
            <a href="index.html">Home</a> |
            <a href="about.html">About</a> |
            <a href="contact.html">Contact</a>
        </nav>

        <h2>Get in Touch</h2>
        <p>Have questions about web development? We'd love to hear from you!</p>

        <div class="contact-info">
            <h3>Contact Information</h3>
            <p><strong>Email:</strong> learn@webdev.com</p>
            <p><strong>Phone:</strong> (555) 123-4567</p>
            <p><strong>Address:</strong> 123 Web Street, Internet City, IC 12345</p>
        </div>

        <h3>Learning Resources</h3>
        <ul>
            <li><a href="https://developer.mozilla.org" target="_blank">MDN Web Docs</a></li>
            <li><a href="https://www.w3schools.com" target="_blank">W3Schools</a></li>
            <li><a href="https://www.freecodecamp.org" target="_blank">FreeCodeCamp</a></li>
        </ul>
    </div>
</body>
</html>
```

**What you should see:**

* Three interconnected HTML pages
* Consistent navigation between pages
* External links that open in new tabs
* Professional styling and layout
* Understanding of relative vs absolute URLs:
  * **Relative URLs:** `about.html`, `contact.html` (same directory)
  * **Absolute URLs:** `https://www.google.com` (external website)
* **Navigation:** Links between pages create a website structure
* **Target attribute:** `target="_blank"` opens links in new tabs
* **Consistent styling:** Same CSS across all pages

## Self-check Quiz (Quiz 9: Internet, IP, DNS and HTTP)

### 1. A video-calling app prefers low delay over guaranteed delivery; an occasional lost frame is acceptable. Which transport protocol suits it better, and why?

* [ ] IP alone, because it guarantees that every packet arrives
* [ ] TCP, because it skips the handshake and is therefore faster
* [ ] UDP, because it guarantees ordered delivery of every packet
* [ ] UDP, because it does not set up a connection or retransmit lost packets, so overhead and delay are lower

### 2. Which HTTP methods are idempotent, meaning repeating the same request has the same end result as sending it once? (Select all that apply)

* [ ] DELETE
* [ ] PUT
* [ ] A PATCH that increments a counter by 1
* [ ] GET
* [ ] POST

### 3. A logged-in user requests an admin-only endpoint. The server recognizes the user but they lack admin rights. Which status code fits best?

* [ ] 401 Unauthorized
* [ ] 404 Not Found
* [ ] 500 Internal Server Error
* [ ] 403 Forbidden

### 4. Your laptop at home shows the address 192.168.0.14, while a "what is my IP" website shows 85.10.20.30. What explains the difference?

* [ ] The website is wrong, since every device has exactly one IP address on the Internet
* [ ] DNS changed the laptop's address while the page was loading
* [ ] The laptop has a private address, and the router translates it to its single public address using NAT
* [ ] 192.168.0.14 is an IPv6 address and 85.10.20.30 is its IPv4 equivalent

### 5. A user types shop.example.com into the browser. What is the job of DNS in this scenario?

* [ ] Split the page into packets and reassemble them in the right order
* [ ] Encrypt the connection between the browser and the server
* [ ] Download the HTML of the page and pass it to the browser
* [ ] Turn the name into an IP address so the browser knows which server to connect to

### 6. You changed the A record of your domain to a new server, but some users still reach the old server for a while. Which statements are correct? (Select all that apply)

* [ ] DNS changes are pushed instantly to every computer in the world
* [ ] Caching happens at several levels, such as browser, operating system and recursive resolver
* [ ] Resolvers and browsers may still have the old answer cached until its TTL expires
* [ ] An A record maps a name to an IPv4 address
* [ ] An A record stores the mail servers of the domain

### 7. Which endpoint design follows REST conventions for removing the user with id 42?

* [ ] PUT /api/removeUser/42
* [ ] DELETE /api/users/42
* [ ] GET /api/deleteUser?id=42
* [ ] POST /api/users/delete/42