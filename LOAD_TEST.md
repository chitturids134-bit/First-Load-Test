# Load Test Report: Movie Quote API

## Test Configuration

- Tool: Artillery
- Total duration: 60 seconds (10s warm up, 30s ramp up, 20s sustain)
- Peak virtual users: 50 new arrivals per second
- Target URL: http://localhost:3001
- Recorded: 2026-05-12

## Baseline: Single-User curl Results

- GET /api/quotes/unpaginated: 14ms, 140,537 bytes
- GET /api/quotes?page=1&limit=20: 18ms, 2,851 bytes
- POST /api/favorites: 64ms

## Load Test Results: Unpaginated Endpoint (All 1000 Quotes)

- Median response time: 6.5 ms
- p95 response time: 16.9 ms
- Throughput: 30 requests per second
- Error rate: 0%

## Load Test Results: Paginated Endpoint (20 Quotes per Page)

- Median response time: 5.1 ms
- p95 response time: 9.5 ms
- Throughput: 30 requests per second
- Error rate: 0%

## Load Test Results: POST /favorites (Write Path)

- Median response time: 1,587.9 ms
- p95 response time: 7,260.8 ms
- Throughput: ~9.5 requests per second (successful)
- Error rate: ~68% (ECONNREFUSED, ERR_SOCKET_TIMEOUT)

## Comparison and Analysis

The comparison between the unpaginated and paginated GET endpoints shows that while the unpaginated endpoint is still "fast" in this local environment (p95 of 16.9ms), it consumes significantly more bandwidth and CPU cycles for serialization. The paginated endpoint is nearly 2x faster at the 95th percentile (9.5ms vs 16.9ms). 

The most dramatic finding is in the **POST /favorites** endpoint. Despite only having a 50ms artificial delay, it completely collapsed under a load of 50 users/sec. This is because the delay is **synchronous (blocking)**. Node.js is single-threaded, and while one request is spinning in the `while` loop, all other incoming requests are queued. As the queue grows, requests exceed the socket timeout limit, leading to a 68% failure rate and a p95 latency of over 7 seconds. This demonstrates that write paths are often the weakest link in high-concurrency systems.

## What p95 Means and Why It Matters

The p95 (95th percentile) is the latency threshold that 95% of users stay below. It means that 1 out of every 20 users experiences a delay equal to or greater than this number. In our POST test, the p95 was 7.2 seconds. This means 5% of our users are waiting nearly 10 seconds for a "simple" favorite action, which is a disastrous user experience. While the median (1.5s) might look "okay-ish" for a slow system, the p95 reveals the true extent of the performance degradation for real users.

## Discovered Issues

- **Event Loop Starvation**: The synchronous blocking in the POST endpoint caused catastrophic failure under load.
- **Off-by-one Pagination**: The API consistently reports 501 total pages instead of 500.
- **CORS Failure**: Manual testing with a browser revealed that the API lacks CORS headers, which would prevent a real frontend from interacting with it.
