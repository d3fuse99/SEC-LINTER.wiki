### ThreadingHTTPServer Architecture
To run locally without external frameworks like Flask or FastAPI, SEC-LINTER leverages Python's built-in `http.server.ThreadingHTTPServer`. 

A standard `HTTPServer` operates in a single thread, processing requests sequentially. If a developer uploads a large folder containing dozens of files, a single-threaded server would block, rendering the web interface unresponsive. `ThreadingHTTPServer` spawns a new OS thread for each incoming connection, ensuring that file parsing and AST traversal do not block browser rendering or other concurrent requests.

### Database Persistence & WAL Mode
Rate-limiting logs are persisted locally using SQLite (`rate_limits.db`) [4]. To handle concurrency and prevent write-locking under multi-threaded request processing, the database is configured in Write-Ahead Logging (WAL) mode:

```python
import sqlite3

def init_db():
    conn = sqlite3.connect('rate_limits.db', timeout=5.0)
    cursor = conn.cursor()
    cursor.execute('PRAGMA auto_vacuum = FULL')
    cursor.execute('CREATE TABLE IF NOT EXISTS limits (ip TEXT, timestamp REAL)')
    cursor.execute('PRAGMA journal_mode=WAL')
    cursor.execute('PRAGMA synchronous=NORMAL')
    conn.commit()
    conn.close()
```

* **`auto_vacuum = FULL`**: Prevents database fragmentation and physical file bloating on disk by automatically vacuuming deleted rate-limit rows.
* **`timeout=5.0`**: Prevents threads from crashing with immediate locking exceptions when waiting to write logs.

---
