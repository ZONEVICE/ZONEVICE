File name: `codexdr`

Alias for `codex resume --dangerously-bypass-approvals-and-sandbox` in the current directory.

```bash
codex resume --dangerously-bypass-approvals-and-sandbox
```

Opens the session picker for the current directory. Additional arguments are forwarded to Codex (for example, `codexdr --last` resumes the most recent session).

---

Permissions (`555` = read + execute):
```bash
sudo chmod 555 /usr/local/bin/codexdr
```

Location of the file: `/usr/local/bin/`

---

Setup script (creates the file with its content and sets permissions):

Note: requires root session in terminal

```bash
#!/bin/bash
set -e

sudo tee /usr/local/bin/codexdr > /dev/null <<'EOF'
#!/bin/bash
exec codex resume --dangerously-bypass-approvals-and-sandbox "$@"
EOF

sudo chmod 555 /usr/local/bin/codexdr
```
