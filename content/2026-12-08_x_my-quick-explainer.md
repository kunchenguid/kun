---
source: x
id: 2130405854893711820
url: "https://x.com/kunchenguid/status/2130405854893711820"
created_at: "2026-12-08T20:55:11.000Z"
type: quote
conversation_id: 2130404797375262847
thread_complete: true
parent_urls:
  - "https://x.com/kunchenguid/status/2130221564482535474"
  - "https://x.com/i/status/2130404797375262847"
parents:
  - id: 2130221564482535474
    author: kunchenguid
    url: "https://x.com/kunchenguid/status/2130221564482535474"
    type: quoted
  - id: 2130404797375262847
    author: unknown
    url: "https://x.com/i/status/2130404797375262847"
    type: replied_to
---

### @kunchenguid

software factory crash course

agent harness = LLM calls + prompts + tools that allow the agent to do stuff

"claude -p" is a good pure agent harness. pi runtime is another good example. at this point, most people should just grab an existing harness

cloud sandboxes are becoming part of the agent harnesses too, as they primarily serves the agents

human harness = UI that makes it easy for humans to interact with agents

unlike agent harnesses which are built to empower agents, human harnesses primarily serves the human's needs

most ADEs are tackling the human harness problem. i think there's a lot more to innovate here

repo harness = rules that keep your codebase good even when the humans and agents are bad

good lint rules, good test suites, good CI workflow architecture - these have tremendous value and LLMs aren't inherently good at these because post-training does not reward long term maintenance right now

i'd say most people aren't investing enough in their repo harnesses yet

software factory = a random permutation of the above someone put together that may work well for a specific team and for a point in time

but as LLMs, humans and repos all evolve, the specific permutation inevitably falls apart and requires constant maintenance to keep up

so what you need is not the factory, but people who can continuously figure out what the right factory should be for your team. this is why almost every "software factory" businesses became an FDE business

crash course done. thank you

### @unknown

Wrote about what the "software factory" is, and is not.

For one: it's not a new term. It's been around since 1968. Versions of it have been built in the past, then abandoned, the learning usually being "just follow sensible engineering practices"

Will it be the same now? https://t.co/Ey10lQ3BGf

### @kunchenguid

@GergelyOrosz my quick explainer - https://t.co/JpraJdHDrO
