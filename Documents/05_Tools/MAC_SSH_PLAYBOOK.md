# Mac SSH Access Playbook

_Last Updated: 2026-04-17_

---

## Why This Matters

SSH to the Mac lets me:
- Use Jason's logged-in browser tabs (ChatGPT, Claude, etc)
- Run locally installed tools (Cursor, gh CLI, etc)
- Access environment variables and credentials

---

## Step-by-Step SSH Access

### Phase 1: Jason's Mac (MUST RUN FIRST)

Jason runs this in his Mac terminal:

```bash
# 1. Start Tailscale (required for network connectivity)
sudo /opt/homebrew/bin/tailscaled --state=/var/lib/tailscale/tailscaled.state

# 2. Verify it's running
tailscale status
```

**Expected output:** Should show "Tailscale is running"

---

### Phase 2: From Eve (Sandbox)

Once Jason confirms Tailscale is running:

```bash
# 3. Test SSH connection
ssh walleyford@100.123.166.7 "echo test"

# 4. Verify gh CLI works
ssh walleyford@100.123.166.7 "export PATH=/usr/local/bin:/opt/homebrew/bin:\$PATH && gh auth status"
```

---

## Verification Commands

| Check | Command | Expected |
|-------|---------|----------|
| Tailscale running (Mac) | `tailscale status` | "Running" or "Online" |
| SSH reaches Mac | `ssh walleyford@100.123.166.7 "echo test"` | Returns "test" |
| gh CLI works | `ssh walleyford@100.123.166.7 "gh --version"` | Returns gh version |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "Connection timed out" | Jason not running Tailscale. Ask him to start it. |
| "Permission denied" | Check ~/.ssh keys or use password |
| "gh: command not found" | Add `PATH=/usr/local/bin:/opt/homebrew/bin:$PATH` |

---

## Current Status

- [ ] Tailscale needs to be RUNNING on Mac before SSH works
- [ ] Verified working from Jason's side  
- [ ] Not working from Eve sandbox yet - times out with 'Connection timed out'

### Suspected Issue
Network path from sandbox (90803e3df31368) to 100.123.166.7:22 may be blocked in sandbox network.

### Next Steps
1. Jason runs Tailscale
2. Jason runs verification commands and confirms success
3. Investigate network path