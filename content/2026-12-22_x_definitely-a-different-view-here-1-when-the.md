---
source: x
id: 2135253805017243783
url: "https://x.com/kunchenguid/status/2135253805017243783"
created_at: "2026-12-22T05:59:12.000Z"
type: reply
conversation_id: 2135244021744460110
thread_complete: false
thread_note: one-hop replied_to/quoted context only; full conversation not walked
parent_urls:
  - "https://x.com/CompleteSkeptic/status/2135244021744460110"
parents:
  - id: 2135244021744460110
    author: CompleteSkeptic
    url: "https://x.com/CompleteSkeptic/status/2135244021744460110"
    type: replied_to
---

### @CompleteSkeptic

believe it or not, this is an incredibly PRO-user move...

structured outputs are a giant footgun for users and erroring is almost always better

simple explanation: if the model outputs syntactically invalid outputs, it is (by definition) confused, and forcing it to be syntactically valid will likely make it even worse semantically (which is the whole point of LLMs)

(don't get me started on how this crap became a standard!!! 💢 )

### @kunchenguid

definitely a different view here

1. when the model gives invalid json, sometimes it’s confused yes. but sometimes it’s just dumb and it’s a mistake 

2. when the model doesn’t guarantee schema, every callsite will then have to check it any way. for deterministic applications this is pure headache and developers would have preferred for this to happen behind the api
