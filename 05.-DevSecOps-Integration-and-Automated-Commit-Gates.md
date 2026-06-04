### Blocking Local Git Commit Gates
To enforce zero-trust security pipelines, SEC-LINTER can be executed directly as a Git `pre-commit` hook. When configured, it scans modified files in the stage area. If any issue of **HIGH** or **MEDIUM** severity is detected, the script exits with a non-zero code (`sys.exit(1)`), blocking the commit.

### Pre-Commit Script Hook
To set up SEC-LINTER as an automated gate, developers can place the following shell script inside `.git/hooks/pre-commit`:

```bash
#!/bin/sh
python server.py --cli .
```

### Architectural Limitations
* **JavaScript Syntax Validation**: Since the backend runs entirely on Python's standard libraries, there is no native JS parser available. JavaScript files are scanned solely using advanced regex heuristics. To resolve syntax verification, the pre-commit pipeline can run parallel linters (such as ESLint) alongside SEC-LINTER.