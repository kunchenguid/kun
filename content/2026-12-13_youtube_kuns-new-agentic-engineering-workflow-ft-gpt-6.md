---
source: youtube
id: qAfbI1Y8hzk
url: "https://www.youtube.com/watch?v=qAfbI1Y8hzk"
created_at: "2026-12-13T02:45:10+00:00"
type: youtube_video
conversation_id: null
thread_complete: true
title: "Kun's New Agentic Engineering Workflow ft. GPT 6.3 Astra, Fable 5.2, Infinitary"
---

# Kun's New Agentic Engineering Workflow ft. GPT 6.3 Astra, Fable 5.2, Infinitary

## Description

Infinitary: https://getinfinitary.com/
Open source repo: https://github.com/infinitary-labs/infinitary-apps
The typing game: https://strongtype.org/

Find everything from me here: https://linktr.ee/kunchenguid

Chapters:
00:00:00 Intro
00:01:46 The harness I use
00:07:06 Requirements
00:11:04 The mindset shift
00:12:03 Parallel planning
00:15:26 Multiple projects
00:17:07 Decision making
00:23:45 Iterating on a plan
00:31:18 Decision inbox
00:34:03 Interactive prototypes
00:50:34 Cost management
00:51:02 Personal software
00:56:44 Fable 5.2 vs GPT 6.3 Astra
00:58:15 Inferred memory
01:00:56 Loops
01:04:48 Built-in runbooks
01:05:34 Browser use
01:09:02 Astra not "getting" me
01:11:27 Presenting proof
01:13:47 Secret management
01:23:50 Fable beats Astra
01:29:36 Astra finally got me
01:30:17 A few mini games
01:38:26 Fable crushed Astra
01:43:55 A tour of all the settings
01:55:17 Dependency graph
02:00:15 It's live!

## Transcript

0:00 Hi captains. It's been a while since I
0:02 made a live coding video. Today I'm back
0:05 with another one to give you a fresh
0:07 look at my latest agentic engineering
0:09 stack. If you are new to my channel, my
0:12 name is I was previously an L8
0:14 senior principal engineer at Meta,
0:16 Microsoft, and Atlassian. A few months
0:19 ago, I shared a video of my agentic
0:21 engineering workflow which got over a
0:23 million views. So, I know many people
0:25 are eager to learn what it looks like to
0:28 do aic engineering professionally with
0:30 the latest capabilities we now have that
0:33 wasn't quite possible a few months ago.
0:35 In this video, I will show you how I
0:37 work now by building a few things end to
0:39 end from scratch. So, you can see every
0:42 part of the workflow. I will cover a new
0:44 set of fundamentals that I think are
0:46 very important such as task graph loops,
0:50 model routing, decision inbox, and more.
0:53 And what I'm going to use is a new
0:55 harness I recently developed to align
0:57 with the latest state-of-the-art. It's
1:00 called Infinitiary. It's free and I open
1:02 sourced it here. If you watched my
1:04 previous videos, then you know I used to
1:06 do almost everything in the terminal.
1:08 That's been where I code for almost 30
1:10 years. But as I work with agents at
1:13 higher and higher velocity, I eventually
1:16 realized the core primitives I was
1:18 working with in a terminal like file
1:20 editing, work trees, multiplexers, agent
1:24 harnesses, even the chat conversations
1:26 have all become things I gave to my
1:28 agents to use. What I need is something
1:32 designed to help me and make my life
1:34 easier as a human developer managing a
1:36 pretty crazy amount of work and having
1:38 to meet the level of quality and
1:41 craftsmanship that I can stand behind.
1:43 It should be a harness for the human,
1:45 not for the agent. Now, let's get into
1:47 Infinitiary and I'll show you what I
1:49 mean by that. So, basically just come to
1:51 the website and hit download and uh
1:54 choose the installer that's on your
1:55 platform. Uh so, it supports Mac OS,
1:58 Linux, and Windows. Uh there's an iOS
2:00 app as well. Um Android is also coming
2:03 uh which is good. So basically just
2:04 download the installer. I already have
2:06 this installed. Uh so I'll just uh go to
2:08 infinitary here. Um the first time you
2:11 launch infinitary uh this is the same
2:13 screen you will be looking at. I have a
2:15 fresh install here. Um so basically uh
2:17 the first thing you choose is where
2:19 infinitary should be running. By default
2:21 I think I just run on the current
2:23 computer uh where it can just uh start
2:25 running. Um but sometimes you want
2:27 infinitary uh the first mate to be on a
2:30 always on machine. Um so a headless
2:32 machine or a cloud VM somewhere that can
2:35 always stays on and then you connect to
2:37 it through your laptop. Uh in which case
2:39 you will start uh this option uh where
2:41 you have infinitary first mate running
2:44 on another computer and control it from
2:46 here. Um if you already have an
2:48 infinitary first mate running somewhere
2:50 uh you can use this third option. Uh but
2:52 basically here I think I'll just set up
2:54 a new install on the current computer to
2:57 get things running. Um and then I just
2:59 choose the subscription. Uh so
3:01 Infinitary uh is a free open source
3:04 tool. Uh it uses whatever AI
3:06 subscriptions you already have. Um so it
3:08 supports a bunch of uh the common
3:10 subscriptions. Uh I have Claude, so I'll
3:13 just connect cloud here. Um and that's
3:16 the uh authorization screen uh which is
3:20 all done. Um, so now, yeah, back to
3:22 Infiniti and it's already uh looks like
3:25 it's already working. Um, so if we go to
3:28 Infiniti's uh intelligence settings, uh,
3:31 we can see I already signed in to my
3:34 cloud subscription here and I can see my
3:36 quota data. Uh, I can continue to sign
3:38 in other connections, uh, other
3:40 subscriptions as well. Uh, so I'll sign
3:42 in codeex and I'll choose browser login
3:45 here. Um and I'll just log in on my
3:49 browser window on another screen. Um and
3:53 uh it should come back. Okay. So now uh
3:56 codeex is also signed in. Uh I can see
3:58 my quota here. Um I can continue to sign
4:00 in uh anti-gravity etc etc. Uh but here
4:03 I think uh this this two is enough for
4:05 me to do this session. Um down here we
4:08 can see uh as soon as I signed in to my
4:11 subscriptions I can see the models
4:13 popping up here. Uh so infinitary has
4:15 this like difficulty buckets uh where we
4:18 can assign models to uh I can explain
4:20 this a little bit later but uh by
4:22 default it will already put the uh
4:24 models into each bucket in a reasonable
4:26 way. Uh so we have this like all these
4:28 models uh here. Um I think we actually
4:31 have GPT uh 6.3 Astra released today. Um
4:36 so uh I can uh just start using the new
4:39 model now uh instead of 6.2 too and we
4:42 can adjust uh which models we like to be
4:44 in each bucket. Uh different buckets are
4:46 for different kind of tasks. Uh so the
4:48 hard bucket is for planning uh research,
4:51 reproducing bugs, etc. etc. Uh and
4:54 normal buckets is for uh doing things
4:57 that's already well defined. Uh so
4:59 typically like implementing something
5:00 that's already planned, already has a
5:02 spec. Uh so I think today since uh I
5:05 really want to try GPT 6.3 Astra I'll
5:09 just add that into uh this bucket here
5:12 uh instead of soul. Uh so we will just
5:14 use Astra more. Another place I want to
5:16 change is this first mate model. Uh
5:19 which one I use as the first mate. I
5:21 want to use Opus 5. Uh that's like been
5:23 my trusted first mate model for quite a
5:26 long time. Uh it works really really
5:27 well. Uh and it's very efficient as
5:29 well. So yeah, this is one place where I
5:32 can set what models to use in which
5:34 case. Uh there is actually another
5:36 easier way which is to just talk to
5:38 firstmate. Um so just say tell first
5:41 mate what I want to do since today I
5:43 really want to test GPT 6.3 Astra uh the
5:46 new release. Uh I'll just tell first
5:48 mate to always use that uh for the next
5:51 day. Um so I'll use voice input here. Um
5:54 and first time I use I do voice inputs
5:57 there's a download uh basically
5:58 downloading the voice model. Um and then
6:01 we are good to go. Yeah. And I'll just
6:03 say for the next day let's always use
6:06 GBT 6.3 Astra uh as the model for any
6:09 kind of work.
6:12 All right. Uh and that's uh a prompt
6:14 sent to first mate. Uh and we can see
6:16 first mate working here. This is the
6:18 first mate uh character. Um and uh it's
6:21 going to basically uh remember my
6:23 preference. Now a really big difference
6:25 you must be seeing right now uh from
6:28 Infiniti's interface comparing to other
6:30 apps is that there is almost nothing on
6:32 the screen. Uh and that is very much
6:34 intentional because most things are
6:36 actually distractions. Um so in
6:38 infinitary we removed almost every
6:40 single element that is not necessary. Um
6:42 there is only this chat input where we
6:45 um send work to the agents. So let's
6:47 just start doing some work and you will
6:49 see how these things work. So today uh
6:51 the project I want to do is a um project
6:53 for my son. My son Eddie is 9 years old
6:56 now. Uh and he's starting to learn to
6:58 type on the keyboard. So I kind of want
7:00 to build a typing game for him uh so
7:02 that he can uh practice and learn to
7:05 type really efficiently. Okay. Product
7:07 building 101. Talk to your users first
7:10 before you build the product. So that's
7:12 what I'm going to do here. Eddie
7:18 Come in. Come in.
7:20 >> Okay, Eddie. Uh, you are learning to
7:23 type, right?
7:24 >> Yeah.
7:24 >> Uh, so I'm thinking about making a
7:26 typing game for you. What do you think
7:28 will make a typing game really awesome
7:30 and interesting for you?
7:32 >> Well, I probably want like a goal so I'm
7:37 more motivated to do it. Hm.
7:39 >> And I also probably want like um maybe
7:44 like achievements.
7:46 >> Oh, okay.
7:47 >> And um if you ever like release it,
7:52 maybe there should be a global
7:53 leaderboard
7:56 >> and maybe you could have like um like
8:00 friends [snorts] in the in like the
8:03 game.
8:03 >> Oo. And also like um mini games like
8:09 side things you can do sometimes
8:12 >> like um a song maker or like um or like
8:20 type your own adventure like something
8:22 like that.
8:23 >> Ah okay. Okay. Okay. Lots of good ideas.
8:27 Okay. Now we have a rough idea for what
8:29 my son likes right. Uh which is a good
8:31 starting point to build this project.
8:33 Uh, so now I will just talk to first
8:35 mate here. I want to build a typing game
8:38 for my son. Uh, I think it's going to be
8:40 a website that I publish. Uh, I will
8:42 likely want to host that on Cloudflare.
8:45 Uh, and we should get a custom domain
8:47 uh, so everyone can uh, visit very
8:49 easily. Uh, the game will need to use
8:51 uh, a goal uh to keep the player
8:53 motivated um, uh, and uh, an achievement
8:57 system as well and a global leaderboard.
9:00 um give me a plan focusing on just the
9:02 technical part. Uh we will deal with the
9:04 game design parts uh later on.
9:10 All right, just send the prompt. Um so
9:14 here um we can see uh first mate is
9:16 working. Uh whenever it's like uh in
9:18 this orange state uh and moving uh it
9:20 means it's working. Uh and first mate is
9:22 asking me something on this card. Uh
9:25 it's saying a technical plan for the
9:26 typing game. uh uh create a new project.
9:30 Okay. Yeah. So it's basically asking me
9:32 whether I uh want to create a new
9:33 project now. Uh and it suggested some
9:36 settings. Uh so projects are how uh
9:39 infinitary manages different things uh
9:41 to work on in infinitary. Uh and where
9:44 changes go to uh local merge uh because
9:47 I haven't connected GitHub yet. I guess
9:49 like do local merge is uh the only
9:50 option. Uh which is okay. I'll do that
9:53 later. Uh GitHub connection. Uh ask
9:55 before merging. Uh so whether um first
9:57 mate will ask me or does the chain just
10:00 merge on its own. Uh and there's
10:02 different rigor level as well. Um
10:04 there's quick default and careful. This
10:06 basically uh says how much engineering
10:09 rigor should uh the team uh the agent
10:12 team use uh to work on this project. Uh
10:15 I think default is a very sensible
10:17 start. Uh so I'll just start here. Um
10:20 and yeah and that's uh basically
10:22 creating the project uh so that we can
10:24 start doing the work.
10:27 And now we can see uh this card. Um it
10:30 says a crew mate is on it. Uh this is
10:32 basically like a first time experience
10:34 where uh Infinity is trying to explain
10:36 how it works. Uh it's got a crew mate
10:39 now uh working on this task for me. Uh
10:41 and the card will come back here later.
10:44 Uh just like the one we saw earlier. So
10:46 it's kind of explaining how it works. Uh
10:48 if we come back here, we will see there
10:50 is one crew mate now orbiting uh the
10:53 first mate character. Uh, and this
10:55 crewmate is Gupty 6.3 Astra. Uh, that's
10:58 was what uh what we said, right? Uh, we
11:01 asked for Astra for everything. So now
11:03 it's using Astra to do this work. Okay.
11:05 Now, another big difference you're
11:06 looking at here is that after we sent a
11:09 prompt, there's almost nothing to look
11:11 at on this screen, right? Uh, and that
11:13 is another intentional design because
11:15 once we sent a prompt, we should not be
11:18 like staring at the chat and looking at
11:20 what kind of tools the agent is working
11:22 on. uh what kind of like uh files it's
11:25 reading those are micro details those
11:27 are not something we should spend time
11:29 on we need to have the mindset of an
11:32 executive in a company uh like a CEO and
11:35 uh when a CEO ask their team to do
11:37 something uh the CEO is not going to
11:40 like keep looking over their shoulders
11:41 right the CEO will then like move on to
11:44 the next thing so that's what we should
11:46 do as well after we send a prompt we
11:48 should not like look at what the agent
11:50 is doing those are details that don't
11:52 really matter too much we should now
11:54 think about what else do we want to do.
11:56 So that's yeah that's a mindset shift in
11:58 infinitary that is very very different
12:00 from other apps uh which may take some
12:02 getting used to. So now let's prompt
12:04 something else, right? Um earlier we
12:06 prompt uh the technical design, right?
12:09 So now let's talk about the game like
12:10 how the game actually works, right? Uh
12:13 so I just talked to first mate again.
12:15 Now I want another plan in parallel uh
12:18 to design the core game loop. My son
12:20 mentioned uh mini games, right? So I'm
12:22 thinking the player would progress uh
12:25 through a lot of levels and each level
12:27 is a mini game that has a different
12:29 mechanic. uh we need to think through
12:31 how many of such levels we need to plan
12:33 for and uh what each level teaches or
12:36 helps the kid practice. Uh and then how
12:39 does an overarching goal system and an
12:41 achievement system fit into the game
12:43 loop. Uh let's just focus on the game
12:45 mechanics, not the art. I'll deal with
12:47 art uh later on. Uh and we'll send that
12:49 prompt here as well. Um now I think
12:52 first mate will probably spin up another
12:54 uh Astra crewmate uh to do the work. Uh
12:57 so that's another uh another plan that's
12:59 happening in parallel. Right. So now we
13:00 have two Astra crewmates working in
13:02 parallel uh to plan different aspects of
13:06 the game. Uh now what else? I think we
13:08 need to think about the art as well.
13:10 Right. Uh so now let's uh send another
13:12 prompt.
13:13 Now let's start yet another plan for the
13:16 art style of the game. Uh given that
13:18 it's a typing game, I think we need to
13:20 have um a keyboard uh with fingers
13:23 overlaying on top. Right. Um, this part
13:25 of the game UI needs to have a
13:27 consistent art style. Um, but then
13:30 because we have many many mini games,
13:32 uh, I'm thinking each miniame would draw
13:34 inspiration uh, from something iconic.
13:38 Uh, so both the miniame mechanic and its
13:40 art style would be consistent with
13:42 whatever iconic reference that is. Um,
13:45 let's create a few prototypes uh, for
13:47 what that may look like. um actually uh
13:51 ask both Fable and Astra to do this same
13:54 thing in parallel. Uh I want to compare
13:56 their prototypes to decide which ones I
13:58 like.
13:59 So I'll send this as well. This one now
14:02 I think will spin up two crew mates.
14:03 Right. So there's a Fable now. Um
14:06 there's another Astra. Right. So now we
14:08 have four agents working now uh working
14:10 on planning different aspects of the
14:12 game. Uh what else should we do? I think
14:14 we uh now need to figure out like what
14:17 those mini games are. Uh right. So let's
14:20 yeah have another prompt. Um
14:23 now separately uh let's start doing
14:25 research for what those mini games could
14:27 be. Uh I want each of them to be
14:30 inspired by something iconic uh from
14:33 games, animes, uh cartoons, uh things
14:36 that kids today will be somewhat
14:39 familiar with. Um give me a list of
14:41 candidates along with what they look
14:43 like for me to review. Um, same as
14:46 before, uh, ask Fable and Astra to do
14:48 this independently in parallel and I'll
14:51 review both, uh, of their results. Okay,
14:54 a lot of prompts. We just gave a lot of
14:56 instructions. Uh, that's how I like to
14:58 articulate my thoughts, uh, all up front
15:01 and have a lot of agents planning
15:03 different aspects of this uh, of this
15:06 whole system. Yeah, this is something
15:07 actually I think is quite important. uh
15:09 is an important part of how I work with
15:11 my agents which is to think upfront
15:14 about how we can parallelize different
15:17 aspects of the project. Uh so whether
15:19 it's a new project or an existing
15:21 project I try to get different agents on
15:24 different aspect of the project. Okay.
15:26 So now we have uh six agents working in
15:29 power now and I think they will all take
15:31 some time. Uh it's not going to be that
15:32 fast. Everything we ask for is quite
15:34 complex, right? Uh so now let's uh
15:37 actually think about uh yet another
15:39 thing uh to work on. So this is
15:41 something else I have been thinking
15:43 about. Uh it's a skill called RDA uh
15:46 reverse engineer anything right? This
15:48 skill has almost 500k stars. It's crazy.
15:52 Um and this skill is quite useful like
15:54 it's uh basically you point at anything
15:57 um and the agent using this skill can
15:59 figure out how that thing works and help
16:01 you like build something similar. uh I
16:04 can see why this is so uh popular. So um
16:07 this skill uh is something quite useful
16:09 but it's mostly for understanding like
16:11 software uh an app right an app a game a
16:14 website it's for software I want this
16:18 for videos because I don't know how to
16:20 make good videos uh especially for like
16:23 those marketing videos uh promoting
16:25 products uh promoting features I don't
16:27 know how to make those really really
16:29 good Apple videos um so I want to build
16:32 a reverse engineer videos kind of skill
16:36 uh to help me do that, right? So, uh I
16:39 will just uh use this URL. I'll just
16:42 point my uh infinitary to that URL. Oh,
16:45 it's saying it's low on memory. Okay,
16:47 I'm running too many things. Uh I will
16:49 not need to uh I probably don't need a
16:51 cleanup. Uh this is something that
16:53 Infiniti comes with. Uh it helps you
16:56 monitor your system resource and suggest
16:58 ways to help you manage that better. U
17:01 but uh I I guess like we have too many
17:02 agents running here and I'm recording a
17:04 video as well. Uh so it's very resource
17:07 intensive. Uh actually um the technical
17:09 plan is here now. Uh so let's look at
17:11 this. This is a card. Uh so a card is
17:14 basically um how infinitary gives
17:17 response to us. Um so you can see here
17:19 there's the chat input where we give
17:21 input and the card is the output. Those
17:24 are the main two things on the screen.
17:26 There's an input, there's an output.
17:28 That's it. Um so this decision card uh
17:31 is uh generated by the agent. This is an
17:34 artifact. Uh it's basically um HTML
17:36 behind the scenes. Uh it can very easily
17:39 visualize like things better than text.
17:42 So here we can see okay this is the
17:44 plan. Put one cloud worker okay uh
17:47 behind a custom domain. Uh makes sense
17:50 the worker uh there's uh static assets.
17:53 Uh the player's browser will get the
17:55 static assets. There's a D1 database for
17:58 the global leaderboard. Okay, this makes
18:00 sense. Uh makes a lot of sense. Um,
18:02 what's a completed run changes? Um, so
18:06 every run update the goal. Uh, record
18:09 achievements. Okay. Uh, ranked run.
18:12 Ranked. Wow. Uh, check the results. Um,
18:15 and publish for up to 30 days. Okay. Um,
18:19 okay. And now there are some choices for
18:21 us to make. Um, two choices for the
18:23 first release. Okay. Uh, how should
18:25 progress move to another device? Okay.
18:29 Uh
18:30 I don't think we want to get into like
18:33 storing data. Um because this is for
18:36 kids uh and there's like a lot of
18:38 regulations. Uh I watched uh the TV show
18:41 Silicon Valley. Uh there's this episode
18:43 where like there's this copper thing uh
18:46 that uh will find people like crazy. So
18:50 uh if we don't handle data correctly, uh
18:52 that's going to be a big problem. Yeah.
18:54 So here I think we should just choose uh
18:56 this one uh uh save in the browser and
18:59 move progress memory by file. That's
19:01 probably safe to do. Uh don't store any
19:03 data. Uh and here uh you can actually
19:06 see like um when infinitary gives me a
19:09 choice to make it shows me the tradeoff
19:11 as well. So there's these two axis. This
19:14 axi uh is optimizing for privacy. This
19:17 axis is optimizing for continuity. Um so
19:20 this option is better for continuity.
19:22 Um, it offers automatically sync uh with
19:25 a family pass key. So, it's better to uh
19:28 for people who want to continue continue
19:30 their progress. Um, but this one is
19:32 better for privacy. So, I'm going to
19:33 optimize for privacy. I don't want to
19:35 get a huge fine from the government,
19:36 right? Um, the second choice. Okay. May
19:39 the leaderboards recognize the same
19:41 browser on later visits? This has the
19:44 same privacy concern, right? So, I guess
19:47 we don't link visits. uh because if we
19:49 do that we have to have like things like
19:52 cookie banners uh things like that I
19:53 don't want to have any privacy concerns
19:55 for people using this uh because it's
19:57 children okay so those are the two
19:59 choices the agent uh Astra here felt
20:02 like was ambiguous so it's asking me and
20:05 that's good right it's really good it's
20:06 asking me uh because uh if it made these
20:09 choices for me uh and cost me to like
20:12 pay a huge fine uh I would uh be so
20:15 pissed um so these choices uh uh we
20:18 already made and now here's the plan. Uh
20:20 here's the execution plan. So Astra
20:23 basically broke this down into multiple
20:25 steps. Uh so there's like setting up the
20:27 Cloudflare site. Uh save private goal uh
20:31 okay in the browser. Add privacy gated
20:34 uh global leaderboard um and an optional
20:37 private progress sync. Uh we don't need
20:39 this. We don't need this, right? Uh
20:42 okay. So this is only if you choose that
20:44 option. So yeah, we don't need this. And
20:46 we can we can choose which ones are
20:48 built with a careful review. Um if you
20:51 are familiar with my other tools uh no
20:53 mistakes careful review is basically no
20:55 mistakes. Uh it's another um higher
20:58 level of rigor. Uh it will do
21:00 adversarial review. It will ask the
21:02 agent to do live validation of it
21:04 changes. Uh so it's basically more
21:06 careful. Uh I actually want uh this one
21:09 to be careful as well. Okay. And here we
21:12 can see the sequence, right? So it's
21:13 this one first and this one and then
21:15 this one. Uh so they are sequentialized.
21:18 Uh which is uh okay. Uh so yeah I think
21:20 that actually settles most of the things
21:23 uh I would be thinking technically. Uh
21:25 so it's good. That's a proof.
21:28 Um and that's one plan done. Uh so when
21:31 the plan is done basically first mates
21:33 will look at the plan and spin up uh
21:35 agents to execute the plan. Right. So
21:37 here we can see u an Astra uh crewmate
21:40 again uh is now implementing the first
21:42 step of the plan. Um and uh it's really
21:45 good that the plan already has those uh
21:48 sequence already defined. Uh what that
21:50 means is that once this step is done the
21:53 next step will start automatically. Uh
21:55 no one needs to orchestrate that um
21:57 manually. Uh I don't need to worry about
21:59 that uh once the plan has started. Um so
22:02 yeah I don't even need to think about
22:03 this anymore. uh the plan will just keep
22:05 implementing uh and uh if the agent
22:07 needs something from me, it will ask uh
22:10 yeah now let's get back to the uh
22:12 reverse engineer thing right uh I will
22:14 say look at this repo yeah and I will
22:18 say
22:20 uh use this rea skill on itself to see
22:24 how it works um I want to create a
22:26 similar agent skill but for videos so
22:29 people can point at any YouTube link or
22:32 a video file and figure out the artistic
22:35 choices uh and generally how a video
22:38 like that can be made. Um so yeah, let's
22:41 plan that. Okay, another prompt. So this
22:44 is a totally different project, right?
22:46 Uh this is not the same project as the
22:48 game anymore. So now uh first M is
22:50 asking me uh to create another project
22:53 uh which uh means it gets me uh it it
22:55 knows that we're talking about a
22:57 different thing now. Um so yeah uh local
23:00 merge ask first default which is good.
23:03 Uh let's start.
23:05 Um I uh yeah so uh we haven't connected
23:09 GitHub yet. So uh first mate right now
23:11 can only work in uh local directories.
23:14 Uh we should probably go to um
23:17 integrations uh to get my uh sign in. Uh
23:21 this is Google uh yeah it has a Google
23:23 integration. Uh but right now I only
23:25 need GitHub. Uh so I'll just uh open
23:28 GitHub. Um and I will sign in here.
23:32 Okay. All set. Uh now we come back to
23:36 Infinitiary. Yep. So now, yeah, GitHub
23:38 is signed in. Uh so it should be able to
23:41 um basically uh push things to my repos
23:44 now. Okay. Uh here's actually another
23:46 card. Uh this is the card that's
23:49 planning uh this one uh planning the
23:52 core game loop. Okay. Um, so 24 typing
23:55 games and the final challenge your son
23:57 builds. My son builds. Okay. Um,
24:01 interesting. Um, 24 mini games. Uh, that
24:05 makes sense. Um, we talked about those
24:07 mini games uh, in our prompt. So, um,
24:11 the loop uh, oh, it actually gave a lot
24:14 of ideas for what those mini games are.
24:16 Um, but that's fine. Uh, we have another
24:18 plan that's looking into this more
24:19 deeply, right? Um, so uh, see a move.
24:22 This is the game loop. Okay. See a move,
24:25 play untimed.
24:27 Uh, okay. Okay. Um, and then get one
24:31 goal, and then choose what's next. Okay.
24:35 Uh, interesting. That's, uh, that's
24:37 reasonable. Uh, as a game loop, uh, word
24:40 chain, cat, tap, pig, uh, five words,
24:46 four spaces. Okay, I think this is a
24:48 little bit abstract. I don't quite get
24:51 uh, what this means. Uh, so I'm going to
24:53 ask,
24:55 uh, build a mini prototype for me to
24:58 understand what you mean. Uh, because I
25:00 can't quite understand, uh, what's the
25:02 game loop looks like yet. Um, don't
25:04 spend too much time. Just build a simple
25:06 prototype to help me understand the
25:08 interactions.
25:09 Okay. Um, and here you can see, um, when
25:12 a card comes back and we have some
25:14 questions, right? We have some
25:15 follow-ups, there is this chat thread
25:17 where we can have discussion uh, with
25:20 the crew mates on this topic. Um this is
25:22 good because uh the discussion right now
25:24 is scoped to this decision. Um something
25:27 that happens very frequently in uh like
25:30 other agentic apps is that we have like
25:32 one chat right one chat for each agent
25:35 and as you start to do more in that chat
25:39 there's like usually multiple topics
25:40 you're discussing with the agents and
25:42 the chat messages becomes multiple
25:44 bullet points uh and you keep talking
25:46 about hey uh is this topic or that topic
25:49 uh and it's very annoying. Uh so right
25:51 now uh each discussion is scoped to one
25:54 decision. Uh so it's very easy to keep
25:56 track of. Um so yeah while the crew mate
25:59 is um making this prototype uh we don't
26:01 really really need this card. Uh we can
26:03 just like minimize it. Uh and it will
26:05 come back whenever it has updates. And
26:08 now since we just uh signed into GitHub
26:10 uh I'm going to tell first mate I have
26:13 signed into GitHub. Now uh for both of
26:16 those projects I actually want them open
26:18 sourced on GitHub. Uh so let's uh set
26:21 that up.
26:23 Okay. Uh so I think first mate will just
26:26 do whatever it takes uh to coordinate
26:28 with those crewmates who are working
26:30 locally right now um to get this uh set
26:33 up. Okay. So now we have more and more
26:35 agents working for us now, right? Uh
26:37 which is great. And uh it's asking for
26:39 my permission. I think uh public uh
26:44 typing game repo the name is a little
26:46 bit uh too like vanilla, right? Um I
26:50 want to uh name this uh what's the name?
26:55 Uh what do we think is a good name for a
26:57 typing game? Uh
27:00 strong [snorts] type. Okay, strong type.
27:03 Uh let's do strong type. I want to name
27:05 this strong type. Uh and this is
27:07 feedback uh to the crew mates. Uh which
27:08 is great. Um actually now uh we can see
27:11 there is actually three cards waiting
27:13 for us now right uh three cards and we
27:15 can switch between them. I want to show
27:17 you something uh because I spend so much
27:20 time in terminal. I really like being
27:22 able to use my keyboard for everything.
27:25 Um so I built a lot of keybinds for
27:27 almost everything in this app. Uh so in
27:29 infinitary um it's probably like one of
27:31 the rare apps where you can do almost
27:34 everything using keyboard. Um this card
27:36 actually just got updated, right? So
27:38 there's like uh a question for me now.
27:41 Which license should both of them use?
27:43 Okay. Uh I will actually use Vim
27:46 keybind. Uh see I can I I can just move
27:49 my cursor using the same Vim motion uh
27:52 that I love in Neo Vim. Uh so I'll move
27:56 to this. Uh I'll choose MIT. Um and
27:59 that's good. Uh so this is creating
28:01 strong type and this is uh I think it's
28:04 all set. I'll send that question back.
28:07 Um and this one uh is uh there's a
28:12 playable example here. Okay. So this
28:14 example uh try uh try the loop. Okay.
28:17 Chapter 4 twins. Uh okay. So this is in
28:20 the chapter. We are on the third uh kind
28:23 of like mini game. Uh and uh let's see.
28:26 I think I need to focus on this. Uh
28:30 okay. Uh next one. C. Okay. A T. Okay.
28:35 Space. Oh, okay. So, basically, it's
28:38 like teaching uh the tabs one by one.
28:42 Um, okay.
28:45 Uh, let's do this quick. Uh, toy. Okay.
28:49 So, okay, that level is done. Now, it
28:51 says that's finished. Uh, slice is
28:54 unlocked. Okay, the next one is
28:55 unlocked. Uh, we can play it or replay.
28:58 Okay, now let's play slice. Uh, oh, now,
29:01 okay, slice is a different kind of game.
29:03 It's not the same as word chain. Okay,
29:05 that's what it means by like word chain
29:07 and slice. Okay. Uh fox wait.
29:11 Okay.
29:13 Okay. Uh easy. Um now pick a cup game.
29:18 Uh
29:20 what is that? Which game goes in my cup?
29:23 Okay. Uh choose one favorite. Uh for
29:26 chapter 4. Uh okay. Which one I like? I
29:30 like word chain. Um my cup. Word chain.
29:34 Connect the words dog gum. Uh, you tried
29:39 your fourth pick. Two more chapters will
29:42 fill the cup. Oh, I see. Basically, my
29:45 cup is a chapter that can be built by
29:47 can be selected by the kid, right? Um, I
29:51 don't I I don't know about that. I feel
29:53 like this my cup thing is not that
29:55 interesting. Um, yeah, I'm going to give
29:59 feedback. Uh, here. Uh I'll just say my
30:03 cup is not that interesting. Um let's
30:07 remove it for now. Okay. Uh just like uh
30:10 reduce the uh complexity. Okay. What
30:14 should open the next chapter? I'll let
30:16 him advance after four finishes. Uh so
30:18 there's two options. One is finish all
30:20 four games with corrections allowed.
30:23 Okay. Uh the other is to get 80% right
30:26 first try. I think finishing all four
30:29 games makes sense, right? uh it's
30:30 probably easier to understand. Uh so
30:33 yeah, let's uh just do that. Um so uh
30:36 yeah, so now there's like different uh
30:38 pieces uh to build. There's like the
30:40 game loop uh for home rows uh game.
30:46 Okay, now we actually need to hold on to
30:47 this uh because we have a separate plan
30:50 figuring out what are uh the actual mini
30:53 games we want, right? Uh so we'll just
30:55 tell him here. Okay, let's uh pause
30:58 here. Uh because we have a separate task
31:01 working on figuring out what the mini
31:03 games are. Uh but I like the the loop
31:05 here. Uh I like the the idea that we
31:07 have chapters and then we have levels.
31:09 Uh so let's uh keep that. Uh but I'll
31:12 come back to you. Okay. Uh we'll tell
31:15 this crew mate that uh and we'll move on
31:17 to the next card. Uh this is creating uh
31:20 the video repository. Uh I also don't
31:23 like that name video. Uh, I want to name
31:28 it, uh, what do we name it? Rea for
31:31 videos. Rea V. Okay. Reeve. Uh,
31:36 okay. I want to name it Reeve. Okay.
31:39 Next card. Uh, this one is a document.
31:42 Uh, this is a PR. This is a PR asking me
31:45 to merge. Um, and it's got, uh, it's
31:48 basically adding MIT license uh, for
31:50 strong type. Okay, this is something I
31:52 really trust the agents to be able to
31:54 do. Uh I don't really worry about this
31:56 too much. Um but this this but there's
31:58 this like risk radar chart here. Uh
32:01 basically it has different dimensions.
32:03 Uh and it will like uh flag which
32:06 dimension is risky. Uh so here it says
32:09 undo uh is this dimension is called
32:12 undo. Uh in terms of undo, this is uh a
32:15 little bit risky, medium risk uh because
32:18 a local revert removed the file but
32:20 cannot recall copies distributed under
32:24 the MIT license. Right? So that's a
32:26 reasonable flag saying like adding a
32:28 license is something that's not very
32:30 easy to undo. Uh which is fine. Um and
32:33 uh I'm fine with MIT. Uh so changing
32:36 typing game uh to strong type. Okay. Uh
32:40 apply change. Uh
32:43 yep. Um and uh this one is uh changing
32:48 the public uh name to reef. Uh this is
32:51 okay to send. Okay. Uh changing typing
32:55 game where changes go. Uh from local
32:57 merge to pull request. Okay. Uh so yeah,
33:00 we just make these decisions one card at
33:02 a time and it's easy to uh think about
33:05 uh what to do. Uh here's another PR. set
33:08 up uh the local typing site and versions
33:11 run format.
33:13 Okay. Uh here's a preview. So this is
33:17 like a screenshot of what the game
33:19 currently looks like. Uh it's very ugly,
33:21 but I guess like it's a initial version,
33:24 right? Uh it's uh just a dummy site uh
33:27 that we can publish to Cloudflare. Uh
33:30 it's fine. Um 3,000 lines though. Uh so
33:33 even this uh is a lot of work. Um so
33:36 yeah. Uh what are the risk though? Um
33:38 dependencies.
33:40 So we added TypeScript, VIT and
33:43 Wrangler. Those are the things that we
33:44 need for a Cloudflare site. Um so that's
33:47 okay. Novelty. This is the first
33:49 implementation. Okay. Uh blast radius.
33:52 Okay. Yeah, these risks are all fine. So
33:54 I'm going to let it merge. Uh create
33:57 video rea uh change video to ree. Okay.
34:01 Uh change it. Okay. What's this?
34:05 Astra, one keyboard, four playable
34:08 worlds. Okay, this is Astra's version of
34:11 this uh game screen. Okay. Uh this is
34:14 looking pretty okay. Pretty good. Uh
34:18 okay. So, there's like hands here. Uh
34:20 can I play this? Oh, yeah. Yeah, I can
34:23 actually play this. Uh so, uh uh Oh,
34:29 actually, it has like the finger uh
34:31 pointed out as well. Uh so if I follow
34:33 the finger I'll finish the game. This is
34:35 actually a a reasonable game. Okay. The
34:38 word is river and uh it's actually like
34:41 water here. Uh there's a fish and the
34:43 fish will uh basically um just like fly
34:46 up the water. Uh so as I type uh each
34:49 character the fish moves which is nice.
34:52 Okay. Uh good Astra. Uh so this game
34:56 screen I think makes sense. Uh so
34:58 there's a keyboard that looks like this.
35:00 There's hands and then there's the mini
35:02 game up there, right? Uh there's a
35:03 different mini game. Uh okay, so this
35:06 game I don't know why it's uh it didn't
35:08 place the game correctly in the box. Um
35:10 but let's see what happens. Okay. F D
35:15 wait.
35:17 Uh oh. Okay. So basically just like move
35:19 the car. Uh okay. Okay. Easy enough. Um
35:24 but uh it should have moved this there.
35:26 But you can see um this game is a very
35:28 different art style. uh from this game.
35:30 Uh so it's trying to show me like
35:32 different games can have different art
35:34 style. Uh what's this? Uh okay. Uh
35:39 oh.
35:41 Oh. Okay. Uh
35:44 uh. Okay. All right. Uh this is a a very
35:48 different art style as well. Oh,
35:51 Minecraft blocks. Okay. So, it's trying
35:53 to uh follow my instruction to find some
35:56 of these iconic um games uh references
35:59 uh to uh draw inspiration from. Okay. Uh
36:02 F. Oh, F is Moss and Jay's eyes. Okay.
36:06 Ah, and space is jump. Okay. Okay. So,
36:10 yeah. So, each uh level is a mini game.
36:13 Uh this is uh Okay. This is Astra. Uh
36:16 and there's different choices. Uh choose
36:19 the look. Uh so uh there's glass,
36:22 there's outline. Okay, outline and
36:25 active fingers. Uh
36:29 uh okay. So active fingers uh will only
36:32 show the active finger. Uh FJ. Okay. Um
36:37 but I think this is a little bit like
36:39 creepy though, like when you only see
36:41 one finger, right? Uh outline. How about
36:44 outline? Let me uh try this uh koi
36:47 climb. Okay. uh play again. Um or okay.
36:52 So basically in this outline option um
36:55 the the hand is less visible than this
36:58 glass option. I like glass. I think this
37:00 is probably like easier to see that
37:03 there's a hand. Um which color should
37:06 link the finger and the key? Okay. Uh so
37:10 that's like uh which uh which finger is
37:13 active, right? Uh this is something that
37:15 I think uh eventually I probably will
37:17 want to give users the choice. Um but
37:20 right now um a green finger feels weird.
37:25 Uh I'll just stay with default amber. Uh
37:29 which scenes should go with this
37:31 keyboard. Okay. I don't want to like uh
37:34 have any scenes right now. Um I only
37:36 want to build uh this uh like overall
37:40 architecture. Um and I want to do this
37:42 carefully. have a careful review. Um I
37:45 will probably like tell uh this uh
37:48 crewmate why. Um we have another task
37:52 where we are diving deeper into like
37:54 exactly what each uh miniame is. Uh so
37:57 here I don't want to build any mini
37:59 game. We should just build the chrome of
38:01 the game. Uh right like the keyboard
38:03 etc.
38:06 Okay. And this message uh is sent to the
38:08 crew mates. I'll say approve and build.
38:10 Uh to build that uh change rea to uh
38:14 from local merge to pull request apply
38:17 uh push main to strong type. Okay. Uh oh
38:22 uh the crewmate cannot push yet. Oh,
38:25 because the repo does not have any
38:27 commit right now. Uh so pull request uh
38:29 maybe it's not ready to do that. I'll
38:32 run uh this in terminal. Uh okay. Okay,
38:35 it's pushed. Um, so we can close this
38:38 now. And, uh, there's, uh, adding MIT
38:41 for the other one. Uh, all good. Uh, 12
38:45 miniame candidates. Okay. Uh, each build
38:48 on something kids know. Okay. Uh, so
38:51 these are the actual candidates. This is
38:53 from Fable. Uh, let's see uh, what they
38:57 are. Okay. Which candidates should go
39:00 forward? Uh, okay. This is a block
39:03 minor. Okay. uh block minor, there's uh
39:06 balloon pop,
39:08 um and there's uh stage beat. Uh oh,
39:12 these are all like reasonable ideas,
39:14 right? Uh these are like pretty good
39:15 ideas. Um but I but I I don't know like
39:18 this art um the art uh does not look
39:21 amazing yet. Uh okay, so Fable uh ninja
39:25 signs. Okay. Um and there's uh critter
39:30 catch. Uh okay. Uh, garden grow. Um,
39:35 these are all like pretty reasonable
39:37 ideas. Oh, among us. Okay. Can we
39:39 actually do this uh like so similarly?
39:42 Um, ink turf. Ah, nice. Ring rush. Okay.
39:49 Order up. Ah.
39:52 Ah. Okay. These are all pretty good
39:53 ideas, but I I think this art looks a
39:56 little childish. Uh, so I I guess that's
39:59 intentional. Um but uh yeah it's a
40:01 little bit odd. I actually want to
40:04 compare this. I I I wonder whether uh
40:07 Astra has already uh done that as well.
40:10 Uh publish video RS is main branch. Oh,
40:12 this is the same push problem. Uh give
40:15 me the command. Okay. Um and uh
40:23 um push main. Yep, this one is the right
40:25 one. Uh running terminal. Uh enter to
40:28 push. Um and then yeah, it's done. Uh
40:34 it's done.
40:37 Okay. Um paused four levels. Yeah,
40:40 that's the previous response. Uh we
40:43 don't need to actually implement those
40:44 four chapters. Okay. These are ideas
40:47 from Astra. Okay. Uh the 10 uh 10 mini
40:51 games. Okay. Uh so Astra gave these
40:54 cloud crossing. Okay. Uh, what's this?
40:58 Twin wing eggs. Uh, false signal. Uh,
41:02 balloon buddies.
41:04 Uh, okay. I kind of like Astra's art a
41:09 little bit better. Uh, don't you think?
41:12 Um, but the game ideas, I don't know.
41:16 Uh, Hook and Glide. Okay. Comve.
41:21 Uh, Halo Encore. Okay. Okay.
41:25 I think the art uh Astra
41:31 um Astra is using like very similar art
41:35 styles for almost every game. That is
41:38 not a great sign. Um but I do think like
41:43 looking at this art uh the color choices
41:46 etc. is a little bit more pleasant to
41:49 look at than what uh Fable gave us
41:52 earlier, right? Uh so I kind of like
41:54 Fable's uh diversity. Fable gave very
41:57 different ideas and a lot of those
41:59 actually have some like pop culture
42:01 reference. Um but uh Astra has some like
42:04 nice colors. Uh so okay. So maybe we'll
42:07 ask them to actually combine like uh
42:09 strong type is public u but still empty.
42:11 Okay. Uh reef is public. Um yep. Uh
42:16 okay. So now we're back here with uh oh
42:19 actually uh the video skill is ready. Um
42:23 we'll settle um the um the game ideas
42:26 first. So there's the uh so there's the
42:31 fable uh ideas uh and then there's the
42:33 astro ideas. Okay. Um let's tell first
42:37 mate uh what we want to do here, right?
42:38 So because here uh we uh we can either
42:41 speak directly to Fable about these
42:43 ideas or speak to Astra. But what I
42:46 actually want to do is to combine them.
42:47 Um, so, uh, I'll just tell first mate,
42:52 I really like, um, Fable's miniame
42:55 ideas. Uh, I think they are diverse and
42:57 they are kind of inspired by some
43:00 popular uh, culture references. Uh,
43:02 which is nice, but I don't quite like
43:04 the art that Fable made. Um, because,
43:08 uh, the colors are kind of like
43:10 childish. Uh, it's, uh, the vector art
43:13 is a little bit blocky as well. Um I
43:16 think uh I want to ask Astra to remake
43:20 the art um choices of each idea in
43:24 fables candidates. Okay. Uh let's do
43:27 that.
43:29 So this is where like we can easily get
43:32 multiple agents to collaborate which is
43:34 nice. You can see like different models
43:37 really have different strengths, right?
43:38 Uh so it's really good that we have
43:40 multiple models to use. Um yeah. Uh,
43:44 Fable I think o overall uh I think Fable
43:47 won this round. Okay. Um, so let's uh we
43:51 can probably like close these two cards.
43:53 Um, okay. So while uh the game uh thing
43:57 is working uh let's look at this video
43:59 rea skill. Okay. From a reference video
44:01 to a shoot plan. Okay. Let's see. Uh
44:04 what a creator would get. Uh I checked
44:08 this teaser. Okay. This is a teaser
44:10 video by hand zampling at this. Uh okay.
44:15 Uh
44:18 okay.
44:19 Uh what I measured, how I read it, what
44:22 I would borrow from rea.
44:25 Uh okay. So it's borrowing some ideas.
44:28 Uh and video rea is going to get like a
44:31 timeline of evidence, creative breakdown
44:34 and plan. Okay. Uh reasonable. Uh, what
44:38 should the first answer emphasize?
44:41 Uh, okay. What are the choices?
44:46 Uh, creator brief. Okay. The first
44:49 answer is it a creator brief or a longer
44:52 scene by scene breakdown? Okay. Um, I
44:56 actually have a different idea here. Um,
44:58 I think we should actually uh like this
45:02 is an agent skill. People can use this
45:04 in cloud code, in codeex, in any kind of
45:06 agent, right? Um but in some of the
45:08 terminal agents, uh using text to
45:11 describe this video ideas is not great.
45:13 It's not easy. Uh so I actually want to
45:17 um uh basically just use lavish uh which
45:19 is another tool that I have to bring up
45:22 an HTML artifact. Um so uh I I'll I'll
45:26 tell it here. I think uh we should use
45:30 lavish axi uh another project of mine uh
45:36 to bring up htm artifact uh so that we
45:41 can respond visually. Uh I have another
45:45 project called vision which does this uh
45:50 look at uh that as reference. Okay so
45:54 that's our response for this question.
45:57 actually uh let's thoughtfully
46:01 design uh the interface we want to
46:06 render in the uh the HTML.
46:11 Uh
46:13 I wanted to uh easily allow the user to
46:17 iterate with the uh agent on the video
46:22 idea. Okay. Um what if uh the agent
46:27 can't watch a YouTube link itself? I
46:30 think there is a tool right? Uh there is
46:32 a uh YouTube DLP something like that. Uh
46:38 there is something like uh which is a
46:42 COI tool we should try to use or you can
46:47 research other solutions as well. Uh
46:51 okay. Uh no need to correct typo there.
46:55 Um okay. So now uh we have some feedback
46:58 that we uh send here, right? Uh I
47:01 actually don't I don't think we're ready
47:02 to approve and build. Uh I'll just chat
47:05 uh and uh say uh look at my feedback.
47:10 Okay. And that's it. So that's uh this
47:13 one. Uh let's iterate on this video rea
47:16 skill a little bit. Um what else? Uh
47:20 typing game art style. Okay. Uh,
47:24 one keyboard. This is Fable's version of
47:27 the game. Uh, like what the game looks
47:31 like. Okay. So, the G Fable basically
47:33 said a scene at at the top, a prompt
47:36 lane. Okay. And a keyboard and guide
47:38 hands. Um, Fable is a little bit more
47:42 thoughtful on how it illustrates this uh
47:45 like concept, right? Um, this is a
47:48 little bit different from what uh Astra
47:49 gave us just now.
47:51 um play the prototypes. Okay, so now we
47:54 have a prototype to play. Uh this is uh
47:56 the same as what Astra gave us. So Astra
47:59 was faster. Fable came back a lot later,
48:01 right? Uh but Fable gave like uh this uh
48:04 idea. Let's see. Um so there is the
48:06 hands as well. Uh there is uh oh uh are
48:09 we focusing on this? Uh a FG A SS brick,
48:16 snow, wood, stone, leaf. Uh, cool. What?
48:23 Brick. Uh, glass. Uh, okay. Okay, this
48:26 is good. Um, the hands, uh, yeah, the
48:29 hands are like Yeah. Okayish. Um,
48:33 there's gloves. There's outline. Oh, the
48:36 ideas are very very similar to uh to
48:40 Astra's ideas. Okay. Uh, fingertips.
48:42 This is only fingertips. Uh, okay. Uh,
48:47 yeah. So, it's very similar. see
48:49 through. How much to see through? Okay,
48:51 this this slider is nice. Uh finger
48:54 colors on keys. Ah.
48:58 Oh, interesting. It has colors on the
49:00 keys to tell the kid uh which finger to
49:03 use. This is nice. Deck same in and
49:06 every level or take the uh levels color.
49:09 Okay. Oh, this actually makes uh the
49:12 deck align with the game's color. So,
49:15 that's nice. I think this looks better.
49:18 If it's the same, uh, then yeah, then it
49:21 feels like way too similar every single
49:23 time. Okay, so let's choose this gloves
49:26 and this this. Okay. Um, and which
49:29 prototypes? Okay, that's also uh the
49:31 same question as Astra gave us as well.
49:33 Uh, which keyboard should the deck draw?
49:36 Uh, US layout,
49:40 which the player picks on first run. Ah,
49:44 okay. I'm actually not that familiar
49:47 with like what's actually different. Uh
49:50 let's go simple for now. Uh this one
49:52 let's say uh say the same thing. Um
49:55 actually we don't need to pick anything.
49:56 We just say here uh the prototypes we
49:59 don't need to keep any of those
50:00 prototype levels um because we have
50:03 another task which is figuring out which
50:05 of those mini games actually are. Uh for
50:08 now let's just build uh the um the game
50:10 Chrome. Okay. There is actually another
50:13 task that's already building a version
50:16 of that. Um I actually like your version
50:18 better. So yeah, use yours to overwrite
50:21 that uh the other one.
50:24 Uh sorry Astra. Uh I still like Fable's
50:27 version better. Okay. Um so uh I will
50:31 tell Fable this plan. Okay. Uh okay. So
50:35 now there is this warning that says the
50:37 typing game has passed $50 limit. So, by
50:41 default, uh, Infiniti has a $50 per task
50:44 limit to avoid like some tasks going
50:47 crazy. Um, but I guess Astra, Fable,
50:49 these are like very expensive, uh,
50:52 agents. Uh, so uh, for now, I'll just
50:55 say no limit. Okay. Uh, so yeah, let's
50:57 keep let them work. We can come back to
51:00 this view where we think about what else
51:01 we want to do, right? Um, so we don't
51:03 need to like uh, keep looking at what
51:05 the agents are doing. Uh, so here you
51:07 can see on the top left there is this
51:09 thing. Now uh so after you complete a
51:11 few tasks uh infinitiary will start to
51:14 tell you uh more of what you can do. Uh
51:17 there is this create your own panel. Uh
51:19 this is something that's really cool in
51:20 infinitary. Uh basically the interface
51:23 starts with nothing on it and everything
51:25 else you can add by yourself. Uh so here
51:28 I can say uh create my own panel. uh it
51:31 will give me this prompt uh the prefix
51:33 to say make me a panel that shows
51:37 my subscription quotota. Um I only want
51:41 to look at weekly quota uh from my
51:43 subscriptions. Um and I want a single
51:47 line chart that shows each subscriptions
51:52 uh remaining weekly quotota percentage.
51:55 Um and every subscription is one line.
51:58 Okay. Um, and that's probably good. And
52:01 different subscriptions should have
52:03 different colors. Uh, so I can easily
52:05 tell. Uh, all right.
52:11 All right. That's probably good. Um, so
52:13 yeah, so this prompt will basically get
52:16 uh first made to spin up another agent
52:18 to build me that panel. Uh, so this
52:21 panel uh once it's built, it will show
52:23 up here. Uh, and I can keep building
52:24 more and more. Um, what else do we
52:26 build? Uh earlier we saw that um the CPU
52:30 or RAM was tight, right? Uh so let's
52:33 build another custom panel uh that
52:35 monitors my CPU and RAM on this machine.
52:38 Okay.
52:40 Um so yeah, um just like have these
52:42 things that I want to keep my eye on.
52:45 Those are the things that's a good
52:47 candidate to become a panel. Uh these
52:49 panels are more persistent than those
52:51 cards, right? So something else I want
52:53 to show you here because right now we
52:54 have two projects working right. Um it's
52:57 sometimes a little bit hard to see like
52:58 which project is at what state. Um at
53:01 the top there's this uh filter. Uh so I
53:04 can basically um like filter by
53:07 different projects, right? Uh so I can
53:09 just look at typing game. Uh which crew
53:11 mates are like belong to the typing
53:13 game. There's like actually five of
53:15 them. Um I can uh also uh look at just
53:19 like the video rea and it will highlight
53:21 the crewmate that is working on the
53:22 video uh skill. Um there's another thing
53:25 that's very helpful uh which is in the
53:27 appearances um where we can actually
53:30 choose to group crew animation by
53:32 project. Uh so this is something I uh
53:35 use as the default. So now we have three
53:38 clusters of crew mates. We can very
53:40 easily see there's like uh one crew
53:43 mates working on the video rea skill,
53:45 right? And there's five crewmates
53:47 working on the typing game. Um so that's
53:49 good. Um and there's two crew mates.
53:51 These are the two building the custom
53:53 panels. Uh I guess uh so these belong to
53:55 the first mate character. Uh so we have
53:57 these three clusters uh that are doing
53:59 things. Uh another view that uh
54:02 infinitary gives us is the tasks panel.
54:05 Uh so everything uh everything we ask
54:07 infinitary to work on becomes a task. Uh
54:10 so everything can be tracked over here.
54:12 There's like two things waiting for me.
54:14 U but these two things are actually
54:16 things uh like we can uh dismiss later
54:18 on uh because we asked for combining
54:21 them together, right? Um so these other
54:24 things are things that are uh things we
54:26 asked for earlier. Uh so there is this
54:29 uh build and publish the typing game,
54:30 right? This is uh a parent task uh and
54:33 it has all these children tasks. Um
54:35 these children tasks are sequenced uh in
54:38 a way that will just like automatically
54:40 start one by one. Um we can collapse
54:42 them. Uh so the parents task becomes one
54:45 row and we can see the progress. Uh so
54:47 we can see uh like it has this many
54:50 tasks. It's already done a few and it's
54:52 doing uh the rest. Uh same goes for the
54:55 uh video one but it's only got one task.
54:57 So that's good. Um and we can see like
54:59 building the panels are uh what's left.
55:02 So yeah, so everything uh is a task that
55:05 can be tracked over there. Um
55:08 we are um okay. So now we have this
55:11 other card. Um that's uh Astra uh
55:14 figuring out how to do that. Okay. Um
55:18 this is the prototype board. This is
55:20 basically prototyping uh what the agent
55:23 using the skill will show the user uh
55:26 once they reverse engineered a video
55:28 right. Um so okay so we have this uh
55:30 this one uh this is uh just like four
55:35 frames I guess. Um and then there's uh
55:37 your idea uh one last ring a ringing
55:41 phone sleep. Okay. So this is explaining
55:44 the idea of the video. Um okay uh shot
55:48 two. Okay.
55:51 Uh okay. So it's got some direction. Uh
55:55 I don't know. I think like this is a
55:56 little bit too like uh simple, too
55:59 naive. Uh I don't think this is like
56:01 very helpful. Uh when I break down a
56:04 video, like if I gave uh this skill, a
56:07 an Apple promo video, right? Um this
56:10 kind of explanation is not that helpful
56:13 in telling me how the video was made. Uh
56:15 so I feel like Astra didn't quite get me
56:18 here. Um so yeah, how a revision works.
56:23 Yeah. Um
56:25 uh YouTube uh okay uh so yeah local
56:28 video file or YouTube via uh YTDLP yeah
56:32 so that part is good uh becomes one
56:35 lavish board I I just don't like this
56:37 lavish board I don't like how the skill
56:40 uh is giving response to the user right
56:43 um yeah so I feel like maybe let's put a
56:46 pause on this uh let's ask fable to do
56:49 the same thing uh because I feel like uh
56:53 This is like an Astra problem. Uh so
56:56 I'll tell first mate I don't quite like
57:00 uh the results from Astra uh to do the
57:04 reverse engineering video skill. Um I
57:07 actually want uh Fable to look at the
57:10 same requirements uh look at what I told
57:13 Astra and try to do another version of
57:16 this. Um and I want to see uh how Fable
57:19 would approach it. uh don't let Fable
57:22 like look at exactly what Astra has done
57:24 because that may bias their result. Ask
57:26 Fable to start from a clean state uh and
57:30 have its own uh assessment and and
57:32 analysis for what would make this skill
57:35 great. Okay.
57:38 Um so yeah, we are doing a lot of
57:40 comparison between um Astra and Fable
57:43 here, which is nice. Uh I guess like
57:45 Astra just came out uh 6.3. Uh it's good
57:48 to have these comparisons uh to help
57:50 anchor my understanding of its uh
57:52 strength and weaknesses. Uh so now uh
57:55 here this card I guess I'll just like
57:57 dismiss it for now. Um and uh later when
58:00 I have the fable results we can compare.
58:02 Now we have the CPU and RAM panel right
58:05 we can see uh here uh it's uh CPU 10
58:09 cores and RAM is here. Okay so I got
58:12 some resource left uh which is nice. Uh
58:14 so I dismiss this card. Um, oh, what is
58:18 this? Uh, when the captain asks a model
58:22 to redo or compare against another
58:24 model's attempt started from a clean
58:27 slate. Okay. Clean state. Uh, it must
58:30 not read the other attempts report.
58:32 Okay. Okay. So, what I just told first
58:35 mate, right, uh, that instruction, first
58:38 mate realized that maybe a preference
58:41 for future as well. Um so it offered
58:44 this card to keep this as a standing
58:47 direction as is part of its memory to
58:49 remember this preference. This is great.
58:52 Um so I will just say keep for uh my
58:55 first mate or keep everywhere. So f keep
58:58 for first mate is like only let first
59:01 mate see this uh instruction. If we say
59:04 keep everywhere then like all the crew
59:06 mates will also see this instruction.
59:08 Should we actually have uh other crew
59:12 mates know this as well? I think so.
59:15 Right. Uh so let's keep everywhere. Uh
59:17 so that uh will become like a memory uh
59:20 that every crew mates uh in the fleet
59:23 will see.
59:24 Okay. Uh
59:27 so um what else? So we have these panels
59:32 here now. Uh but I actually think it's a
59:35 little bit too busy on the right side.
59:37 I'll just drag it uh to the left hand
59:39 side. Uh this weekly quota left. Okay,
59:41 that's my quota. Uh I have codeex.
59:44 Codeex is uh still got a lot. Uh and we
59:46 did so many things. Uh it didn't really
59:48 move much. Uh it's been like relatively
59:51 efficient. Uh so that's good. I'll move
59:54 that over here as well. Uh so we'll just
59:55 keep an eye on this. Uh and if it's like
59:58 changing too much, it's burning too much
59:59 quota, we will see very quickly. Uh
1:00:02 which is nice. So here we can see on the
1:00:05 bottom right there is this knowledge
1:00:06 panel. Now uh I'll pop this open. Uh so
1:00:09 in the knowledge panel this is like uh
1:00:12 the standing direction that we just uh
1:00:14 kept right. So this is the the one that
1:00:16 says whenever we redo or compare with
1:00:18 another model uh do this kind of
1:00:20 approach. So this is kept in this
1:00:22 knowledge base. Everything we tell the
1:00:25 first mate um the uh first mate will
1:00:27 analyze should this be kept in the
1:00:29 knowledge base and if it is uh then it
1:00:32 will stay here. Uh so we can throw like
1:00:34 articles, we can throw like uh
1:00:36 preferences, all kinds of things to
1:00:38 first mate and it will use this
1:00:40 knowledge base to uh store them for us
1:00:42 and each direction has uh its assignment
1:00:45 for which agents should see that uh does
1:00:48 it belong to a project? Does it belong
1:00:50 to uh first mate only or every crewmate?
1:00:52 Right? So it has the different settings
1:00:54 uh which is nice.
1:00:57 Um there is also an automation here uh
1:01:00 which is uh interesting. I don't
1:01:02 remember setting an automation. What is
1:01:04 this? Oh, and the one day GPT 6.3 Astra
1:01:08 pin. Okay, so right now um basically uh
1:01:12 first mate, uh because we asked for it,
1:01:15 uh it pinned GPT 6.3 Astra as the only
1:01:18 model we use by default. Uh so uh it set
1:01:22 uh when we asked for that uh we set uh
1:01:24 for one day, right? Uh so first mate set
1:01:27 this uh automation basically said uh in
1:01:30 one day it will trigger this automation
1:01:32 and it will uh unpin the model I guess
1:01:35 uh which is nice. Uh so this automation
1:01:38 can be used for like loops. Um you can
1:01:40 set up like daily loops, weekly loops uh
1:01:43 and this kind of uh oneoff thing as
1:01:45 well. Uh what I usually do with this
1:01:47 automation is to set up various kind of
1:01:49 loops that can self-improve my project.
1:01:52 Um, so I uh something I typically ask,
1:01:55 I'll just say this now.
1:01:58 Uh, let's start a daily automation that
1:02:01 runs every day at 3:00 a.m. that
1:02:03 analyzes uh what I have done uh in the
1:02:06 past day across all the projects and
1:02:09 analyze what are some of the
1:02:11 inefficiencies that uh that caused me to
1:02:14 um slow down or use uh way too many
1:02:17 tokens that are not necessary. um find
1:02:20 those inefficiencies and propose uh
1:02:23 things that can improve them.
1:02:26 Okay. Uh so that's an automation uh that
1:02:28 I have in pretty much like every first
1:02:31 mate instance that I have. Um there's uh
1:02:34 other various other kinds of automations
1:02:36 you can set as well. Um uh which I
1:02:39 probably won't go through every single
1:02:41 one here. Uh there's like one chart
1:02:42 shows weekly quota. Okay. This is the
1:02:44 quota panel that's also done. Uh so
1:02:47 that's good. Yeah. So now we can see uh
1:02:49 the automation panel has two automations
1:02:51 now. There's the daily inefficiency
1:02:52 review as well, right? So every day 3:00
1:02:54 AM will uh this will be triggered. So
1:02:57 yeah, we already have a lot of things
1:02:58 happening, right? Uh let's uh probably
1:03:01 think about like what else that needs to
1:03:03 be done for us to actually get this
1:03:05 results. Um I think for the typing game
1:03:08 website, we haven't actually set up the
1:03:10 website yet, right? Uh so let's ask
1:03:11 first mate for the typing game. Um, have
1:03:15 we actually set up a Cloudflare site?
1:03:18 Uh, because I do want this published.
1:03:20 So, uh, the site has to actually be set
1:03:22 up right on Cloudflare. Uh, and we need
1:03:25 to get a domain as well. Uh, so let's,
1:03:28 uh, get onto it.
1:03:31 Uh, okay. So, yeah, basically, um, I,
1:03:34 uh, spend my time thinking about what
1:03:37 else needs to be done. Uh, how to get
1:03:39 the result I want. Uh, instead of like
1:03:41 what is each agent doing? Uh that's like
1:03:43 uh not very useful to look at. Uh this
1:03:45 is another PR. This is to save private
1:03:48 goals and achievement in the browser.
1:03:50 Okay. Uh so it's showing uh it's showing
1:03:53 me this like screenshots to compare
1:03:56 before and after. So before uh typing
1:03:59 like before it's just like a single form
1:04:02 after there is this uh private progress
1:04:05 check. So now it's able to actually
1:04:06 check the progress. Okay. when a save
1:04:09 fails. Okay. When when it fails, uh then
1:04:14 uh run not saved. Okay. Yeah,
1:04:16 reasonable. Uh so it's ugly, but uh it's
1:04:19 uh it's working. It's functional. Uh so
1:04:21 let's merge it. Um yeah, so you can see
1:04:24 um like crewmates in infinitary, they
1:04:27 have this builtin uh behaviors for how
1:04:30 to do engineering. like when they put up
1:04:32 a PR they should try to do before after
1:04:34 comparison to help uh the user
1:04:36 understand what's actually changing um
1:04:38 they should do the risk assessment as
1:04:40 well to have the radar chart so we can
1:04:42 see like where the risky areas are uh
1:04:45 things like that is they are all built
1:04:46 in uh you can actually see them here uh
1:04:49 you can see them in this runbooks so
1:04:51 this all all these like common workflows
1:04:54 delivery judgment testing rules uh what
1:04:57 are like good test cases um rigor levels
1:05:00 uh commit like programs. Uh yeah, batch
1:05:03 pull requests. Uh so there's a lot of
1:05:06 built-in behaviors and you can toggle
1:05:08 them on versus off. Uh okay. So if you
1:05:11 don't need something, you can just like
1:05:12 toggle them off. So that's yeah, that's
1:05:15 uh how infinitary um the crew mates in
1:05:18 infinitary actually knows all of those
1:05:20 things out of the box. All those
1:05:22 runbooks, they are basically my
1:05:24 engineering stack. So when you use those
1:05:26 runbooks, you are kind of using uh a
1:05:28 stack that I have been using as well,
1:05:30 which I think helps uh the agents do uh
1:05:33 agentic engineering better. Uh so here
1:05:36 we have a card that ask us to sign in uh
1:05:38 to check the typing games Cloudflare
1:05:41 setup. Okay. Yeah. So uh the agents they
1:05:44 don't have access to cloudflare, right?
1:05:45 They cannot spend money to set up a
1:05:47 site. Uh so that needs me. Uh so I will
1:05:51 open browser and sign in. So um Infiniti
1:05:54 has this built-in browser here. Uh so
1:05:56 this browser is something uh both me and
1:05:58 the agents can use. Uh and that's how we
1:06:02 do stuff together. Um and most of the
1:06:04 time I'm just doing like payment sign in
1:06:06 like this kind of stuff. Uh I will sign
1:06:08 in here. Okay. I think by now uh you
1:06:11 probably have got an idea of how I work
1:06:14 with Infinitiary. Uh how I work with the
1:06:16 cards uh etc etc. Basically the cards
1:06:19 are a decision inbox for me. Uh, every
1:06:22 card is something I should look at or I
1:06:24 should make some decisions on or I
1:06:26 should like give feedback to the agent.
1:06:28 Uh, so every time I see a card, I deal
1:06:31 with it. Uh, and when there's no card, I
1:06:34 think about what else to do. That's how
1:06:35 I work with uh, Infintory here. Uh,
1:06:37 maybe while we wait, uh, one thing I
1:06:40 want to show you is, uh, the video I
1:06:42 really want to reverse engineer. Uh, I
1:06:45 think a lot of the Apple's videos are
1:06:48 just like really nice. Uh this is the
1:06:49 one uh from iPhone 18 Pro announcement.
1:06:52 Uh so uh let's like quickly watch it.
1:06:57 Once you've been to the moon,
1:07:00 where do you go next?
1:07:03 Back to work.
1:07:09 You start.
1:07:15 >> Okay, you can kind of get the idea,
1:07:17 right? uh this video is like really
1:07:19 wellm made. Um but if you ask me, I can
1:07:22 only tell you it's like uh I can only
1:07:25 say it's really good. Uh I don't
1:07:28 actually know like what is making this
1:07:30 good. Uh I can't name it. I can't name
1:07:33 the things because I'm just not very
1:07:35 good at like creating those kind of
1:07:37 videos. Um so uh what I hope the skill
1:07:41 can tell me is like describing what is
1:07:44 really good about this video. What are
1:07:46 the core ideas? What are the artistic
1:07:48 choices that made it good? Right? So
1:07:51 that's what I hope uh from the uh skill.
1:07:53 Uh we'll see uh later on whether we can
1:07:55 actually get it. Uh this is card. This
1:07:58 is a card asking me the hyping game has
1:08:00 no cloud for your site yet. Okay. Uh
1:08:03 what is private setup? Uh I'll keep both
1:08:05 private until reapproval.
1:08:08 Uh
1:08:10 create uh this private staging and
1:08:12 production. Ah okay. Okay. Uh yeah. Uh
1:08:15 let's do it.
1:08:18 Uh, choose one typing game domain. Okay.
1:08:21 Uh, oh, it found some domains for me.
1:08:24 Uh, type pond type metal. I don't like
1:08:28 that. Um, I uh I named this strong type,
1:08:34 right? Uh we should find something
1:08:38 uh
1:08:40 like strong type
1:08:43 like strong type.com
1:08:46 or like strong type.edu
1:08:49 or strong type.org. Okay. Uh Astra go
1:08:54 look for that.
1:08:56 Uh yeah but uh but it's it's okay. It
1:08:59 knows that we need to get a domain and
1:09:01 uh that's how we do it. Okay. Astress
1:09:04 redraw of those 12 mini games. Nice. Um,
1:09:08 block minor. Ah, Astress drawings are
1:09:12 like are actually pretty good, right?
1:09:14 Uh, these these drawings are nice.
1:09:18 Um, but
1:09:22 Huh. But I think Astro is messing
1:09:24 something up. Astro is making them like
1:09:27 all the same style,
1:09:30 right? Like all these games, all these
1:09:32 mini games, they are not respecting the
1:09:35 original like iconic uh reference. Uh
1:09:39 they are like all being drawn in the
1:09:43 same art style. That is a problem. Um
1:09:46 Astra uh you don't get it. Uh I think
1:09:50 you are still like missing something. Um
1:09:54 okay, let's see whether uh if we give
1:09:56 feedback uh to Astra whether Astra can
1:09:58 actually get it. Uh let let's see.
1:10:02 We need uh each game uh each game's art
1:10:05 style to follow the uh inspiration like
1:10:09 follow the iconic reference that uh
1:10:12 caused us to uh build this mini game. Uh
1:10:16 so try to respect the original iconic
1:10:19 art style that matches that miniame not
1:10:23 like making every single miniame uh
1:10:25 follow a similar art style.
1:10:29 Okay, hopefully I explained that uh
1:10:32 clearly enough. Uh and uh let's see
1:10:34 whether Astra will uh do it. Okay. Uh
1:10:37 approve strongtype.org. Okay.
1:10:39 Strongtype.org is available 850.
1:10:43 Uh so that's okay, right? Uh I will
1:10:46 approve it and open payment. Okay. Uh so
1:10:50 yeah, this is like uh what I do. Um I
1:10:53 just pay. Uh okay. Agree. Agree. Pay.
1:10:58 All right. our return control. Uh, it's
1:11:00 already paid. Uh, add the shared typing
1:11:03 deck uh with guided US keys. Okay, let's
1:11:06 see what this is. Oh, this card says uh
1:11:08 there's newer commits that were not
1:11:10 pushed. Uh, merge returns when that's
1:11:13 pushed. Okay, maybe it's because uh it's
1:11:16 like overwriting this with Fables
1:11:18 version or something. Okay, Cloudflare
1:11:20 confirmed uh strongtype.org is
1:11:22 registered. Okay, that's good to know.
1:11:25 Uh so our website is uh on the way.
1:11:28 [snorts]
1:11:28 Uh now there's another card. Uh add the
1:11:31 shared typing deck. Okay. This is the
1:11:33 the one we just uh saw. Okay. Uh so
1:11:36 let's see. Uh before was this ugly page
1:11:39 with nothing. Now there's this uh UI
1:11:42 now. Okay. Uh yeah, it's got fables
1:11:45 version. Okay. So it's got colored keys
1:11:47 and fingers. Uh cool. This is uh what we
1:11:50 need. Uh okay. Typing correcting. So,
1:11:54 yeah, it's it's Oh, there's actually a
1:11:55 video demo. Uh, so let's see.
1:12:00 Yep. Yep.
1:12:02 Okay. Yeah, it's working. Uh, strong
1:12:06 type. Okay.
1:12:08 Okay. Cool. Merge. So, we got uh the uh
1:12:13 basic typing game structure over there.
1:12:15 Uh, merge into the site. Uh, and we got
1:12:18 the Cloudflare domain name as well. So I
1:12:20 think uh the crew mate is probably
1:12:21 working on setting up the site
1:12:23 deployment and everything. Um oh now we
1:12:26 need to think about uh how do we
1:12:28 actually deploy right? Uh let's talk to
1:12:30 first mate.
1:12:32 Uh I don't know whether the crew mate
1:12:34 has already covered this or not. Uh but
1:12:35 we need to make sure that every time we
1:12:38 merge a change to main branch it will
1:12:40 get deployed to the cloudfare site. Um,
1:12:43 so if we have a gap in our plan that
1:12:45 that's missed that we need to get the
1:12:47 deployment pipeline ready. Okay. Yeah.
1:12:50 Every time I look at this screen, I'm
1:12:52 not actually like looking into each crew
1:12:54 mates. Uh, this animation is just like
1:12:56 spinning over there. I don't really care
1:12:58 about it. Uh, what I think uh what I try
1:13:00 to spend my time thinking is what else
1:13:04 do we need to do to get the goal to get
1:13:06 the outcome that we want. Sometimes like
1:13:08 this thinking process will find gaps
1:13:10 like that, right? Um so I think uh I
1:13:13 just saw like this new crewmate got spun
1:13:15 up uh deploy to Cloudflare on every
1:13:18 merge to main right. So so that was a
1:13:20 real gap uh that we didn't implement. So
1:13:22 now there's a crew mates working on
1:13:23 that. Um and we can think about what
1:13:26 else do we want to do. Uh this one is
1:13:27 another PR that says bind staging and
1:13:30 production to this D1 database. Okay. Uh
1:13:32 and it's got one risk sensitivity. Uh
1:13:37 select database for future deployments.
1:13:39 Yeah. So it's the database. Uh it's a
1:13:41 little bit sensitive. Um but yeah, this
1:13:43 is what we asked for. Um I'll merge this
1:13:46 one as well. So okay, so here's another
1:13:49 one. Uh add Cloudflare API token to
1:13:52 secrets. Um secret storage is locked. Uh
1:13:57 I need to unlock it. Okay. Uh so the
1:14:00 agent is trying to get an API token to
1:14:03 access Cloudflare, but the API token uh
1:14:06 needs to be stored securely. So,
1:14:08 Infiniti comes with its own uh secret
1:14:10 management uh solution which is like
1:14:13 storing secrets on your machine in your
1:14:14 keychain. Uh it's not going to any cloud
1:14:16 service or anything. Um it's free and uh
1:14:19 just works for you. Um but it needs the
1:14:22 keychain uh unlock. Uh so I will unlock.
1:14:26 Uh yeah. So here's this uh prompt.
1:14:30 Okay. So now uh the agent is saying add
1:14:33 the API token to secrets. uh is asking
1:14:35 me to create the token because uh this
1:14:38 is something actually is intentional. Um
1:14:41 the agent cannot do this in its browser
1:14:43 because when the agent do this in the
1:14:45 browser the agent will actually see the
1:14:48 secret. Um if the agent see the secret
1:14:50 value then it will get into the agent
1:14:52 transcript it will get into the HTTP
1:14:54 request. It will get into everywhere. Uh
1:14:56 and then the secret can get leaked
1:14:58 right. So this one I will just do
1:15:00 myself.
1:15:04 And it's really nice that uh this uh
1:15:06 step-by-step guide is here, right? So
1:15:08 I'll just follow this uh create custom
1:15:11 token
1:15:12 uh name it uh strong type deploy
1:15:18 [sighs] uh start from scratch and I'll
1:15:21 need an account policy. Uh I'm doing
1:15:24 this on my other screen so uh so you
1:15:26 cannot see my Cloudflare dashboard. Um,
1:15:30 so I need workers scripts uh edit
1:15:34 permission and uh what else? D1 D1
1:15:39 added. Okay, so now we are creating a
1:15:42 token that just has enough uh
1:15:44 permissions for this job. Um, and we
1:15:47 will create the token now. And I will
1:15:51 get the token. I'll paste it in here.
1:15:54 And this gets stored into my keychain.
1:15:56 And then um uh Infiniti can use that uh
1:15:59 whenever it needs this secret. Uh so
1:16:02 save it. Okay. Uh authorize Wrangler uh
1:16:06 for the private typing game deployment.
1:16:08 Okay. Authorize deployment of course. Um
1:16:11 so give the API token to Python 3. Okay.
1:16:15 So now the crew mate is trying to run
1:16:17 Python and needs the secret. Uh and I
1:16:20 will allow for this task. uh because
1:16:22 this whole task is about deploying to
1:16:24 Cloudflare which needs the API token
1:16:26 right so uh I'll allow and I'll type in
1:16:30 the password
1:16:32 yeah so that's that that's basically
1:16:34 giving permissions and credentials etc
1:16:36 to the crewmates to work on my
1:16:39 cloudflare site without exposing the
1:16:42 secret anywhere so this is a little bit
1:16:44 different from like other approaches
1:16:45 where you kind of like copy paste an API
1:16:48 token into a environment file um envir
1:16:51 Environment files are very dangerous
1:16:53 because when your secret values, your
1:16:55 API keys and etc etc exist in a file any
1:16:59 agent can read the file without your
1:17:02 permission right so you would not know
1:17:04 uh did an agent read my credential and
1:17:07 store it somewhere else you wouldn't
1:17:08 know but when it's in the keychain when
1:17:11 it uh is stored in this secret
1:17:12 management solution in infinitary every
1:17:15 time an agent needs to access a secret
1:17:18 it needs to ask yeah so secret
1:17:20 management is something That's quite
1:17:21 useful in Infinitiary. Uh especially uh
1:17:24 when you pair up uh the iOS app, the
1:17:26 mobile app. Uh so I can just approve
1:17:28 this uh permission request on my phone
1:17:31 uh if I'm away from home uh without
1:17:34 getting the agents blocked. So now what
1:17:36 else? Um [clears throat] I think we are
1:17:38 like revamping uh the miniame art style.
1:17:42 Um and there are 12 mini games. Uh but I
1:17:45 think in the original plan we set 24
1:17:48 mini games, right? Um so something has
1:17:50 to reconcile that. Um so let's ask
1:17:55 [clears throat]
1:17:56 I think in the original plan for the for
1:17:58 the um typing game we said uh the core
1:18:01 game loop will have 12 uh 24 mini games.
1:18:06 Um but uh the prototypes that we did uh
1:18:09 there were only 12. So something has to
1:18:11 reconcile that. uh I want to know like
1:18:14 should we actually um have 24 uh which
1:18:17 means we need to prototype more or stay
1:18:19 with uh 12 okay so uh I want to
1:18:23 understand how we bridge that gap
1:18:25 so uh yeah let's see okay uh the answer
1:18:28 is here uh bridging 24 levels uh okay
1:18:33 the gap closes if a level and a miniame
1:18:36 are separate things huh oh
1:18:40 good point uh I'd play each of the 12
1:18:43 mini games twice. Oh,
1:18:47 that's smart. Uh
1:18:50 uh. Okay. Um yeah, then we don't need to
1:18:53 like spend time building like that many
1:18:55 games.
1:18:56 Um but I think that's like there's a
1:18:59 trade-off, right? Um so there's like
1:19:01 less diversity um but more uh easy to
1:19:07 finish. So it's got these choices. Um, I
1:19:10 think I actually still want more
1:19:12 diversity. Um, so I'll say prototype 12
1:19:16 more games. Okay. And it said, uh,
1:19:18 Fable's task here already listed 15
1:19:21 spare ideas. Okay, Fable. Good, Fable.
1:19:25 Uh, so I guess I'll just ask Astra to um
1:19:29 prototype those spare ideas then. Uh,
1:19:32 let's say prototype 12 more ideas. Um,
1:19:35 but I think we need to make sure Astra
1:19:37 doesn't mess up the art style.
1:19:40 Make sure uh we don't mess up the art
1:19:42 style again. Uh, each game uh each
1:19:45 miniame should have its own style that
1:19:47 matches uh the iconic game reference.
1:19:50 Um, yeah. And uh this time I think let's
1:19:54 uh do 12 prototypes in parallel. Uh so
1:19:58 we don't need to like bottleneck on one
1:20:00 single task. We can do 12 of them uh in
1:20:03 parallel. [snorts]
1:20:06 Uh so that will get down faster. Um uh
1:20:09 let's make sure use Astra. Uh because 12
1:20:12 fable crew mates will be very expensive.
1:20:15 Okay. Um now another PR check and deploy
1:20:18 every main push to cloud flare. Okay.
1:20:21 This one is uh basically a CI change,
1:20:23 right? Uh so before after we can read uh
1:20:26 this before after uh before no GitHub
1:20:29 actions workflow. Okay. So now there's
1:20:31 one workflow deploys on every successful
1:20:34 main push. Okay, that's what we ask for.
1:20:36 Why are there so many risks though? Uh
1:20:39 affects production. Okay. Uh every push
1:20:42 to main now starts a release. Yeah. Uh
1:20:44 sensitivities production environment.
1:20:46 Okay. Because it's like touching
1:20:48 production environment. So now it's like
1:20:49 very risky. Uh tests only uh undo. Yeah.
1:20:54 Uh uh novelty. Yeah. Okay. That all
1:20:58 makes sense. Let's just merge. Uh, who
1:21:01 should parents contact about strong
1:21:03 type? Why would parents want to contact
1:21:06 me? Strong type needs a public operator
1:21:09 name. Okay.
1:21:11 Okay. I guess that's me. Um,
1:21:16 uh, co at.com.
1:21:21 Okay.
1:21:22 So, uh, use this details. Retention
1:21:25 period. What is deleting parent
1:21:28 correspondence within 30 days of closing
1:21:30 a request? Uh
1:21:33 why do we need this? What?
1:21:36 Uh are we storing data?
1:21:40 The operator must check copa. Yeah, this
1:21:42 is the thing I'm afraid of. Um okay, let
1:21:46 me ask why do we need this? We are not
1:21:49 storing any data, right? Uh what is
1:21:53 triggering this need?
1:21:58 I guess we're storing leaderboard.
1:22:01 Um, but let's confirm. Okay, now it's
1:22:04 getting into like this uh murky area
1:22:06 that I don't want to touch. Um, ranking
1:22:10 add an optin local leaderboard with
1:22:12 private removal receipt. Okay, local
1:22:15 leaderboard is better. Um, but I guess
1:22:17 we set up a database for a reason. Um,
1:22:20 removal receipts. I actually don't need
1:22:23 to look at this too much because this is
1:22:24 like just like logic, pure logic.
1:22:27 There's no production impact yet. Uh
1:22:29 it's a new subsystem. Yeah, I do want to
1:22:32 understand though uh if we save this uh
1:22:35 local leaderboard, how does that become
1:22:37 a global leaderboard, right? Um
1:22:45 how does this reconcile with our need to
1:22:48 have a global leaderboard?
1:22:51 Um, yeah, let's like make sure we
1:22:53 understand these nuances. Uh, so we're
1:22:56 just like not merging these things
1:22:57 blind, uh, when things don't quite add
1:22:59 up. Uh, so this response is, okay, the
1:23:03 crew mate response is right. The current
1:23:05 game doesn't save progress or send
1:23:07 keystrokes. Um, reloading clears the
1:23:11 streak and accuracy. Privacy check comes
1:23:14 from publishing a site intended for
1:23:16 children. Okay, let's do this one now.
1:23:19 Um, and this one's response was, uh,
1:23:21 this PR builds and test one shared
1:23:23 leaderboard, but it does not make it
1:23:25 global yet. Uh, two browsers ranked
1:23:28 against, uh, the same local database.
1:23:30 Uh, okay. So, this is maybe like the
1:23:33 first step. To go to go global, the
1:23:36 release team will need to connect the
1:23:39 game to one hosted board after privacy
1:23:43 uh, provider and parental consent
1:23:45 requirements are met. Okay. Yeah, makes
1:23:48 sense.
1:23:49 um play for reef. Okay. Uh this is the
1:23:53 video skill that Fable made. Okay. So,
1:23:55 let's see whether it's uh better. Um
1:23:58 what running Rea on itself showed. Okay,
1:24:01 that's it. Homework. I don't need to
1:24:02 care about that. What a handrun trial on
1:24:06 a real video showed. Okay. Fable ran a
1:24:09 video real video uh to show um the
1:24:12 trial. Uh so it's got like all this.
1:24:15 This is still his homework, right? So,
1:24:17 it's just like showing me what it has
1:24:19 done. This is cool. Uh, what what video
1:24:22 is this? Coffee run. Where did they find
1:24:24 this? Uh, interesting. Okay. Uh, what's
1:24:28 that? Oh, that's still the video. Um,
1:24:31 okay. Um, how the video skill works.
1:24:34 Okay. So, it's uh basically laid out how
1:24:36 the skill will work. Link or file,
1:24:38 YouTube link or MP4. The tool measures
1:24:41 once uh cut, cut colors, repeats, sound,
1:24:46 speech. Okay. Um, evidence folder. Okay.
1:24:50 Kept on disk. And then overview, the
1:24:52 whole video, four sheets, segment, one
1:24:55 scene, denser. Okay. Strip or crop. Oh,
1:25:00 this is a little bit more professional,
1:25:01 right? This is like this is this sounds
1:25:05 like someone who understands videos. Um,
1:25:08 so, uh, it's already a little bit
1:25:09 better. Claims ledger. Okay, I need to
1:25:12 see it to believe it. uh what a person
1:25:16 gets. Okay. Uh it's like something like
1:25:19 this.
1:25:21 Oh, okay. So, uh Fable does not know my
1:25:24 feedback uh to uh Astra earlier that we
1:25:28 should use lavish axi. So, I guess uh we
1:25:30 need to repeat that. Let's answer uh
1:25:33 Fable's questions first. Okay. How
1:25:35 should the skill hear a video? Uh oh,
1:25:39 it's about the sound. So, how does he
1:25:41 understand sound? Um, do we use a hosted
1:25:46 model uh or not? I guess
1:25:50 uh yeah, I guess this is probably right.
1:25:53 Uh when the user has a API key that has
1:25:56 a better model to understand audio, then
1:25:58 that's better. Oh, uh let's do that. Uh
1:26:01 which kinds of video gets their own
1:26:03 guide and test examples first? Oh, so so
1:26:08 see Fable is asking me all these nuanced
1:26:11 questions like what kind of videos are
1:26:13 we thinking about, right? Um ads. Uh so
1:26:17 these are the default it think we should
1:26:19 cover. Creator videos. Uh yeah, like
1:26:23 that's a very popular format of videos.
1:26:25 Short vertical videos. Yeah. Music
1:26:27 videos. Yeah.
1:26:30 Film. I don't think we want to do like
1:26:32 film. Motion graphics. Yes. screen
1:26:36 recordings and tutorials. Yeah, not so
1:26:38 much. Okay, so those are the things I
1:26:40 really care about. Uh this skill needs
1:26:42 to re be really good at analyzing these
1:26:44 kind of videos. Um what does a person
1:26:47 walk away with? Uh
1:26:50 yeah, so this is where we need to give
1:26:52 the feedback. Um
1:26:55 we should
1:26:57 uh generate uh a an interactive
1:27:02 artifact using lavish axi another
1:27:06 project of mine. Um my other project
1:27:11 vision uh does that uh look at it as a
1:27:16 reference but don't copy it exact uh do
1:27:21 what makes sense for this project. Okay.
1:27:25 Um okay. So yeah how do agents reach it?
1:27:31 Uh a skill plus a command line tool with
1:27:34 no MCP server. Uh why do we need a
1:27:37 command line tool? Okay, so I questioned
1:27:39 this a little bit. Okay, so let's
1:27:41 annotate this uh command line tool. Do
1:27:44 we really need this? Um can't it be just
1:27:50 some uh scripts? All right. Um cue this.
1:27:54 Okay. Uh what else? Um okay. So yeah,
1:27:57 that's all the questions Fable asked. Uh
1:28:00 so let's uh try to answer these
1:28:02 questions uh and give feedback to uh
1:28:05 Fable as the first round of feedback.
1:28:07 Okay. Uh look at my feedback. Uh I will
1:28:12 send this. Okay. Next card. Privacy. Uh
1:28:17 explain basic hosting and parent request
1:28:20 handling. Um okay. Um how did we explain
1:28:25 basic privacy? Oh, there's a privacy for
1:28:28 players and parents. Oh, nice. Um,
1:28:31 privacy for players and parents. What
1:28:34 does the game remember? You can see your
1:28:36 streak and accuracy besides the typing
1:28:39 prompt. Reload the page. Uh, we don't
1:28:42 save progress on the server. Okay, good.
1:28:45 Um, no accounts online ranking, etc.,
1:28:48 etc. Okay. Um, yeah, emailed the site
1:28:51 operator. Um, okay. Okay. This one is
1:28:53 still being worked on, so we can dismiss
1:28:55 it. Um, okay. We actually have a lot of
1:28:59 agents working now. Uh we have a ton of
1:29:02 agents here. Here. Oh, this is because
1:29:04 we started all those prototypes. Uh so
1:29:06 we have like 12 prototypes being done in
1:29:09 parallel. Uh that's why we have a lot of
1:29:11 agents. We can watch our um quota burn
1:29:14 here, right? Uh it's not too bad. Uh I
1:29:16 still have 92%. Um so it's not like uh a
1:29:20 um it's not costing me too much. Um I
1:29:22 think Astra uh 6.3
1:29:25 um is pretty efficient, right? Uh that's
1:29:27 one of the major selling points when
1:29:29 they announced the model. Uh so I think
1:29:31 this showing we did a lot of work. Uh
1:29:33 and it's not like burning the tokens too
1:29:35 fast. Uh 12 mini games each in the style
1:29:38 that inspired it. Okay. So block miner
1:29:40 is like Minecraft. Uh this is like Yeah.
1:29:44 Okay. Okay. Now it's right. Uh when I
1:29:47 gave Astra the feedback, now Astra gets
1:29:50 it. Um but Astra didn't like realize
1:29:53 this by itself. Okay. This is very good.
1:29:56 These arts uh these are like pretty
1:29:58 good. Um and uh yeah. Yeah, I would say
1:30:02 like these are like matching my
1:30:05 expectation. Um so let's go with it.
1:30:08 That's good. Done. Uh so Astra made
1:30:11 those mini game prototypes. Um and um I
1:30:13 think we will need to actually get them
1:30:15 integrated uh into the game. Um okay. So
1:30:19 this is a prototype um of a game tile
1:30:22 drop. Okay. So this is like like Tetris,
1:30:25 right?
1:30:26 Um, okay. Um, J
1:30:31 D K. Oh, this is nice. This is actually
1:30:34 pretty uh pretty good. Uh, feels pretty
1:30:37 good to play. Um, J. Oh, I think my son
1:30:41 Eddie will like this. Um, play again.
1:30:43 Okay, that's good. Um, this is only the
1:30:46 prototype. Now we approve and build.
1:30:48 Okay. Um, yeah. So now we have more and
1:30:51 more of these um prototypes like these
1:30:53 mini games being built uh into the real
1:30:55 game. Uh which is nice. What are other
1:30:57 cards? Okay, this is another prototype.
1:30:59 Um these are actually like pretty good
1:31:01 prototypes. Uh all the climb. Okay. F
1:31:07 uh F J D K J F. What if I press
1:31:13 something wrong? Let's see. Oh. Oh, it
1:31:17 doesn't work. Okay. So, uh basically
1:31:20 just have to uh keep doing it. Okay. Uh
1:31:23 All right. Uh approve and build. Okay.
1:31:26 What's this? Rhythm duel. Okay. Uh F
1:31:33 F
1:31:35 Oh.
1:31:43 Oh. Nice.
1:31:55 Cool. Uhoh.
1:31:58 Plants and zombies.
1:32:00 Um.
1:32:03 Oh. Root. Root. Mint. Leaf. Pear. Rain.
1:32:11 Ooh. Cool. Let's build it. Oh, what's
1:32:14 this? Uh, fishing. Um, tuna.
1:32:19 Uh, caught a tuna. Okay. Puffer. Uh,
1:32:23 caught a puffer. Okay. Ray. Uh, snapper.
1:32:27 Cool. Uh, I like this. Uh, caught a
1:32:30 bass. Okay. Cash journal. Okay. Uh, I
1:32:34 like it. So, uh, yeah, the prototypes
1:32:37 just keep coming back. Um, and, uh, we
1:32:40 just keep approving them and get them
1:32:42 built into the site. Uh, I'm really
1:32:44 excited about this now. I'm really
1:32:46 looking forward to seeing all this come
1:32:48 together uh into a real typing game. Uh,
1:32:51 and uh, tomorrow I'm going to show this
1:32:52 to my son and see if Eddie likes it.
1:32:56 Another prototype. Uh, this one is like
1:32:58 an RPG or something.
1:33:01 Uh, R.
1:33:03 What? Ring. Ring. Ring. Oh. Oh,
1:33:08 uppercase. Okay. Ring bell.
1:33:13 Is it Dom?
1:33:17 Okay. Yeah, it's showing me the shift.
1:33:19 Uh, moon shine. So, it's getting more
1:33:22 advanced, right? Uh, vault. Wait, vault
1:33:27 open. Okay. Okay, that's done. Uh,
1:33:29 approve.
1:33:30 Um, now after I played a few of these
1:33:33 games, um, I realized one problem. like
1:33:37 uh are those difficulty levels actually
1:33:39 lining up uh to like a really nice
1:33:42 progression, right? Uh we can't like
1:33:45 have like too many easy games. Uh what's
1:33:47 this? Slurp. Slurp.
1:33:52 Oh, okay.
1:33:55 Uh oh, this is nice. This is nice.
1:33:59 Hatch. Cool. Clear. I really like these
1:34:02 games. Uh they are they are pretty
1:34:04 awesome. Uh, what is this? FJ. Uh, wait.
1:34:08 Oh, I need to focus on this first. J K D
1:34:13 K.
1:34:20 Oh, cool. Um, tile drop. Okay. Uh, add a
1:34:25 standalone four row typing puzzle. Oh,
1:34:28 this is this one. Oh, yeah. So, so the
1:34:30 the real PR is that is here. Uh this is
1:34:34 uh like yeah earlier it was a prototype.
1:34:36 Let's watch the video and see if it's
1:34:37 working correctly. Yeah. Okay. Yeah,
1:34:41 it's working well. Let's merge uh this
1:34:44 one. Oh, another prototype. Web swing.
1:34:46 Oh,
1:34:48 Spider-Man
1:34:49 catch
1:34:51 the wind.
1:34:54 Oh, wow. That animation was good. Fly
1:34:58 past the train.
1:35:01 Wow. The rooftops
1:35:04 glow. Wow. Wow. Wow. Wow. This is nice.
1:35:10 Um. Wow. What is this? Uh, poor dash.
1:35:15 Ah, wow.
1:35:18 Wow.
1:35:20 That's so cool. Um, so yeah, some of the
1:35:23 the mini games started coming back and
1:35:26 now I need to make sure they are like
1:35:27 sequenced correctly. Uh is any task
1:35:31 making sure that all those 24 mini games
1:35:35 are um sequenced uh correctly and lining
1:35:38 up in terms of difficulty level so that
1:35:41 when a kid has that has no experience uh
1:35:44 starts from this game can actually
1:35:46 progress through uh the entire journey
1:35:49 very smoothly. Uh if not we need to
1:35:52 bridge the gap.
1:35:55 Okay, this is just like making sure uh
1:35:57 the game remains cohesive uh after all
1:36:00 those like independent pieces coming
1:36:02 back, right? So, um that's a very
1:36:04 important thing to have.
1:36:08 Yeah. So, this is like uh this is the
1:36:11 jumping one already done. Uh yeah. So, I
1:36:14 basically just like merged these PRs. Uh
1:36:16 you see like uh I am clicking merge for
1:36:19 every single one of them. But I actually
1:36:21 don't think uh I need to like look at
1:36:23 every one of them because uh the
1:36:25 implementation pretty much just like
1:36:26 match what we uh planned as a prototype.
1:36:29 Uh so I'm going to tell first mate uh
1:36:32 from now on uh the PRs that are
1:36:36 implementing a miniame that's I already
1:36:38 approved uh as part of its plan do not
1:36:41 need to ask me for merge. Uh it can just
1:36:43 merge by itself.
1:36:46 Um yeah so the nice thing about
1:36:48 infinitary is like all kinds of
1:36:49 preferences uh or this kind of um
1:36:52 permission handling etc etc everything I
1:36:55 can just talk to first mate you see
1:36:57 first mate sending signals to every
1:36:58 single one of those crew mates is
1:37:00 telling them hey you can merge the PR by
1:37:03 yourself now you don't need to ask um so
1:37:05 that's basically how this uh works it's
1:37:08 very flexible there's no like hard rules
1:37:11 a lot of those settings and hard rules
1:37:13 are uh something you can override right
1:37:15 through instruction. Um the real um uh
1:37:18 thing that cannot be overridden uh is
1:37:21 usually related to security uh to
1:37:24 secrets uh this kind of approvals uh
1:37:26 that cannot be overridden. Yeah. So here
1:37:29 we can see right uh adding this uh this
1:37:32 one uh it's said merged on its own. So
1:37:34 it's not asking me to click anymore. Uh
1:37:36 so now I can just like go grab a coffee
1:37:39 uh or do something else and come back
1:37:40 and all the PRs will get merged.
1:37:44 Yeah. Speaking of which, I'm actually
1:37:46 going to go get some coffee. Uh it's a
1:37:48 little bit late in the night. I need
1:37:50 some coffee. Uh so I'll come back in a
1:37:53 bit. Uh and hopefully by the time I come
1:37:54 back, everything is done. Okay, I'm
1:37:57 back. Uh we have a lot of cards now. So
1:38:00 um when there are a lot of cards, uh an
1:38:03 easy way to understand like what they
1:38:06 are is to have this list view. Uh so
1:38:08 when you do this list view, it's like
1:38:10 becoming like a Gmail inbox kind of
1:38:12 view. Uh, so I can see like a lot of
1:38:14 those are just like those mini games
1:38:16 being completed, right? Uh, so I can
1:38:18 like just check them off. Uh, I don't
1:38:19 need to look at them. U, but I'm very
1:38:21 excited about this one because this is
1:38:23 the video skill. Uh, I want to see what
1:38:26 that is now. Okay. So this is, uh,
1:38:29 Fable's uh, response. Okay. Uh, scripts
1:38:32 are enough. Okay. Um, no need to have a
1:38:35 command line tool. Okay. um under what a
1:38:39 person gets uh deliverable. Okay. Okay.
1:38:44 Now there is the lavish interactive
1:38:47 artifact. Okay. Okay. This is great. Uh
1:38:50 this is the uh the the the report that
1:38:53 uh the fable created skill will get. Um
1:38:57 so this is looking better, right? It's
1:38:59 it's got a video timeline here uh to
1:39:02 help uh the user understands like how
1:39:04 this video breaks down into different
1:39:07 parts. Uh it's got like colors uh
1:39:10 structure, color changes, detected car
1:39:14 cuts, loudness. Okay. Yeah, this is much
1:39:18 better. Um
1:39:20 this uh is much much closer. So if we
1:39:23 compare this, right? Uh this is Fable's
1:39:26 uh creation. Uh oh, it's got closer
1:39:29 looks as well. Okay, so this is Fable's
1:39:32 creation. Uh where is the Astress?
1:39:34 Astress. Yeah, this is Astress. This is
1:39:38 uh just like not as good, right? Uh so
1:39:42 like sorry Astra. Like this is uh not
1:39:46 the same thing. Um I think this one is
1:39:48 much much more professional looking. Um,
1:39:51 so I think I'm gonna abandon the Astra
1:39:53 one and just like double down on Fable
1:39:56 and have Fable refine this, right? So,
1:39:58 uh, I'm gonna give some feedback uh to
1:40:01 this one. Okay. Uh, I am going to say
1:40:06 I think your overall approach with um
1:40:09 the lavish artifact is right. Uh, I like
1:40:11 the structure of that page. Um, but I
1:40:14 think we should do a more thoughtful um
1:40:17 UX design for this whole page layout. Um
1:40:21 and uh including the look and feel as
1:40:23 well. I want this to look clean and
1:40:26 elegant and minimal. Um kind of like a
1:40:29 studio um an Adobe product uh maybe um
1:40:32 but not that complex uh not like o
1:40:35 overwhelming. Um, so yeah, think about
1:40:38 uh how we create a really clean look uh
1:40:41 for this and um and make sure that users
1:40:44 who are using this skill do not have to
1:40:47 recreate this whole like studio
1:40:49 interface every single time they use the
1:40:51 skill. Um a lot of these should be built
1:40:53 in components that can be reused by the
1:40:56 skill, right? So uh so the report uh is
1:40:59 very efficient to create.
1:41:01 Okay. Um that's probably like the most
1:41:03 important feedback I'll give uh to Fable
1:41:06 on this. Let's see whether Fable has
1:41:08 other questions, right? Uh so uh I think
1:41:11 Fable is really good at this. Um it
1:41:16 nailed a lot of these aspects. Uh so
1:41:19 yeah uh I'll probably just like give the
1:41:21 feedback and let it iterate on this uh
1:41:24 on this interface
1:41:26 so that we can like make this a little
1:41:27 better. Um I think we're almost there.
1:41:29 Um I think once it's done u I'll have it
1:41:32 build it and then we will use the Apple
1:41:34 YouTube video uh to test whether this is
1:41:37 actually working. Okay. So this is uh
1:41:40 Fable's thing. Um this is another mini
1:41:43 game. Uh it's done. Uh a beginner's path
1:41:46 through all 24 mini games. Okay. No
1:41:49 earlier task covered all 23 transitions.
1:41:52 Uh so I would connect to Yeah. Um
1:41:56 untimed practice before each new skill.
1:41:59 Uh okay.
1:42:04 Uh okay. Build the six chapter path. Um
1:42:10 so it's trying to line up uh this the
1:42:12 difficulty level of every single
1:42:14 miniame. Um I think it's like an
1:42:16 overkill to do this uh like with so many
1:42:20 individual tasks though. Um I think
1:42:25 uh we should uh like do this uh as a
1:42:28 single task.
1:42:30 Um
1:42:32 or
1:42:35 yeah I guess like individual tasks is
1:42:37 better because they can paralyze uh like
1:42:39 all these can start at the same time
1:42:41 right uh and once the first 13 finished
1:42:44 uh then the 14 one starts. Okay. Okay.
1:42:46 So it's actually a good plan. Uh I I was
1:42:48 overthinking. Okay. And uh we have these
1:42:52 two cards here. Um one is the Astress
1:42:54 version of the video skill which I don't
1:42:56 think I need. Uh so I'm going to tell
1:42:58 Astra to aband abandon this one.
1:43:00 uh abandon. Okay. Yeah. So, uh now uh
1:43:04 the Fable version uh is still being
1:43:06 worked on. Uh it's redesigning the board
1:43:09 uh with a more clean studio look. Uh so,
1:43:12 we'll see what that looks like.
1:43:14 Actually, now I wonder, has the website
1:43:17 already been published?
1:43:20 Have we already deployed the website? Uh
1:43:22 can I already visit it?
1:43:25 Yeah, let's see. Um because I think we
1:43:28 did the main branch CI pipeline, right?
1:43:30 And we did API keys, etc. Uh it's not
1:43:34 public yet. Okay. Okay. Uh okay, that's
1:43:37 good. Uh it took the right approach. Uh
1:43:39 don't make it public yet. Um
1:43:43 can I try it? Oh, so there's no public
1:43:45 address yet. Okay. Uh so we'll wait.
1:43:47 We'll wait for the domain setup. Uh
1:43:51 garden grow. Uh yeah, these are just the
1:43:54 games. While we wait for the work to
1:43:56 finish, uh let me maybe uh give you a
1:43:58 tour around the settings. Uh because
1:44:00 this is where a lot of the interesting
1:44:02 capabilities uh live. Yeah. So there are
1:44:04 some general settings here. Uh and
1:44:06 there's like appearances. Uh this is
1:44:09 where you can change the size, um like
1:44:11 how cards show up, etc., etc. And then
1:44:14 there's like themes as well. There's
1:44:16 many many built-in themes. And then you
1:44:18 can describe your own. You can just like
1:44:20 prompt it and ask for your own theme. Um
1:44:22 there's font as well. Uh, and it's also
1:44:25 got many languages already translated.
1:44:28 Uh, there's music as well. Uh, so I'm
1:44:30 probably not going to demo it here, but
1:44:32 uh, you can turn on ambient music. Uh,
1:44:34 and Infiniti will procedurally generate
1:44:37 the music for you as you work. Uh, and
1:44:40 there's different styles. Uh, you can
1:44:42 also ask for your own music. Uh, which
1:44:43 is really fun to play with. Um, there's
1:44:46 panels. These are the panels that we
1:44:48 built ourselves. And some of them are
1:44:50 builtin panels. Uh so you can decide
1:44:52 where they go and whether to show them
1:44:54 or not. Uh there's key binds. Um so it
1:44:58 comes with a few presets. Uh so Vim,
1:45:00 Emacs, VS Code, T-Max. Uh so these
1:45:02 common keybinds come with the uh their
1:45:05 familiar presets. Uh but you can change
1:45:07 any of them here. Uh down below.
1:45:10 Um there's projects. Uh these are the
1:45:12 projects that we created. Uh typing game
1:45:15 uh video reverse engineer. Uh so you can
1:45:17 manage your projects in here. uh each
1:45:19 project can have multiple repos which is
1:45:22 really nice when you have a collection
1:45:24 of repos that belong to the same domain.
1:45:27 Uh so this is very convenient when you
1:45:29 manage all the repos through the same
1:45:31 set of settings. Uh you can also have
1:45:33 tags. Uh I'll probably like do another
1:45:35 video just to talk about this because
1:45:37 this is super useful. Um and then
1:45:39 there's the intelligence tab where we
1:45:41 look at the subscriptions uh and models.
1:45:45 Uh this is where we play with model
1:45:47 routing. um we can change different
1:45:48 models uh to be used for different type
1:45:50 of tasks. Um there is also um this
1:45:54 decision models. Um so um these are the
1:45:57 use cases that we can use uh with a
1:45:59 decision model. A decision model is like
1:46:02 Jeff uh those kind of system one models.
1:46:04 They are really cheap, really fast, uh
1:46:06 much much cheaper than LLMs. Uh and they
1:46:09 can handle a lot of these uh important
1:46:12 use cases in the experience. Um there's
1:46:16 run books that I showed earlier. Uh
1:46:18 these control the behaviors of both the
1:46:20 first mate and crew mates uh in
1:46:22 infinitary. Um you can create your own.
1:46:24 Uh so you can just ask first mate to
1:46:26 create whatever runbook you think uh
1:46:29 needs to be a repeated behavior uh in
1:46:31 your crew. Uh there's the usage tab as
1:46:34 well. Uh this is where you can track
1:46:36 your usage, your token usage. Um and uh
1:46:39 once I have more data once I do a little
1:46:41 bit more days I have more like things
1:46:43 show up here. Um you can look at the
1:46:46 breakdown of different models how how
1:46:48 much they cost. Uh so uh just this
1:46:50 session I used most of them uh with
1:46:52 Astra right that's what we asked. So
1:46:55 most of the cost is from Astra. Uh and
1:46:57 there is like first mate how much first
1:47:00 mate cost uh and how much each project
1:47:02 cost. Uh and so far typing game is the
1:47:05 one that cost the most. Um and we can
1:47:07 look at each individual task as well. Uh
1:47:10 so these are the recent tasks. How much
1:47:12 did they cost? Um this is where you can
1:47:14 identify some of the bottlenecks uh in
1:47:17 your work. Uh so if something is costing
1:47:20 a lot uh you should analyze uh this
1:47:22 table and see how you can avoid that. Um
1:47:26 because it's December uh there is this
1:47:28 wrapped uh report uh which you can
1:47:31 generate uh so you can generate
1:47:32 different types of reports to showcase
1:47:35 uh how you have been uh running your
1:47:37 crew in infinitary uh which is really
1:47:40 fun. Uh I share this on my X uh and
1:47:42 there's a screenshot over there. Um and
1:47:45 then there's automation. Uh these are
1:47:46 like the loops uh that you can set up to
1:47:49 run. Uh I use this to triage my open
1:47:52 source uh issues and PRs self-improve
1:47:55 efficiency uh etc etc uh in my crew. Uh
1:47:59 I have maybe like 20 different uh
1:48:03 I have at least 20 automation rules here
1:48:05 uh set up on my uh work machine. Um
1:48:08 there's integrations uh so these are
1:48:10 like GitHub uh Google uh you can connect
1:48:13 to any MCP server. Uh there's a few
1:48:15 built-in ones uh like notion, Atlassian,
1:48:17 linear uh slack uh etc. uh so these uh
1:48:21 integrations once they are connected uh
1:48:23 you can just talk to your first page and
1:48:25 they can access everything there. Um and
1:48:28 there's uh secrets um this is where you
1:48:31 store the API tokens etc safely. Uh so
1:48:34 this will not get accessed by anything
1:48:36 else. And then there's devices. Uh so
1:48:38 right now everything is running on my
1:48:40 MacBook right now. uh this one single
1:48:42 machine, but you can actually uh connect
1:48:44 more machines to this fleet. Uh so you
1:48:47 can have other machines that can also
1:48:48 take agents uh and do work. Uh you can
1:48:51 also have other machines connect to this
1:48:53 machine and control work here. Uh you
1:48:55 can also have your phone uh connect to
1:48:57 this machine as well. So there's a lot
1:48:59 of different configurations you can do.
1:49:00 Uh you basically add more devices here.
1:49:03 You can add a phone and your phone scans
1:49:05 the QR code and get connected. Uh the
1:49:07 setup is very flexible. I see many
1:49:09 people having very different
1:49:11 configurations that work well for them.
1:49:12 Yeah. So this is something that's
1:49:14 different for everyone. Uh depends on
1:49:15 what devices you use. Yeah. So those are
1:49:18 like the highle capabilities that you
1:49:20 can explore uh within infinitary. Okay.
1:49:23 So now we have 11 cards waiting for us.
1:49:25 Let's see what they are. So most of them
1:49:27 are just the games, right? Like all of
1:49:29 them. All of them are just the games.
1:49:30 Okay. So we got a lot of the work done.
1:49:32 Uh which is great. Um Astra has been
1:49:36 hard at work. Uh so yeah a lot of these
1:49:39 things are getting into their place uh
1:49:41 which is great and we can see here in
1:49:43 this task panel this parent task right
1:49:46 this is about the typing game it's
1:49:48 almost done it's got a lot of progress
1:49:50 uh these gray boxes are done and the
1:49:53 remaining steps are here so we can just
1:49:55 like very quickly understand where are
1:49:57 we um and we can see here the crew um
1:50:00 the animation uh the crew mates are
1:50:02 becoming less and less uh which is a
1:50:04 good thing uh so that means our work is
1:50:06 converging And we are almost there. Oh,
1:50:09 and I just remembered uh we had these
1:50:11 two research tasks, right? These were
1:50:13 like the original research that were um
1:50:16 exploring which mini games to do. Uh I
1:50:19 no longer need those, right? So,
1:50:22 uh we still have two research tasks
1:50:24 about the miniame candidates uh sitting
1:50:26 there waiting for me. Uh those are no
1:50:28 longer needed because we already have
1:50:29 the mini games built, right? So, let's
1:50:31 close them. Uh there's this task now,
1:50:34 TYG73.
1:50:36 This one is fixing a timeout in the
1:50:38 worker site check. I didn't initiate
1:50:41 this. I didn't ask for it. I didn't know
1:50:43 even know what this fix is. Um, this is
1:50:46 something that the workers uh the crew
1:50:48 mates found when they are doing work.
1:50:50 They found another bug that's unrelated
1:50:52 to their work. Uh, that's not blocking
1:50:54 their work, but it's something that's
1:50:56 worth fixing. So, they file the task and
1:50:58 get this started. So, now this one is
1:51:00 first being reproduced and then it's
1:51:02 going to go through fix uh and verify
1:51:04 and deploy. Yeah, this is something that
1:51:06 uh happens in Infinitiary. Uh when the
1:51:08 crew mates are discovering problems,
1:51:11 they don't let those problems fall
1:51:12 through the cracks. Um important
1:51:14 problems will get uh started right away.
1:51:16 Uh unimportant problems will get put
1:51:18 into the backlog. Uh so we can look at
1:51:21 them later. Okay. Fable came back with
1:51:24 uh an iteration on this uh visual
1:51:27 artifact. Uh so this is the latest
1:51:29 interface. Okay. Uh this is looking more
1:51:33 professional now. Um, so it's got like
1:51:35 some uh choices uh uh yeah, these are
1:51:39 the key choices made by the original
1:51:42 video. Uh so people can quickly like uh
1:51:44 walk through them to understand uh the
1:51:46 artistic choices uh recipe evidence. Uh
1:51:50 there is a timeline. Good. Good. Yeah, I
1:51:52 think this is a good starting point. Uh
1:51:53 let's probably just go with this. Uh
1:51:55 there's other screens as well. Um yeah,
1:51:59 let's get this built into the repo so we
1:52:01 can start testing it. Uh okay. Um under
1:52:04 what the person guess that's a new
1:52:06 prototype. Yeah. Uh let's see whether uh
1:52:09 there's like more uh questions Fable
1:52:12 have for us. Uh nope. Okay. So let's see
1:52:16 which parts uh do I want to have a
1:52:19 careful review uh to make sure uh it's
1:52:22 really robust. Uh measuring scripts. Uh
1:52:25 this one I probably want a careful
1:52:27 review. Uh craft guides. These are like
1:52:30 instructions. usually don't need a
1:52:32 careful review because careful review is
1:52:34 more like detecting logical errors. Uh
1:52:36 these prompts are best uh evaluated by
1:52:39 real examples, real data. Um add speech
1:52:43 fallback. Uh no, that's okay. Um this
1:52:47 one was default already checked. Um
1:52:49 optional hosted listener. Uh okay. Yeah.
1:52:53 Um build the std
1:52:56 build the studio board kit. Uh yeah,
1:52:59 this one needs uh to be careful. Um
1:53:03 okay, publish the first showcases. I
1:53:07 think that's valuable, but I actually
1:53:09 want uh wanted to use the Apple video.
1:53:14 Um okay, so I would just give it that. I
1:53:18 don't think we need public showcases. I
1:53:21 do want to use this as a real example to
1:53:26 walk through the skill.
1:53:29 and see if it works well in practice.
1:53:34 Okay, now a proof and build. Uh that's
1:53:37 probably going to take a while um
1:53:39 because it has many steps. Some of the
1:53:41 steps have careful review and you can
1:53:44 see uh it's being like created here,
1:53:46 right? Uh so there is this parent task.
1:53:48 Now uh there's all these steps. Each
1:53:50 step has a dependency. So it's already
1:53:52 got a graph created. Um, so once this is
1:53:55 done, this will start. Uh, and this one
1:53:58 depends on those two ones. Uh, so the
1:54:00 dependencies are all set up. So we don't
1:54:03 need to worry about that. I don't need
1:54:04 to think about when to start each task.
1:54:06 Uh, they will automatically progress
1:54:08 through. Um, so I'll collapse them into
1:54:11 this like progress view. So I can just
1:54:13 like watch how they go. Uh, this is a
1:54:15 test. Uh, stop wrangler before deleting
1:54:19 watched assets. Makes sense. Uh, it has
1:54:22 no risk. like this is like really low
1:54:25 risk change. Um yeah, so I think the
1:54:29 typing game is almost there. Uh this
1:54:32 video skill will likely take a little
1:54:34 while longer. Um especially because the
1:54:36 planning phase we used Fable. Um I think
1:54:38 by now you can see a very clear
1:54:40 difference in the speed uh of response.
1:54:43 Uh everything we ask Fable to do is like
1:54:45 really really slow. Uh everything we ask
1:54:48 Astra to do is very fast. uh but on some
1:54:51 of the uh like nuanced problems right uh
1:54:54 what should the video skill actually do
1:54:57 uh what should the video skill show to
1:54:58 the user these are things that fable I
1:55:01 think still has better judgment and the
1:55:03 results earlier that come uh came back
1:55:06 from Astra was just not as good so
1:55:08 there's yeah still a pretty big
1:55:10 difference I would say uh in the amount
1:55:12 of wisdom and taste and judgment between
1:55:15 Fable and Astra right now and here there
1:55:18 is something useful I want to show you.
1:55:20 Um, you can see there's a line here,
1:55:22 right? There's a line and an arrow. This
1:55:24 is a dependency line. This means this
1:55:27 crew mate depends on this one. Um, if we
1:55:30 go into this uh crew mate and we can
1:55:33 actually look at uh the agent session.
1:55:36 Uh, the last message from this agent is
1:55:38 saying privacy clearance is complete uh
1:55:40 and CloudFr HTTPS certificate is active.
1:55:44 The current homepage still shows only
1:55:46 the keyboard check. I'm waiting for this
1:55:48 other task to connect the playable games
1:55:51 before requesting public launch
1:55:53 approval. So this uh task is about uh
1:55:56 getting the domain and hosting setup,
1:55:58 right? Uh to really launch the game and
1:56:01 it realized this other task is working
1:56:03 on the actual like connecting the
1:56:05 playable game uh into the uh site. So it
1:56:08 decided that it needs to wait for this
1:56:10 other task and it used this uh
1:56:13 dependency to model this weight. Um so
1:56:15 we uh basically without like looking
1:56:18 into the details I can just immediately
1:56:20 tell that this task is blocking this one
1:56:23 uh and this one needs to um be the one
1:56:25 that finishes sooner. Sometimes what
1:56:27 happens uh when I work is that I will
1:56:29 realize there's a lot of crew mates all
1:56:32 pointing arrows at the same one. Uh that
1:56:34 means there's a common bottleneck.
1:56:36 There's a blocker that's like stopping
1:56:38 everyone else from making progress. And
1:56:40 that's where I can start to spend some
1:56:42 time to dig in and see can we actually
1:56:44 accelerate that progress um so that the
1:56:47 blocker is not um so that's the blocker
1:56:50 is not slowing everyone down. Okay. Uh
1:56:53 this card is ready. This is from the
1:56:55 reverse engineer video skill. Um and
1:56:59 it's saying uh it's the first change in
1:57:01 the whole planned chain. Um this is
1:57:03 turning video links and files into
1:57:05 timecoded craft evidence. Okay. Uh so
1:57:08 it's the script I guess. Um it's able to
1:57:12 break down a video uh into like
1:57:14 individual frames etc etc. Okay. Yeah.
1:57:18 This is like just internal details. I
1:57:19 don't really care about this too much.
1:57:21 Uh what I will probably spend more time
1:57:23 looking is the uh the final result.
1:57:26 Um there's this other one uh connect 24
1:57:30 games. Okay. This is a typing game uh
1:57:33 from first to J. Yeah. So this is like
1:57:35 connecting all the everything together
1:57:38 uh into this journey. So there's like
1:57:40 this uh different part of the chapters.
1:57:44 Um yeah, so this is what we earlier um
1:57:48 we designed. Uh I guess I'll just need
1:57:50 to play through this to really
1:57:51 experience it. Um I'll get it merged. Um
1:57:54 and merging that I think will unblock
1:57:57 this dependency. Um so once this is done
1:58:01 uh the dependency uh this one yeah
1:58:04 should also be able to progress. Uh so
1:58:06 that's actually the final step before we
1:58:09 can get the site deployed. Um so super
1:58:12 excited. I think uh once this task is
1:58:16 closed uh we will be able to actually
1:58:18 play this on the custom domain we just
1:58:20 bought.
1:58:21 Gemini API key. Uh okay. Uh this is for
1:58:25 testing uh the audio analysis I guess. A
1:58:29 free tier project is sufficient. Uh
1:58:31 okay, I will get the key.
1:58:34 All right, I got the key. Uh saving this
1:58:37 into secret as well. Um
1:58:40 download three models for local video
1:58:43 checks. Okay, what are we checking? Uh
1:58:46 to check accuracy and cost. Uh
1:58:50 whisper. Okay. Okay. It's um analyzing
1:58:53 the uh voice. Uh okay. OCR trans. Okay.
1:58:58 Uh total is this? Yeah, it's not too
1:59:00 big. Allow Safari automation is
1:59:03 unavailable for the studio board.
1:59:06 Safari automation. Oh, so it's trying to
1:59:10 do live validation uh of the studio
1:59:13 page, I guess. Um but it cannot automate
1:59:16 Safari. Um I think it's okay. We don't
1:59:19 need Safari. Uh we'll still test uh
1:59:22 Chrome and Firefox, right? Uh proceed
1:59:24 without Safari. Yeah. Um so yeah
1:59:28 whenever we do a careful um change uh
1:59:31 use the careful rigor level the crewmate
1:59:33 will try to live validates every single
1:59:36 thing end to end. Um so it's being very
1:59:38 very careful. Um but sometimes we're
1:59:40 okay with like having some gaps in the
1:59:42 validation. Uh allow Gemini to analyze.
1:59:46 Yeah. Uh use the API key I just got.
1:59:49 Okay. The card is here. This one is
1:59:52 asking us to uh approve the publish.
1:59:55 Right. So, it's publishing on the
1:59:56 website. Uh, make the game public. Yes,
1:59:59 let's do it. Uh, permanently redirect
2:00:02 HTTP. Uh, and dubdubdub there. Okay.
2:00:05 It's got a lot of the boilerplate setup
2:00:08 uh done for us, which is nice. Publish.
2:00:11 Let's go. Um, Gemini API key. Yeah. Wow.
2:00:16 Strong type is live at strongtype.org.
2:00:19 Okay. Uh, it seems the game is now ready
2:00:22 to play. Okay. Uh let's go check in our
2:00:25 browser strongype.org.
2:00:28 Okay. Uh the page is here. Um I think I
2:00:31 want to make this page a little bit more
2:00:33 game like. Uh okay. So I'll do more um
2:00:36 polishing. Uh let's start. Um and
2:00:39 there's a little like show me. Okay. FJ.
2:00:43 Okay. Uh let's warm up. Uh this is play
2:00:46 play now. Ah. Okay. Um, so it's got the
2:00:50 finger, um, like colors and everything.
2:00:53 Um, it says left index, tap F, then
2:00:56 lift. Oh, okay. So, it's pretty
2:00:58 detailed. Uh, it's probably like, uh,
2:01:01 it's probably okay for someone who's
2:01:03 never played before. Uh, let me zoom in
2:01:05 so uh, it's easier to see. Um, okay. So,
2:01:10 F J F.
2:01:14 Okay. F uh F J.
2:01:19 Okay, nicely done. Okay. Uh so it's got
2:01:23 this like uh like nice uh score when you
2:01:26 are done. Um but I think I will likely
2:01:29 want to have the achievement system be a
2:01:32 little bit more cohesive throughout the
2:01:34 game. Uh let's see what happens next. Uh
2:01:37 this one is Audi climb decay. Okay, play
2:01:41 now. Oh, it's the jump. Okay. F J D K J
2:01:47 F K K D F K K J J J J J J J J J J J J J
2:01:51 J J J J J J J J D D D D D D D D D D D D
2:01:52 D D D D D D D D D D D D D D D D D D D D
2:01:52 D D D D D D D D D Okay, uh Okay, when
2:01:54 it's done, it's like switching to this
2:01:56 screen. Um yeah, I feel like like some
2:01:59 of these pages definitely need more
2:02:01 polishing. Uh they can be a lot more
2:02:03 delightful. Um but the basic game loop
2:02:06 is there. U basically you get one level
2:02:08 done, you switch to next. Um and there's
2:02:10 some warm up you can do. Um there's like
2:02:13 show me free practice. Um yeah, I think
2:02:18 my son uh Eddie will likely enjoy this
2:02:21 uh when I show him tomorrow. Uh so I'll
2:02:23 probably just like load up this website
2:02:25 on his browser and have him try this out
2:02:28 uh and see what happens. Uh it's really
2:02:29 good. We got a website up and running
2:02:31 now. Um it's got so many mini games. Uh
2:02:33 each miniame has its own art style. Uh
2:02:36 what we made uh was uh reasonable was
2:02:39 pretty good starting points. I'll do
2:02:41 more polishing. Um, now the only thing
2:02:44 left uh is the video reverse engineer
2:02:46 skill. Um, this one will likely take a
2:02:50 little bit more longer because uh I
2:02:52 think uh analyzing the real example uh
2:02:55 the real Apple video will likely take
2:02:57 some time. I'll probably do this on my
2:02:59 own time and uh get this reverse
2:03:01 engineer video skill published once it's
2:03:04 good. Hopefully today I have given you a
2:03:06 good look into how I work with my
2:03:08 agents. Now um how I articulate inputs
2:03:12 uh to a single orchestrator first mate,
2:03:14 how I apply my judgments uh and give
2:03:17 feedback to the agent uh one decision at
2:03:20 a time and how I use Infinitiary as a
2:03:22 harness to really make things easy for
2:03:25 me. I hope you all enjoyed this video. I
2:03:27 will drop links in the video description
2:03:29 so you can find everything I mentioned.
2:03:31 Thank you for watching and see you next
2:03:33 time.
