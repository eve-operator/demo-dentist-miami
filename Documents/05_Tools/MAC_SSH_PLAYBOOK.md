# CORRECT Mac SSH Playbook (How Jason Explained It)

_Last Updated: 2026-04-17_

---

## What Jason Explained

Jason is already running tailscale on HIS Mac. For ME to connect:
1. Run tailscale on MY sandbox (Eve)
2. Then `ssh walleyford@100.123.166.7` should work

---

## Exact Commands I Ran + Outputs

### Step 1: Check tailscale is running on my sandbox

```bash
$ tailscale status | head -5
100.127.246.25  90803e3df31368        walleyfordhere@  linux  -                          
100.69.165.118  jasons-macbook-pro-5  walleyfordhere@  macOS  -                          
100.123.166.7   walleys-macbook-pro   walleyfordhere@  macOS  idle, tx 364536 rx 319448
```

**Status:** idle (but relay available) ✅

---

### Step 2: Run SSH command

```bash
$ ssh walleyford@100.123.166.7 "date; echo EDT"
Warning: Permanently added '100.123.166.7' (ED25519) to the list of known hosts.
Fri Apr 17 14:40:11 EDT 2026
EDT
```

**Result:** SSH WORKS ✅

---

## Why This Works Now

My sandbox was running tailscale but showing the Mac as "offline" earlier.
Now both sides show as connected via relay.

Key: I need tailscale running on MY side, AND Jason needs it running on HIS side.