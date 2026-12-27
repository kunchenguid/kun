---
source: x
id: 2137049970826158537
url: "https://x.com/kunchenguid/status/2137049970826158537"
created_at: "2026-12-27T04:56:32.000Z"
type: reply
conversation_id: 2137041182400413996
thread_complete: false
thread_note: one-hop replied_to/quoted context only; full conversation not walked
parent_urls:
  - "https://x.com/tinkermight/status/2137044992229278101"
parents:
  - id: 2137044992229278101
    author: tinkermight
    url: "https://x.com/tinkermight/status/2137044992229278101"
    type: replied_to
---

### @tinkermight

@kunchenguid do u have a diagram to show how those machine are connected, what's running on each one of them, and how does the orchestration get handled

### @kunchenguid

@tinkermight yeah it's a very simple topology. all devices i mentioned are in my tailscale, and they all connect to my mac mini which runs first mate as the orchestrator

they can also connect to each other via SSH if needed to but most of the time it's first mate orchestrating everything
