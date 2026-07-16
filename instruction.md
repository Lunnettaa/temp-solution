There is an Apache-style access log at /app/access.log. Each line contains a client IP address, a timestamp, a quoted HTTP request (method, path, protocol), a status code, and a response size.

Parse the log and write a JSON summary report to /app/report.json. The report must be a single JSON object with exactly these three keys:

- "total_requests": the total number of request lines in the log, as an integer
- "unique_ips": the number of distinct client IP addresses, as an integer
- "top_path": the request path that appears most often in the log, as a string (e.g. "/some/page.html")

Count every request line regardless of HTTP method or status code.

Success criteria:

1. A valid JSON report exists at /app/report.json.
2. "total_requests" equals the number of requests in the log.
3. "unique_ips" equals the number of distinct client IP addresses.
4. "top_path" is the most-requested path.