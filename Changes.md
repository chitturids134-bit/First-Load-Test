# Changes and Observations

## Hidden Performance/Implementation Errors Discovered

1.  **CORS Missing**: The server lacks `cors` middleware. Any frontend attempt to fetch from a different origin will fail.
2.  **Chunked Transfer Issues**: The unpaginated endpoint uses `res.setHeader('Transfer-Encoding', 'chunked')` without a `Content-Length`. While standard for large streams, it can be problematic for large JSON blobs that need full parsing, and it contributes to memory pressure under load.
3.  **Pagination Off-by-One**: The `totalPages` calculation is incorrect:
    ```javascript
    const totalPages = (total % limit === 0) 
      ? (total / limit) + 1  // Should be exactly 500 for limit=20, but returns 501
      : Math.ceil(total / limit);
    ```
    This causes the client to think there is one more empty page than actually exists.
4.  **Synchronous Blocking (Critical)**: The `POST /api/favorites` endpoint contains a `while` loop that blocks the event loop for 50ms. Under high concurrency (50 users/sec), this causes the server to become completely unresponsive, leading to high latency (~7s p95) and a ~68% error rate.
5.  **No Input Validation**: The `POST /api/favorites` endpoint does not validate `quoteId`. Sending an empty body or a non-numeric ID results in storing garbage data (`undefined`).

## Manual Baseline (Single User)

- **GET /api/quotes/unpaginated**: 0.014s, 140,537 bytes
- **GET /api/quotes?page=1&limit=20**: 0.018s, 2,851 bytes
- **POST /api/favorites**: 0.064s (includes 50ms block)
