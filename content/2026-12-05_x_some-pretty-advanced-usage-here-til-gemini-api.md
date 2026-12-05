---
source: x
id: 2129124584263975146
url: "https://x.com/kunchenguid/status/2129124584263975146"
created_at: "2026-12-05T08:03:52.000Z"
type: reply
conversation_id: 2129113819582546180
thread_complete: false
thread_note: one-hop replied_to/quoted context only; full conversation not walked
parent_urls:
  - "https://x.com/ssbrouhard/status/2129113819582546180"
parents:
  - id: 2129113819582546180
    author: ssbrouhard
    url: "https://x.com/ssbrouhard/status/2129113819582546180"
    type: replied_to
---

### @ssbrouhard

Using @kunchenguid's @getinfinitary and paying for Google AI Pro or Ultra? Your plan includes monthly developer credits: $10 on Pro, $40 on Ultra 5x, and $100 on Ultra 20x!

Google’s plan breakdown: https://t.co/JQKbhEpDub

I hooked the Gemini API CLI up to Infinitary and a crewmate on my Mac mini made this quick demo image from one prompt: “A friendly robot mascot for a developer tool.” The CLI is very capable!

To try it, sign in with the Google account that has your subscription and claim the credits for the billing account linked to your Gemini API project. Claim your credits.

Then paste this whole prompt into Infinitary’s first mate:

"Set up Google’s Gemini API CLI on the machine where my Infinitary crewmates run. Check whether gemini-api is installed. Install or update it to the latest official release from https://t.co/vr8dNzzdmE and verify the version.

Use the Google Cloud project linked to the billing account where I claimed my credits. If Antigravity already uses gemini-api with that project on this machine, reuse its configuration and saved key. Otherwise, walk me through creating a Gemini API key for that project and saving it locally with gemini-api configure. I’ll enter the key privately in my terminal. Keep it out of chat, logs, and the runbook. 

Create an Infinitary runbook so crewmates know where and how to use the CLI. Then have a crewmate run gemini-api --version in its own shell, create the assets folder if needed and ship it!"

💡Use Codex computer use or any agent with @trycua  to speed up the process if generating Gemini API key or Google Cloud Project for the first time.

### @kunchenguid

@ssbrouhard @getinfinitary some pretty advanced usage here! 

TIL gemini api cli is a complete different thing from antigravity cli lol 😂
