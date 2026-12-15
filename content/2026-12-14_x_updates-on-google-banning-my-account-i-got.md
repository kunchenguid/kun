---
source: x
id: 2132557921666081089
url: "https://x.com/kunchenguid/status/2132557921666081089"
created_at: "2026-12-14T19:26:44.000Z"
type: quote
conversation_id: 2132557921666081089
thread_complete: true
parent_urls:
  - "https://x.com/kunchenguid/status/2130788395710562415"
parents:
  - id: 2130788395710562415
    author: kunchenguid
    url: "https://x.com/kunchenguid/status/2130788395710562415"
    type: quoted
---

### @kunchenguid

google just suspended my AI ultra subscription just as I started to praise their recent change allowing more flexible integration of antigravity in 3rd party apps

i've only used a single account, no pooling, no proxy, no inspecting oauth token, no calling backend APIs. every request is strictly done through agy acp - literally nothing else. everything is strictly following the updated terms

until google can sort out their mess with what their policy actually is, i strongly recommend everyone to avoid subscribing to any of google's AI plans, because this is unusable

### @kunchenguid

updates on google banning my account - i got some info which i think is useful for anyone using antigravity in a custom setup

most importantly, the last terms update made it sound like as long as you use agy cli or acp then you are fine, but that's NOT the case! 

many officially supported commands in "agy acp" WILL get you banned, such as using the "--agent" argument that sets a custom config, which is what i unknowingly did

i still haven't got a full clarification for what is ok vs not yet. as of now, agy is basically a minefield that can blow up on you and you have no real way to know what's safe vs not

my advice for google is below. it may sound a bit blunt but take it from a friendly developer who's been frustrated just one too many times -

1. stop centering your strategy around your harness

right now you are a power plant who says "my electricity only works if you use my dishwasher" - it shouldn't take a genius to see this is a ridiculous strategy

having a first party harness is table stakes, not your competitive advantage. your edge is going to be great models which only you can build. use that to collaborate with the ecosystem instead of competing with them and making your models hard to use

antigravity should be an asset, but your strategy of forcing user choice made it a liability

2. clean up your mess

i honestly thought the last round of terms update nailed this, until i walked into the minefield and got blown up

you are a trillion dollar company and you release a command line tool whose officially supported commands get your users banned? is this acceptable by your standards?

how about not expose commands that can get people banned? how about rejecting calls that you don't allow, instead of accepting them and then blame your users for doing what your tool says they can do?

3. you have a great team. this is a failure in leadership

people like @rodydavis are absolute beasts helping the community non-stop. people who have criticism towards google should look towards their leadership, not people who are fixing the mess created by a poor strategy

fix your OKRs and KPIs. no one should goal on antigravity adoption and everyone should goal on total gemini model usage if you want your AI to succeed
