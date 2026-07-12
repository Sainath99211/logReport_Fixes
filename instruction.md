# Access Log Analysis Task

You are given an access log file in the working directory. Your task is to analyze the log and generate a JSON report containing a summary of the traffic.

## Requirements

1. Locate and read the access log file provided in the working directory.

2. Count the total number of requests present in the log file.

3. Identify all unique clients that made requests and include request counts for each client.

4. Identify the most requested pages/resources and include their request counts.

5. Create a JSON report file named `report.json` in the working directory.

6. The generated `report.json` file must contain:
   - `total_requests`: The total number of requests found in the log.
   - `clients`: An object where each key represents a client and each value represents the number of requests made by that client.
   - `popular_pages`: An object where each key represents a page/resource and each value represents the number of requests for that page.

7. The JSON output must be generated from the access log data and must not contain hardcoded results.

8. The task should produce the same output when executed multiple times with the same input log.
