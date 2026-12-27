---
source: x
id: 2137041182400413996
url: "https://x.com/kunchenguid/status/2137041182400413996"
created_at: "2026-12-27T04:21:36.000Z"
type: post
conversation_id: 2137041182400413996
thread_complete: true
---

### @kunchenguid

is your agent fleet resilient enough to survive a complete power outage? i just had a blackout that helped stress test my setup, here’s what happened -

my primary first mate runs on my mac mini and it was cut off abruptly 

my wifi continued to work as they are on a backup battery system

my macbook was fine, and some agents were running on it - they continued but they couldn’t report progress to first mate. messages queued in their outbox and they continued to do their work otherwise

my phone usually connected to my mac mini’s first mate, but since mac mini is down, it couldn’t. but it knew my macbook exists and has a copy of infinitary’s db, so it asked me whether i want to promote the macbook to become the first mate. i chose no because power would usually come back soon

i then went to take a nap

40 minutes later, power came back. mac mini auto came back on because i had set its behavior to always power on by itself. it auto logged in as well and started infinitary

first mate then came back, started running, realized it had a blackout and started resuming work

messages queued by agents on my macbook automatically went through to the first mate and orchestration continued

a few minutes later, push notifications on my phone woke me up from my nap. a bunch of PRs started merging. some decisions to be made. entire fleet on full cylinders again like nothing happened

best thing of all this was that i didn’t have to do a single thing for the recovery. it’s a great feeling to have the peace of mind that i can leave the agent fleet completely unattended and they are going to work for as long as they can
