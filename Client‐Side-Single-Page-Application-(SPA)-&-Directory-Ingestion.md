### Folder Ingestion & Recursive Traversal
Traditional web applications require uploading directories to the server via multi-part form requests, which uses server resources and disk space. SEC-LINTER is entirely client-driven: it reads, filters, and prepares project structures in-memory before sending them to the stateless `/analyze` endpoint.

To read dropped folders, `script.js` uses the HTML5 FileSystem API. It converts dropped items into entries using `webkitGetAsEntry()` and traverses directories recursively:

```javascript
async function traverseDirectory(entry, fileList) {
    if (entry.isFile) {
        const file = await new Promise((resolve) => entry.file(resolve));
        if (file.size > 2 * 1024 * 1024) {
            appendSystemLog(`SKIPPED: [${file.name}] - FILE EXCEEDS 2MB LIMIT.`);
            return;
        }
        const ext = file.name.split('.').pop().toLowerCase();
        const isGitIgnore = file.name === '.gitignore';
        const allowed = ['py', 'js', 'html', 'txt', 'json', 'env', 'yml', 'yaml', 'conf', 'ini', 'gitignore'];
        if (allowed.includes(ext) || isGitIgnore) {
            const text = await file.text();
            fileList.push({ filename: entry.fullPath.substring(1), code: text });
        }
    } else if (entry.isDirectory) {
        const ignored = ['.git', 'node_modules', 'venv', 'env', '__pycache__', '.idea', '.vscode'];
        if (ignored.includes(entry.name)) return;
        const reader = entry.createReader();
        const entries = await new Promise((resolve) => reader.readEntries(resolve));
        for (const childEntry of entries) {
            await traverseDirectory(childEntry, fileList);
        }
    }
}
```

### Security Limits (Memory Guards)
* **File Size Guard**: During directory recursive traversal, any file exceeding **2MB** is automatically skipped. This prevents the browser from freezing when reading large assets or database files in-memory.
* **Graceful Error Handling**: If the server rejects the request (e.g., Payload Too Large `413`, Rate Limit `429`, or server offline), the UI gracefully captures the error and displays a clear error warning instead of locking.

---