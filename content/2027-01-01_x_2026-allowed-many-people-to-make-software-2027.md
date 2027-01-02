---
source: x
id: 2139104579002446326
url: "https://x.com/kunchenguid/status/2139104579002446326"
created_at: "2027-01-01T21:00:48.000Z"
type: post
conversation_id: 2139104579002446326
thread_complete: true
---

### @kunchenguid

2026 allowed many people to make software. 2027 is when a lot more people will start doing data science and machine learning

a good starting point is evals. it’s becoming a baseline skill for people working with agents

here’s a prompt you can do

“i want to comprehensively understand the effect of … <skill/system prompt/tool/mcp> on my workflow. design how to use my real agent sessions to build a dataset and run a rigorous evaluation”

don’t prescribe too much of the “how” - it’s better to let the model figure that out on the fly based on what you are trying to eval and what’s in your data. opus level models and above should all be very good at this already

if the eval shows the thing is bad, and you want to improve it, then do this prompt:

“do a proper holdout on the eval and start hillclimbing it through modifications i can do in my setup. keep iterating until we have exhausted valid hypotheses that can further improve”

especially for people who have custom agentic workflows, be prepared to run a lot of these because this is almost the new software development now that most software is run by agents
