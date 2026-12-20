---
source: x
id: 2134412049069519160
url: "https://x.com/kunchenguid/status/2134412049069519160"
created_at: "2026-12-19T22:14:22.000Z"
type: reply
conversation_id: 2131960149325783486
thread_complete: false
thread_note: one-hop replied_to/quoted context only; full conversation not walked
parent_urls:
  - "https://x.com/daniel_cassian/status/2134405442176733482"
parents:
  - id: 2134405442176733482
    author: daniel_cassian
    url: "https://x.com/daniel_cassian/status/2134405442176733482"
    type: replied_to
---

### @daniel_cassian

@kunchenguid @gamedev26 @getinfinitary Not really. I started a task and the implementation was wrong, so in that bottom bar i told it that's incorrect so it started a new one. Then looking through cards the new one was also wrong...so in total i had like 5 cards

### @kunchenguid

yeah this sounds like you ended up with overlapping tasks. it depends on how you prompted it and what models were handling it

if you are simply sending some feedback to correct an output, you can do it inside the card thread - this goes to the existing crewmate, which should not start a new task. then you can always stay with that one card

if you think something's not quite right, you can use "/feedback" in the app to submit a report which can help debug
