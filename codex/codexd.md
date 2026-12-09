File name: `codexd`

Alias for `codex --dangerously-bypass-approvals-and-sandbox` in the current directory.

```bash
codex --dangerously-bypass-approvals-and-sandbox
```

---

Permissions (`555` = read + execute):
```bash
sudo chmod 555 /usr/local/bin/codexd
```

Location of the file: `/usr/local/bin/`

---

Setup script (creates the file with its content and sets permissions):

Note: requires root session in terminal

```bash
#!/bin/bash
set -e

sudo tee /usr/local/bin/codexd > /dev/null <<'EOF'
#!/bin/bash
exec codex --dangerously-bypass-approvals-and-sandbox "$@"
EOF

sudo chmod 555 /usr/local/bin/codexd
```
