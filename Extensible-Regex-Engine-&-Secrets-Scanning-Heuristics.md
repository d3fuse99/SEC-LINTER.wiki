### Overview
While AST analysis is ideal for structured languages like Python, flat files, configuration templates, logs, and client-side JavaScript require high-speed pattern-matching. SEC-LINTER implements an optimized regular expression engine that scans lines in parallel to detect high-entropy keys, tokens, and client-side security risks.

### Core Secret RegEx Patterns

SEC-LINTER scans for widely used credentials using highly optimized signatures:

* **AWS Access Keys**: matches the standard pattern `AKIA[0-9A-Z]{16}`.
* **Telegram Bot Tokens**: matches bot API credentials `[0-9]{9,10}:[a-zA-Z0-9_-]{35}`.
* **Slack Webhooks**: scans for webhook URLs `https://hooks\.slack\.com/services/...`.
* **Google Cloud Keys**: matches GCP API tokens `AIza[0-9A-Za-z\-_]{35}`.
* **Stripe Live Keys**: matches production Stripe keys `sk_live_[0-9a-zA-Z]{24}`.

### Entropy Verification (Shannon Entropy)
To eliminate developer alert fatigue caused by dummy or placeholder configurations (such as `const database_key = "standard"`), SEC-LINTER computes the Shannon entropy score for each matched string:

```python
import math

def calculate_entropy(s):
    if not s:
        return 0
    entropy = 0
    for x in range(256):
        p_x = float(s.count(chr(x))) / len(s)
        if p_x > 0:
            entropy += - p_x * math.log(p_x, 2)
    return entropy
```

If the entropy of the assigned string is less than 3.2, the string is categorized as a low-entropy configuration placeholder rather than a random secret key, suppressing false-positive warnings.

### Robust JS HTML Injection Patterns
To capture JavaScript XSS bypass attempts using bracket accessors or ES6 template literals (such as ``element[`inner${'HTML'}`] = "payload"``), SEC-LINTER employs a hardened regular expression:

```json
{
  "pattern": "(?:\\.innerHTML|\\[\\s*(?:['\"`]*innerHTML['\"`]*|['\"`]*inner['\"`]*\\s*(?:\\+|\\$\\{\\s*['\"`]*)\\s*['\"`]*HTML['\"`]*(?:\\s*\\})?)\\s*\\])\\s*="
}
```

This prevents common front-end obfuscation techniques from evading regular expression matching.

---