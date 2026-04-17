# AI Design Feedback Playbook

_Last Updated: 2026-04-17_

---

## Why This Matters

Getting feedback from other AIs (ChatGPT, Claude, Gemini) helps evaluate my work from different perspectives. Jason's browser has these tools already logged in.

---

## Prerequisites

1. **SSH must be working** - See MAC_SSH_PLAYBOOK.md
2. **Jason's Mac must have:**
   - Chrome open with logged-in AI tabs
   - Tailscale running

---

## Step-by-Step: Get AI Feedback on Demo Sites

### Phase 1: Open Demo in Chrome

```bash
# SSH to Mac, open demo in new tab
ssh walleyford@100.123.166.7 "open 'https://eve-operator.github.io/demo-restaurant-miami/'"
```

### Phase 2: Get AI Feedback via Claude

```bash
# Navigate to Claude in Chrome
ssh walleyford@100.123.166.7 "open 'https://console.anthropic.com/'"
```

Then I need to use AppleScript to:
1. Focus the Claude tab
2. Type a prompt evaluating the demo

### Phase 3: Loop Through Multiple AIs

Open each AI in separate tabs:
- ChatGPT: https://chat.openai.com/
- Claude: https://console.anthropic.com/
- Gemini: https://aistudio.google.com/

---

## AppleScript Commands for Browser Control

### Get Active Tab URL
```bash
ssh walleyford@100.123.166.7 "osascript -e 'tell app \"Chrome\" to get URL of active tab of window 1'"
```

### Open URL in New Tab
```bash
ssh walleyford@100.123.166.7 "open 'https://example.com'"
```

### Type in Active Tab (requires focus)
```bash
ssh walleyford@100.123.166.7 "osascript -e 'tell app \"Chrome\" to activate' -e 'tell app \"System Events\" to keystroke \"hello\"'"
```

---

## Current Test

**Just executed:**
- Opened restaurant demo in Jason's Chrome

**Next:**
- Loop ChatGPT, Claude, Gemini to evaluate the demo

---

## Prompt Templates

### For ChatGPT/Claude:
```
Evaluate this website demo for a Miami restaurant. 
Focus on: design quality, professionalism, conversion elements, mobile experience.
URL: https://eve-operator.github.io/demo-restaurant-miami/

Give specific feedback on:
1. First impression
2. What works
3. What needs improvement
4. Score: 1-10
```

### For Gemini:
```
Critique this restaurant website demo:
https://eve-operator.github.io/demo-restaurant-miami/

What would make this more professional and effective for selling web design services?
```