---
source: x
id: 2138451128358691246
url: "https://x.com/kunchenguid/status/2138451128358691246"
created_at: "2026-12-31T01:44:14.000Z"
type: reply
conversation_id: 2138440371462148273
thread_complete: false
thread_note: one-hop replied_to/quoted context only; full conversation not walked
parent_urls:
  - "https://x.com/Stephen_DFI/status/2138443921067999467"
parents:
  - id: 2138443921067999467
    author: Stephen_DFI
    url: "https://x.com/Stephen_DFI/status/2138443921067999467"
    type: replied_to
---

### @Stephen_DFI

@kunchenguid How though? My tests eat all my machine's resources if I run even close to that amount

### @kunchenguid

1. make the execution extremely efficient. not everything needs to run every time. and most compilers, linters, formatters etc that were built more than 3 years ago are outdated. use new ones optimized for agents

2. use a task scheduler (infinitary comes with one out of the box) so there won’t be too much things running in parallel exhausting the machine. they get queued instead

3. heavy test runs execute in CI (mine runs in my self hosted local machines)
