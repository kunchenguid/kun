---
source: x
id: 2138451267307630935
url: "https://x.com/kunchenguid/status/2138451267307630935"
created_at: "2026-12-31T01:44:47.000Z"
type: quote
conversation_id: 2138440371462148273
thread_complete: true
parent_urls:
  - "https://x.com/kunchenguid/status/2138451128358691246"
  - "https://x.com/pdevito3/status/2138444213150961773"
parents:
  - id: 2138451128358691246
    author: kunchenguid
    url: "https://x.com/kunchenguid/status/2138451128358691246"
    type: quoted
  - id: 2138444213150961773
    author: pdevito3
    url: "https://x.com/pdevito3/status/2138444213150961773"
    type: replied_to
---

### @kunchenguid

1. make the execution extremely efficient. not everything needs to run every time. and most compilers, linters, formatters etc that were built more than 3 years ago are outdated. use new ones optimized for agents

2. use a task scheduler (infinitary comes with one out of the box) so there won’t be too much things running in parallel exhausting the machine. they get queued instead

3. heavy test runs execute in CI (mine runs in my self hosted local machines)

### @pdevito3

@kunchenguid What’s the trick here with how theyre operating? Even with maxed-out hardware, I’d think they get capped eventually (verifying a few dozen feature worktrees at once,possibly spinning up docker infra or iPhone simulators or whatever it might be). Gotta be something else happening?

### @kunchenguid

@pdevito3 https://t.co/5BlTOou12R https://t.co/C8IjcT2X2i
