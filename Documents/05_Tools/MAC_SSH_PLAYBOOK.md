# Mac SSH Access Playbook

_Last Updated: 2026-04-17_

---

## Why This Matters

SSH to the Mac lets me:
- Use Jason's logged-in browser tabs (ChatGPT, Claude, etc)
- Run locally installed tools (Cursor, gh CLI, etc)
- Access environment variables and credentials

---

## Step-by-Step SSH Access (CORRECT)

### Phase 1: Eve's Sandbox (RUN FIRST)

Eve runs this:

```bash
# Check if tailscale is running
tailscale status
```

If not running:

```bash
tailscale up
```

**Status should show:** "active; relay" next to sandbox

---

### Phase 2: Jason's Mac (MUST RUN)

Jason runs this in his Mac terminal:

```bash
# Start Tailscale
sudo /opt/homebrew/bin/tailscaled --state=/var/lib/tailscale/tailscaled.state

# Check status - should show as "active" or "online"
tailscale status
```

---

### Phase 3: From Eve's Sandbox

```bash
# Test SSH connection
ssh walleyford@100.123.166.7 "echo test"

# Run commands on Mac
ssh walleyford@100.123.166.7 "export PATH=/usr/local/bin:/opt/homebrew/bin:\$PATH && gh auth status"
```

---

## Current Status

- [x] Eve's Tailscale: RUNNING (100.127.246.25)
- [x] Jason's Tailscale: RUNNING (100.123.166.7)
- [x] SSH: Working ✅

---

## Verification Commands

| Check | Command | Expected |
|-------|---------|----------|
| Eve Tailscale running | `tailscale status` | Shows "active; relay" |
| Jason Tailscale running | `tailscale status` | Shows "active; relay" |
| SSH reaches Mac | `ssh walleyford@100.123.166.7 "echo test"` | Returns "test" |
| gh CLI works | `ssh walleyford@100.123.166.7 "gh --version"` | Returns gh version |

---

## Key Insight

**BOTH sides need tailscale running!**

- Eve's sandbox (90803e3df31368): runs tailscale
- Jason's Mac (walleys-macbook-pro): must run tailscaled

When both show "active; relay", SSH works.