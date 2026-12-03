---
source: youtube
id: MSbacZ99E14
url: "https://www.youtube.com/watch?v=MSbacZ99E14"
created_at: "2026-09-13T14:12:43+00:00"
type: youtube_video
conversation_id: null
thread_complete: true
title: High Throughput Agentic Engineering with Kun
---

# High Throughput Agentic Engineering with Kun

## Description

Find everything from me: https://linktr.ee/kunchenguid

my discord server: https://discord.gg/Wsy2NpnZDu
firstmate: https://github.com/kunchenguid/firstmate

--------

Chapters:
00:00 Intro
00:50 Firstmate
03:37 First task
04:58 Remove distractions
06:34 Crewmates
07:12 Model routing
11:49 More tasks
15:56 Task tracking
22:07 Second mates
25:31 Interactive prototypes
29:26 Discord and X relay
32:49 Context window management
37:51 Yolo merge vs no mistakes
40:58 Giving feedback
43:40 Catching up
46:41 More decision making
51:08 PR with no mistakes

## Transcript

0:00 Hi everyone, or should I say hi
0:02 captains? Many of you might have already
0:04 watched my previous videos because they
0:06 got more than a million views. If you
0:08 haven't yet, my name is Kuhn. I was an
0:11 L8 principal engineer previously at
0:13 Meta, Microsoft, and Atlassian. My
0:15 previous videos shared a lot of the
0:18 basics about agentic engineering. So
0:20 this time I'm hoping to share a more
0:22 advanced workflow focusing on high
0:25 throughput multitasking through a large
0:27 number of agents. I walk through it by
0:30 just showing you how I get some real
0:32 work done. Let's jump in.
0:34 As always, we will start with a clean
0:36 terminal and the first thing I'm going
0:37 to launch is Herder.
0:39 Herder is basically my new tmux. Uh it's
0:42 a multiplexer. It manages all my agent
0:44 sessions and allows me to easily
0:45 navigate between the sessions. You will
0:47 see that in a bit in this video. And
0:49 then I'm going to go into my FirstMate
0:52 directory.
0:53 Uh if you haven't heard of FirstMate
0:54 yet, uh it is a open source project that
0:57 I created. Uh it's got quite some
0:59 popularity. Uh a lot of people are using
1:01 this. This is basically my workflow.
1:04 FirstMate is the essence of my workflow
1:06 and uh the core idea is that uh I only
1:10 talk to one agent, which is the
1:11 FirstMate, and the FirstMate will
1:13 orchestrate all the other agents for me
1:15 so that I don't have to juggle between
1:17 all the sessions and context switch all
1:19 the time. Uh it's FirstMate doing that
1:21 and you will see that in a bit. Um the
1:23 way to set up FirstMate is super easy.
1:25 You just just clone this repo and launch
1:27 your agent in this repo. Uh so now that
1:30 I'm in the FirstMate directory, I just
1:32 launch my agent. Uh I use Pi. Um I I use
1:35 both Pi and Cloud Code. Uh I basically
1:38 use Cloud Code for whenever I want to
1:39 use an anthropic model uh like Opus and
1:42 Fable, and I use Pi for everything else
1:45 because Pi uh basically it can use any
1:48 other model, uh allows me to switch
1:50 between models very easily as well. Uh I
1:52 actually um right now I'm using Grok
1:54 4.5. Um right now uh as of this day um
1:58 Grok 4.6 is already but I actually like
2:02 4.5 better because Grok 4.5 is faster
2:06 and more efficient and more straight to
2:08 the point. 4.6 is a little bit like Opus
2:11 5. It's got this weird personality where
2:15 it doesn't quite speak like a human. So
2:19 I like 4.5 better, and that's something
2:21 I recommend in general that when the new
2:23 model comes out, don't assume the new
2:26 model is always better than the last.
2:28 Just use it for a bit and get a sense
2:30 for how the model behaves by yourself
2:33 and look at how other people have
2:34 summarized their learnings as well.
2:37 So yeah, this is First Mate, and this
2:39 agent session is where I literally do
2:42 everything. All my projects, all my
2:44 tasks, I just use this single agent
2:46 session to do it. And maybe to show you
2:47 what that looks like, I'll just ask
2:49 First Mate.
2:50 List all the projects that we managed
2:52 through this fleet.
2:57 Yeah, and you notice that I use voice
3:00 input by default, and that's how I work.
3:02 Voice input is just faster than typing
3:05 most of the time, like this kind of
3:07 natural language prompts.
3:08 The only case where I don't use voice is
3:11 when I have to type a URL or something
3:13 like that. Yeah, and you can see First
3:15 Mate has already listed all the projects
3:16 that I currently manage through First
3:18 Mate. It's a lot of projects, right?
3:21 This is like how many? 36 projects in
3:24 total.
3:24 So this is I do everything across these
3:27 36 projects. I do a lot of tasks. Most
3:30 of these are open source projects that I
3:32 published. Some of them are private
3:34 projects as well, and I do everything
3:36 just through First Mate. And to show you
3:37 how I do that, maybe I just like walk
3:39 through some real tasks. The first thing
3:41 I probably want to do is this project
3:44 called Backpacks.
3:46 Backpacks is a tool that you can use to
3:50 help you improve your agent
3:53 agent.md or cloud.md. The way this tool
3:56 works is that it will analyze all your
3:58 agent sessions in the past and use that
4:01 to detect what can we improve about your
4:04 agent.md and cloud.md so that your
4:07 agents can work better next time.
4:09 Um and this tool I'll probably do a
4:11 dedicated video about this in the future
4:13 but right now I just want to do one
4:15 improvement which is something I'll just
4:18 tell first mate.
4:20 Hey first mate, previously we planned an
4:22 idea for backpack which is to allow
4:25 backpack to collect agent sessions
4:27 across multiple remote machines. Um I
4:30 think the plan is already there. Can we
4:32 pull that out and then dispatch a crew
4:34 mate to work on that?
4:38 All right. So that's how I ask first
4:41 mate to do one task and first mate will
4:44 look into the projects and figure out
4:47 which project this is about and how to
4:50 find the previously already made plan
4:53 and use that to delegate to another
4:55 implementer agent to do it.
4:58 You will notice that first mate agent is
5:01 already working
5:02 but we don't see any tool calls, we
5:04 don't see anything in in this Pi agent
5:06 terminal, right?
5:08 And the and the only thing we see is
5:10 this little boat that is like floating
5:12 around and sometimes the agent chain of
5:15 thought is showing up as well but it
5:17 quickly gets dismissed.
5:19 This is done by a custom Pi extension
5:22 that I built. It's it comes with the
5:25 first mate repo
5:26 and the reason I do this is that I
5:29 really don't need to look at what's the
5:31 agent is doing. It's making all those
5:33 tool calls, it's reading files, it's
5:35 doing this and that.
5:37 I don't actually need to know that. Most
5:39 of the time those things are
5:40 distractions and noise. So I built this
5:43 little custom extension called calm
5:47 calm.
5:48 And this calm command in Pi will
5:51 basically allow me to hide all those
5:53 noise and just show this little boat
5:55 that I can allow me to know the agent is
5:58 working, is not stuck. If I do want to
6:01 see what kind of tool calls were being
6:03 made, I can type a com slash com to
6:07 toggle this details. So now I can see,
6:10 oh, it's making this two call. It's
6:12 spawning a crewmate, right?
6:14 So yeah, that's what the agent is doing,
6:15 but most of the time I just turn on com
6:18 mode and I just
6:21 don't need to look at all those noise.
6:23 And then that allows me to focus. That
6:25 allows me to actually think about what
6:27 do I actually need to do next, right? So
6:30 that's what's important, not looking at
6:32 the two calls and everything.
6:34 So one thing I do want to show here,
6:38 okay, First Mate said it's found the
6:41 plan and dispatched it.
6:44 So now we can see there is a crewmate
6:46 here, right, in the left-hand side panel
6:49 where we can look at all the sessions,
6:51 all the agents. We can see here there is
6:53 a backpack SSH. This is basically
6:56 another terminal tab
6:58 where another agent has spawned up in
7:00 its running Opus five.
7:02 It's got the requirements and it's now
7:04 building the thing. It's building what
7:07 we what I asked. This is basically a
7:09 crewmate that spawned up by First Mate
7:11 earlier.
7:12 And the reason we're using Opus five
7:15 here is that
7:18 if we look if we toggle com mode off and
7:21 let's see if we can find the previous
7:25 two calls.
7:27 We can probably see that before First
7:31 Mate decided to launch the crewmate, it
7:34 called a few things. It called this
7:36 quota taxi.
7:38 And it used a skill called quota array
7:41 dispatch.
7:42 This is something that's really
7:43 important and that's why I want to talk
7:46 through this.
7:47 First Mate
7:49 when First Mate is about to dispatch a
7:51 crewmate to do something, it will look
7:54 at a bunch of rules to decide which
7:56 agent and which LLM to use for that
7:59 crewmate. So let me turn this back off
8:02 and let me show you.
8:04 Let me go find the config file. It's a
8:07 config file the config directory called
8:09 crewdispatch.json.
8:11 This is my
8:13 dispatch rules. You can configure yours.
8:16 And I actually don't write this rule
8:18 file by hand. I ask FirstMate to do
8:21 this. I just tell FirstMate what my
8:23 preferences are, and FirstMate will
8:25 configure this file for me.
8:27 And the rules, we can look through this.
8:29 For new feature development work,
8:31 this iOS app that I have always use
8:34 Fable.
8:35 Fable is like really good at building
8:38 good UI. And this iOS app actually is a
8:41 paid app. I really want to make sure
8:43 it's taken good care of. So I use Fable
8:45 for that.
8:47 And the task requires generating images.
8:51 If it needs images, then I use Codex as
8:54 the harness and then GPT 5.6. So
8:57 Codex has a native tool for generating
9:00 images because OpenAI has the image
9:02 generation model, right? So I use Codex
9:05 to do that.
9:06 There's also when the task is technical
9:09 product design, architecture, or
9:12 planning work that is like genuinely
9:14 very difficult. So it's a difficult
9:16 planning work. I use Fable. I use Kimi K
9:19 3. I use Astra.
9:22 So I basically allowed these three
9:24 models to do this kind of very complex
9:26 and ambiguous planning for me.
9:28 And there's like why as well. So it
9:30 helps the model make the decisions. And
9:33 then if the task is a simple bug fix
9:36 whose root cause and expected behavior
9:38 is already well defined, then I use
9:39 Luna. I use Sonnet. I use
9:43 cursor Grok 4.6.
9:46 And then the default if a task doesn't
9:48 fall under any of those rules, then the
9:50 default is Claude Opus and this cursor
9:54 and Grok 4.6 high.
9:57 So that's basically my rules for how I
9:59 dispatch the crew mates. And when you
10:03 see I have multiple models defined here,
10:05 right? So when this rule matches, there
10:08 There three models that's uh available.
10:11 And when this happens, uh the first mate
10:15 will look at which uh model has the most
10:18 quota available and choose the one that
10:21 has the most quota. So I'll show you um
10:23 how I look at my quota as well. I use
10:26 this tool called quota X E. That's
10:28 another project I built. Uh it can give
10:31 us um this data
10:33 uh where I can just easily monitor how
10:35 my quota is doing. I have a subscription
10:37 from Claude. I have a Codex. I have a
10:40 cursor. I have a Grok as well. Uh and
10:43 this is where they sit currently. Uh I
10:45 actually took a vacation right before
10:47 this and I have a ton of quota available
10:50 uh which is awesome. Uh so I can build a
10:52 lot of stuff. And this quota X E is
10:54 actually um this T U I is for human, but
10:57 uh the default C O I is for agent to
11:00 use. Uh so first mate will call quota X
11:02 E to get access to all my quota
11:05 information and use the model that has
11:07 the most quota available so that I don't
11:10 waste any quota. Uh so this is like
11:13 really useful because otherwise I have
11:15 to constantly look at this myself. Um
11:17 and with like people like T Ball
11:19 constantly resetting Codex quota, it's
11:22 really hard to keep track of that,
11:23 right? Uh so that's why I use this
11:27 way uh let first mate to manage all this
11:30 dispatching for me. Uh and first mate
11:32 for this case uh it decided to use an
11:34 Opus 5. Uh so that 's why it launched
11:37 this Opus 5 crew mates under this first
11:40 mate structure.
11:41 Um so I yeah I don't actually look at
11:44 the crew mates
11:46 most of the time. I just think about
11:48 what I want to do next. There is another
11:50 project that I want to make some
11:52 improvements on.
11:54 I'll show you.
11:55 There is a project I recently built I
11:57 really find quite interesting.
12:00 It's called Fly With Me.
12:02 And this project is a is a game
12:06 basically.
12:07 And let me show you. I'll launch a new
12:08 seed.
12:10 It's basically a game, but it's kind of,
12:12 uh it's something to help me relax. I I
12:15 I usually put this on my uh second
12:17 monitor uh when I'm coding, and it's
12:20 just like uh I'll turn off the sound. Uh
12:23 it's just like a really relaxing uh bird
12:26 that is flying across the world, uh and
12:28 this whole world is uh procedurally
12:31 generated, uh so it's always different.
12:33 Uh and I can just put this on the second
12:35 monitor and like uh keep focusing on my
12:38 work. Um so the thing I want to do with
12:40 this uh with this game right now uh is
12:43 that I want to improve some of the
12:44 visuals uh in this game. Uh so I'll just
12:47 go back to um my first mate and say uh
12:51 tell first mate some of the ideas.
12:54 Hey um I want to make some uh
12:56 improvements to uh Fly With Me. Uh I
12:59 have three ideas. One is that I want to
13:02 prototype uh some better-looking snowy
13:06 mountains.
13:07 Uh so when there's uh a mountain with
13:10 snow uh right now it doesn't look as
13:12 good. Uh I want to prototype a few
13:14 really good-looking uh mountains um that
13:17 we can uh render. Uh so that's one.
13:20 Another idea I have is that uh at night
13:23 right now uh we just show a uh night
13:26 sky. We have the Milky Way, which is
13:28 good, uh but I also want to have
13:30 northern lights. Um they should show up
13:33 kind of randomly, uh not always, uh but
13:36 uh they should look like uh realistic
13:38 northern lights. Um the third idea is
13:41 that right now there's only one bird and
13:43 we cannot choose between different kind
13:45 of birds. Uh I want to prototype uh a
13:48 few different kind of birds that people
13:49 can choose.
13:51 Um
13:52 so yeah, for each of these ideas I want
13:55 you to um prototype three different
13:57 variants uh so I can choose uh which one
14:01 uh I like.
14:02 Um and uh
14:05 once the prototypes are ready uh ask the
14:07 crew mates to give me uh that in lavish
14:11 for me to review. And each idea should
14:13 be done by a Fable crew mates uh in
14:16 parallel.
14:20 All right. So basically I gave a long
14:22 ramble of ideas that I have. I like to
14:25 do this a lot. Um and you can see I
14:27 asked for prototypes um and I asked the
14:30 prototypes to be given to me through
14:33 Lavish, which we'll look at in a bit.
14:36 It's a really good way to visually
14:38 validate the ideas and just pick very
14:40 easily and give feedback as well.
14:43 And I specifically asked for Fable
14:46 because
14:47 the reason was like I was looking at the
14:49 quota, right? We have a whole bunch of
14:51 Fable quota available. So why not use
14:54 that? So I use Fable to do these
14:56 prototypes and they usually can give
14:59 really good results. Yeah. So this is
15:02 basically while the previous back pass
15:05 task is still ongoing, the crew mate is
15:08 still working on that. I just keep
15:10 giving more and more ideas to First
15:11 Mate. And First Mate is not
15:15 because First Mate is not the one that's
15:16 actually doing the work, it's always
15:18 available to talk to me. And whenever
15:21 there is some more work, First Mate will
15:22 just spin up more crew mates to do that
15:25 and then come back to me and I can talk
15:26 to it as well.
15:28 If I have more like more ideas, although
15:30 First Mate is working like this boat is
15:32 still moving, that's saying like First
15:34 Mate is working, I can just keep typing
15:36 more ideas here. I can just talk to
15:38 First Mate, type more and more prompts
15:40 and queue those prompts. All right? So I
15:42 don't actually have to wait for First
15:44 Mate to finish up or anything. I just
15:47 keep giving more and more prompts.
15:49 And that's how I work with First Mate to
15:53 like get a lot of tasks spun up in
15:55 parallel.
15:56 Something else that I also like to do is
15:59 when I work through so many projects,
16:02 there's usually a lot of decisions that
16:03 were previously discussed but haven't
16:06 been made, right? And and sometimes it's
16:09 really easy to like lose track of which
16:12 things we talked about that have been
16:14 done versus have not been done yet.
16:16 In First Mate there is built-in skill
16:19 called bearings that can do this. This
16:21 will basically allow First Mate to
16:24 collect a snapshot of all the active
16:27 tasks across the fleet and give me a
16:29 snapshot.
16:31 But the default bearings will give me
16:33 that in the terminal, which sometimes is
16:36 like a little bit hard to read. So I
16:38 actually have a variant of that called
16:40 bearings lavish, which will get First
16:42 Mate to give me that report in lavish.
16:45 So I'll just show you.
16:47 I used the follow-up prompt to queue
16:48 this right behind the current actions.
16:52 So First Mate will not run this yet.
16:54 It's queued as a follow-up. So only when
16:57 First Mate has done the current set of
16:59 actions, then it will do the follow-up
17:02 prompt. So this is a good way to make
17:04 sure First Mate is not being distracted.
17:07 It's actually doing things one by one.
17:09 If I need to actually steer First Mate
17:11 to do something, I can also steer
17:13 instead of follow-up. So follow-up, I
17:15 think it's Alt Enter, and steer is just
17:19 Enter. So if I type a prompt and Enter,
17:21 it will become a steer that will
17:22 immediately send to First Mate.
17:25 That's a Pi feature actually, and it's
17:28 very handy to have the distinction
17:30 between follow-up and steer.
17:32 So we can see here First Mate has spun
17:34 up back pass this crew mate
17:37 and three [clears throat]
17:38 other fly something crew mates, right?
17:41 These are the three ideas that I asked
17:43 just now. And First Mate is just
17:45 finishing up dispatching all the crew
17:47 mates.
17:48 And we can check, right? It's using
17:49 fable. So just as we asked. That is
17:52 something that's very useful is like I
17:55 can specifically ask for a certain agent
17:58 harness or a certain model to be used
18:01 for the task that I am about to do.
18:04 This is useful when I have some opinion
18:07 or judgment on what is the right model.
18:10 And
18:12 yeah, for different tasks, I can just
18:14 easily get the right model to work on
18:16 them.
18:16 And right right now First Mate said all
18:19 those three fly with the new prototypes
18:21 underway. And now the follow-up prompt
18:24 Bearing lavish just got sent, right? So
18:27 that's how a follow-up prompt work. All
18:29 right. First mate just brought up this
18:32 lavish report. This Bearing report in
18:35 lavish.
18:36 And it's a really nicely structured like
18:40 interactive HTML
18:42 that has what's what's charted next,
18:45 what is currently underway. These are
18:47 the things that's already happening and
18:49 what's recently landed. As the top,
18:51 there's like all these captain's call.
18:53 These are the decisions I have to make.
18:55 So let me look through this.
18:57 These were usually like things that were
18:59 previously discussed and haven't been
19:01 done. So it's good to make a decision
19:05 on. So there is a workaround for lavish
19:07 onboard.
19:09 This one Yeah, I remember this one, but
19:11 I don't want to do that right now. I
19:12 just decide Claude exit confirm
19:15 dialogue. This is for first mate. And
19:18 Claude recently introduced a new
19:19 dialogue where when you try to exit
19:22 Claude when some background tasks are
19:24 running,
19:25 it will show up a dialogue that blocks
19:27 the exit, which is really annoying. So I
19:29 think we actually have to do this.
19:31 Treat as non non wedge. Yep.
19:36 This lease props up. Yeah, this one I
19:39 remember. I I don't want to do that
19:41 right now.
19:43 And I'll just look through like all
19:44 these decisions. These were usually like
19:46 things that we previously discovered.
19:48 Herder missing endpoints recreate. Yep,
19:50 that's a bug.
19:52 Keep refuse escalate.
19:56 Yep.
19:57 That's the right behavior.
19:59 URL wrap. This is for the ship app. And
20:02 this is a bug we'll
20:05 we'll fix now. Ship a follow-up.
20:08 This is a another improvement for ship
20:11 for a first time user experience to
20:13 teach user about the multiplexer. This
20:16 is quite complex. So I'm going to keep
20:18 that held and discuss that a little a
20:21 deeper.
20:22 This is the die glide banner. Um yeah,
20:24 this one I actually want to build now.
20:26 Uh so,
20:27 I'll do that. Uh design kit mock
20:29 removal. Yep, I remember this one needs
20:32 to be done. Uh I'll decide as well.
20:35 Um yeah, you can see there are quite
20:37 some decisions, right? Because I'm
20:38 working through a lot of different
20:40 projects, and uh these projects as I
20:43 work through them, uh I usually have
20:45 like a lot of discussions with First
20:46 Mate, and some of the decisions I just
20:48 haven't made. Um so, uh it's good to
20:50 have this like First Mate keeping track
20:52 of that for me. Um dial nested fan
20:56 editor. Yep, I need that now. Um
20:59 what else?
21:00 Drag into group.
21:02 Uh
21:03 yeah, this is uh where like um users can
21:06 customize uh the dial in the ship app.
21:09 Um I will do that later.
21:12 Um so, okay. So, all the decisions uh we
21:14 have recorded uh the follow-up. Uh so, I
21:17 just send this back.
21:18 Yeah, we can see here there's a working
21:20 spinner. That means uh the feedback uh
21:22 was sent back to First Mate. Uh and uh I
21:25 can actually just end the session now.
21:27 Uh if I go back to First Mate, yep,
21:29 First Mate is now um having a boat, uh
21:31 which means First Mate is working. Um
21:33 so, it's likely that First Mate just
21:35 received the feedback and is now acting
21:37 on them.
21:38 Uh we'll give First Mate a bit of time
21:40 to see uh what First Mate does. Okay,
21:42 here we can see First Mate just got back
21:44 to us. Uh it said um
21:47 the uh the four uh decisions about First
21:49 Mate uh it's listed here. Uh actually,
21:52 there's like nothing needed. Uh the one
21:54 thing uh I decided to build was actually
21:56 already released. It's already in the
21:58 code base. Um so, uh ship.
22:01 Uh we decided to um build this now,
22:05 build this now, and fix that, and
22:06 prioritize this. Uh so, there's a lot of
22:08 work on this ship project.
22:11 And we can see um the work is actually
22:13 being routed to this uh second mate. We
22:15 can see there's a crew mate under here
22:17 that's uh currently running. Um second
22:20 mate is basically a way to scale up uh
22:23 First Mate's charter. Um so, you can see
22:25 as we give more and more tasks to first
22:27 mate, uh we already have four tasks,
22:29 right? Um, if we keep giving more and
22:31 more tasks um to first mate, at some
22:34 point you will realize, oh, first mate
22:36 is like way too busy uh because it's
22:38 always orchestrating those tasks and
22:40 have no time to even talk to me. Um, so
22:42 at some point you will have to scale up
22:45 and this is uh what I did. I basically
22:47 created a whole bunch of second mates to
22:49 own different domains um of the charter.
22:52 So this second mate uh ship uh owns
22:55 everything related to this ship app. So
22:58 every uh piece of work that's on this
23:00 ship app will get routed to this second
23:02 mate. So first mate doesn't have to
23:03 orchestrate all that. Uh it can just
23:05 send the ask to this second mate and the
23:08 second mate will do it. Um, and we can
23:10 see here first this second mate is
23:12 already has already spun up this crew
23:14 mate uh for the URL wrap bug fix. Uh
23:17 there's a few more that will likely be
23:19 spun up soon as well. Um, every second
23:22 mate is actually a first mate by itself.
23:25 Um, so I can actually just go into uh
23:27 this second mate and see what it's
23:29 doing. Uh I can talk to it just like a
23:31 normal first mate. Um, and uh maybe uh
23:34 let me show one example. Uh this is uh a
23:36 second mate for the Addis Wallet app. Uh
23:39 this app was the app I built in my last
23:42 video. This app is actually already
23:43 released in the App Store uh but I
23:45 actually forgot uh which features got in
23:48 versus not, so I'll just ask.
23:51 Uh which features have already landed
23:54 that's not released to the App Store
23:56 yet?
23:59 Right? Um, so I can just talk to this
24:01 second mate. Every second mate is also a
24:04 first mate. Uh so it will manage its own
24:06 crew mates. Uh it has its own memory and
24:08 instructions and everything. Um, so I
24:11 can just talk to it. Uh I can also talk
24:14 to it through first mate, right? I can
24:16 ask first mate the same question here
24:18 and first mate will route the question
24:20 to that second mate uh whenever
24:22 appropriate. Most of the time uh I
24:24 actually go with the easy route where I
24:26 just talk to first mate. Yeah, so second
24:28 mate is now uh trying to answer our
24:31 question and we can let it do its work.
24:33 Um and you can see here um there is a
24:36 local versus mini. Uh this is a herder
24:39 feature. So herder has the ability to
24:42 manage all the agent sessions across
24:44 multiple machines. Um so this mini is my
24:47 Mac mini uh which is uh
24:50 actually on my shelf right now. Um it's
24:52 running headlessly. So I don't connect
24:55 any monitors or mouse or keyboard to the
24:57 Mac mini. I just let it run headlessly.
25:00 And this mini actually manages a lot of
25:03 have a lot of second mates running on
25:05 it. Uh so the mini has the second mate
25:07 for first mate development, for ship,
25:10 for Alice wallet, for Axie, for
25:12 there's a default one as well. Um so the
25:15 mini has basically more hardware
25:18 resources than my MacBook. This current
25:20 local machine is a MacBook. It has a
25:23 little bit less power than what my mini
25:25 has. So I assigned a lot of the domains
25:28 to the Mac mini
25:30 so it can do more work. Okay, there's
25:33 actually a lavish board that's just
25:34 brought up to me. Um and we can see it's
25:37 the bird kinds for fly with me. This is
25:39 what I asked earlier, right? And it's
25:42 done by fable. So now it's ready for
25:44 review.
25:45 It's really nice to have this lavish
25:47 interactive artifact. You will see the
25:49 current bird, right? This is the current
25:51 bird. It took screenshots so that I can
25:54 see what the current bird looks like.
25:57 And
25:58 board soaring raptor. Okay, this is a
26:01 prototype, right? So this is a new kind
26:02 of bird and it's giving me this preview.
26:06 This is really nice. I really like
26:08 looking at these previews.
26:11 So I actually like this one. This this
26:13 is okay.
26:15 What is this?
26:16 Slender swallow. What is a what is a
26:19 slender swallow? I I don't know either
26:22 of those words.
26:23 But
26:25 it looks nice. It's okay. This one I
26:28 probably will also keep.
26:30 There is a large ocean glider. Okay,
26:32 this is just like the current one,
26:34 right? Like it's uh a little bit
26:36 different, but very similar. Okay.
26:39 This is a long-necked crane. Oh, cranes.
26:43 I like cranes.
26:44 Uh they are good.
26:46 What is this? Soft night owl. Wow, it
26:49 has so many prototypes. It's done a lot
26:51 of work for us. Um so okay. Uh so
26:53 there's an owl. I kind of like this owl
26:56 as well. It's like round and cute. Um so
26:59 uh
27:00 what do we need to look at here? Each
27:02 kind closer. Okay, closer.
27:04 Uh okay, that's closer.
27:07 Um it actually explained uh like the key
27:10 features um of each um bird. Uh that's
27:13 really nice. Uh but I think I already
27:15 like have seen enough about these birds
27:17 to know what I like. Uh usually at the
27:20 bottom it will list uh the decisions for
27:22 me to make, right? So recommendations.
27:24 Uh carry forward, carry forward.
27:26 Uh
27:27 oh, it actually um
27:29 it actually recommended to iterate
27:31 before deciding.
27:33 Um okay. So uh let's pick, right?
27:36 Um current bird. Uh current bird, we
27:40 don't need to do anything, right? Um
27:43 broad this raptor, yes. Uh the swallow,
27:47 I uh
27:48 I I like it. Um the glider Uh the glider
27:52 is kind of like uh the same as the
27:54 current one, so I'm not going to uh want
27:56 it. Uh I need the crane, I need the owl.
27:59 Okay?
28:00 Uh so yeah, these are our decisions and
28:03 we'll just kill this
28:05 uh and send it back. Uh I I'll just say
28:07 like uh let's build
28:09 uh the birds we
28:11 decided. Okay?
28:13 And send it and end. And that's it.
28:15 That's my feedback back to Fable. And
28:17 Fable um that crewmate who uh prototyped
28:20 this should uh receive my feedback about
28:24 which birds that we wanted to forward.
28:26 Um and uh that's it. Uh so that's the um
28:29 only thing we had to do with that
28:32 prototype.
28:33 Um we can see here that ship has already
28:35 spawned up three ship crew mates, right?
28:38 Working on three things in parallel. So
28:40 right now, how many do we have? We have
28:42 1 2 3 4
28:44 5 6 7. We have seven crew mates working
28:46 in parallel.
28:47 Um, and we can keep giving more. Like
28:49 first mate is idle right now, right?
28:51 First mate is not doing anything. We can
28:53 just keep giving more ideas. Um, I
28:55 that's what I will typically do. I just
28:57 keep giving more and more. Um,
29:00 and this this wallet just answered our
29:02 question as well, the second mate.
29:04 It landed since this not released.
29:07 There's a few Okay, there's a few new
29:09 user facing features that's landed but
29:11 not released.
29:12 Auto pay local Oh, these are not
29:14 released yet. Okay.
29:16 Yeah, so now I can decide do I want to
29:19 like release those features. I will
29:21 probably put that aside for now.
29:23 We have enough to like work through
29:25 here. Yeah, so while we wait for this
29:27 current work items to finish, something
29:30 I want to show you that's really cool
29:32 is that I have a Discord channel here
29:35 built with Kun. We actually have a lot
29:37 of cool people in this server now.
29:39 There's a lot of people online and I
29:42 think there's like more than 1,000 2,000
29:43 people now in the server.
29:46 So we have like constant discussions
29:49 about first mate, about models and
29:51 harnesses
29:52 as well. It's a really cool community.
29:55 And if you want to build with agents,
29:58 you enjoy discussing like tips and
30:00 tricks with others, this Discord server
30:02 is a really good place.
30:04 But the thing I want to show you is like
30:06 I have this bug reports channel that I
30:08 usually come here to look at what things
30:11 I should be fixing.
30:12 Let me see what I haven't looked at yet.
30:16 I think this one I probably haven't
30:18 looked at yet. Yeah, so this one
30:20 What is this?
30:22 [clears throat] It's a tree house. Okay.
30:23 Tree house is another project I have.
30:26 And it's a bug report saying this hook
30:28 is not firing. Okay.
30:31 So it seems there's a lot of debug
30:33 information already available. So
30:35 something I will show you here is that I
30:37 can actually add my first mate. Uh so, I
30:40 can just there's a bot here that's my
30:42 first mate. I can just ask my first mate
30:45 to
30:46 investigate this,
30:48 right? So, I can just add my first mate
30:50 here. And this bot is actually relay
30:55 relaying this message back to my actual
30:59 first mate here running this local
31:00 session. So, this bot that's moving is
31:03 likely from that mention. So, I can just
31:07 like basically summon my first mate,
31:10 this single agent session that I have
31:12 from different places. I can right now
31:15 it supports Discord and X as well.
31:18 Maybe I can also show you that. So, on X
31:22 I also sometimes when people report
31:24 problems, right? So, this
31:26 a person reporting something saying
31:29 confused by settings, send feedback in
31:32 this ship app.
31:33 Okay. So, here I can also just add
31:37 my first mate,
31:39 right? And say
31:43 Let's improve this confusing
31:47 message.
31:52 All right?
31:53 [clears throat] Yeah. So, this add this
31:55 mention will also get relayed to my
31:59 first mate session. Yeah. So, now if we
32:01 come back to this Discord thread,
32:03 we should see first mate reply very soon
32:06 now. Yeah. It just replied. I captain
32:09 looking into the treehouse pre-destroy
32:10 hook, not firing on destroy. We will
32:13 report back. Yeah. So, now if we come
32:14 back to this X thread, first mate also
32:16 replied saying I captain clarifying that
32:19 send feedback version message. Right?
32:21 So, that's really good. This is just
32:23 like how I work across different
32:25 surfaces. It's so nice to have all these
32:28 messages from all these different
32:29 channels and surfaces all funneled into
32:32 this single agent session, right? So,
32:34 this first mate agent session literally
32:36 holds all my intent and all the context
32:39 across every project that we have. Uh so
32:41 it can play a really good role in
32:44 coordinating across everything and
32:45 orchestrating all the crew to get things
32:48 done for us. Okay, while we wait for the
32:51 other crewmates to come back to us,
32:53 maybe one thing that I want to quickly
32:55 talk through here is the context window.
32:57 So here you can see the Grok 4.5, the
33:01 default context window limit is 500k
33:03 tokens. So here it says we already used
33:06 more than 40% of that.
33:08 And a lot of people ask me whether they
33:11 should manually manage this context
33:13 window and when they should compact,
33:16 when they should reset and everything to
33:18 keep the context window efficient and
33:21 optimized.
33:22 So my take on this is that there's a lot
33:25 of things you can do to manage this
33:28 context window and optimize that and get
33:30 some savings. Sometimes you can get the
33:33 agents to use less context to do the
33:35 same things and get things done with
33:37 less cost.
33:38 Sometimes you can also
33:41 optimize this so that the agent is a
33:44 little bit smarter because if you have a
33:46 lot of context loaded, it can degrade
33:48 your agent's performance as well. So
33:50 there's a lot of things you can do. But
33:52 my take is that I actually advise
33:55 against managing that yourself manually.
33:57 The reason is that our most precious
34:00 resource right now, the biggest
34:02 bottleneck across everything we do with
34:04 agents is our attention and time, our
34:07 human attention and time. So if you use
34:10 your mental bandwidth to deal with this
34:13 like little optimizations here and
34:15 there, then you don't have enough time
34:17 and enough energy to think about what
34:20 should we build. And that is actually
34:22 the most important thing. So I actually
34:25 think you can just waste a little bit.
34:27 It's okay to not be optimal about
34:30 everything, right? There's there's going
34:32 to be tools, there's going to be things
34:34 that will help us manage that
34:36 automatically.
34:37 And eventually things will just catch up
34:40 and those features will get built the
34:42 harness, and we don't have to worry
34:44 about that anymore. So, right now, I
34:46 actually suggest what you do is that you
34:48 set a constant threshold.
34:51 So, 500K for Grok is actually a very
34:53 reasonable threshold. For Codex, for
34:56 Claude,
34:57 Claude code may be a little bit
34:59 different because Claude code has a
35:01 default of 1 million tokens as the
35:03 context window limit. That is a little
35:05 bit too high, I would say. So, Claude
35:08 code, there is different settings. I
35:10 think there is a environment variable
35:12 you can set to limit your context window
35:15 size. Let me see if I can find it
35:16 actually.
35:17 I have that in my dotfiles.
35:20 Dotfiles.
35:22 If I search for auto compaction.
35:26 Yeah, so this is the environment
35:28 variable you can set, Claude code auto
35:30 compact window, and I have that set to
35:33 500K. So, that means every time the
35:35 session reaches 500K tokens, it will
35:38 automatically compact.
35:40 And that's all I suggest right now.
35:43 You just set a threshold that allows the
35:45 agent to automatically compact the
35:48 session so it doesn't become too
35:50 expensive and too inefficient.
35:53 Otherwise, just forget about it. Don't
35:55 think about the context window too much.
35:57 If your brain is thinking about the
35:59 context window all the time, you don't
36:01 have enough time to think about what to
36:02 build.
36:03 So, I want you to optimize your time and
36:07 attention on what is the right thing to
36:09 build because that is the most important
36:12 thing. If you do that right, you will
36:14 get back much, much more value than what
36:17 you can save with these little tricks.
36:20 I hope that makes sense. Oh, and here
36:22 actually first made reported the
36:24 treehouse finding, right? So, treehouse
36:27 investigation is done. Finding is here,
36:29 not a destroy bug.
36:30 Real defect is hooks intentionally
36:33 discarded for safety. What?
36:35 And that drop is silent. We dropped
36:38 hooks.
36:41 Okay. Oh, so hooks in the repo is being
36:44 discarded.
36:46 Uh, destroy, never run.
36:48 Keep ignoring repo hooks. Uh, I now
36:51 remembered. That is a security thing.
36:53 Yes. Um, so it makes a one-time warning.
36:57 Um, okay.
36:59 Uh,
37:01 yes. Uh, let's ship the warning fix and
37:03 also reply uh to that Discord thread uh
37:06 for what is happening here.
37:10 Um, yeah. So uh we will do that uh and
37:14 that is the closure for the treehouse uh
37:16 bug report. Um, so there there's a lot
37:19 of bug reports coming in Discord uh in
37:21 GitHub issues. Uh, I just funnel them
37:24 all into my agent session uh here in the
37:26 First Mate and that First Mate helped me
37:28 do the investigations uh and all the
37:30 stuff. Uh, I didn't even have to look
37:32 into the crew mate that did the
37:33 investigation here, right? Uh, so that
37:35 is the benefit of First Mate. I just
37:37 talked to First Mate and First Mate will
37:39 orchestrate everything for me. Uh, I
37:41 don't have to like actually juggle
37:43 between all these sessions. Uh, how many
37:45 sessions? Like we had like uh I think at
37:47 some point we had nine sessions or 10
37:48 sessions and most of the time I don't
37:50 really look at any of them. Oh, First
37:52 Mate gave another update. Uh, so um
37:54 there's this
37:55 uh treehouse warning fix is dispatched.
37:58 Uh, Discord update is posted. Um, Friday
38:01 with [clears throat] me bird kinds
38:02 merged. Okay.
38:03 Uh, if you missed it, I didn't miss it.
38:05 Uh, so there's a PR
38:07 and we can see uh this PR didn't even
38:09 ask for my review uh and I'll show you
38:11 why. Um, it's because uh I told First
38:14 Mate to do that. Uh, I'll show you the
38:16 rules. Uh, so in First Mate uh I think
38:20 it's in config uh
38:24 config or in data? In data?
38:26 Um, projects
38:28 uh .md.
38:31 Uh, so in this projects .md there is a
38:33 policy being set on every single
38:35 project. Uh, so if I search for Fly With
38:38 Me uh this is uh policy that I set. It's
38:41 called direct PR plus YOLO. Um, so this
38:45 basically says First Mate,
38:47 make your judgment calls on this uh and
38:50 every change should raise a PR um
38:53 without going through no mistakes uh and
38:55 just YOLO merge if it looks good. Um, so
38:58 this is for projects where uh I don't
39:01 think uh an uh problem will actually
39:03 cause any harm because this fly with me
39:06 uh project is just like a toy. Um, no
39:08 one is actually depending on it. So
39:10 yeah. So you can see every project has a
39:12 different policy here. Uh for most of
39:14 the project I have uh I have no mistakes
39:16 on uh and some of them have YOLO, some
39:20 of them don't have YOLO. The ones that
39:22 have YOLO on is usually the projects
39:24 where a code change will not get
39:27 released immediately um and we have a
39:29 chance to test them out before we
39:31 release them. Uh so yeah, this is where
39:33 um the policies are being managed and
39:35 you can tell your first mate as well
39:37 which projects actually need no
39:39 mistakes, which projects actually need
39:41 your eyes before merging a PR. Um, so
39:44 this is very um helpful for managing
39:47 different levels of uh God Rails. Uh not
39:50 everything need no mistakes, not
39:52 everything need uh a human review uh
39:55 depending on how high stake that is. Uh
39:57 and for no mistakes uh for those of you
40:00 who are already familiar with that, no
40:02 mistakes uh is a very strong validation
40:06 pipeline that will do adversarial review
40:08 and uh make sure the code change is
40:10 really safe to merge. Uh that takes a
40:13 long time and use a lot of tokens. So I
40:15 don't actually always use no mistakes
40:17 for every change I do. A good way to
40:19 think about this is like for this code
40:22 change, would you have asked another
40:24 human to review this code? Uh if you
40:27 would not have have another code
40:28 reviewer, then you probably don't need
40:30 no mistakes. Um if the code change is
40:33 risky and high stake enough that you
40:36 would otherwise ask a human peer to
40:38 review, then it's probably worth uh
40:40 activating no mistakes to make sure
40:42 that's really good. Um and I'll probably
40:44 like show you an example of a PR that's
40:47 merged through no mistakes for you to
40:49 what that looks like.
40:50 Um there's actually another uh ship uh
40:52 change that's landed as well. Uh the
40:54 design kit mock removal. Uh good. That's
40:57 good.
40:58 Um I think we just had another uh lavish
41:02 artifact ready for review as well. This
41:04 is the snow capped mountains that I
41:06 asked for. Uh I'm very excited to look
41:08 at what this looks like.
41:10 Uh
41:10 what the snow does today. Yeah I don't
41:12 need to know that. Uh yeah today uh it's
41:15 good to for you to see that. It's like
41:17 this. And it's not like very mountain
41:21 looking, right? That's the reason I
41:22 asked for a better snowy mountain. Uh
41:26 Fable
41:27 Fable is like really
41:29 careful here. It's like done some
41:31 calculations and everything. Uh
41:33 and it's it's got a good like climate
41:36 model.
41:37 Uh
41:38 interesting.
41:39 Um three shading studies. I did a lot of
41:42 studies. That's why it took so much
41:43 time.
41:44 So there is this like painted alpine,
41:47 okay? There is this uh storybook cap,
41:50 okay?
41:51 Uh interesting. Uh
41:55 Uh there's this glacial jade.
41:58 Uh how's this different from the other
41:59 ones?
42:00 It looks like kind of similar. Uh
42:03 and what's this? Carved peaks, the
42:07 terrain study. Oh okay.
42:11 Uh
42:12 oh this looks good.
42:14 Uh this is like it'll go above the
42:16 cloud. That is also nice.
42:20 Uh compare. We can actually preview this
42:23 different uh
42:24 variant.
42:26 Ooh
42:29 This is so nice. Like um
42:33 uh it's just really good to have this
42:35 visual validation for what this is
42:37 actually going to look like. Uh it's a
42:40 really good way to discuss prototypes.
42:42 Um I actually quite like uh this carved
42:45 peaks. This look pretty nice. Um but I
42:48 don't
42:50 want to accept this just yet.
42:52 Um, I think I actually want this
42:55 uh the mountain peaks to look more like
42:58 Mount Everest, that kind of mountain if
43:00 you know what I mean. Um, so I will give
43:03 some feedback here.
43:06 Uh, this is mostly good. This is a good
43:08 improvement, but I actually want the
43:10 mountain peaks to look more like Mount
43:13 Everest.
43:14 Can you go like find some photos of
43:17 Mount Everest and K2,
43:19 those mountain peaks, and try to get our
43:23 mountains to be closer to that looking?
43:28 All right. So that feedback goes back to
43:30 the fable crewmates. So that's my
43:32 feedback.
43:34 And let's
43:35 come back here and we can see treehouse
43:37 warning fix is also underway. Maybe one
43:40 thing I'll show you is like you can see
43:43 like we went to the lavish artifact to
43:45 review stuff, right? And while we are
43:47 reviewing, the first mate has already
43:50 like printed a lot of information,
43:52 right? It's got so many things. And
43:54 across this whole session, did I miss
43:57 something, right? Did I actually look
43:59 through everything First Mate told me?
44:01 It's really unclear. And this is where
44:03 the chat UX is a little bit limiting.
44:06 So what I have here is like in First
44:08 Mate repo, there is a built-in skill
44:10 called Ahoy. It's just a really good way
44:13 to catch up on things. So Ahoy basically
44:16 tells First Mate to summarize what First
44:19 Mate has told you since your last
44:21 message and also pull out any open
44:24 decisions that you haven't made yet,
44:26 right? So here we can see it told us
44:29 it's landed this bird kinds, this mock
44:33 removal. There's a bunch of things still
44:35 underway and there's still some things
44:37 waiting for me. And these things I
44:40 actually directly gave feedback to the
44:42 crewmates, so it should be okay.
44:45 There's an open call, snowy mountains.
44:47 Yep. So
44:49 the reason First Mate doesn't know we
44:52 already made a decision on snowy
44:53 Mountains. I already gave feedback to
44:56 the crewmates. It's because I gave that
44:58 directly through Lavish.
45:00 And that goes straight to the crewmates
45:02 and doesn't
45:04 go through First Mate. So First Mate
45:06 thinks it's still open, which is okay.
45:08 And very soon the crewmate will give an
45:10 update and First Mate will catch up as
45:12 well.
45:13 So this is basically a good way for me
45:16 to get a sense. Did I miss something? Is
45:19 everything okay? Just ahoy. And I can
45:22 just keep spamming ahoy. It's a very
45:24 cheap call. This skill doesn't cost too
45:26 many tokens. It's basically a
45:28 summarization across the previous
45:30 session. Just make it a lot easier
45:33 for me to keep getting a very clear
45:37 sense of what is the next step. Yeah, I
45:39 think for now I just want to wait for at
45:41 least one PR that went through No
45:43 Mistakes pipeline so I can show you what
45:46 does a PR that went through No Mistakes
45:49 and has done the more rigorous
45:51 validation looks like. It's very
45:53 different from the YOLO PR that we
45:55 merged earlier. Oh, here we can see
45:57 something interesting is happening. The
45:59 Treehouse warning fix is already
46:01 validated, pushed to this commit, but we
46:04 couldn't create a PR because GitHub
46:06 seems to be returning internal server
46:08 error.
46:09 So First Mate received this update and
46:12 it's basically authorized a retry,
46:15 asking the crewmates to just try again.
46:17 It seems it's healthy now
46:19 and gave me this update. And I didn't
46:21 have to do anything. I didn't I may not
46:23 even be looking at this message right
46:25 now. So this is one of the values that
46:27 you can get from First Mate, which is
46:29 that it's an orchestrator that will take
46:31 care of these things for you. So you
46:33 don't have to worry about, oh, there's a
46:35 GitHub error and I need to retry. You
46:38 don't need to think about that. First
46:39 Mate will just take care of it. Okay, we
46:41 have a new Lavish board to review. Let's
46:44 take a look.
46:47 Five kinds.
46:48 This is a follow-up on the five birds.
46:52 I think
46:54 Yeah, so it's figuring out how do we let
46:56 people choose the birds uh and it
46:59 proposed uh all these different colors
47:01 as well. Uh so each kind of bird can
47:04 have many many different kind of colors.
47:05 This is pretty cool.
47:07 Um
47:08 okay.
47:11 Yeah, looks nice, right? Looks really
47:13 nice. Um okay. So this is pretty
47:16 straightforward. I would say we just do
47:17 it. Um the word opens uh oh how how does
47:21 it open? Okay.
47:23 Um
47:26 I think that's pretty straightforward.
47:29 Yeah.
47:31 Um
47:33 let's see what decisions we have. Oh it
47:35 even made sure um the UI will work well
47:37 on the phone.
47:38 Um that's very thorough.
47:41 Uh cool.
47:43 So decisions, recommendations,
47:46 uh decisions for the captain. What does
47:48 the corner word do?
47:50 Uh opens the strip. Yeah.
47:53 Uh
47:54 grouped by kind, own colors first, keep
47:57 cycling kinds.
47:59 Yeah, I think we should do A. Yeah. Just
48:01 a straightforward chooser.
48:04 Who whose colors fly when nobody
48:07 chooses? Each kind has its own color.
48:10 Yeah, that's good.
48:11 Uh what should be promoted from the
48:14 scout? Uh we want uh I want to build
48:16 this.
48:17 Um
48:18 and together with the list under. Yeah,
48:21 everything. Okay. Uh send it back. Let's
48:24 build it.
48:25 Uh
48:26 oh another board, the snowy mountains.
48:28 Okay. Uh that's also ready for review.
48:31 Okay. So it looked at some real photos
48:34 of uh Mount Everest, right? Uh that's
48:36 what I asked. And it's got this
48:38 reference images. Uh it like this made
48:42 sure the agent actually understood what
48:44 I mean by like good looking mountains.
48:47 Um so this is um good.
48:50 Uh
48:51 so uh okay.
48:54 Uh oh yeah, this is starting to look
48:56 better because it's got like the rocks
48:58 and um the snow.
49:01 Um oh yeah.
49:04 Um okay.
49:08 What else do we need to review?
49:11 Um okay, so these are the previous
49:13 variants, right? And I think the agent
49:16 just introduced this new variant D
49:19 uh
49:20 here.
49:22 Uh okay, cool. I think this is better.
49:25 Um so let's probably make a decision on
49:27 this as well.
49:28 Um
49:31 compare.
49:35 Uh
49:35 okay, let's see.
49:37 Uh I think the variant D is the new one.
49:40 Um and yeah, I think it's like better
49:42 than the other ones.
49:44 Um
49:45 so let's do it.
49:48 Uh
49:49 let's do it. Let's do it. Um D
49:53 wait.
49:55 Uh
49:56 yeah, it's just straightforward D,
49:57 right?
49:58 Uh okay, let's just choose D.
50:01 Should the mountains themselves change?
50:04 Uh
50:07 what? How does the mountain change?
50:09 Pyramid peaks as shown. Uh taller. Yeah,
50:13 I do want the shapes to change. Uh
50:17 taller and sharper.
50:20 Um okay.
50:23 Cool.
50:23 That's it as well. So yeah, this is
50:25 basically how I make decisions. Uh the
50:28 agents will bring these decisions to me
50:30 with a lot of context, with a lot of the
50:32 um uh the homework that I can see um and
50:35 the visuals, the prototypes as well.
50:37 This process really helps me understand
50:39 what the agent has done, what we are
50:41 actually choosing between, and also
50:43 helps the agent get to a good
50:45 implementation that I will be happy with
50:48 as well.
50:48 Uh so let's get back to this. Um yeah,
50:51 the choices are locked in. I think I
50:53 might have made a mistake in the
50:54 beginning and I didn't actually get the
50:57 Northern Lights uh prototype to start uh
51:00 there's no crewmates that's doing the
51:02 northern lights.
51:03 Uh
51:04 yeah, I guess that's okay. I'll do that
51:05 later. Uh for now uh we'll just ignore
51:07 that. Okay, we just have two more PRs
51:10 landed. Uh the bird variants uh selector
51:13 and the treehouse warning fix. Uh let's
51:15 look at the treehouse one
51:17 um because I think this one went through
51:18 no mistakes uh and I also let um first
51:22 mate do YOLO merge for this one because
51:24 treehouse does not automatically
51:25 release. Uh every time I create a new
51:27 release I will test things out as well.
51:29 Uh but even at the this PR level um no
51:32 mistakes does a lot of heavy lifting for
51:35 us. Uh so I'll just walk through the PR
51:37 structure here. The intent was basically
51:39 my requirements uh for this task. Um and
51:42 what changed? There's a quick summary.
51:44 Uh uh de duplicated uh warning. Yep. Uh
51:48 that's what we asked. Uh and there's a
51:49 risk assessment. This is very helpful
51:52 because um usually when the PR is having
51:55 a uh big blast radius or having some
51:58 kind of unresolved uh problem it will
52:00 have a medium or high uh risk assessment
52:03 for me. When I see this is low I already
52:05 know like I don't I probably don't need
52:07 to take too much look. Um and there's a
52:09 testing section. Uh these are the live
52:11 validation that um no mistakes the
52:14 agents in the no mistakes pipeline did.
52:17 Uh so it did uh nine out of 10
52:19 scenarios.
52:20 Uh and these scenarios are basically the
52:22 things that prove this change does work
52:25 according to our intent. Right? So uh it
52:28 said get this um uh this lease will
52:31 warns on STD error.
52:33 Um repository level hooks remain
52:35 untrusted uh not executed. Yeah, so it
52:38 basically like validated everything that
52:40 we care about this live with the product
52:43 end to end. Uh and there's evidence as
52:45 well. Um and I think there's like yeah,
52:48 there's further like uh logs that we can
52:50 look at to uh understand uh what was
52:53 really tested. There was one scenario
52:56 skipped uh and this one was untested. Uh
52:59 repository config configuration
53:01 documentation directs user to place
53:03 this. Oh documentation. Okay. Yeah,
53:06 documentation does not need a live
53:07 testing. So, uh that's probably it.
53:09 Yeah, so this risk assessment and
53:11 testing, uh this validation is basically
53:13 how I develop uh confidence in a code
53:16 change without having to look through
53:18 every single line of the code. Usually
53:20 when the risk assessment is not low,
53:22 then I will go take a look at the code
53:24 as well. Uh but when it's low and it's
53:26 well tested, I don't even look at the
53:28 code. Uh it's usually just good. Okay,
53:30 we are probably not going to wait for
53:32 every single uh crewmate to finish.
53:34 Hopefully this video so far has already
53:36 given you a look into how I work, how I
53:39 direct a large number of agents to work
53:41 in parallel without going insane. I will
53:43 drop a link to everything I mentioned in
53:46 the description of this video. And if
53:47 you have any questions, please just
53:49 leave a comment or join my Discord
53:51 server and I'll try to get back to you.
53:53 Thank you for watching and see you next
53:55 time.
