---
source: x
id: 2134029769838850238
url: "https://x.com/kunchenguid/status/2134029769838850238"
created_at: "2026-12-18T20:55:20.000Z"
type: reply
conversation_id: 2133994803113128297
thread_complete: false
thread_note: one-hop replied_to/quoted context only; full conversation not walked
parent_urls:
  - "https://x.com/jayparkcanada/status/2134013164400296191"
parents:
  - id: 2134013164400296191
    author: jayparkcanada
    url: "https://x.com/jayparkcanada/status/2134013164400296191"
    type: replied_to
---

### @jayparkcanada

@kunchenguid Update: found the cause. Not the standby memory leak. Two returned merge cards waiting on checks, on tasks with 499+ events, hit the reworkHeld loop and stalled startup after task-channel. Cleared their wait and it starts in 2.8s at ~530 MB. Details + workaround in #1204

### @kunchenguid

@jayparkcanada @getinfinitary thanks for the report! taking a look asap
