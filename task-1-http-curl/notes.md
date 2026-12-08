
# Mini-Task 1: HTTP Requests & Diagnostics (`curl`)

## 1. Verbose GET Request
Command:
curl -v "https://httpbin.org"

Key takeaways:
- `*` shows connection details (DNS, IP, TLS handshake).
- `>` shows outgoing request headers (`Host`, `User-Agent`, `Accept`).
- `<` shows incoming response headers (`HTTP/2 200`, `content-type: application/json`).

## 2. POST, PUT, and DELETE Requests

- **POST (Create a resource):**
  `curl -v -X POST "https://httpbin.org" -H "Content-Type: application/json" -d '{"server": "web-01", "status": "active"}'`

- **PUT (Update/replace a resource):**
  `curl -v -X PUT "https://httpbin.org" -H "Content-Type: application/json" -d '{"server": "web-01", "status": "maintenance"}'`

- **DELETE (Remove a resource):**
  `curl -v -X DELETE "https://httpbin.org"`

Key takeaways:
- `-X` specifies the HTTP method (`POST`, `PUT`, `DELETE`).
- `-H "Content-Type: application/json"` informs the server that the body is JSON.
- `-d` attaches the JSON data payload (`POST` and `PUT` use it; `DELETE` usually does not).
- Sending an unsupported method to an endpoint returns `HTTP/2 405 Method Not Allowed`.

## 3. HTTP Status Codes Analysis (`/status/{code}`)

Commands tested:
- `curl -v "https://httpbin.org"`
- `curl -v "https://httpbin.org"`
- `curl -v "https://httpbin.org"`
- `curl -v "https://httpbin.org"`
- `curl -v "https://httpbin.org"`
- `curl -v "https://httpbin.org"`

Key takeaways:
- **2xx (Success):** `200 OK` — Request processed successfully.
- **4xx (Client Errors):**
  - `400 Bad Request` — Invalid payload syntax or missing parameters.
  - `401 Unauthorized` — Missing or invalid authentication credentials/token.
  - `403 Forbidden` — Authenticated, but lacks authorization/permissions.
  - `404 Not Found` — Endpoint or resource does not exist.
- **5xx (Server Errors):**
  - `500 Internal Server Error` — Backend server failure or unhandled application error.

