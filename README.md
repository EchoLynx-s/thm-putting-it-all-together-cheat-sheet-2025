# TryHackMe: Putting It All Together — 2025 Newcomer Cheat Sheet (EchoLynx)

A fast, practical companion for the **Putting It All Together** room (Pre‑Security → How the Web Works). Exact Q&A, hands‑on steps, and plain‑English explanations — updated for **2025**.

---

## TL;DR — What you’ll do
- **Task 1:** Recap the web request flow — request → DNS lookup → HTTP → render.
- **Task 2:** Learn **load balancers**, **CDNs**, **databases**, and **WAFs** (with clear roles, when to use, and gotchas).
- **Task 3:** Understand how **web servers** work (root dirs, **virtual hosts**, static vs. dynamic) with real‑world config snippets.
- **Task 4:** Complete an interactive **request‑order** quiz to reveal a flag.

---

## Room Q&A (exact answers)
### Task 1 — Putting It All Together
- **I’ve read this…** → **No answer needed**

### Task 2 — Other Components
- **What can be used to host static files and speed up a client’s visit?** → **CDN**
- **What does a load balancer perform to make sure a host is still alive?** → **Health check**
- **What can be used to help against the hacking of a website?** → **WAF**

### Task 3 — How Web Servers Work
- **What does web server software use to host multiple sites?** → **Virtual Hosts**
- **What is the name for the type of content that can change?** → **Dynamic**
- **Does the client see the backend code?** → **Nay (No)**

### Task 4 — Quiz
- **Flag** → **`THM{YOU_GOT_THE_ORDER}`**

---

## Step‑by‑step walkthrough

### Task 1 — The request pipeline (quick mental model)
1. **You request a site** in your browser.
2. Browser needs the **server IP** → checks local cache → queries **DNS**.
3. Browser talks to the server using **HTTP/HTTPS**.
4. Server returns **HTML/CSS/JS/images**. Browser **renders** the page.

> Mental model: **Browser → DNS → (WAF/Firewall) → Load Balancer → Web Server → (Database) → Response → Render.**

---

### Task 2 — Other Components (deep dive, organized)

#### 1) Load Balancers (LB)
**Purpose:** Scale horizontally, increase availability, and provide failover.**How it works:** Clients hit the **LB first**; the LB forwards each request to a **healthy** backend server.

**Common algorithms**
- **Round‑robin:** cycle through servers in order.
- **Least connections / weighted:** prefer the **least‑busy** server; can weight stronger nodes higher.
- **IP‑hash / stickiness:** keep a client on the **same** backend (use only when necessary).

**Health checks**
- Periodic probes (HTTP, HTTPS, or TCP) with **interval**, **timeout**, and **retries**.
- If a node fails, LB **removes** it from rotation until it passes checks again.

**When to use**
- Traffic spikes, planned maintenance, zero‑downtime deploys, and **blue‑green**/canary rollouts.

**Gotchas & tips**
- **Sticky sessions** complicate scaling; prefer **stateless** sessions (e.g., JWT) or shared session stores.
- Terminate **TLS at the LB** when possible; re‑encrypt to backend if policy requires.
- Monitor **5xx rates**, **latency**, **healthy host count**, and **surge queues**.

---

#### 2) CDNs (Content Delivery Networks)
**Purpose:** Serve **static assets** (CSS/JS/images/video) from **edge locations** close to users to reduce latency and origin load.

**How it works**
- Your asset URLs (or a subdomain like `static.example.com`) are **CNAMEd** to the CDN.
- CDN caches content at **edge POPs**; first request may be a **cache miss** (fetches from origin), later are **cache hits**.

**Best practices**
- **Cache‑busting:** include a **version hash** in filenames (`app.4e12a3.js`) to safely cache for long durations.
- Set **Cache‑Control** and **ETag/Last‑Modified** correctly.
- Use **HTTPS** end‑to‑end; enable **HTTP/2 or HTTP/3** for multiplexing and lower latency.

**When to use**
- Global audience, large static payloads, repeated downloads (framework bundles, hero images, product photos).

**Gotchas & tips**
- Define the **cache key** (path + query + headers as needed) to avoid accidental misses.
- Plan **invalidation** for urgent purges; otherwise rely on versioned assets.
- Protect origin with **allow‑list** to only accept traffic **from CDN** egress IPs (prevents origin bypass).

---

#### 3) Databases
**Purpose:** Persist application state (users, posts, sessions, inventories).

**Types & examples**
- **Relational (SQL):** MySQL, Postgres, MSSQL — structured schemas, ACID transactions.
- **Document/NoSQL:** MongoDB — flexible documents, easy horizontal scaling.
- (You’ll meet many in labs — choose based on data model & consistency needs.)

**Operational notes**
- Use **indexes** for frequent queries; avoid N+1 patterns.
- Pool connections from the app; size pools based on DB resources.
- Replication for **read scaling**; backups + PITR for recovery.

**Security basics**
- **Least privilege** DB users; separate **read/write** roles.
- Store credentials securely (not in code); rotate periodically.

---

#### 4) WAF (Web Application Firewall)
**Purpose:** Filter **malicious HTTP** traffic before it reaches the app (Layer 7).

**Capabilities**
- Detect patterns for **SQLi**, **XSS**, path traversal, SSRF indicators, etc.
- **Rate limiting** and **bot detection**; block, challenge, or log‑only modes.
- Rule sets (e.g., **OWASP CRS**) with per‑route exceptions to reduce false positives.

**Deployment tips**
- Place WAF **in front of origin** (often at the CDN/LB layer).
- Start in **monitoring** mode, review logs, then switch to **block** for high‑confidence rules.
- Keep an **allow‑list** for critical services and automate rule updates.

---

### Task 3 — How Web Servers Work (deep dive, organized)

#### 1) Web server software
- **Apache**, **Nginx**, **IIS**, **Node.js** (plus others). They **listen** for connections and serve content via **HTTP**.

#### 2) Root directories (defaults you’ll see in labs)
- Linux (Apache/Nginx): **`/var/www/html`**
- Windows (IIS): **`C:\inetpub\wwwroot`**

If you request `http://www.example.com/picture.jpg`, the server maps to the file inside the **root dir** (e.g., `/var/www/html/picture.jpg`).

#### 3) Virtual Hosts (multiple sites on one server)
**Idea:** One server can host **many** domains; it selects the right site by reading the **Host** header.

**Nginx example**
```nginx
server {
  listen 80;
  server_name one.com;
  root /var/www/website_one;
}

server {
  listen 80;
  server_name two.com;
  root /var/www/website_two;
}
```

**Apache example**
```apache
<VirtualHost *:80>
  ServerName one.com
  DocumentRoot /var/www/website_one
</VirtualHost>

<VirtualHost *:80>
  ServerName two.com
  DocumentRoot /var/www/website_two
</VirtualHost>
```

> For HTTPS, use **SNI** so multiple TLS certs can coexist by hostname on a single IP.

#### 4) Static vs. Dynamic content
- **Static:** files served **as‑is** (images, CSS, JS, unchanging HTML).
- **Dynamic:** server generates output **per request** (blogs, search, dashboards).

**PHP mini‑example**
Request: `http://example.com/index.php?name=adam``index.php`:
```php
<html><body>Hello <?php echo $_GET["name"]; ?></body></html>
```
Response to the client:
```html
<html><body>Hello adam</body></html>
```
Note that the **client never sees the PHP** logic — only the **rendered** HTML.

**Operational tips**
- Send correct **MIME types** (e.g., `text/html`, `application/javascript`).
- Enable **access/error logs**; watch for 404/500 spikes.
- Keep the server minimal: disable unused modules and auto‑indexing of directories.

---

### Task 4 — Ordering the flow (quiz)
1. **Request website** in browser.
2. Resolve IP via **recursive DNS** (may consult **root** and **authoritative** servers).
3. Pass through **firewall/WAF**, then **load balancer**.
4. Establish **TCP 3‑way handshake** with selected server.
5. **Web server** handles request; may query **database**.
6. Browser receives files and **renders** the page.
7. Copy the flag: **`THM{YOU_GOT_THE_ORDER}`**.

---

## Mini‑glossary (2025)
- **Load balancer:** Distributes requests across servers; improves uptime and scale.
- **CDN:** Edge caching network for static assets close to users.
- **WAF:** Layer‑7 firewall that filters malicious HTTP traffic.
- **Virtual host:** Config that maps Host header → site root to serve many sites from one server.
- **Static content:** Unchanging files served directly.
- **Dynamic content:** Server‑generated output that varies by input or time.
- **Health check:** Periodic probe to verify a node is alive.

---

## 2025 notes & good practice
- Enforce **HTTPS** everywhere; consider **HSTS**. Prefer modern **TLS** ciphers.
- Use **CDN caching** + **versioned** asset filenames for safe long‑term caching.
- Protect origins with **WAF**, **rate limits**, and **bot** mitigations.
- Prefer **stateless** auth where possible; keep session stores external if needed.
- Log, monitor, and alert on **latency**, **error rates**, **cache hit‑ratio**, and **WAF** actions.

---
