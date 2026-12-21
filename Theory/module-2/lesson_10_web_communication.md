# Lesson 10. Web Communication: Client-Server Model, Web Socket, Cookies, Sessions, Cache

### Summary

Web communication technologies form the foundation of modern web applications, enabling everything from simple web pages to complex real-time applications. Understanding these technologies is crucial for building effective web applications that can handle user interactions, maintain state, and provide optimal performance. This comprehensive guide covers the essential communication patterns and technologies that power the modern web.

### Plan

- Introduction
- Client-Server Model - Request-response cycle, stateless HTTP
- WebSocket - Real-time communication, persistent connections
- Cookies - Client-side storage, attributes, security
- Sessions - Server-side state management, session lifecycle
- Cache - Performance optimization, caching strategies
- Common Beginner Mistakes / Misconceptions
- Summary
- Practical Exercises
- Self-check Quiz

---

## Introduction

Web communication technologies form the foundation of modern web applications, enabling everything from simple web pages to complex real-time applications. Understanding these technologies is crucial for building effective web applications that can handle user interactions, maintain state, and provide optimal performance. This comprehensive guide covers the essential communication patterns and technologies that power the modern web.

> **In simple words:** The **client-server model** is a restaurant: you (the browser) order, the kitchen (the server) cooks and serves — and it forgets you right after (HTTP is *stateless*). A **cookie** is a cloakroom ticket: the server hands you a small ticket, and you show it with every next request so it can recognise you. A **session** is the coat itself hanging in the cloakroom — the real data stays on the server, you only carry the ticket number (session ID). A **cache** is keeping a copy of something close at hand so you don't have to fetch it again. A **WebSocket** is a phone call instead of letters: once connected, both sides can talk at any time.

---

## Client-Server Model - Request-response cycle, stateless HTTP

### Client-Server Model

The client-server model is the foundation of web communication, where clients request services and servers provide them through structured communication protocols. Understanding this model is essential for web development as it defines how all web interactions work.

**Key Components:**

- **Client** is software that requests services, including web browsers, mobile apps, and other applications that consume web services
- **Server** is software that provides services and resources, handling requests and delivering responses to clients
- **Request-Response cycle** forms the basic pattern where clients send requests and servers respond with data or actions
- **Stateless** means each request is independent, with no memory of previous interactions between client and server
- **Protocol** defines the rules for communication, with HTTP and HTTPS being the most common web protocols

The client-server model enables scalable web applications by separating concerns between user interface (client) and business logic (server).

### HTTP Request-Response Cycle

HTTP follows a simple request-response pattern for web communication, where every web interaction follows this cycle to make it predictable and reliable for both clients and servers.

**Cycle Steps:**

- **Client sends HTTP request** with specific method, URL, headers, and optional body data
- **Server processes request** by parsing the request, executing business logic, and preparing a response
- **Server sends HTTP response** with status code, headers, and response body containing the requested data
- **Connection management** varies between HTTP versions, with HTTP/1.0 closing connections and HTTP/1.1+ reusing them
- **Stateless nature** means no memory is maintained between requests, requiring additional mechanisms for state management

```javascript
// Client-side request (browser)
fetch('/api/users')
    .then(response => response.json())
    .then(data => console.log(data));

// Server-side response (Node.js with the Express framework: `app` is an Express application)
app.get('/api/users', (req, res) => {
    const users = [
        { id: 1, name: 'John' },
        { id: 2, name: 'Jane' }
    ];
    res.json(users);
});

// HTTP Request format
// GET /api/users HTTP/1.1
// Host: example.com
// User-Agent: Mozilla/5.0...
// Accept: application/json

// HTTP Response format
// HTTP/1.1 200 OK
// Content-Type: application/json; charset=utf-8
// Content-Length: 47
//
// [{"id":1,"name":"John"},{"id":2,"name":"Jane"}]
```

### Stateless Nature of HTTP

HTTP is stateless, meaning each request is independent, which has implications for web development and requires additional mechanisms to maintain user state across requests.

**Key Characteristics:**

- **Each request is independent** and doesn't rely on information from previous requests
- **Server doesn't remember previous requests** making it impossible to track user sessions without additional mechanisms
- **No built-in user state management** requires developers to implement their own state tracking solutions
- **Requires additional mechanisms** like cookies, sessions, or tokens to maintain user state
- **Enables scalability and reliability** as servers can handle requests independently without maintaining complex state

```javascript
// Stateless example - each request is independent
app.get('/page1', (req, res) => {
    res.send('Page 1 - no memory of previous requests');
});

app.get('/page2', (req, res) => {
    res.send('Page 2 - no memory of previous requests');
});

// To maintain state, we need additional mechanisms
// (req.cookies requires the cookie-parser middleware: app.use(require('cookie-parser')()))
app.get('/login', (req, res) => {
    // Set cookie to remember user (Express maxAge is in MILLISECONDS: 900000 ms = 15 min)
    // Demo only! A plain "user=john" cookie can be edited by anyone in DevTools.
    // Real apps store a random session ID or a signed token instead (see Sessions below and Lesson №11).
    res.cookie('user', 'john', { maxAge: 900000, httpOnly: true });
    res.send('Logged in');
});

app.get('/profile', (req, res) => {
    // Check cookie to identify user (the browser sent it automatically)
    const user = req.cookies.user;
    if (user) {
        res.send(`Welcome back, ${user}!`);
    } else {
        res.send('Please log in');
    }
});
```

---

## WebSocket - Real-time communication, persistent connections

### What are WebSockets?

WebSocket provides persistent, full-duplex communication between client and server, enabling real-time data exchange. Unlike HTTP's request-response model, WebSockets maintain a persistent connection, enabling real-time communication.

**Key Features:**

- **Persistent connection** maintains an open connection between client and server throughout the session
- **Full-duplex communication** allows both client and server to send data simultaneously
- **Real-time data exchange** enables instant updates without the need for polling or refresh
- **Lower latency than HTTP** eliminates the overhead of establishing new connections and sending full HTTP headers for each message
- **Ideal for live applications** such as chat, gaming, live updates, and collaborative editing

**How a WebSocket connection starts (the "handshake"):**

- The client sends a normal HTTP/1.1 `GET` request with the headers `Connection: Upgrade` and `Upgrade: websocket` (plus a random `Sec-WebSocket-Key`)
- If the server agrees, it answers with status **`101 Switching Protocols`** (and a `Sec-WebSocket-Accept` header)
- From then on the same TCP connection carries WebSocket *messages* (frames) in both directions — it is no longer HTTP
- URLs use `ws://` (unencrypted) or `wss://` (encrypted with TLS, like HTTPS — always use it in production)

```bash
# Handshake request (client → server)
GET /chat HTTP/1.1
Host: localhost:8080
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==

# Handshake response (server → client)
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

WebSockets are perfect for applications that require real-time communication and instant updates. If only the server needs to push updates (e.g. notifications, live scores), the simpler **Server-Sent Events (SSE)** over plain HTTP may be enough.

### WebSocket Use Cases

WebSockets are perfect for applications requiring real-time communication, with many modern web applications benefiting from WebSocket technology for instant updates and interactive features.

**Common Use Cases:**

- **Chat applications** enable instant messaging between users without page refreshes
- **Live gaming** provides real-time multiplayer experiences with instant updates
- **Real-time notifications** deliver instant alerts and updates to users
- **Collaborative editing** allows multiple users to edit documents simultaneously
- **Live data feeds** provide real-time updates for stock prices, sports scores, and news
- **Online trading platforms** require instant updates for price changes and order execution

```javascript
// Chat application example (browser code; a server must be listening at this URL)
class ChatRoom {
    constructor(currentUser) {
        this.currentUser = currentUser;
        this.socket = new WebSocket('ws://localhost:8080/chat'); // use wss:// in production
        this.setupEventListeners();
    }

    setupEventListeners() {
        this.socket.onmessage = (event) => {
            const message = JSON.parse(event.data);
            this.displayMessage(message);
        };
    }

    sendMessage(text) {
        const message = {
            type: 'message',
            text: text,
            timestamp: Date.now(),
            user: this.currentUser
        };
        this.socket.send(JSON.stringify(message));
    }

    displayMessage(message) {
        const messageElement = document.createElement('div');
        messageElement.textContent = `${message.user}: ${message.text}`;
        document.getElementById('messages').appendChild(messageElement);
    }
}

// Live notifications example
const notificationSocket = new WebSocket('ws://localhost:8080/notifications');

notificationSocket.onmessage = (event) => {
    const notification = JSON.parse(event.data);
    showNotification(notification.title, notification.message); // your own UI function
};
```

---

## Cookies - Client-side storage, attributes, security

### What are Cookies?

Cookies are small pieces of text data (`name=value` pairs) that a server asks the browser to store, so websites can remember information about users across multiple visits and page requests.

**Key Characteristics:**

- **Small pieces of text** — about 4 KB maximum per cookie (name + value + attributes)
- **Set by the server** with the `Set-Cookie` response header (or by JavaScript via `document.cookie`)
- **Stored by browser** on the user's device for future use (the browser keeps them in its own internal storage, not as separate files you edit by hand)
- **Sent automatically with requests** in the `Cookie` request header to the site that set the cookie — as long as the `Domain`, `Path`, `Secure`, `SameSite` and expiry rules allow it
- **Client-side storage** means data is stored on the user's device — so the user can read and change it; never trust cookie values blindly
- **Domain-specific** cookies are only sent to the domain that created them (and its subdomains, if the `Domain` attribute is set)

```bash
# Server → browser (response header)
Set-Cookie: sessionId=abc123; Path=/; Max-Age=900; HttpOnly; Secure; SameSite=Lax

# Browser → server (every following request to that site)
Cookie: sessionId=abc123
```

Cookies are essential for maintaining user preferences, authentication state, and tracking user behavior across web sessions.

### Cookie Attributes

Cookie attributes control how cookies behave and enhance security, with understanding these attributes being crucial for proper cookie management and security.

**Key Attributes:**

- **name** serves as the cookie identifier for referencing the cookie
- **value** contains the actual cookie data stored
- **domain** specifies which domains receive the cookie (if omitted, only the exact host that set it)
- **path** determines which paths within the domain receive the cookie
- **expires** sets when the cookie expires using a specific date
- **max-age** sets the cookie lifetime in seconds as an alternative to expires (if neither is set, it is a *session cookie* deleted when the browser closes)
- **secure** ensures the cookie is only sent over HTTPS connections (most modern browsers make an exception for `http://localhost` during development)
- **httpOnly** prevents JavaScript (`document.cookie`) from reading the cookie, so a malicious script injected into the page (XSS) can't steal it — use it for session cookies
- **sameSite** controls whether the cookie is sent with requests coming from *other* sites, which protects against CSRF (Cross-Site Request Forgery — another site secretly making requests on your behalf). Values: `Strict`, `Lax`, `None`. If you don't set it, Chrome and other Chromium browsers treat the cookie as `Lax`. `SameSite=None` is only accepted together with `Secure`

```javascript
// Cookie with various attributes (Express)
res.cookie('sessionId', 'abc123', {
    domain: 'example.com',         // Sent to example.com AND all its subdomains (api.example.com, ...)
    path: '/admin',                // Only sent for URLs under /admin
    maxAge: 900000,                // Express uses MILLISECONDS here (= 15 minutes); it writes Max-Age=900 and Expires for you
    // expires: new Date(Date.now() + 900000), // Alternative to maxAge — set one of them, not both
    secure: true,                  // HTTPS only
    httpOnly: true,                // No JavaScript access
    sameSite: 'strict'             // CSRF protection
});

// Different sameSite values
res.cookie('lax', 'value', { sameSite: 'lax' });       // Same-site requests + top-level navigations from other sites (clicking a link)
res.cookie('strict', 'value', { sameSite: 'strict' }); // Only same-site requests (not even when following a link from another site)
res.cookie('none', 'value', { sameSite: 'none', secure: true }); // Also cross-site requests (Secure is required)

// Cookie parsing (what cookie-parser does for you): "a=1; b=x=y" → { a: '1', b: 'x=y' }
function parseCookies(cookieString = '') {
    return cookieString.split(';').reduce((cookies, cookie) => {
        const index = cookie.indexOf('=');
        if (index === -1) return cookies;            // skip empty/invalid parts
        const name = cookie.slice(0, index).trim();
        const value = cookie.slice(index + 1).trim(); // values may themselves contain '='
        cookies[name] = decodeURIComponent(value);
        return cookies;
    }, {});
}
```

### First-Party vs Third-Party Cookies

Understanding the difference between first-party and third-party cookies is important for privacy, security, and compliance with regulations like GDPR.

**First-Party Cookies:**

- **Set by the domain you're visiting** and are directly related to the website you're on
- **Used for essential functionality** like user authentication and preferences
- **Generally more trusted** by users and browsers
- **Examples** include login sessions, shopping cart contents, and user preferences

**Third-Party Cookies:**

- **Set by different domains** than the one you're currently visiting
- **Used for tracking and advertising** across multiple websites
- **Privacy implications** as they can track users across different sites
- **Browser restrictions** — some browsers (e.g. Safari, Firefox) block or partition third-party cookies by default, others give users controls; the rules keep changing, so don't build features that depend on third-party cookies

```javascript
// First-party cookie (same domain)
// User visits example.com; a script on example.com sets:
document.cookie = "user_preference=dark_mode; path=/; max-age=31536000"; // 1 year (max-age is in seconds here)

// Third-party cookie (different domain)
// User visits example.com, but the page loads an ad/iframe from ads.example-network.com,
// and THAT domain sets a cookie → it's a third-party cookie from the user's point of view.

// Note: document.cookie only returns "name=value" pairs, e.g. "user_preference=dark_mode; theme=blue".
// Attributes (Domain, Path, Expires, HttpOnly, SameSite...) are NOT visible to JavaScript,
// and HttpOnly cookies are not visible at all. To inspect them use
// DevTools → Application (Chrome) / Storage (Firefox) → Cookies.
console.log(document.cookie);

// Alternatives for client-only data that the server doesn't need:
// localStorage is per-origin (first-party), is NOT sent with requests,
// and is readable by any script on the page — never store passwords or tokens there.
localStorage.setItem('user_preference', 'dark_mode');

// For login state, keep data on the server (sessions) and send only an ID in an HttpOnly cookie
// (or a token in the Authorization header). Never put session IDs in URLs — URLs end up in
// browser history, logs and the Referer header.
```

---

## Sessions - Server-side state management, session lifecycle

### What are Sessions?

Sessions provide server-side storage of user state information, solving the stateless nature of HTTP by maintaining user data on the server side.

**Key Characteristics:**

- **Server-side storage** keeps user data on the server rather than the client
- **User state management** maintains information about the user across multiple requests
- **Session ID identifies user** — a long random identifier, normally stored in an `HttpOnly` cookie (avoid URL parameters: they leak through history, logs and the Referer header)
- **More secure than storing data in cookies** because the sensitive data stays on the server — the cookie only carries a meaningless random ID
- **Can store complex data** including objects, arrays, and other complex data structures

**Session Lifecycle:**

1. **Create** — the user logs in; the server creates a session record (e.g. `{ userId: 42 }`) with a new random ID (best practice: generate a *new* ID at login to prevent "session fixation")
2. **Send** — the server returns `Set-Cookie: sid=<random id>; HttpOnly; Secure; SameSite=Lax`
3. **Use** — the browser sends the cookie with every request; the server looks up the session by ID and knows who the user is
4. **Expire / destroy** — the session ends after a timeout (inactivity or absolute) or on logout, when the server deletes the record and clears the cookie

Sessions are essential for maintaining user authentication, shopping carts, and other stateful information in web applications.

### Session Storage Options

Different storage options for sessions have different trade-offs, with the right choice depending on your application's requirements for performance, scalability, and persistence.

**Storage Options:**

- **Memory** provides fast access but is not persistent (sessions are lost on restart) and doesn't work across multiple servers — fine for learning, not for production
- **Database** offers persistence and scalability but can be slower than memory-based solutions
- **Redis** (an in-memory key-value database) provides fast access, automatic expiry and can be shared by many servers, making it the most popular choice for production
- **File system** is simple to implement but has limited scalability for high-traffic applications

```javascript
// npm install express express-session
const express = require('express');
const session = require('express-session');
const app = express();

// Memory store (default) — the express-session docs warn: NOT for production
app.use(session({
    secret: process.env.SESSION_SECRET, // a long random string used to sign the session ID cookie
    resave: false,
    saveUninitialized: false
    // Uses memory by default
}));

// --- Use ONE of the stores below instead of the memory store ---

// Redis store: npm install connect-redis redis
const { RedisStore } = require('connect-redis'); // connect-redis v8+ (older versions used a different import)
const { createClient } = require('redis');
const redisClient = createClient(); // defaults to redis://localhost:6379
redisClient.connect().catch(console.error); // redis v4+ needs an explicit connect()

app.use(session({
    store: new RedisStore({ client: redisClient }),
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
        httpOnly: true,                     // default in express-session
        secure: process.env.NODE_ENV === 'production', // HTTPS-only in production
        sameSite: 'lax',
        maxAge: 1000 * 60 * 60 * 24         // 24 hours (milliseconds)
    }
}));

// MongoDB store: npm install connect-mongo mongodb
const { MongoStore } = require('connect-mongo'); // connect-mongo v6+ (v5: const MongoStore = require('connect-mongo'))

app.use(session({
    store: MongoStore.create({
        mongoUrl: 'mongodb://localhost/session-store',
        touchAfter: 24 * 3600 // Lazy session update: save unchanged sessions at most once per 24h (seconds)
    }),
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false
}));

// File store: npm install session-file-store
const FileStore = require('session-file-store')(session);

app.use(session({
    store: new FileStore({
        path: './sessions',
        ttl: 86400 // 24 hours (seconds)
    }),
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false
}));

// Using the session in a route
app.post('/login', (req, res) => {
    // ...check username/password first (Lesson №11)...
    req.session.regenerate(() => {      // new session ID at login
        req.session.userId = 42;        // stored on the SERVER, only the ID goes to the browser
        res.send('Logged in');
    });
});

app.post('/logout', (req, res) => {
    req.session.destroy(() => res.clearCookie('connect.sid').send('Logged out'));
});
```

---

## Cache - Performance optimization, caching strategies

### What is Caching?

Caching stores frequently accessed data for faster retrieval, which is essential for web performance as it reduces load times and server resources.

**Key Benefits:**

- **Store frequently accessed data** in fast-access storage for quick retrieval
- **Faster retrieval than original source** significantly reduces response times
- **Reduces server load** by serving cached content instead of processing requests
- **Improves user experience** through faster page loads and better responsiveness
- **Multiple cache levels** provide different caching strategies for different types of content

Caching is one of the most effective ways to improve web application performance and user experience.

### Browser Caching

Browsers cache resources to improve performance and reduce bandwidth usage, with understanding browser caching helping you optimize your web applications and control how resources are cached.

**Key Concepts:**

- **HTTP cache headers** control how browsers cache resources
- **Cache-Control directives** specify caching behavior and expiration times:
  - `max-age=3600` — the copy is "fresh" for 3600 seconds; the browser reuses it without asking the server
  - `public` — any cache (browser, CDN, proxy) may store it; `private` — only the user's browser (for personal data)
  - `no-cache` — the copy *may* be stored, but must be **revalidated** with the server before every use (it does **not** mean "don't cache")
  - `no-store` — don't store it anywhere at all (use for sensitive data like bank pages)
  - `immutable` — the file will never change at this URL (used with versioned file names)
- **ETags for validation** — the server sends `ETag: "v1"` (a fingerprint of the content); next time the browser asks with `If-None-Match: "v1"`, and if nothing changed the server answers **`304 Not Modified`** with no body, saving bandwidth
- **Last-Modified headers** provide timestamps for the same kind of validation (`If-Modified-Since` → `304`)
- **Cache invalidation** — because a fresh cached copy isn't re-requested, the usual way to force browsers to fetch new content is to change the URL (cache busting, e.g. `app.3f2a1c.js`)

```javascript
// Server-side cache headers (Express)
app.get('/api/data', (req, res) => {
    const data = { message: 'Hello World' };

    // Set cache headers
    res.set('Cache-Control', 'public, max-age=3600'); // Fresh for 1 hour

    // Express automatically adds an ETag to res.json()/res.send() responses and
    // replies with 304 Not Modified when the request's If-None-Match matches it.
    // (A hard-coded ETag like '"abc123"' would be WRONG if the content can change.)
    res.json(data);
});

// Static file caching
app.use(express.static('public', {
    maxAge: '1d', // Cache static files for 1 day
    etag: true,
    lastModified: true
}));

// Cache busting: put the version (or a content hash) in the FILE NAME / URL,
// then the file can be cached "forever" — a new version gets a new URL.
app.use('/assets', express.static('dist', {
    maxAge: '1y',      // 1 year
    immutable: true    // Cache-Control: public, max-age=31536000, immutable
}));

// HTML with cache-busted resources (the HTML itself should NOT be cached for long):
// <link rel="stylesheet" href="/assets/styles.8d2f1a.css">
// <script src="/assets/app.1.2.3.js"></script>
```

### CDN and Edge Caching

Content Delivery Networks provide global caching for better performance by caching content at edge locations worldwide, bringing content closer to users for faster delivery.

**Key Benefits:**

- **Global edge locations** place cached content in data centers around the world
- **Closer to users** reduces latency by serving content from nearby locations
- **Reduced latency** significantly improves loading times for users worldwide
- **Automatic caching** handles content distribution and caching automatically
- **Cache invalidation** allows you to update cached content when needed

```javascript
// CDN configuration example
// Usually you simply reference CDN URLs in your HTML, e.g.:
// <img src="https://cdn.example.com/images/logo.png">
// (or put the CDN in front of your whole site — it then forwards cache misses to your server)

// CDN cache headers
app.get('/api/public-data', (req, res) => {
    res.set({
        'Cache-Control': 'public, max-age=86400', // 1 day (browsers and CDN)
        'CDN-Cache-Control': 'public, max-age=604800', // 7 days, only for CDNs that support this header
        'Vary': 'Accept-Encoding' // keep separate cached copies for gzip / brotli / uncompressed
    });

    res.json({ data: 'public content' });
});

// Cache invalidation
app.post('/api/update-content', async (req, res) => {
    // Update content
    await updateContent(req.body);

    // Invalidate CDN cache
    await invalidateCDNCache('/api/public-data');

    res.json({ success: true });
});

// CDN cache purging (pseudo-code)
async function invalidateCDNCache(path) {
    const purgeUrl = `https://api.cdn-provider.com/purge`;
    await fetch(purgeUrl, {
        method: 'POST',
        headers: { 'Authorization': `Bearer ${cdnApiKey}` },
        body: JSON.stringify({ path: path })
    });
}
```

---

## Common Beginner Mistakes / Misconceptions

- **"`Cache-Control: no-cache` means don't cache."** It means "store it, but revalidate with the server before every use". To forbid storing, use `no-store`.
- **Putting sensitive or trusted data directly into cookies or `localStorage`** (user role, "isAdmin=true", passwords). The client can read and change them — keep such data on the server (sessions) or in a signed token.
- **Forgetting cookie security attributes.** Session cookies should be `HttpOnly`, `Secure` (on HTTPS) and have a sensible `SameSite` (usually `Lax`). Remember: `SameSite=None` only works with `Secure`.
- **Mixing up units:** the `Max-Age` cookie attribute is in seconds, but Express's `res.cookie(..., { maxAge })` is in milliseconds; `Cache-Control: max-age` is in seconds.
- **Using the default in-memory session store in production.** Sessions are lost on every restart and not shared between servers — use Redis or a database.
- **"WebSocket is just faster HTTP, use it everywhere."** It starts with an HTTP handshake (`101 Switching Protocols`) and then becomes a separate, stateful protocol. For normal request-response APIs, plain HTTP is simpler and cacheable.

---

## Summary

Web communication technologies enable modern web applications by providing the fundamental building blocks for client-server interaction, real-time communication, state management, and performance optimization.

**Key Technologies:**

- **Client-server model** forms the foundation of web communication with request-response patterns
- **WebSockets** enable real-time, persistent connections for instant updates and interactive features
- **Cookies** provide client-side state management with various security and privacy considerations
- **Sessions** offer server-side state management with different storage options and trade-offs
- **Caching** optimizes performance through multiple levels of content storage and retrieval

**Key Takeaways:**

- **Choose the right technology for your use case** based on requirements for real-time communication, state management, and performance
- **Understand security implications** of each approach, especially regarding cookies, sessions, and data storage
- **Implement proper caching strategies** to improve performance and reduce server load
- **Consider privacy and compliance requirements** when implementing tracking and state management
- **Monitor and optimize performance** regularly to ensure optimal user experience

---

## Practical Exercises

> You need Node.js (v22 or newer), a browser (Chrome, Edge or Firefox) and `curl` (built into macOS, Linux and Windows 10+). On Windows, run the commands in **Git Bash** (installed together with Git) so they work exactly as shown (in Windows PowerShell `curl` may be an alias for a different command). Create a folder (e.g. `web-communication`) and put all files there. Stop a running server with **Ctrl+C**.

### Exercise 1: Inspect Requests, Responses and Cookies in DevTools

See the request-response cycle and real cookies of a real website.

**Task:**

Use the browser's developer tools to look at an HTTP request, its response headers, and the cookies a website stores.

**Steps:**

1. Open `https://github.com` in Chrome/Edge (no need to log in)
2. Open DevTools (F12) → **Network** tab, then reload the page (Ctrl+R / Cmd+R)
3. Click the first request (`github.com`, type "document") and look at the **Headers** tab
4. Find the `Set-Cookie` response headers and the `Cookie` request header
5. Open the **Application** tab (Firefox: **Storage**) → **Cookies** → `https://github.com`

**Expected Output:**

- Request method `GET`, status `200`
- Several `Set-Cookie` response headers (e.g. `_gh_sess`, `_octo`, `logged_in`) with attributes like `path=/`, `HttpOnly`, `secure`, `SameSite=Lax`
- In the Application tab: a table of cookies with columns Name, Value, Domain, Path, Expires, HttpOnly, Secure, SameSite
- **Solution**

  **What to look at:**

  1. **General** (top of the Headers tab): Request URL `https://github.com/`, Request Method `GET`, Status Code `200 OK`
  2. **Response Headers:** `Set-Cookie: logged_in=no; expires=...; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax`, plus `content-type: text/html; charset=utf-8` and `cache-control: max-age=0, private, must-revalidate`
  3. **Request Headers:** on the *second* reload you will see `cookie: _octo=...; logged_in=no; ...` — the browser now sends back the cookies it received the first time
  4. **Application → Cookies:**
  5. `_gh_sess` has **HttpOnly ✓** — try `document.cookie` in the **Console** tab: `_gh_sess` and `logged_in` are *not* listed, because JavaScript can't read HttpOnly cookies
  6. `_octo` has no HttpOnly flag, so it *does* appear in `document.cookie`
  7. The **Domain** `.github.com` means the cookie is also sent to subdomains like `gist.github.com`
  8. The server sets cookies with `Set-Cookie`; the browser sends them back automatically with `Cookie`
  9. HttpOnly hides a cookie from JavaScript, but **not** from the user — you can still see and edit it in DevTools. Never trust cookie values on the server without checking them
  10. The exact cookie names may change over time — what matters is recognising the headers and attributes

### Exercise 2: A Node.js Server That Sets and Reads a Cookie

Build a visit counter that "remembers" you only thanks to a cookie.

**Task:**

Create a tiny server with Node's built-in `http` module that stores a visit counter in a cookie and reads it back on each request.

**Steps:**

1. Create `cookie-server.js` with the code below
2. Run `node cookie-server.js` and open `http://localhost:3000`
3. Reload the page several times and watch the counter
4. Look at the cookie in DevTools → Application → Cookies, then delete it and reload
5. Test with `curl`, including a "fake" cookie

**Input Example:**

```javascript
// cookie-server.js
const http = require('node:http');

// Turn "a=1; b=2" into { a: '1', b: '2' }
function parseCookies(header = '') {
    const cookies = {};
    for (const part of header.split(';')) {
        const index = part.indexOf('=');
        if (index === -1) continue;
        cookies[part.slice(0, index).trim()] = decodeURIComponent(part.slice(index + 1).trim());
    }
    return cookies;
}

const server = http.createServer((req, res) => {
    if (req.url !== '/') {             // ignore /favicon.ico etc.
        res.writeHead(404);
        return res.end('Not found');
    }

    const cookies = parseCookies(req.headers.cookie);
    const visits = Number(cookies.visits || 0) + 1;

    // Ask the browser to store (or update) the cookie for 1 hour
    res.setHeader('Set-Cookie', `visits=${visits}; Max-Age=3600; Path=/; HttpOnly; SameSite=Lax`);
    res.setHeader('Content-Type', 'text/plain; charset=utf-8');
    res.end(`Visit number: ${visits}\nCookie header you sent: ${req.headers.cookie || '(none)'}\n`);
});

server.listen(3000, () => console.log('Open http://localhost:3000'));
```

**Expected Output:**

- First visit: `Visit number: 1` and `Cookie header you sent: (none)`
- Each reload increases the number: `Visit number: 2`, `Cookie header you sent: visits=1`, …
- After deleting the cookie in DevTools, the counter starts again from 1
- **Solution**

  **Testing with curl** (in a second terminal while the server runs):

```bash
# -i shows the response headers: here is the Set-Cookie
curl -i http://localhost:3000/
# HTTP/1.1 200 OK
# Set-Cookie: visits=1; Max-Age=3600; Path=/; HttpOnly; SameSite=Lax
# Content-Type: text/plain; charset=utf-8
# ...
# Visit number: 1
# Cookie header you sent: (none)

# curl doesn't remember cookies by default → always "1".
# -c saves cookies to a file, -b sends them back (like a browser does):
curl -c cookies.txt -b cookies.txt http://localhost:3000/   # Visit number: 1
curl -c cookies.txt -b cookies.txt http://localhost:3000/   # Visit number: 2
curl -c cookies.txt -b cookies.txt http://localhost:3000/   # Visit number: 3

# The client fully controls what it sends:
curl -b "visits=999" http://localhost:3000/
# Visit number: 1000
# Cookie header you sent: visits=999
```

- **Key observations:**
  - HTTP is stateless: the server only "remembers" you because the browser sends `Cookie: visits=N` with every request
  - `Max-Age=3600` is in **seconds** here (raw header); in Express's `res.cookie()` the `maxAge` option is in milliseconds
  - Cookies are controlled by the client — the last `curl` "cheated" the counter. That's why real apps keep important data on the server (sessions, Exercise 5) or sign it (JWT, Lesson №11)

### Exercise 3: Caching with Cache-Control and ETag

See a `304 Not Modified` response with your own eyes.

**Task:**

Create a server that sends an `ETag` and `Cache-Control: no-cache`, and answers `304` when the client already has the current version.

**Steps:**

1. Create `cache-server.js` with the code below and run `node cache-server.js` (stop the previous server first — both use port 3000)
2. Request the page with `curl -i` and note the `ETag`
3. Send the same request with the header `If-None-Match: <that ETag>`
4. Change the content via `/update` and repeat step 3
5. Bonus: open `http://localhost:3000` in the browser with DevTools → Network open and reload a few times

**Input Example:**

```javascript
// cache-server.js
const http = require('node:http');
const crypto = require('node:crypto');

let content = 'Hello, cache!';

// ETag = a short fingerprint (hash) of the content: same content → same ETag
const makeEtag = (text) => `"${crypto.createHash('sha1').update(text).digest('hex').slice(0, 12)}"`;

const server = http.createServer((req, res) => {
    if (req.url === '/update') {                 // change the content to see a new ETag
        content = `Updated at ${new Date().toISOString()}`;
        return res.end('Content updated\n');
    }
    if (req.url !== '/') {
        res.writeHead(404);
        return res.end('Not found');
    }

    const etag = makeEtag(content);
    res.setHeader('ETag', etag);
    res.setHeader('Cache-Control', 'no-cache'); // "you may store it, but check with me before reusing it"

    if (req.headers['if-none-match'] === etag) {
        res.writeHead(304);                      // Not Modified: no body is sent
        return res.end();
    }

    res.setHeader('Content-Type', 'text/plain; charset=utf-8');
    res.end(content + '\n');
});

server.listen(3000, () => console.log('Open http://localhost:3000'));
```

**Expected Output:**

- First request: `200 OK`, `ETag: "0383975fccab"`, `Cache-Control: no-cache` and the body `Hello, cache!`
- Request with `If-None-Match: "0383975fccab"`: `304 Not Modified` and **no body**
- After `/update`: the old ETag no longer matches → `200 OK` with a new ETag and new content
- **Solution**

```bash
curl -i http://localhost:3000/
# HTTP/1.1 200 OK
# ETag: "0383975fccab"
# Cache-Control: no-cache
# Content-Type: text/plain; charset=utf-8
# ...
# Hello, cache!

curl -i -H 'If-None-Match: "0383975fccab"' http://localhost:3000/
# HTTP/1.1 304 Not Modified
# ETag: "0383975fccab"
# Cache-Control: no-cache
# (no body)

curl http://localhost:3000/update
# Content updated

curl -i -H 'If-None-Match: "0383975fccab"' http://localhost:3000/
# HTTP/1.1 200 OK
# ETag: "<a different value>"
# ...
# Updated at 2026-...

# Compare with a real website (headers only):
curl -I https://developer.mozilla.org/en-US/
# cache-control: public, max-age=3600
# etag: "..."
```

- **In the browser:** the first load shows status `200`; on reload the browser automatically sends `If-None-Match` (see Request Headers) and gets `304`.

  **Key observations:**
  - `no-cache` does **not** mean "don't cache" — the browser stores the response but revalidates it every time. "Don't store at all" is `no-store`
  - A `304` saves bandwidth: only headers travel, the body is reused from the cache
  - The ETag is a fingerprint of the content: same content → same ETag; content changes → ETag changes

### Exercise 4: WebSocket Echo Server

Create a real-time connection where the server talks back instantly.

**Task:**

Build a WebSocket echo server with the `ws` package and connect to it with Node's built-in `WebSocket` client.

**Steps:**

1. In your folder run `npm init -y` and `npm install ws`
2. Create `ws-server.js` and run `node ws-server.js`
3. In a second terminal create `ws-client.js` and run `node ws-client.js`
4. Bonus: look at the handshake with `curl`

**Input Example:**

```javascript
// ws-server.js
const { WebSocketServer } = require('ws');
// ES modules version: import { WebSocketServer } from 'ws';

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (socket) => {
    console.log('Client connected');
    socket.send('Welcome! Send me something.');

    socket.on('message', (data) => {
        const text = data.toString();           // messages arrive as Buffers
        console.log('Received:', text);
        socket.send(`Echo: ${text}`);
    });

    socket.on('close', () => console.log('Client disconnected'));
});

console.log('WebSocket server running at ws://localhost:8080');
```

```javascript
// ws-client.js
// Node.js 22+ has a built-in WebSocket client (the same API as in browsers) — no install needed
const socket = new WebSocket('ws://localhost:8080');

socket.addEventListener('open', () => {
    console.log('Connected!');
    socket.send('Hello from Node.js');
});

socket.addEventListener('message', (event) => {
    console.log('From server:', event.data);
    if (event.data.startsWith('Echo:')) socket.close(); // got our echo back → done
});

socket.addEventListener('close', () => console.log('Connection closed'));
```

**Expected Output:**

- Client terminal: `Connected!`, `From server: Welcome! Send me something.`, `From server: Echo: Hello from Node.js`, `Connection closed`
- Server terminal: `Client connected`, `Received: Hello from Node.js`, `Client disconnected`
- **Solution**

  **Client output:**

```bash
node ws-client.js
# Connected!
# From server: Welcome! Send me something.
# From server: Echo: Hello from Node.js
# Connection closed
```

- **Server output:**

```bash
# WebSocket server running at ws://localhost:8080
# Client connected
# Received: Hello from Node.js
# Client disconnected
```

- **Bonus — see the HTTP handshake:**

```bash
curl -i --max-time 2 \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://localhost:8080/
# HTTP/1.1 101 Switching Protocols
# Upgrade: websocket
# Connection: Upgrade
# Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
# (curl then waits / times out — it doesn't speak WebSocket)

curl -i http://localhost:8080/
# HTTP/1.1 426 Upgrade Required   ← a normal HTTP request without "Upgrade" is refused
```

- **Try it in the browser:** open `about:blank` in a new tab, then DevTools → **Network** (filter **Socket**/**WS**) and **Console**, paste the code of `ws-client.js` into the Console. In the Network tab, click the request: status `101 Switching Protocols`, and the **Messages** tab shows every message in both directions.

  **Key observations:**
  - A WebSocket starts as an HTTP request and is "upgraded" with `101 Switching Protocols`
  - After that, both sides can send messages at any time over one open connection — no new request per message
  - Common mistake: in ES modules (`"type": "module"` or `.mjs`) write `import { WebSocketServer } from 'ws'` — `WebSocket.Server` is `undefined` there

### Exercise 5: Server-Side Sessions from Scratch

Understand what `express-session` does under the hood.

**Task:**

Store user data on the server in a `Map` and give the browser only a random session ID in a cookie.

**Steps:**

1. Create `session-server.js` with the code below and run `node session-server.js` (port 3000 must be free)
2. "Log in" with `curl`, saving the cookie to a file
3. Open `/profile` with and without the cookie, and with a made-up session ID
4. Log out and try `/profile` again
5. Log in again, restart the server, try `/profile` — what happened?

**Input Example:**

```javascript
// session-server.js
const http = require('node:http');
const crypto = require('node:crypto');

const sessions = new Map(); // sessionId → data. Lives in memory: restarting the server logs everyone out

function getSessionId(req) {
    const match = (req.headers.cookie || '').match(/(?:^|;\s*)sid=([^;]+)/);
    return match ? match[1] : null;
}

const server = http.createServer((req, res) => {
    const url = new URL(req.url, 'http://localhost');
    const sid = getSessionId(req);
    const session = sid ? sessions.get(sid) : undefined;
    res.setHeader('Content-Type', 'text/plain; charset=utf-8');

    if (req.method === 'POST' && url.pathname === '/login') {
        const name = url.searchParams.get('name') || 'guest';
        const newSid = crypto.randomUUID();                 // long random, impossible to guess
        sessions.set(newSid, { name, loggedInAt: new Date().toISOString() });
        res.setHeader('Set-Cookie', `sid=${newSid}; HttpOnly; SameSite=Lax; Path=/; Max-Age=1800`);
        return res.end(`Logged in as ${name}\n`);
    }

    if (req.method === 'POST' && url.pathname === '/logout') {
        if (sid) sessions.delete(sid);                      // destroy the session on the server
        res.setHeader('Set-Cookie', 'sid=; Path=/; Max-Age=0'); // and ask the browser to delete the cookie
        return res.end('Logged out\n');
    }

    if (url.pathname === '/profile') {
        if (!session) {
            res.statusCode = 401;
            return res.end('Not logged in\n');
        }
        return res.end(`Hello, ${session.name}! Session data on the server: ${JSON.stringify(session)}\n`);
    }

    res.statusCode = 404;
    res.end('Not found\n');
});

server.listen(3000, () => console.log('Session server on http://localhost:3000'));
```

**Expected Output:**

- Login: `Logged in as Anna` and a `Set-Cookie: sid=<random UUID>; HttpOnly; ...` header
- `/profile` with the cookie: `Hello, Anna! Session data on the server: {...}`
- `/profile` without the cookie or with a fake ID: `401` and `Not logged in`
- After logout or a server restart: `Not logged in`
- **Solution**

```bash
curl -i -X POST -c jar.txt "http://localhost:3000/login?name=Anna"
# HTTP/1.1 200 OK
# Set-Cookie: sid=7dc09673-0d6a-47f8-a99c-3f73490b1e5d; HttpOnly; SameSite=Lax; Path=/; Max-Age=1800
# ...
# Logged in as Anna

curl -b jar.txt http://localhost:3000/profile
# Hello, Anna! Session data on the server: {"name":"Anna","loggedInAt":"2026-..."}

curl -i http://localhost:3000/profile                  # no cookie
# HTTP/1.1 401 Unauthorized ... Not logged in

curl -i -b "sid=i-am-hacker" http://localhost:3000/profile
# HTTP/1.1 401 Unauthorized ... Not logged in

curl -X POST -b jar.txt -c jar.txt http://localhost:3000/logout
# Logged out

curl -b jar.txt http://localhost:3000/profile
# Not logged in
```

- **After a restart:** the cookie still exists in `jar.txt`, but the server's `Map` was emptied, so the session ID points to nothing → `Not logged in`.

  **Key observations:**
  - The browser holds only a meaningless random ID; the real data (`name`, `loggedInAt`) stays on the server — unlike Exercise 2, the user can't change it
  - Guessing a valid ID is practically impossible because `crypto.randomUUID()` is long and random
  - In-memory sessions disappear on restart and aren't shared between several servers — that's why production apps use Redis or a database as the session store
  - (Login via a query parameter is only for simplicity here — real apps send credentials in the POST body over HTTPS)

---

## Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

---

## Quiz 10: Client-Server, WebSocket, Cookies, Sessions and Cache

> Self-check quiz for Lesson 10. Some questions have one correct answer, others have several.

### 1. Your app runs on three Node.js instances behind a load balancer and uses express-session with the default in-memory store. Users are randomly logged out. What is the most likely fix?

- ( ) Put the session ID into the URL query string
- ( ) Move sessions to a shared store such as Redis or a database
- ( ) Increase the cookie Max-Age to one year
- ( ) Store the user's password in the cookie instead of the session ID

### 2. A server responds with Set-Cookie: theme=dark; Path=/; Max-Age=3600. What does the browser do on the following requests to the same site within the next hour?

- ( ) It automatically includes Cookie: theme=dark in the request headers
- ( ) It sends the cookie only when JavaScript explicitly reads document.cookie
- ( ) It sends the whole Set-Cookie line back, including Path and Max-Age
- ( ) Nothing, because the server must repeat Set-Cookie on every response

### 3. Which statements about WebSocket are correct? (Select all that apply)

- [ ] WebSocket should replace ordinary REST endpoints in every application because it is always simpler
- [ ] After the handshake, both the client and the server can send messages at any time over the same connection
- [ ] wss:// is the TLS-encrypted variant and should be used in production
- [ ] Each WebSocket message is sent as a separate HTTP request with full headers
- [ ] The connection starts as an HTTP request and the server agrees with status 101 Switching Protocols

### 4. Your team deploys a new version of app.js, but users keep getting the old file because it was served with Cache-Control: max-age=31536000. What is the usual way to avoid this problem in future releases?

- ( ) Send Cache-Control: no-cache for the HTML page only and keep the same JavaScript file name
- ( ) Ask users to clear their cookies after every release
- ( ) Switch the application from HTTP to WebSocket
- ( ) Put a version or content hash into the file name (for example app.3f2a1c.js), so each release gets a new URL

### 5. You want to keep a session cookie away from any malicious script injected into your page (XSS). Which cookie attribute addresses this?

- ( ) HttpOnly
- ( ) Path=/
- ( ) Max-Age
- ( ) Secure

### 6. An API response contains Cache-Control: no-cache together with an ETag. Which statements are correct? (Select all that apply)

- [ ] If the content has not changed, the server can answer 304 Not Modified without a body
- [ ] On revalidation the browser sends the stored ETag in the If-None-Match header
- [ ] The browser may store the response but must check with the server before reusing it
- [ ] A 304 response always carries the full body again so the cache can be refreshed
- [ ] no-cache forbids storing the response anywhere at all

### 7. An online shop stores cart=3items; role=admin directly in a cookie and trusts the role on the server. Why is this a poor design?

- ( ) Cookies cannot store more than one name=value pair per site
- ( ) Cookies are encrypted by the browser, so the server cannot decode the role
- ( ) The server cannot read cookies that it set itself
- ( ) The client controls cookie values and can change them, so trusted data such as roles should stay on the server