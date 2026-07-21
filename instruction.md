Read the Apache-style access log at /app/access.log and generate /app/report.json.

The output must be valid JSON with exactly the following keys:

{
  "total_requests": <integer>,
  "unique_ips": <integer>,
  "top_path": "<string>"
}

Success criteria:

1. Create the file /app/report.json.
2. The file contains valid JSON.
3. total_requests equals the total number of log entries in /app/access.log.
4. unique_ips equals the number of distinct client IP addresses in /app/access.log.
5. top_path equals the most frequently requested request path in /app/access.log.