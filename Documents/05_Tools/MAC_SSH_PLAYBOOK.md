# Mac SSH Access Playbook

_Last Updated: 2026-04-17_

---

## Why This Matters

SSH to the Mac lets me:
- Use Jason's logged-in browser tabs (ChatGPT, Claude, etc)
- Run locally installed tools (Cursor, gh CLI, etc)
- Access environment variables and credentials

---

## CORRECT Step-by-Step SSH Access

### Phase 1: Eve's Sandbox (RUN FIRST - Already Done)

```bash
# Eve runs this on HER sandbox (ALREADY RUNNING):
tailscale up

# Verify:
tailscale status
```

Eve's status should show "active; relay" 

---

### Phase 2: Jason's Mac (MUST RUN)

Jason runs this in his Mac terminal:

```bash
# 1. Start Tailscale (required for network connectivity)
sudo /opt/homebrew/bin/tailscaled --state=/var/lib/tailscale/tailscaled.state

# 2. Verify it's running - shows "active; relay"
tailscale status
```

**Expected output:** Should show "active; relay" next to his Mac

---

### Phase 3: From Eve (Sandbox)

Once Jason confirms Tailscale is running with `tailscale status`:

```bash
# 3. Test SSH connection
ssh walleyford@100.123.166.7 "echo test"

# 4. Verify gh CLI works
ssh walleyford@100.123.166.7 "export PATH=/usr/local/bin:/opt/homebrew/bin:\$PATH && gh auth status"
```

---

## Current Status

- [x] Eve's Tailscale: RUNNING
- [ ] Jason's Tailscale: OFFLINE (needs to start)
- [ ] SSH: Waiting for Jason's Tailscale to start

---

## Verification Commands

| Check | Command | Expected |
|-------|---------|----------|
| Eve Tailscale running | `tailscale status` | Shows "active; relay" |
| Jason Tailscale running | Jason runs `tailscale status` | Shows "active; relay" for his Mac |
| SSH reaches Mac | `ssh walleyford@100.123.166.7 "echo test"` | Returns "test" |
| gh CLI works | `ssh walleyford@100.123.166.7 "gh --version"` | Returns gh version |

---

## The Key Point

**Jason:** You need to RUN tailscale on YOUR Mac (the one you want me to connect to).
**Eve:** Already has tailscale running on sandbox.

If Jason's Tailscale is showing "offline" in `tailscale status` output, that's why SSH fails.