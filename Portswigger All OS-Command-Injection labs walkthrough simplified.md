## Shell Chaining & Injection Concepts (With Examples)

- **Semicolon (`;`) — Sequential execution regardless of prior command status:**
  ```text
  id; uname -a
  ```
- **Pipe (`|`) — Pipeline passing standard output from one command into another:**
  ```text
  ls -la | grep config
  ```
- **Logical OR (`||`) — Conditional execution when the preceding command fails:**
  ```text
  cat /nonexistent_file || id
  ```
- **Logical AND (`&&`) — Conditional execution when the preceding command succeeds:**
  ```text
  true && id
  ```
- **Ampersand (`&`) — Background execution in shell environments:**
  ```text
  sleep 3 & id
  ```
- **Command substitution (`$(...)` / `` `...` ``) — Subshell execution substituting output inline:**
  ```text
  echo "user=$(id)"
  ```
  ```text
  echo "kernel=`uname -s`"
  ```
- **Blind observation — Time-based delays or output redirection to web-accessible paths when responses omit command output:**
  ```text
  ; sleep 5
  ```
  ```text
  ; id > /var/www/html/out.txt
  ```
- **Input surface — Audit every request parameter, header, and serialized field that may reach a system call:**
  ```http
  POST /api/export HTTP/1.1
  Host: example.local
  X-Export-Format: pdf; id
  Content-Type: application/json

  {"filename":"report.pdf$(id)","options":{"compression":"zip; sleep 3"}}
  ```

## Remediation

- **Avoid invoking OS shells (`sh`/`bash`/`cmd.exe`) from application code; use language-native libraries or safe process execution APIs with strict argument allowlists:**
  ```python
  import subprocess

  # Safe: passes arguments directly as a list without invoking a shell
  subprocess.run(["ping", "-c", "2", "127.0.0.1"], check=True)
  ```
- **Validate and normalize inputs against expected formats before any system interaction:**
  ```python
  import re

  def is_valid_host(value: str) -> bool:
      return bool(re.fullmatch(r"[A-Za-z0-9.-]{1,253}", value))
  ```
