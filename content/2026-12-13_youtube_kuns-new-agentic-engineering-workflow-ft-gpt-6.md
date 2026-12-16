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
Video reverse engineering skill: https://github.com/kunchenguid/reav

My son Eddie has a YT channel too: https://www.youtube.com/@eddie-play-z 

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

0:00 Hi captains, it's been a while since I
0:02 made a live coding video. Today, I'm
0:04 back with another one to give you a
0:06 fresh look at my latest agentic
0:09 engineering stack. If you're new to my
0:11 channel, my name is Joon. I was
0:13 previously an L8 senior principal
0:14 engineer at Meta, Microsoft, and
0:17 Atlassian. A few months ago, I shared a
0:20 video of my agentic engineering
0:21 workflow, which got over a million
0:23 views. So I know many people are eager
0:26 to learn what it looks like to do
0:28 agentic engineering professionally with
0:30 the latest capabilities we now have that
0:33 wasn't quite possible a few months ago.
0:35 In this video, I will show you how I
0:37 work now by building a few things end to
0:39 end from scratch so you can see every
0:42 part of the workflow. I will cover a new
0:44 set of fundamentals that I think are
0:46 very important, such as task graph,
0:49 loops, model routing, decision inbox,
0:52 and more.
0:53 And what I'm going to use is a new
0:55 harness I recently developed to align
0:57 with the latest state of the art. It's
1:00 called Infiniteri. It's free and I open
1:02 sourced it here. If you watched my
1:04 previous videos, then you know I used to
1:06 do almost everything in the terminal.
1:08 That's been where I code for almost 30
1:11 years. But as I work with agents at
1:13 higher and higher velocity, I eventually
1:16 realized the core primitives I was
1:18 working with in the terminal, like file
1:20 editing, work trees, multiplexers, agent
1:23 harnesses, even the chat conversations,
1:26 have all become things I give to my
1:28 agent to use.
1:30 What I need is something designed to
1:32 help me and make my life easier as a
1:35 human developer managing a pretty crazy
1:37 amount of work and having to meet the
1:39 level of quality and craftsmanship that
1:42 I can stand behind. It should be a
1:44 harness for the human, not for the
1:46 agent. Now, let's get into Infiniteri
1:48 and I'll show you what I mean by that.
1:50 So basically just come to the website
1:52 and hit download and uh choose the
1:54 installer that's on your platform.
1:56 Uh so it supports Mac OS, Linux, and
1:58 Windows. Uh there's an app as well. Um
2:01 Android is also coming, uh which is
2:03 good. So, basically just download the
2:05 installer. I already have this
2:06 installed. Uh so, I'll just uh go to
2:08 Inferentia here.
2:10 Um the first time you launch Inferentia,
2:12 uh this is the same screen you will be
2:13 looking at. I have a fresh install here.
2:16 Um so, basically uh the first thing you
2:18 choose is where Inferentia should be
2:20 running.
2:21 By default, I think uh it just runs on
2:22 the current computer uh where it can
2:24 just uh start running. Um but sometimes
2:27 you want Inferentia uh the first mate to
2:29 be on a always on machine.
2:31 Um so, a headless machine or a cloud VM
2:34 somewhere that can always stays on and
2:36 then you connect to it through your
2:38 laptop. Uh in which case, you will start
2:40 uh this option uh where you have
2:42 Inferentia first mate running on another
2:44 computer and control it from here.
2:47 Um if you already have an Inferentia
2:49 first mate running somewhere, uh you can
2:51 use this third option. Uh but basically
2:53 here, I think I'll just set up a new
2:55 install uh on the current computer to
2:57 get things running.
2:58 Um and then I just choose the
3:00 subscription. Uh so, Inferentia uh is a
3:03 free open source tool. Uh it uses
3:05 whatever AI subscriptions you already
3:07 have. Um so, it supports a bunch of uh
3:10 the common subscriptions.
3:11 Uh I have Claude, so I'll just connect
3:13 Claude here. Um and that's the uh
3:17 authorization screen uh which is all
3:20 done.
3:21 Um so now, yeah, back to Inferentia and
3:23 it's already uh looks like it's already
3:25 working. Um so, if we go to Inferentia's
3:29 uh intelligence settings, uh we can see
3:32 uh I already signed in to my Claude
3:34 subscription here and I can see my quota
3:36 data.
3:37 Uh I can continue to sign in other
3:39 connections, uh other subscriptions as
3:41 well. Uh so, I'll sign in Codex and I'll
3:44 choose browser login here.
3:46 Um and I will just log in on my browser
3:50 window on another screen. Um and uh it
3:53 should come back. Okay. So now, uh Codex
3:56 is all also signed in. Uh I can see my
3:58 quota here. Um I can continue to sign in
4:00 uh anti-gravity, etc., etc. Uh here I
4:03 think uh this this tool is enough for me
4:05 to do this session. Um down here, we can
4:08 see uh as soon as I signed in to my
4:11 subscriptions, I can see the models
4:13 popping up here.
4:14 Uh so Infinity has this like difficulty
4:17 buckets uh where we can assign models
4:19 to. Uh I can explain this a little bit
4:21 later, but uh by default, it will
4:23 already put the uh models into each
4:25 bucket in a reasonable way. Uh so we
4:27 have this like all these models uh here.
4:30 Um I think we actually have GPT uh 6.3
4:34 Astra released today. Um so uh I can uh
4:38 just start using the new model now uh
4:40 instead of 6.2. And we can adjust uh
4:42 which models we like to be in each
4:44 bucket. Uh different buckets are for
4:46 different kind of tasks. Uh so the hard
4:48 bucket is for planning, uh research,
4:51 reproducing bugs, etc., etc.
4:53 Uh and normal bucket is for uh doing
4:56 things that's already well defined. Uh
4:59 so typically like implementing something
5:00 that's already planned, already has a
5:02 spec. Uh so I think today since uh I
5:05 really want to try GPT 6.3 Astra, I'll
5:09 just add that into uh this bucket here
5:12 uh instead of Soul. Uh so we will just
5:14 use Astra more. Another place I want to
5:16 change is this firstmate model, uh which
5:19 one I use as the firstmate. I want to
5:21 use Opus 5. Uh that's like been my
5:24 trusted firstmate model for quite a long
5:26 time. Uh it works really, really well.
5:28 Uh and it's very efficient as well. So
5:30 yeah, this is one place where I can set
5:33 what models to use in which case. Uh
5:35 there is actually another easier way,
5:37 which is to just talk to Firstmate.
5:39 Um so just say tell Firstmate what I
5:41 want to do. Since today I really want to
5:43 test GPT 6.3 Astra, uh the new release,
5:47 uh I'll just tell Firstmate to always
5:49 use that uh for the next day.
5:51 Um so I'll use voice input here. Um and
5:54 first time I use uh I do voice input,
5:56 there is a download uh basically
5:58 downloading the voice model. Um and then
6:01 we are good to go. Yeah, and I'll just
6:03 say for the next day, let's always use
6:06 GPT 6.3 Astra uh as the model for any
6:09 kind of work.
6:12 All right, uh and that's uh a prompt
6:14 sent to Firstmate.
6:15 Uh and we can see Firstmate working
6:17 here. This is the Firstmate uh
6:18 character. Um and uh it's going to
6:21 basically uh remember my preference.
6:24 Now, a really big difference you must be
6:26 seeing right now uh from Infinitary's
6:28 interface comparing to other apps is
6:30 that there's almost nothing on the
6:32 screen. Uh and that is very much
6:34 intentional because most things are
6:36 actually distractions. Um so in
6:38 Infinitary, we removed almost every
6:40 single element that is not necessary. Um
6:42 there is only this chat input where we
6:44 um send work to the agents. So let's
6:47 just start doing some work and you will
6:49 see how these things work. So today, uh
6:51 the project I want to do is a um project
6:53 for my son. My son Eddie is 9 years old
6:56 now, uh and he's starting to learn to
6:58 type on the keyboard. So I kind of want
7:00 to build a typing game for him uh so
7:02 that he can uh practice and learn to
7:04 type really efficiently. Okay, product
7:07 building 101. Talk to your users first
7:10 before you build the product. So that's
7:12 what I'm going to do here. Eddie.
7:18 >> Come in.
7:18 >> Come in.
7:20 Okay, Eddie, uh you are learning to
7:23 type, right?
7:24 >> Yeah.
7:24 >> Uh so I'm thinking about making a typing
7:26 game for you. What do you think will
7:28 make a typing game really awesome and
7:30 interesting for you?
7:32 >> Well, I probably want like a goal so I'm
7:36 more motivated to do it.
7:39 >> Hmm.
7:39 >> And I also probably want like um maybe
7:44 like achievements.
7:46 >> Oh, okay.
7:47 >> And um if you ever like release it,
7:51 maybe there should be a global
7:53 leaderboard.
7:54 >> Hmm.
7:56 >> And maybe you could have like um like
8:00 friends [snorts] in the in like the
8:03 game.
8:03 >> Ooh.
8:04 >> And also like um mini games like side
8:09 things you can do sometimes.
8:11 >> Mmm.
8:12 >> Like um the song maker or like um
8:18 or like type your own adventure, like
8:22 something like that.
8:23 >> Ah, okay, okay. Okay, that's some good
8:25 ideas. Okay, now we have a rough idea
8:28 for what my son likes, right? Uh which
8:30 is a good starting point to build this
8:32 project. Uh so now I'll just talk to
8:34 Firstmate here.
8:36 I want to build a typing game for my
8:38 son. Uh I think it's going to be a
8:40 website that I publish. Uh I'll likely
8:42 want to host that on Cloudflare. Uh and
8:45 we should get a custom domain, so
8:47 everyone can uh visit very easily.
8:49 Uh the game will need to use uh a goal
8:52 uh to keep the player motivated. Um uh
8:55 and a an achievement system as well, and
8:58 a global leaderboard. Um give me a plan
9:01 focusing on just the technical part. Uh
9:03 we will deal with the game design parts
9:05 uh later on.
9:10 All right.
9:11 Just send the prompt. Um so here, um we
9:15 can see uh Firstmate is working. Uh
9:17 whenever it's like uh in this orange
9:18 state uh and moving, uh it means it's
9:20 working.
9:21 Uh and Firstmate is asking me something
9:23 on this card. Uh it's saying a technical
9:25 plan for the typing game. Uh uh create a
9:29 new project. Okay. Yeah, so it's
9:31 basically asking me whether I uh want to
9:33 create a new project now. Uh and it
9:35 suggested some settings. Uh so projects
9:37 are how uh Infinity manages different
9:40 things uh to work on in Infinity uh and
9:44 where changes go to uh local merge. Um
9:46 because I haven't connected GitHub yet,
9:48 uh I guess like local merge is uh the
9:50 only option. Uh which is okay. I'll do
9:52 that later. Uh GitHub connection. Uh ask
9:55 before merging. Uh so whether um
9:57 Firstmate will ask me or does the change
10:00 just merge on its own. Uh and there's
10:02 different rigor level as well. Um
10:04 there's quick, default, and careful.
10:06 This basically uh says how much
10:08 engineering rigor should uh the team uh
10:11 the agent team use uh to work on this
10:14 project? Uh I think default is a very
10:16 sensible start, uh so I'll just start
10:18 here. Um and yeah, and that's uh
10:22 basically creating the project uh so
10:24 that we can start doing the work.
10:27 And now we can see uh this card. Um it
10:30 says a crewmate is on it. Uh this is
10:32 basically like a first time experience
10:34 where uh Infinity is trying to explain
10:36 how it works. Uh it's got a crewmate now
10:39 uh working on this task for me uh and
10:42 the card will come back here later uh
10:44 just like the one we saw earlier. So
10:46 it's kind of explaining how it works. Uh
10:48 if we come back here, we will see there
10:50 is one crewmate now orbiting uh the
10:52 first mate character. Uh and this
10:55 crewmate is GPT 6.3 Astra.
10:58 Uh that was what uh what we said, right?
11:00 Uh we asked for Astra for everything. So
11:03 now it's using Astra to do this work.
11:05 Okay, now another big difference you're
11:06 looking at here is that after we sent a
11:09 prompt, there is almost nothing to look
11:11 at on this screen, right? Uh and that is
11:13 another intentional design because once
11:15 we sent a prompt, we should not be like
11:18 staring at the chat and looking at what
11:21 kind of tools the agent is working on,
11:23 uh what kind of like uh files it's
11:25 reading.
11:25 Those are micro details. Those are not
11:28 something we should spend time on. We
11:30 need to have the mindset of an executive
11:32 in a company, uh like a CEO. And uh when
11:35 a CEO ask their team to do something, uh
11:38 the CEO is not going to like keep
11:40 looking over their shoulders, right? The
11:42 CEO will then like move on to the next
11:44 thing. So that's what we should do as
11:46 well. After we send a prompt, we should
11:48 not like look at what the agent is
11:50 doing. Those are details that don't
11:52 really matter too much. We should now
11:54 think about what else do we want to do.
11:56 So that's, yeah, that's a mindset shift
11:58 in Infinity that is very, very different
12:00 from other apps, uh which may take some
12:02 getting used to. So now let's prompt
12:04 something else, right? Um earlier we
12:06 prompt uh the technical design, right?
12:09 So now let's talk about the game, like
12:10 how the game actually works, right? Uh I
12:13 just talk to first mate again. Now, I
12:15 want another plan in parallel uh to
12:18 design the core game loop. My son
12:20 mentioned uh mini games, right? So, I'm
12:22 thinking the player will progress uh
12:25 through a lot of levels and each level
12:27 is a mini game that has a different
12:29 mechanic. Uh we need to think through
12:31 how many of such levels we need to plan
12:33 for and uh what each level teaches or
12:36 helps the kid practice.
12:38 Uh and then how does an overarching goal
12:40 system and an achievement system fit
12:42 into the game loop? Uh let's just focus
12:44 on the game mechanics, not the art. I'll
12:46 deal with art uh later on. Uh and we'll
12:49 send that prompt here as well. Um now, I
12:52 think first mate will probably spin up
12:53 another uh Astra crewmate uh to do the
12:56 work. Uh so that's another uh another
12:58 plan that's happening in parallel,
12:59 right? So, now we have two Astra
13:01 crewmates working in parallel uh to plan
13:04 different aspects of the game. Uh now,
13:07 what else? I think we need to think
13:08 about the art as well, right? Uh so now
13:11 let's uh send another prompt.
13:13 Now, let's start yet another plan for
13:15 the art style of the game. Uh given that
13:18 it's a typing game, I think we need to
13:20 have um a keyboard uh with fingers
13:23 overlaying on top, right? Um this part
13:25 of the game UI needs to have a
13:27 consistent art style. Um but then
13:30 because we have many, many mini games,
13:32 uh I'm thinking each mini game would
13:34 draw inspiration uh from something
13:37 iconic.
13:38 Uh so both the mini game mechanic and
13:40 its art style would be consistent with
13:42 whatever iconic reference that is. Um
13:45 let's create a few prototypes uh for
13:47 what that may look like.
13:49 Um actually, uh ask both Fable and Astra
13:53 to do this same thing in parallel. Uh I
13:55 want to compare their prototypes to
13:57 decide which ones I like.
13:59 So, I'll send this as well. This one
14:01 now, I think will spin up two crewmates,
14:03 right? So, there's a Fable now. Um
14:06 there's another Astra, right? So, now we
14:08 have four agents working now, uh working
14:10 on planning different aspects of the
14:12 game.
14:13 Uh what else should we do? I think we uh
14:15 now need to figure out like what those
14:17 mini games are. Uh right? So let's yeah,
14:20 have another prompt. Um
14:23 Now separately, uh let's start doing
14:25 research for what those mini games could
14:27 be.
14:28 Uh I want each of them to be inspired by
14:31 something iconic uh from games, animes,
14:34 uh cartoons, uh things that kids today
14:38 will be somewhat familiar with.
14:40 Um give me a list of candidates along
14:42 with what they look like for me to
14:44 review. Um same as before, uh ask Fable
14:48 and Astra to do this independently in
14:50 parallel, and I'll review both uh of
14:52 their results.
14:53 Okay. A lot of prompts. We just gave a
14:56 lot of instructions. Uh that's how I
14:58 like to articulate my thoughts uh all up
15:00 front and have a lot of agents planning
15:03 different aspects of this uh of this
15:06 whole system. Yeah, this is something
15:07 actually I think is quite important. Uh
15:09 it's an important part of how I work
15:11 with my agents, which is to think up
15:13 front about how we can parallelize
15:16 different aspects of the project.
15:18 Uh so whether it's a new project or an
15:21 existing project, I try to get different
15:23 agents on different aspects of the
15:25 project. Okay, so now we have uh six
15:28 agents working in parallel now, and I
15:30 think they will all take some time. Uh
15:31 it's not going to be that fast.
15:33 Everything we ask for is quite complex,
15:35 right? Uh so now let's uh actually think
15:37 about uh yet another thing uh to work
15:40 on. So this is something else I have
15:42 been thinking about. Uh it's a skill
15:44 called REA, uh reverse engineer
15:47 anything, right? This skill has almost
15:49 500k stars. It's crazy. Um and this
15:52 skill is quite useful. Like it's uh
15:54 basically you point at anything, um and
15:57 the agent using this skill can figure
15:59 out how that thing works and help you
16:02 like build something similar. Uh I can
16:04 see why this is so uh popular. So um
16:07 this skill uh is something quite useful,
16:09 but it's mostly for understanding like
16:11 software, uh an app, right? An app, a
16:14 game, a website. It's for software. I
16:17 want this for
16:19 because I don't know how to make good
16:21 videos, uh especially for like those
16:23 marketing videos, uh promoting products,
16:25 uh promoting features. I don't know how
16:28 to make those really, really good Apple
16:30 videos. Um so I want to build a reverse
16:33 engineer videos kind of skill uh to help
16:37 me do that, right? So uh I will just uh
16:40 use this URL. I'll just point my uh
16:43 Infinitary to that URL. Oh, uh it's
16:45 saying it's low on memory. Okay, I'm
16:47 running too many things. Uh I will not
16:49 need to uh I probably don't need a
16:51 cleanup. Uh this is something that
16:53 Infinitary comes with. Uh it helps you
16:56 monitor your system resource and suggest
16:58 ways to help you manage that better. Um
17:01 but uh I I guess like we have too many
17:02 agents running here and I'm recording a
17:04 video as well. Uh so it's very resource
17:07 intensive. Uh actually, um the technical
17:09 plan is here now. Uh so let's look at
17:11 this. This is a card. Uh so a card is
17:14 basically um how Infinitary gives
17:17 response to us.
17:18 Um so you can see here there's the chat
17:20 input where we give input and the card
17:23 is the output. Those are the main two
17:25 things on the screen. There's an input,
17:27 there's an output. That's it.
17:29 Um so this decision card uh is uh
17:31 generated by the agent. Uh this is an
17:34 artifact. Uh it's basically um HTML
17:36 behind the scenes. Uh it can very easily
17:39 visualize like things better than text.
17:42 So here we can see, okay, this is the
17:44 plan. Put one Cloudflare worker, okay,
17:47 uh behind a custom domain. Uh makes
17:49 sense. The worker, uh there is uh static
17:52 assets. Uh the player's browser will get
17:55 the static assets. There's a D1 database
17:57 for the global leaderboard. Okay, this
17:59 makes sense. Uh makes a lot of sense. Um
18:02 what a completed run changes?
18:05 Um so every run, update the goal, uh
18:08 record achievements. Okay. Uh ranked
18:11 run. Ranked, wow. Uh check the result um
18:15 and publish for up to 30 days. Okay. Um
18:19 okay. And now there are some choices for
18:21 us to make. Um two choices for the first
18:23 release, okay? Uh how should progress
18:26 move to another device, okay? Uh I don't
18:31 think we want to get into like storing
18:33 data um because this is for kids.
18:37 Uh and there's like a lot of
18:38 regulations. Uh I watched uh the TV show
18:41 Silicon Valley. Uh there's this episode
18:43 where like there's this copper thing uh
18:46 that uh will fine people like crazy. So,
18:50 uh if we don't handle data correctly, uh
18:52 that's going to be a big problem. Yeah,
18:54 so here I think we should just choose uh
18:56 this one uh uh save in the browser and
18:59 move progress manually by file. That's
19:01 probably safe to do. Uh don't store any
19:03 data. Uh and here uh you can actually
19:06 see like um when Infinity gives me a
19:09 choice to make, it shows me the tradeoff
19:11 as well. So, there's these two axes.
19:14 This axis uh is optimizing for privacy.
19:17 This axis is optimizing for continuity.
19:20 Um so this option is better for
19:22 continuity. Um it offers automatic sync
19:25 uh with the family passkey. So, it's
19:27 better to uh for people who want to
19:28 continue continue their progress. Um but
19:31 this one is better for privacy. So, I'm
19:33 going to optimize for privacy. I don't
19:34 want to get a huge fine from the
19:36 government, right? Um the second choice,
19:38 okay? May the leaderboard recognize the
19:41 same browser on later visits. This has
19:44 the same privacy concern, right? So, I
19:47 guess we don't link visits uh because if
19:49 we do that, we have to have like things
19:51 like cookie banners, uh things like
19:53 that. I don't want to have any privacy
19:55 concerns for people using this uh cuz
19:57 it's children. Okay, so those are the
19:58 two choices the agent uh Astra here felt
20:02 like was ambiguous. So, it's asking me.
20:04 And that's good, right? It's really good
20:06 it's asking me uh because uh if it made
20:09 these choices for me uh and caused me to
20:12 like pay a huge fine, uh I would uh be
20:14 so pissed.
20:15 Um so these choices uh uh we already
20:18 made. And now here's the plan. Uh here's
20:21 the execution plan. So, Astra basically
20:23 broke down into multiple steps. Uh so
20:25 there's like setting up the Cloudflare
20:27 site, uh save private goal, uh okay, in
20:32 the browser, add privacy gated uh global
20:35 leaderboard, um and an optional private
20:37 progress sync. Uh we don't need this. We
20:40 don't need this, right? Uh okay, so this
20:42 is only if you choose that option. So,
20:44 yeah, we don't need this. And we can we
20:46 can choose which ones are built with a
20:49 careful review.
20:50 Um if you are familiar with my other
20:52 tools, uh no mistakes. Careful review is
20:55 basically no mistakes. Uh it's another
20:57 um higher level of rigor. Uh it will do
21:00 adversarial review. It will ask the
21:02 agent to do live validation of its
21:04 changes. Uh so it's basically more
21:05 careful. Uh I actually want uh this one
21:09 to be careful as well. Okay. And here we
21:12 can see the sequence, right? So it's
21:13 this one first and this one and then
21:15 this one. Uh so they are sequentialized,
21:18 uh which is uh okay. Uh so yeah, I think
21:20 that actually settles most of the things
21:22 uh I would be thinking technically.
21:25 Uh so it's good. Let's approve.
21:28 Um and that's one plan done. Uh so when
21:31 the plan is done, basically FirstMate
21:33 will look at the plan and spin up uh
21:35 agents to execute the plan, right? So
21:37 here we can see uh an Astra uh crewmate
21:40 again uh is now implementing the first
21:42 step of the plan. Um and uh it's really
21:45 good that the plan already had those uh
21:48 sequence already defined.
21:50 Uh what that means is that once this
21:52 step is done, the next step will start
21:54 automatically. Uh no one needs to
21:56 orchestrate that uh manually. Uh I don't
21:58 need to worry about that uh once the
22:00 plan has started.
22:01 Um so yeah, I don't even need to think
22:03 about this anymore. Uh the plan will
22:04 just keep implementing uh and uh if the
22:07 agent needs something from me, it will
22:09 ask. Uh yeah, now let's get back to the
22:12 uh reverse engineer thing, right? Uh I
22:14 will say look at this repo. Yeah, and I
22:18 will say
22:20 uh use this REA skill on itself to see
22:24 how it works.
22:25 Um I want create a similar agent skill
22:27 but for videos. So people can point at
22:30 any YouTube link or a video file and
22:34 figure out the artistic choices uh and
22:36 generally how a video like that can be
22:39 made.
22:40 Um so yeah, let's plan that. Okay,
22:41 another prompt. So this is a totally
22:43 different project, right? Uh this is not
22:46 the same project as the game anymore. So
22:48 now uh Firstmate is asking me uh to
22:50 create another project uh which uh means
22:52 it gets me.
22:55 Uh it it knows that we're talking about
22:56 a different thing now. Um so yeah, uh
22:59 local merge ask first default, which is
23:03 good. Uh let's start.
23:06 Um I uh yeah, so uh we haven't connected
23:09 GitHub yet. So uh Firstmate right now
23:11 can only work in uh local directories.
23:14 Uh we should probably go to um
23:17 integrations uh to get my uh sign in.
23:21 Uh this is Google. Uh yeah, it has a
23:22 Google integration, uh but right now I
23:24 only need GitHub. Uh so I'll just uh
23:28 open GitHub um and I'll sign in here.
23:32 Okay, all set. Uh now we come back to
23:36 Infinitary. Yep. So now yeah, GitHub is
23:38 signed in. Uh so it should be able to um
23:41 basically uh push things to my repos
23:44 now. Okay, uh here's actually another
23:46 card. Uh this is the card that's
23:49 planning uh this one uh planning the
23:52 core game loop. Okay. Um so 24 typing
23:55 games and a final challenge your son
23:57 builds.
23:58 Uh my son builds, okay. Um interesting.
24:02 Um 24 mini games. Uh that makes sense.
24:05 Um we talked about those mini games uh
24:08 in our prompt.
24:10 So um the loop uh oh, it actually gave a
24:13 lot of ideas for what those mini games
24:15 are. Um but that's fine. Uh we have
24:17 another plan that's looking into this
24:19 more deeply, right?
24:20 Um so uh see a move. This is the game
24:23 loop. Okay. See a move, play untimed.
24:27 Uh okay. Okay. and then get one goal and
24:32 then choose what's next. Okay. Uh
24:36 interesting. That's uh that's reasonable
24:38 uh as a game loop. Uh word chain.
24:41 Cat, tap, pig. Uh five words, four
24:46 spaces. Okay. I think this is a little
24:49 bit abstract. I don't quite get uh what
24:51 this means.
24:52 Uh so I'm going to ask uh build a mini
24:57 prototype for me to understand what you
24:59 mean uh cuz I can't quite understand uh
25:02 what the game loop looks like yet.
25:04 Um don't spend too much time. Just build
25:05 a simple prototype to help me understand
25:07 the interactions.
25:09 Okay. Um and here you can see um when a
25:12 card comes back and we have some
25:14 questions, right? We have some
25:15 follow-ups. There is this chat thread
25:17 where we can have discussion uh with the
25:20 crewmates on this topic. Um this is good
25:23 because uh the discussion right now is
25:25 scoped to this decision.
25:27 Um something that happens very
25:28 frequently in uh like other agentic apps
25:31 is that we have like one chat, right?
25:33 One chat for each agent. And what as you
25:36 start to do more in that chat, there's
25:39 like usually multiple topics you're
25:41 discussing with the agent and the chat
25:42 messages becomes multiple bullet points
25:45 uh and you keep talking about, hey, uh
25:47 it's this topic or that topic uh and
25:49 it's very annoying. Uh so right now, uh
25:52 each discussion is scoped to one
25:54 decision. Uh so it's very easy to keep
25:56 track of. Um so yeah, while the crewmate
25:59 is uh making this prototype, uh we don't
26:01 really need this card. Uh we can just
26:03 like minimize it uh and it will come
26:05 back whenever it has updates. And now,
26:08 since we just uh signed into GitHub, uh
26:10 I'm going to tell FirstMate
26:13 I have signed into GitHub now.
26:15 Uh for both of those projects, I
26:16 actually want them open sourced on
26:18 GitHub. Uh so let's uh set that up.
26:23 Okay.
26:24 Uh so I think FirstMate will just do
26:26 whatever it takes uh to coordinate with
26:28 those crewmates who are working locally
26:30 right now um to get this uh set up.
26:33 Okay, so now we have more and more
26:35 agents working for us now, right? Uh
26:37 which is great. And uh it's asking for
26:39 my permission. I think uh
26:43 public uh typing game repo, the name is
26:46 a little bit uh too like vanilla, right?
26:49 Um I want to uh name this uh what's the
26:54 name? Uh what do we think is a good name
26:56 for a typing game? Uh
27:00 Strong [snorts] type. Okay, strong type.
27:03 Uh let's do strong type.
27:04 I want to name this strong type. Uh and
27:06 this is feedback uh to the crewmates uh
27:08 which is great. Um actually now uh we
27:11 can see there's actually three cards
27:13 waiting for us now, right? Uh three
27:14 cards and we can switch between them. I
27:16 want to show you something. Uh because I
27:19 spend so much time in terminal, I really
27:21 like being able to use my keyboard for
27:24 everything. Um so I built a lot of key
27:26 binds for almost everything in this app.
27:29 Uh so in Infinity, um it's probably like
27:31 one of the rare apps where you can do
27:34 almost everything using keyboard. Uh
27:36 this card actually just got updated,
27:38 right? So there's like uh a a a question
27:40 for me now. Which license should both of
27:43 them use, okay? Uh I will actually use
27:46 Vim keybind. Um see, I can I I can just
27:49 move my cursor using the same Vim motion
27:52 uh that I love in Neovim. Uh so I'll
27:55 move to this. Uh I'll choose MIT. Um and
27:59 that's good. Uh so this is creating
28:01 strong type and this is uh I think it's
28:04 all set.
28:05 I'll send that question back. Um and
28:08 this one uh is uh there's a playable
28:12 example here. Okay. So this example uh
28:15 try uh try the loop, okay? Chapter four.
28:19 Uh okay, so this is in the chapter we
28:21 are on the third uh kind of like mini
28:24 game. Uh and uh let's see. I think I
28:27 need to focus on this.
28:28 Uh
28:30 Okay. Uh next one C, okay. A T, okay.
28:35 Space. Oh, okay. So, basically it's like
28:38 teaching uh the tabs one by one. Um
28:43 okay.
28:45 Uh let's do this quick. Uh toy. Okay.
28:49 So, okay, that level is done. Now it
28:51 says that's finished. Uh slice is
28:54 unlocked. Okay, the next one is
28:55 unlocked. Uh we can play it or replay.
28:58 Okay, now let's play slice. Uh oh, now
29:01 okay. Slice is a different kind of game.
29:03 It's not the same as word chain. Okay.
29:05 That's what it means by like word chain
29:07 and slice. Okay. Uh fox. Wait. Space.
29:11 Okay.
29:13 Okay. Uh easy. Um now pick a cup game.
29:18 Uh
29:19 what is that? Which game goes in my cup?
29:23 Okay. Uh choose one favorite uh for
29:26 chapter four. Uh okay, which one I like?
29:30 I like word chain. Um my cup word chain.
29:33 Connect the words.
29:35 Dog, dumb.
29:38 Uh you tried your fourth pick. Two more
29:41 chapters will fill the cup. Oh, I see.
29:44 Basically, my cup is a chapter that can
29:46 be built by can be selected by the kid,
29:49 right?
29:50 Um I don't I I don't know about that. I
29:53 feel like this my cup thing is not that
29:55 interesting. Um yeah, I'm going to give
29:59 feedback uh here. Uh I'm just say My cup
30:03 is not that interesting.
30:06 Um let's remove it for now. Okay? Uh
30:09 just like uh reduce the uh complexity.
30:13 Okay, what should open the next chapter?
30:15 I'll let him advance after four
30:17 finishes. Uh so there's two options. One
30:19 is finish all four games with
30:22 corrections allowed, okay? Uh the other
30:24 is to get 80% right first try. I think
30:28 finishing all four games makes sense,
30:30 right? Uh it's probably easier to
30:31 understand. Uh so yeah, let's uh just do
30:34 that. Um so uh yeah, so now there's like
30:37 different uh pieces uh to build. There's
30:40 like the game loop, uh four home rows uh
30:44 game.
30:46 Okay, now we actually need to hold on to
30:47 this uh because we have a separate plan
30:50 figuring out what are uh the actual mini
30:53 games we want, right? Uh so we'll just
30:55 tell him here.
30:57 Okay, let's uh pause here uh because we
30:59 have a separate task working on figuring
31:02 out what the mini games are. Um but I
31:04 like the the loop here. Uh I like the
31:06 the idea that we have chapters and then
31:08 we have levels. Uh so let's uh keep
31:11 that. Uh but I'll come back to you.
31:14 Okay, uh we'll tell this crewmate that
31:16 uh and we'll move on to the next card.
31:19 Uh this is creating uh the video REA
31:21 repository. Uh I also don't like that
31:24 name, video REA. Uh I want to name it uh
31:29 what do we name it? REA for videos,
31:32 REAV, okay? Reev. Uh
31:36 Okay, I want to name it Reev. Okay, next
31:39 card.
31:40 Uh this one is a document. Uh this is a
31:43 PR. This is a PR asking me to merge. Um
31:47 and it's got uh it's basically adding
31:49 MIT license uh for strong type. Okay,
31:51 this is something I really trust the
31:53 agent to be able to do. Uh I don't
31:55 really worry about this too much. Um but
31:57 this this But there's this like risk
31:59 radar chart here. Uh basically it has
32:01 different dimensions uh and it will like
32:05 uh flag which dimension is risky. Uh so
32:08 here it says undo uh is a this dimension
32:11 is called undo. Uh in terms of undo,
32:14 this is uh a little bit risky, medium
32:17 risk uh because a local revert remove
32:20 the file but cannot recall copies
32:22 distributed under the MIT license,
32:25 right? So that's a reasonable flag
32:27 saying like adding a license is
32:29 something that's not very easy to undo.
32:31 Uh which is fine. Um and uh I'm fine
32:33 with MIT. Uh so changing typing game uh
32:38 to strong type, okay? Uh apply change.
32:41 Uh yep. Um and uh this one is uh
32:47 changing the public uh name to reef. Uh
32:50 this is okay to send. Okay? Uh changing
32:54 typing game. Where changes go? Uh from
32:57 local merge to pull request, okay? Uh so
33:00 yeah, we just make these decisions one
33:02 card at a time and it's easy to uh think
33:05 about uh what to do. Uh here's another
33:07 PR. Set up uh the local typing site and
33:10 versions run format.
33:13 Okay.
33:14 Uh here's a preview. So this is like uh
33:17 a screenshot of what the game currently
33:19 looks like. Uh it's very ugly, but I
33:22 guess like it's a initial version,
33:24 right? Uh it's uh just a dummy site uh
33:27 that we can publish to Cloudflare.
33:29 Uh it's fine. Um 3,000 lines though. Uh
33:32 so even this uh is a lot of work. Um so
33:36 yeah, uh what other risk though? Um
33:38 dependencies.
33:40 So we added TypeScript, Vite, and
33:43 Wrangler. Those are the things that we
33:44 need for a Cloudflare site. Um so that's
33:47 okay. Novelty, this is the first
33:49 implementation, okay?
33:51 Uh blast radius. Okay. Yeah, these risks
33:53 are all fine, so I'm going to let it
33:55 merge. Uh create video REA. Uh I change
33:59 video REA to reef, okay?
34:01 Uh change it. Okay, what's this? Astra,
34:06 one keyboard, four playable worlds.
34:09 Okay, this is Astra's version of this uh
34:12 game screen, okay?
34:13 Uh this is looking pretty okay, pretty
34:17 good. Uh okay, so there is like hands
34:20 here. Uh can I play this? Oh yeah, yeah.
34:23 I can actually play this. Uh so uh uh
34:28 Oh, actually it has like the finger uh
34:31 pointed out as well. Uh so if I follow
34:33 the finger, I'll finish the game. This
34:35 is actually a a a reasonable game. Okay,
34:38 the word is river and uh it's actually
34:40 like water here. there's a fish and the
34:43 fish will uh basically um just like fly
34:46 up the water. Uh so as I type uh each
34:49 character, the fish moves, which is
34:51 nice. Okay. Uh good, Astra. Uh so this a
34:56 game screen, I think makes sense. Uh so
34:58 there's a keyboard that looks like this.
34:59 There's hands and then there's the mini
35:01 game up there, right? Uh there's a
35:03 different mini game. Uh okay, so this
35:06 game, I don't know why it's uh it didn't
35:08 place the game correctly in the box, um
35:10 but let's see what happens, okay?
35:13 F D Wait, U. Uh oh, okay. So basically
35:18 just like move the car. Uh okay.
35:22 Okay, easy enough. Um but uh it should
35:25 have moved this there. But you can see
35:27 um this game is a very different art
35:28 style uh from this game. Uh so it's
35:31 trying to show me like different games
35:33 can have different art style.
35:34 Uh what's this? Uh okay. Uh
35:39 Oh.
35:40 Oh. Okay. Uh uh okay. All right. Uh this
35:47 is a a very different art style as well.
35:50 Oh, Minecraft blocks. Okay. So it's
35:53 trying to uh follow my instruction to
35:55 find some of these iconic um games uh
35:58 references uh to uh draw inspiration
36:01 from. Okay. Uh F. Oh, F is moss and J is
36:05 eyes. Okay. Ah. And space is jump. Okay.
36:09 Okay. So yeah, so each uh level is a
36:12 mini game. Uh this is uh okay, this is
36:15 Astra. Uh and there's different choices.
36:18 Uh choose the look. Uh so uh there's
36:20 glass.
36:22 There's outline. Okay, outline and
36:25 active fingers. Ah.
36:29 Ah, okay. So active fingers uh will only
36:32 show the active finger. Uh F, J. Okay.
36:36 Um but I think this is a little bit like
36:39 creepy though, like when you only see
36:41 one finger, right?
36:43 Uh outline. How about Let me uh try this
36:46 uh koi climb, okay? Uh play again. Um R.
36:51 Okay. So basically in this outline
36:54 option, um the the hand is less visible
36:58 than this glass option. I like glass. I
37:00 think this is probably like easier to
37:02 see that there's a hand. Um which color
37:05 should link the finger and the key?
37:08 Okay. Uh so that's like uh which uh
37:11 which finger is active, right?
37:14 Uh this is something that I think uh
37:16 eventually I probably will want to give
37:18 users the choice, um but right now, um a
37:23 green finger feels weird.
37:25 Uh I'll just stay with default amber. Uh
37:29 which scenes should go with this
37:31 keyboard? Okay? I don't want to like uh
37:34 have any scenes right now.
37:36 Um I only want to build uh this uh like
37:39 overall architecture. Um and I want to
37:42 do this carefully, have a careful
37:44 review. Um I will probably like tell uh
37:47 this uh crewmate why.
37:49 Um We have another task where we are
37:53 diving deeper into like exactly what
37:55 each uh mini game is. Uh so here I don't
37:58 want to build any mini game. We should
38:00 just build the chrome of the game, uh
38:02 right? Like the keyboard, etc.
38:06 Okay. And this message uh is sent to the
38:08 crewmate. I'll say approve and build uh
38:11 to build that. Uh change REA to uh from
38:14 local merge to pull requests. Apply. Uh
38:17 push main to strong type, okay?
38:20 Uh oh. Uh the crewmate cannot push yet.
38:24 Oh, because the repo does not have any
38:27 commit right now. Uh so pull request uh
38:29 maybe it's not ready to do that. I'll
38:31 run uh this in terminal. Uh okay. Okay,
38:35 it's pushed. Um so we can close this
38:38 now. And uh there's uh adding MIT for
38:41 the other one.
38:42 Uh all good. Uh 12 mini game candidates.
38:46 okay? Uh each built on something kids
38:49 know, okay? Uh so these are the actual
38:52 candidates. This is from Fable. Uh let's
38:55 see uh what they are. Okay. Which
38:58 candidates should go forward? Uh okay,
39:02 this is a block miner, okay? Uh block
39:05 miner, there's a balloon pop. Um and
39:09 there is a stage beat. Uh oh, these are
39:12 all like reasonable ideas, right? Uh
39:14 these are like pretty good ideas. Um but
39:16 I but I I don't know like this art. Um
39:19 the art uh does not look amazing yet. Uh
39:22 okay, so Fable. Uh ninja signs, okay? Um
39:27 and there is a glitter catch. Uh okay,
39:33 uh garden grow.
39:35 Um these are all like pretty reasonable
39:37 ideas. Among us, okay? Can we actually
39:39 do this uh like so similarly? Um ink
39:43 turf. Ah, nice.
39:47 Ring rush, okay? Order up. Ah.
39:52 Ah, okay. These are all pretty good
39:53 ideas, but I I think this art looks a
39:56 little childish. Uh so I I guess that's
39:59 intentional. Um but uh yeah, it's a
40:01 little bit odd. I actually uh want to
40:04 compare this. Uh I I I wonder whether uh
40:07 Astra has already uh done that as well.
40:10 Uh publish video artist main branch. Oh,
40:12 this is the same push problem.
40:14 Uh give me the command, okay? Um and uh
40:22 um push main. Yep, this one is the right
40:25 one. Uh run in terminal. Uh enter to
40:28 push. Um and then yep, it's done. Uh
40:34 It's done.
40:37 Okay. Um paused four levels. Yeah,
40:40 that's the previous response. Uh we
40:43 don't need to actually implement those
40:44 four chapters.
40:45 Okay, these are ideas from Astra, okay?
40:48 Uh the
40:49 uh 10 mini games, okay? Uh so Astra gave
40:53 these. Cloud crossing, okay? Uh what's
40:58 this? Twin wing eggs. Uh false signal.
41:02 Uh balloon buddies.
41:05 Uh okay. I kind of like Astra's art a
41:09 little bit better. Uh don't you think?
41:12 Um but the game ideas, I don't know. Uh
41:17 hook and glide, okay. Comma Cove.
41:21 Uh Halo Encore, okay.
41:24 Okay. I think
41:27 the art uh Astra um Astra is using like
41:33 very similar art styles for almost every
41:36 game.
41:37 That is not a great sign. Um but I do
41:42 think like looking at this art, uh the
41:45 color choices, etc., is a little bit
41:48 more pleasant to look at than what uh
41:51 Fable gave us earlier, right? Uh so I
41:53 kind of like Fable's uh diversity. Fable
41:57 gave very different ideas and a lot of
41:58 those actually have some like pop
42:00 culture reference. Um but uh Astra has
42:03 some like nice colors. Uh so okay. So
42:06 maybe we'll ask them to actually combine
42:08 like uh strong type is public um but
42:11 still empty, okay? Uh Reeve is public.
42:14 Um yep. Uh okay. So now we're back here
42:18 with uh oh actually uh the video REA
42:20 skill is ready. Um we'll settle um the
42:25 um the game ideas first.
42:27 So there's the uh
42:30 So there's the Fable uh ideas uh and
42:33 then there's the Astra ideas, okay? Um
42:36 let's tell first mate uh what we want to
42:38 do here, right? So because here uh we uh
42:40 we can either speak directly to Fable
42:42 about these ideas or speak to Astra. But
42:45 what I actually want to do is to combine
42:47 them. Um so uh I'll just tell first
42:50 mate.
42:52 I like um Fable's mini game ideas. Uh I
42:56 think they are diverse and they are kind
42:58 of inspired by some popular uh culture
43:01 references, uh which is nice.
43:03 But I don't quite like the art that
43:06 Fable made um because uh the colors are
43:09 kind of like childish. Uh it's uh the
43:13 vector art is a little bit blocky as
43:14 well.
43:15 Um I think uh I want to ask Astra to
43:19 remake the art um choices of each idea
43:24 in Fable's candidates, okay? Uh let's do
43:27 that.
43:29 So this is where like we can easily get
43:32 multiple agents to collaborate, which is
43:34 nice. You can see like different models
43:37 really have different strength, right?
43:38 Uh so it's really good that we have
43:40 multiple models to use. Um yeah. Uh
43:44 Fable, I think overall, uh I think Fable
43:47 won this round, okay?
43:49 Um so let's uh we can probably like
43:52 close these two cards. Um okay, so while
43:55 uh the game uh thing is working, uh
43:58 let's look at this video REA skill,
44:00 okay? From a reference video to a shoot
44:02 plan. Okay, let's see. Uh what a creator
44:05 would get? Uh I checked uh this teaser.
44:09 Okay, this is a teaser video by hand
44:11 sampling at this uh okay.
44:15 Uh
44:18 okay.
44:19 Uh what I measured, how I read it, what
44:22 I would borrow from REA.
44:25 Uh okay, so it's borrowing some ideas.
44:28 Uh and video REA is going to get like a
44:31 timeline of evidence, creative breakdown
44:34 and plan. Okay, uh reasonable. Uh what
44:38 should the first answer emphasize?
44:41 Uh okay, what are the choices?
44:46 Uh creator brief. Okay, the first
44:49 answer, is it a creator brief or a
44:52 longer scene by scene breakdown? Okay.
44:55 Um I actually have a different idea
44:58 here. Um I think we should actually uh
45:01 like this is an agent skill. People can
45:03 use this in cloud code, in codex, in any
45:06 kind of agent, right? Um but in some of
45:08 the terminal agents, uh using text to
45:11 describe this video ideas is not great.
45:13 It's not easy. Uh so I actually want to
45:16 um uh basically just use Lavish, uh
45:19 which is another tool that I have to
45:21 bring up an HTML artifact.
45:24 Um so uh I'll I'll I'll tell it here. I
45:27 think uh we should use Lavish XE, uh
45:32 another project of mine, uh to bring up
45:38 HTML artifact uh so that we can respond
45:42 visually.
45:43 Uh I have another project called Vision
45:48 which does this. Uh look at uh that as
45:53 reference. Okay? So that's our response
45:55 for this question. Um actually uh let's
45:59 thoughtfully
46:01 design uh the interface we want to
46:06 render in the uh the HTML.
46:11 Uh
46:13 I want it to uh easily allow the user to
46:17 iterate with the uh agent on the video
46:21 idea. Okay? Um what if uh the agent
46:27 can't watch a YouTube link itself? I
46:30 think there is a tool, right? Uh there
46:32 is a uh YouTube DLP, something like
46:37 that. Uh there's something like uh which
46:42 is a CLI tool we should try to use.
46:46 Or you can research other solutions as
46:50 well. Uh okay. Uh no need to correct
46:53 typo there. Um okay, so now uh we have
46:57 some feedback that we uh send here,
46:59 right? Uh I actually don't I don't think
47:02 we're ready to approve and build. Uh
47:04 I'll just chat uh and uh say uh look at
47:08 my feedback, okay?
47:10 And that's it. So, that's uh this one.
47:13 Uh let's iterate on this video REA skill
47:17 a little bit. Um what else? Uh typing
47:21 game art style, okay? Uh one keyboard.
47:25 This is Fable's version of the game. Uh
47:30 like what the game looks like, okay? So,
47:32 the Fable basically set a scene at at
47:34 the top, a prompt lane, okay? And a
47:37 keyboard and guide hands. Um Fable is a
47:41 little bit more thoughtful on how it
47:43 illustrates this uh like concept, right?
47:47 Um this is a little bit different from
47:48 what uh Astra gave us just now. Um play
47:52 the prototypes. Okay. So, now we have a
47:54 prototype to play. Uh this is uh the
47:56 same as what Astra gave us. So, Astra
47:59 was faster. Fable came back a lot later,
48:01 right? Uh but Fable gave like uh this uh
48:04 idea. Let's see. Um so, there's the
48:06 hands as well. Uh there is uh oh uh are
48:09 we focusing on this?
48:11 Uh a f g a s s brick, snow, wood, stone,
48:19 leaf, uh coal. What?
48:23 Brick, uh glass. Uh okay. Okay. This is
48:26 good. Um but the hands uh yeah, the
48:29 hands uh are like yeah, okayish. Um
48:33 there's gloves, there's outline.
48:36 Oh, the ideas are very, very similar to
48:39 uh to Astra's ideas, okay? Uh
48:42 fingertips. This is only fingertips. Uh
48:45 okay.
48:46 Uh yeah, so it's very similar. See
48:49 through. How much to see through? Okay,
48:51 this this slider is nice. Uh finger
48:54 colors on keys. Ah.
48:58 Oh, interesting. It has colors on the
49:00 keys to tell the kid uh which finger to
49:03 use. This is nice. Deck same in an every
49:06 level or take the uh level's color.
49:09 Okay. Oh, this actually makes uh the
49:12 deck align with the game's color. So,
49:15 that's nice. I think this looks better.
49:18 If it's the same, uh then yeah, then it
49:21 feels like way too similar every single
49:23 time. Okay. So, let's choose this,
49:25 gloves and this, this. Okay. Um and
49:28 which prototypes? Okay. That also uh the
49:31 same question as uh Astra gave us as
49:33 well. Uh which keyboard should the deck
49:35 draw?
49:36 Uh US layout. Hmm.
49:39 Hmm. Which the player picks on first
49:43 run. Ah, okay. I'm actually not that
49:46 familiar with like what's actually
49:48 different.
49:49 Uh let's go simple for now. Uh this one,
49:52 let's say uh say the same thing. Um
49:55 actually, we don't need to pick
49:56 anything. We just say here. Uh the
49:58 prototypes, we don't need to keep any of
50:00 those prototype levels um because we
50:02 have another task, which is figuring out
50:05 which of those mini games actually are.
50:07 Uh for now, let's just build uh the um
50:10 the game Chrome, okay? There is actually
50:13 another task that's already building a
50:15 version of that. Um I actually like your
50:18 version better, so yeah, use yours to
50:20 override that uh the other one.
50:24 Uh sorry, Astra. Uh I still like Fable's
50:27 version better. Okay. Um so uh I will
50:31 tell Fable this plan.
50:33 Okay. Uh okay. So now, there is this
50:36 warning that says the typing game has
50:38 passed $50 limit. So by default, uh
50:41 Infinity has a $50 per task limit to
50:45 avoid like some task going crazy.
50:47 Um but I guess Astra, Fable, these are
50:50 like very expensive uh agents. Uh so uh
50:53 for now, I will just say no limit, okay?
50:56 Okay. Uh so yeah, let's keep uh let them
50:58 work. We can come back to this view
51:00 where we think about what else we want
51:02 to do, right? Um so we don't need to
51:04 like uh keep looking at what the agents
51:05 are doing. Uh so here you can see on the
51:08 top left, there is this thing now. Uh so
51:10 after you complete a few tasks, uh
51:12 Infiniter will start to tell you uh more
51:15 of what you can do.
51:16 Uh there is this create your own panel.
51:19 Uh this is something that's really cool
51:20 in Infiniter. Uh basically the interface
51:23 starts with nothing on it and everything
51:25 else you can add by yourself.
51:27 Uh so here I can say uh create my own
51:30 panel. Uh it will give me this prompt uh
51:32 the prefix to say, make me a panel that
51:35 shows
51:37 my subscription quota.
51:39 Um I only want to look at weekly quota
51:43 uh from my subscriptions. Um and I want
51:46 a single line chart that shows each
51:50 subscription's uh remaining weekly quota
51:54 percentage.
51:55 Um and every subscription is one line,
51:57 okay? Um and that's probably good. And
52:01 different subscriptions should have
52:03 different colors uh so I can easily
52:05 tell.
52:06 Uh all right.
52:11 All right, that's probably good. Um so
52:13 yeah, so this prompt will basically get
52:16 uh first made to spin up another agent
52:19 to build me that panel. Uh so this panel
52:21 uh once it's built, it will show up
52:23 here. Uh and I can keep building more
52:25 and more. Um what else do we build? Uh
52:27 earlier we saw that um the CPU or RAM
52:30 was tight, right? Uh so let's build
52:33 another custom panel uh that monitors my
52:36 CPU and RAM on this machine, okay?
52:40 Um so yeah, um just like have these
52:42 things that I want to keep my eye on.
52:45 Those are the things that's a good
52:47 candidate to become a panel. Uh these
52:49 panels are more persistent than those
52:51 cards, right? So something else I want
52:52 to show you here, because right now we
52:54 have two projects working, right? Um
52:56 it's sometimes a little bit hard to see
52:58 like which project is at what state. Um
53:01 at the top, there is this uh filter. Uh
53:04 so I can basically um like filter by
53:06 different projects, right? Uh so I can
53:09 just look at typing game, uh which
53:11 crewmates are like belong to the typing
53:13 game. There's like actually five of
53:15 them.
53:16 Um I can uh also uh look at just like
53:19 the video REA and it will highlight the
53:21 crewmate that is working on the video uh
53:23 skill. Um there's another thing that's
53:25 very helpful, uh which is in the
53:27 appearances, uh where we can actually
53:30 choose to group crew animation by
53:32 project. Uh so this is something I uh
53:35 use as the default. So now we have three
53:38 clusters of crewmates. We can very
53:40 easily see there's like uh one crewmate
53:43 working on the video REA skill, right?
53:46 And there's five crewmates working on
53:47 the typing game. Um so that's good. Um
53:50 and there's two crewmates. These are the
53:52 two building the custom panels, I guess.
53:54 Uh so these belong to the first mate
53:55 character.
53:56 Uh so we have these three clusters uh
53:58 that are doing things. Uh another view
54:01 that uh Infinity gives us is the tasks
54:04 panel. Uh so everything, uh everything
54:07 we ask Infinity to work on becomes a
54:09 task.
54:10 Uh so everything can be tracked over
54:12 here. There's like two things waiting
54:14 for me, uh but these two things are
54:16 actually things uh like we can uh
54:18 dismiss later on uh because we ask for
54:20 combining them together, right?
54:22 Um so these other things are things that
54:25 are uh things we asked for earlier. Uh
54:28 so there's this uh build and publish the
54:30 typing game, right? This is uh a parent
54:32 task uh and it has all these children
54:34 tasks.
54:35 Um these children tasks are sequenced uh
54:38 in a way that will just like
54:39 automatically start one by one. Um we
54:41 can collapse them. Uh so the parent task
54:44 becomes one row and we can see the
54:46 progress. Uh so we can see uh like it
54:49 has this many tasks, it's already done a
54:51 few and it's doing uh the rest. Uh same
54:54 goes for the uh video one, but it's only
54:56 got one task, so that's good.
54:58 Um and we can see like building the
55:00 panels are uh what's left. So yeah, so
55:03 everything uh is a task that can be
55:05 tracked over there. Um
55:08 we are um Okay, so now we have this
55:11 other card um that's uh Astra uh
55:14 figuring out how to do that.
55:17 Okay. Um this is the prototype board.
55:20 This is basically prototyping uh what's
55:22 the agent using the skill will show the
55:25 user uh once they reverse engineered a
55:27 video, right?
55:28 Um so okay, so we have this uh this one.
55:32 Uh this is uh just like four frames, I
55:35 guess. Um and then there's uh your idea.
55:39 Uh one last ring, a ringing phone. Okay,
55:42 so this is explaining the idea of the
55:45 video. Um okay. Uh shot two. Okay.
55:51 Uh okay. So, it's got some direction. Uh
55:55 I don't know. I think like this is a
55:56 little bit too like uh simple, too
55:59 naive.
56:00 Uh I don't think this is like very
56:02 helpful. Uh when I break down the video,
56:04 like if I gave uh this skill a an Apple
56:08 promo video, right?
56:09 Um this kind of explanation is not that
56:12 helpful in telling me how the video was
56:15 made. Uh so I feel like Astra didn't
56:17 quite get me here. Um so yeah, how a
56:22 revision works. Yeah. Um uh YouTube uh
56:27 okay. Uh so yeah, local video file or
56:29 YouTube via uh YT-DLP. Yeah, so that
56:32 part is good.
56:34 Uh becomes one lavish board. I I just
56:36 don't like this lavish board. I don't
56:38 like how the skill uh is giving response
56:41 to the user, right? Um
56:44 Yeah, so I feel like maybe let's put a
56:46 pause on this. Uh let's ask Fable to do
56:49 the same thing uh because I feel like uh
56:53 this is like an Astra problem.
56:55 Uh so I'll tell Firstmate. I don't quite
56:59 like uh the result from Astra uh to do
57:03 the reverse engineering video skill.
57:06 Um I actually want uh Fable to look at
57:10 same requirements, uh look at what I
57:12 told Astra and try to do another version
57:15 of this. Um and I want to see uh how
57:18 Phable would approach it.
57:20 Uh don't let Phable like look at exactly
57:23 what Astra has done because that may
57:25 bias their result. Ask Phable to start
57:27 from a clean state uh and have its own
57:30 uh assessment and and analysis for what
57:34 would make this skill great, okay?
57:38 Um so yeah, we are doing a lot of
57:40 comparison between um Astra and Phable
57:43 here, which is nice. Uh I guess like uh
57:45 Astra just came out uh 6.3. Uh it's good
57:48 to have these comparisons uh to help
57:50 anchor my understanding of its uh
57:52 strength and weaknesses.
57:54 Uh so now uh here this card, uh I guess
57:56 I'll just like dismiss it for now. Um
57:59 and uh later when I have the Phable
58:00 result, we can compare. Now, we have the
58:03 CPU and RAM panel, right? We can see uh
58:06 here uh it's uh CPU 10 cores and RAM is
58:10 here. Okay, so I got some resource left
58:13 uh which is nice. Uh so I dismiss this
58:15 card.
58:17 Um Oh, what is this? Uh when the captain
58:21 asks a model to redo or compare against
58:24 another model's attempt, start it from a
58:27 clean slate. Okay, clean state. Uh it
58:30 must not read the other attempts report.
58:32 Okay. Okay. So what I just told
58:35 Firstmate, right? Uh that instruction,
58:38 Firstmate realized that maybe a
58:40 preference for future as well. Um so it
58:44 offered this card to keep this as a
58:46 standing direction as it's part of its
58:48 memory to remember this preference. This
58:51 is great. Um so I'll just say keep for
58:54 uh my Firstmate or keep everywhere. So
58:58 keep for Firstmate is like only let
59:00 Firstmate see this uh instruction.
59:03 If we say keep everywhere, then like all
59:05 the crewmates will also see this
59:07 instruction. Should we actually have uh
59:12 other crewmates know this as well. I
59:14 think so, right? Uh so let's keep
59:16 everywhere. Uh so that's uh will become
59:19 like a a memory uh that every crewmates
59:22 uh in the fleet will see.
59:24 Okay. Uh
59:27 so um
59:30 what else? So we have these panels here
59:33 now, uh but I actually think it's a
59:35 little bit too busy on the right side.
59:37 I'll just drag it uh to the left hand
59:39 side. Uh this weekly quota left. Okay,
59:41 that's my quota. Uh I have Codex. Codex
59:44 is uh still got a lot. Uh and we did so
59:47 many things. Uh it didn't really move
59:49 much. Uh it's been like relatively
59:51 efficient. Uh so that's good. I'll move
59:53 that over here as well. Uh so we'll just
59:55 keep an eye on this uh and if it's like
59:58 changing too much, it's burning too much
59:59 quota, we will see very quickly, uh
1:00:02 which is nice. So here we can see on the
1:00:05 bottom right, there is this knowledge
1:00:06 panel now. Uh I'll pop this open. Uh so
1:00:09 in the knowledge panel, this is like uh
1:00:12 the standing direction that we just uh
1:00:14 kept, right? So this is the the one that
1:00:16 says whenever we redo or compare with
1:00:18 another model, uh do this kind of
1:00:20 approach. So this is kept in this
1:00:22 knowledge base. Everything we tell the
1:00:25 first mate, um the uh first mate will
1:00:27 analyze, should this be kept in the
1:00:29 knowledge base? And if it is, uh then it
1:00:32 will stay here. Uh so we can throw like
1:00:34 articles, we can throw like uh
1:00:36 preferences, all kinds of things to
1:00:38 first mate and it will use this
1:00:39 knowledge base to uh store them for us.
1:00:42 And each direction has uh its assignment
1:00:45 for which agents should see that. Uh
1:00:48 does it belong to a project? Does it
1:00:49 belong to uh first mate only or every
1:00:52 crewmate, right? So it has the different
1:00:53 settings, uh which is nice.
1:00:57 Um there is also an automation here, uh
1:01:00 which is uh interesting. I don't
1:01:02 remember setting an automation. What is
1:01:04 this? Oh, and the one day GPT 6.3 Astra
1:01:08 pin. Okay. So right now, um basically uh
1:01:12 first mate uh because we asked for it,
1:01:15 it pinned GPT 6.3 Astra as the only
1:01:18 model we use by default. Uh so uh it
1:01:21 said uh when we ask for that, uh we set
1:01:24 uh for one day, right? Uh so Firstmate
1:01:27 set this uh automation, basically said
1:01:30 uh in one day, it will trigger this
1:01:32 automation and it will uh unpin the
1:01:34 model, I guess. Uh which is nice. Uh so
1:01:37 this automation can be used for like
1:01:39 loops. Um you can set up like daily
1:01:41 loops, weekly loops uh and this kind of
1:01:44 uh one off thing as well. Uh what I
1:01:46 usually do with this automation is to
1:01:48 set up various kind of loops that can
1:01:50 self-improve my project. Um so I uh
1:01:54 something I typically ask, uh I'll just
1:01:55 say this now.
1:01:58 Uh let's start a daily automation that
1:02:00 runs every day at 3:00 a.m.
1:02:03 that analyzes uh what I have done uh in
1:02:06 the past day across all the projects and
1:02:09 analyze what are some of the
1:02:11 inefficiencies that uh that caused me to
1:02:14 um slow down or use uh way too many
1:02:17 tokens that are not necessary.
1:02:19 Um find those inefficiencies and propose
1:02:23 uh things that can improve them.
1:02:26 Okay. Uh so that's an automation uh that
1:02:28 I have in pretty much like every
1:02:31 Firstmate instance that I have. Um
1:02:33 there's uh various other kinds of
1:02:35 automations you can set as well, um uh
1:02:38 which I uh probably won't go through
1:02:40 every single one here. Uh there's like
1:02:42 one chart shows weekly quota. Okay, this
1:02:44 is the quota panel that's also done. Uh
1:02:46 so that's good. Yeah, so now we can see
1:02:48 uh the automation panel has two
1:02:50 automations now. There's the daily
1:02:52 inefficiency review as well, right? So
1:02:53 every day 3:00 a.m. will uh this will be
1:02:56 triggered. So yeah, we already have a
1:02:58 lot of things happening, right? Uh let's
1:03:00 uh probably think about like what else
1:03:02 that needs to be done for us to actually
1:03:04 get this results.
1:03:06 Um I think for the typing game website,
1:03:08 we haven't actually set up the website
1:03:10 yet, right? Uh so let's ask Firstmate.
1:03:13 For the typing game, um have we actually
1:03:15 set up a Cloudflare site? Uh I do want
1:03:19 this published. So uh the site has to
1:03:22 actually be set up, right, on
1:03:23 Cloudflare. Uh and we need to get a
1:03:25 domain as well. Uh so let's uh get onto
1:03:28 it.
1:03:31 Uh okay. So yeah, basically um I uh
1:03:34 spend my time thinking about what else
1:03:37 needs to be done, uh how to get the
1:03:39 result I want uh instead of like what is
1:03:41 H agent doing. Uh that's like uh not
1:03:44 very useful to look at. Uh this is
1:03:46 another PR. This is to save private
1:03:48 goals and achievements in the browser,
1:03:50 okay? Uh so it's shown uh it's showing
1:03:53 me this like screenshots to compare
1:03:56 before and after. So before uh typing
1:03:59 like before it's just like a a single
1:04:01 form. After, there is this uh private
1:04:04 progress check. So now it's able to
1:04:06 actually check the progress, okay?
1:04:08 When a safe fails, okay, when when it
1:04:11 fails, uh then uh run not saved, okay?
1:04:16 Yeah, reasonable. Uh so it's ugly, but
1:04:18 uh it's uh it's working, it's
1:04:20 functional.
1:04:21 Uh so let's merge it. Um yeah, so you
1:04:23 can see um like crewmates in Infinitary,
1:04:26 they have this built-in uh behaviors for
1:04:30 how to do engineering. Like when they
1:04:32 put up a PR, they should try to do
1:04:33 before after comparison to help uh the
1:04:36 user understand what's actually
1:04:38 changing. Um they should do the risk
1:04:39 assessment as well to have the radar
1:04:41 chart so we can see like where the risky
1:04:43 areas are.
1:04:44 Uh things like that, they are all built
1:04:46 in. Uh you can actually see them here.
1:04:49 Uh you can see them in this runbooks. So
1:04:51 this all all these like common
1:04:53 workflows, delivery judgment, testing
1:04:56 rules, uh what are like good test cases,
1:04:59 um rigor levels, uh commit like
1:05:01 programs, uh yeah, batch pull requests.
1:05:04 Uh so there's a lot of built-in
1:05:06 behaviors and you can toggle them on
1:05:09 versus off. Uh okay, so if you don't
1:05:11 need something, you can just like toggle
1:05:13 them off. So that's yeah, that's uh how
1:05:16 Infinitary um the crewmates in
1:05:18 Infinitary actually knows all of those
1:05:20 things out of the box. All those
1:05:22 runbooks, they are basically my
1:05:24 engineering stack. So when you use those
1:05:26 runbooks, you are kind of using uh a
1:05:28 stack that I have been using as well,
1:05:30 which I think helps uh the agents do uh
1:05:33 agentic engineering better.
1:05:35 Uh so here we have a card that asks us
1:05:37 to sign in uh to check the typing games
1:05:40 Cloudflare setup. Okay. Yeah. So uh the
1:05:43 agents, they don't have access to
1:05:44 Cloudflare, right? They cannot spend
1:05:46 money to set up a site. Uh so that needs
1:05:48 me. Uh so I will open browser and sign
1:05:52 in. So um Infinitory has this built-in
1:05:55 browser here. Uh so this browser is
1:05:57 something uh both me and the agents can
1:05:59 use uh and that's how we do stuff
1:06:02 together. Um and most of the time I'm
1:06:04 just doing like payment, sign in, like
1:06:06 this kind of stuff.
1:06:08 Uh I will sign in here. Okay, I think by
1:06:10 now uh you probably have got an idea of
1:06:13 how I work with Infinitory, uh how I
1:06:16 work with the cards, uh etc., etc.
1:06:18 Basically, the cards are a decision
1:06:20 inbox for me. Uh every card is something
1:06:23 I should look at or I should make some
1:06:25 decisions on or I should like give
1:06:27 feedback to the agent. Uh so every time
1:06:29 I see a card, I deal with it. Uh and
1:06:32 when there's no card, I think about what
1:06:34 else to do. That's how I work with uh
1:06:36 Infinitory here. Uh maybe while we wait,
1:06:39 uh one thing I want to show you is uh
1:06:41 the video I really want to reverse
1:06:44 engineer. Uh I think uh a lot of the
1:06:46 Apple's videos are just like really
1:06:48 nice. Uh this is the one uh from iPhone
1:06:51 18 Pro announcement. Uh so uh let's like
1:06:54 quickly watch it.
1:06:57 >> Once you've been to the moon,
1:07:00 where do you go next?
1:07:03 Back to work.
1:07:09 You start with a chip.
1:07:11 You engineer a new CPU core. You
1:07:13 engineer a new GPU core.
1:07:15 >> Okay, you can kind of get the idea,
1:07:17 right? Uh this video is like really well
1:07:19 made. Um but if you ask me, I can only
1:07:22 tell you it's like uh I can only say
1:07:26 it's really good. Uh I don't actually
1:07:28 know like what is making this good. Uh I
1:07:32 can't name it. I can't name the things
1:07:34 because I'm just not very good at like
1:07:36 creating those kind of videos. Um so uh
1:07:39 what I hope the skill can tell me is
1:07:42 like describing what is really good
1:07:44 about this video. What are the core
1:07:46 ideas? What are the artistic choices
1:07:48 that made it good, right? So that's what
1:07:51 I hope uh from the uh skill. Uh we'll
1:07:54 see uh later on whether we can uh
1:07:55 actually get it.
1:07:57 Uh this is card this is a card asking me
1:07:59 the typing game has no cloud for your
1:08:00 site yet. Okay. Uh what is private
1:08:04 setup? Uh I'll keep both private until
1:08:06 reads approval.
1:08:08 Uh create uh this private staging and
1:08:12 production. Ah, okay, okay. Uh yeah, uh
1:08:15 let's do it.
1:08:18 Uh choose one typing game domain. Okay.
1:08:21 Uh oh, it found some domains for me. Uh
1:08:25 type pond, type metal. I don't like
1:08:28 that. Um I uh
1:08:32 I named this strong type, right? Uh we
1:08:35 should find something
1:08:38 uh
1:08:40 like strong type
1:08:43 like strongtype.com
1:08:46 or like strongtype.edu
1:08:49 or strongtype.org.
1:08:51 Okay? Uh Astra, go look for that.
1:08:56 Uh yeah, but uh but it's it's okay. It
1:08:59 knows that we need to get a domain and
1:09:01 uh that's how we do it. Okay. Astra's
1:09:04 redraw of those 12 mini games. Nice. Um
1:09:08 block miner. Ah Astra's drawings are
1:09:12 like are actually pretty good, right? Uh
1:09:15 these these drawings are nice.
1:09:18 Um but
1:09:22 huh But I think Astra is messing
1:09:24 something up. is making them like all
1:09:28 the same style.
1:09:30 Right? Like all these games, all these
1:09:32 mini games, they are not respecting the
1:09:35 original like iconic uh reference.
1:09:38 Uh they are like all being drawn in the
1:09:42 same art style. That is the problem. Um
1:09:46 Astra, uh you don't get it. Uh I think
1:09:50 you're still like missing something. Um
1:09:54 Okay, let's see whether uh if we give
1:09:56 feedback uh to Astra, whether Astra can
1:09:58 actually get it.
1:10:00 Uh let's see.
1:10:02 We need uh each game, uh each game's art
1:10:05 style to follow the uh inspiration, like
1:10:09 follow the iconic reference that uh
1:10:12 caused us to uh build this mini game.
1:10:16 Uh so try to respect the original iconic
1:10:19 art style that matches that mini game,
1:10:22 not like making every single mini game
1:10:25 uh follow a similar art style.
1:10:29 Okay, hopefully I explained that uh
1:10:31 clearly enough uh and uh let's see
1:10:34 whether Astra will uh do it. Okay. Uh
1:10:37 approve strongtype.org. Okay,
1:10:39 strongtype.org is available. 850
1:10:43 uh so that's okay, right? Uh I will
1:10:46 approve it and open payment. Okay. Uh so
1:10:50 yeah, this is like uh what I do. Um I
1:10:53 just pay. Uh Okay. Agree, agree. Pay.
1:10:57 All right, I'll return control. Uh it's
1:11:00 already paid. Uh add the shared typing
1:11:03 deck uh with guided US keys. Okay, let's
1:11:05 see what this is. Oh, this card says uh
1:11:08 there's newer commits that were not
1:11:10 pushed.
1:11:11 Uh merge returns when that's pushed.
1:11:13 Okay. Maybe it's because uh it's like
1:11:16 overwriting this with Fable's version or
1:11:18 something. Okay, Cloudflare confirmed uh
1:11:21 strongtype.org is registered. Okay?
1:11:24 That's good to know. Uh so our website
1:11:26 is uh on the way. [snorts]
1:11:29 Uh now there's another card uh at the
1:11:31 shared typing deck. Okay, this is the
1:11:33 the one we just uh saw. Okay? Uh so
1:11:36 let's see. Uh before was this ugly page
1:11:39 with nothing.
1:11:40 Now there's this uh UI now. Okay? Uh
1:11:43 yeah, it's got Fable's version. Okay? So
1:11:45 it's got colored keys and fingers. Uh
1:11:48 cool. This is uh what we need.
1:11:51 Uh okay, typing correcting. So yeah,
1:11:54 it's it's Oh, there's actually a video
1:11:56 demo. Uh so let's see.
1:12:00 Yep. Yep.
1:12:02 Okay. Yeah, it's working. Uh strong
1:12:06 type. Okay.
1:12:09 Okay, cool. Merge. So we got uh the uh
1:12:13 basic typing game structure over there
1:12:15 uh merged into the site.
1:12:17 Uh and we got the Cloudflare domain name
1:12:19 as well. So I think uh the crewmate is
1:12:21 probably working on setting up the site
1:12:22 deployment and everything. Um oh, now we
1:12:26 need to think about uh how do we
1:12:28 actually deploy, right? Uh let's talk to
1:12:30 first mate.
1:12:32 Uh I don't know whether the crewmate has
1:12:34 already covered this or not, uh but we
1:12:35 need to make sure that every time we
1:12:38 merge a change to main branch, it will
1:12:40 get deployed to the Cloudflare site.
1:12:43 Um so if we have a gap in our plan that
1:12:45 that's missed that, we need to get the
1:12:47 deployment pipeline ready. Okay. Yeah,
1:12:50 every time I look at this screen, I'm
1:12:52 not actually like looking into each
1:12:54 crewmate. Uh this animation is just like
1:12:56 spinning over there. I don't really care
1:12:58 about it. Uh what I think, uh what I try
1:13:00 to spend my time thinking is what else
1:13:04 do we need to do to get the goal, to get
1:13:06 the outcome that we want. Sometimes like
1:13:08 this thinking process will find gaps
1:13:11 like that, right? Um so I think uh I
1:13:13 just saw like this new crewmate got spun
1:13:15 up uh deployed to Cloudflare on every
1:13:18 merge to main, right? So so that was a
1:13:20 real gap uh that we didn't implement. So
1:13:22 now there's a crewmate working on that.
1:13:24 Um and we can think about what else do
1:13:26 we want to do. Uh this one is another PR
1:13:28 that says bind staging and production to
1:13:30 this D1 database, okay? Uh and it's got
1:13:33 one risk, sensitivity. Uh select
1:13:37 database for future deployments. Yeah,
1:13:39 so it's database uh it's a little bit
1:13:41 sensitive, um but yeah, this is what we
1:13:43 ask for.
1:13:45 Um I'll merge this one as well. So,
1:13:48 okay, so here is another one. Uh add
1:13:51 Cloudflare API token to secrets. Um
1:13:54 secret storage is locked.
1:13:57 Uh I need to unlock it. Okay. Uh so the
1:14:00 agent is trying to get an API token to
1:14:02 access Cloudflare, but the API token uh
1:14:06 needs to be stored securely. So
1:14:08 Infinitary comes with its own uh secret
1:14:10 management uh solution, which is like
1:14:13 storing secrets on your machine, in your
1:14:14 keychain. Uh it's not going to any cloud
1:14:16 service or anything. Um it's free and uh
1:14:19 just works for you.
1:14:20 Um but it needs the keychain uh unlock.
1:14:23 Uh so I will unlock.
1:14:26 Uh yeah, so here is this uh prompt.
1:14:30 Okay. So now uh the agent is saying add
1:14:33 the API token to secrets. Uh it's asking
1:14:35 me to create the token because uh this
1:14:38 is something actually is intentional. Um
1:14:41 the agent cannot do this in this browser
1:14:43 because when the agent do this in the
1:14:45 browser, the agent will actually see the
1:14:47 secret.
1:14:48 Um if the agent see the secret value,
1:14:51 then it will get into the agent
1:14:52 transcript. It will get into the HTTP
1:14:54 request. It will get into everywhere. Uh
1:14:56 and then the secret can get leaked,
1:14:58 right? So this one I'll just do myself.
1:15:04 And it's really nice that uh this uh
1:15:06 step-by-step guide is here, right? So
1:15:08 I'll just follow this. Uh create custom
1:15:11 token. Uh name it uh strong type deploy.
1:15:18 [sighs] Uh start from scratch and I'll
1:15:21 need an account policy.
1:15:23 Uh I'm doing this on my other screen, so
1:15:25 uh so you cannot see my Cloudflare
1:15:28 dashboard. Um so I need workers scripts
1:15:33 uh edit permission and uh what else? D1.
1:15:38 D1 edit. Okay. So now we are creating a
1:15:42 token that just has enough uh
1:15:44 permissions for this job. Um and we will
1:15:48 create the token now.
1:15:51 And I will get the token. I'll paste it
1:15:53 in here. And this gets stored into my
1:15:56 keychain and then um uh Infinitory can
1:15:59 use that uh whenever it needs this
1:16:00 secret.
1:16:01 Uh so save it. Okay. Uh authorized
1:16:05 wrangler uh for the private typing game
1:16:07 deployment. Okay. Authorized deployment,
1:16:09 of course. Um so give the API token to
1:16:13 Python 3. Okay. So now the crewmate is
1:16:16 trying to run Python and needs the
1:16:18 secret. Uh and I will allow for this
1:16:21 task uh because this whole task is about
1:16:23 deploying to Cloudflare which needs the
1:16:25 API token, right? So uh I'll allow and
1:16:29 I'll type in the password.
1:16:32 Yeah, so that's that. That's basically
1:16:34 giving permissions and credentials etc
1:16:36 to the crewmate to work on my Cloudflare
1:16:39 site without exposing the secret
1:16:42 anywhere. So this is a little bit
1:16:43 different from like other approaches
1:16:45 where you kind of like copy paste an API
1:16:48 token into a environment file.
1:16:50 Um environment files are very dangerous
1:16:53 because when your secret values, your
1:16:55 API keys and etc etc exist in a file,
1:16:58 any agent can read the file without your
1:17:02 permission, right? So you would not know
1:17:04 uh did an agent read my credential and
1:17:07 store it somewhere else? You wouldn't
1:17:08 know. But when it's in the keychain,
1:17:10 when it uh it's stored in this secret
1:17:12 management solution in Infinitory, every
1:17:15 time an agent needs to access a secret,
1:17:18 it needs to ask. Yeah, so secret
1:17:20 management is something that's quite
1:17:21 useful in Infinitory uh especially uh
1:17:24 when you pair up uh the iOS app, the
1:17:26 mobile app. Uh so I can just approve
1:17:28 this uh permission request on my phone
1:17:31 uh if I'm away from home uh without
1:17:33 getting the agents blocked. So now what
1:17:35 else? Um [clears throat] I think we are
1:17:38 like revamping uh the mini game art
1:17:41 style. Um and there are 12 mini games.
1:17:44 Uh but I think in the original plan, we
1:17:47 said 24 mini games, right? Um so
1:17:50 something has to reconcile that. Um so
1:17:52 let's ask. I
1:17:55 [clears throat]
1:17:56 think in the original plan for the for
1:17:58 the um typing game, we said uh the core
1:18:01 game loop will have 12 uh 24 mini games.
1:18:06 Um but uh the prototypes that we did, uh
1:18:09 there were only 12. So something has to
1:18:11 reconcile that. Uh I want to know like
1:18:14 should we actually um have 24 uh which
1:18:16 means we need to prototype more or stay
1:18:19 with uh 12. Okay? So uh I want to
1:18:22 understand how we bridge that gap.
1:18:25 So uh yeah, let's see. Okay, uh the
1:18:28 answer is here. Uh bridging 24 levels uh
1:18:32 okay.
1:18:33 The gap closes if a level and the mini
1:18:35 game are separate things. Huh. Oh.
1:18:39 Good point. Uh I'd play each of the 12
1:18:43 mini games twice.
1:18:45 Oh.
1:18:47 That's smart. Uh
1:18:50 Uh okay. Um yeah, then we don't need to
1:18:52 like spend time building like that many
1:18:55 games.
1:18:56 Um but I think that's like there's a
1:18:59 trade-off, right? Um so there's like
1:19:01 less diversity, um but more uh easy to
1:19:07 finish. So it's got these choices. Um I
1:19:10 think I actually still want more
1:19:12 diversity.
1:19:13 Um so I'll say prototype 12 more games.
1:19:17 Okay, and it said uh Fable's task here
1:19:19 already listed 15 spare ideas. Okay,
1:19:22 Fable.
1:19:23 Good, Fable. Uh so I guess I'll just ask
1:19:27 uh Astra to um prototype those spare
1:19:30 ideas then. Uh let's say prototype 12
1:19:33 more ideas. Um but I think we need to
1:19:36 make sure Astra doesn't mess up the art
1:19:38 style.
1:19:40 Make sure uh we don't mess up the art
1:19:42 style again. Uh each game, uh each mini
1:19:45 game should have its own style that
1:19:47 matches uh the iconic game reference.
1:19:50 Um yeah, and uh this time I think let's
1:19:53 uh do 12 prototypes in parallel. Uh so
1:19:58 we don't need to like uh bottleneck on
1:20:00 one single task. We can do 12 of them uh
1:20:02 in parallel. [snorts]
1:20:06 Uh so that will get done faster. Um uh
1:20:09 let's make sure use Astra uh cuz 12
1:20:12 fable crewmates will be pretty
1:20:14 expensive, okay?
1:20:16 Um now another PR. Check and deploy
1:20:18 every main push to cloudflare. Okay.
1:20:20 This one is uh basically a CI change,
1:20:23 right? Uh so before after we can read uh
1:20:26 this before after.
1:20:27 Uh before no GitHub actions workflow.
1:20:30 Okay. So now there is one workflow
1:20:32 deploys on every successful main push.
1:20:34 Okay, that's what we ask for. Why are
1:20:36 there so many risks though?
1:20:38 Uh affects production. Okay. Uh every
1:20:42 push to main now starts a release. Yeah.
1:20:44 Uh sensitivities production environment.
1:20:46 Okay. Because it's like touching
1:20:48 production environment, so now this is
1:20:49 like very risky.
1:20:51 Uh tests only uh undo yeah uh novelty.
1:20:56 Yeah. Okay. That all makes sense. Let's
1:20:58 just merge. Uh who should parents
1:21:02 contact about StrongType? Why would
1:21:04 parents want to contact me? StrongType
1:21:07 needs a public operator name. Okay.
1:21:11 Okay, I guess that's me. Um uh
1:21:18 at.com.
1:21:21 Okay.
1:21:22 So uh use this details. Retention
1:21:25 period. What is deleting parents
1:21:28 correspondence within 30 days of closing
1:21:30 a request? Uh why do we need this?
1:21:35 What?
1:21:36 Uh are we storing data?
1:21:40 The operator must check Copa. Yeah, is
1:21:42 the thing I'm afraid of. Um okay, let me
1:21:47 ask. Why do we need this? We are not
1:21:49 storing any data, right?
1:21:51 Uh what is triggering this need? I
1:21:58 guess we're storing leaderboard.
1:22:01 Um but let's confirm, okay? Now it's
1:22:04 getting into like this uh murky area
1:22:06 that I don't want to touch. Um ranking.
1:22:10 Add an opt-in local leaderboard with
1:22:12 private removal receipts. Okay, local
1:22:15 leaderboard is better. Um but I guess we
1:22:17 set up a database for a reason. Um
1:22:20 removal receipts. I actually don't need
1:22:23 to look at this too much because this is
1:22:25 just like logic, uh pure logic. There's
1:22:27 no production impact yet. Uh it's a new
1:22:30 subsystem. Yeah. I do want to understand
1:22:32 though, uh if we save this uh local
1:22:35 leaderboard, how does that become a
1:22:37 global leaderboard, right?
1:22:40 Um
1:22:45 How does this reconcile with our need to
1:22:48 have a global leaderboard?
1:22:51 Um yeah, let's like make sure we
1:22:53 understand these nuances uh so we're
1:22:55 just like not merging these things blind
1:22:58 uh when things don't quite add up.
1:23:00 Uh so this response is okay. The
1:23:03 crewmate response is right. The current
1:23:05 game doesn't save progress or send
1:23:07 keystrokes. Um reloading clears the
1:23:11 streak and the accuracy. Privacy check
1:23:13 comes from publishing a site intended
1:23:16 for children. Okay, let's do this for
1:23:18 now. Um and this one's response was uh
1:23:21 this PR builds and tests one shared
1:23:23 leaderboard, but it does not make it
1:23:25 global yet.
1:23:26 Uh two browsers ranked against uh the
1:23:29 same local database. Uh okay. So this is
1:23:32 maybe like the first step. To go to go
1:23:35 global, the release team will need to
1:23:38 connect the game to one hosted board
1:23:41 after privacy uh provider and consent
1:23:45 requirements are met. Okay, yeah, makes
1:23:47 sense. Um play for Reeve. Okay, uh this
1:23:52 is the video skill that Fable made.
1:23:55 Okay, so let's see whether it's uh
1:23:56 better. Um what running REA on itself
1:24:00 showed. Okay, that's its homework. I
1:24:02 don't need to care about that. What a
1:24:05 hand run trial on a real video showed.
1:24:07 Okay, Fable ran a video real video uh to
1:24:11 show um the trial. Uh so it's got like
1:24:15 all this This is still its homework,
1:24:16 right? So it's just like showing me what
1:24:18 it has done. This is cool. Uh what what
1:24:21 video is this? Coffee run. Where did
1:24:24 they find this? Uh interesting. Okay. Uh
1:24:27 what's that? Oh, that's still the video.
1:24:30 Um okay. Um how the video skill works.
1:24:34 Okay, so it's uh basically laid out how
1:24:36 the skill will work. Link or file,
1:24:38 YouTube link or MP4.
1:24:40 The tool measures once uh cut, colors,
1:24:45 repeat, sound, speech. Okay. Um evidence
1:24:49 folder. Okay, kept on disk. And then
1:24:51 overview the whole video for sheets.
1:24:54 Segment, one scene, dancer. Okay, strip
1:24:57 or crop. Oh, this is a little bit more
1:25:01 professional, right? This is like this
1:25:03 is this sounds like someone who
1:25:05 understands videos. Um so uh it's
1:25:08 already a little bit better. Claims
1:25:10 ledger. Okay, I need to see it to
1:25:13 believe it.
1:25:15 Uh what a person gets. Okay. Uh it's
1:25:18 like something like this.
1:25:21 Oh, okay. So uh Fable does not know my
1:25:24 feedback uh to uh Astra earlier that we
1:25:28 should use lavish axie. So I guess uh we
1:25:30 need to repeat that. Let's answer uh
1:25:33 Fable's questions first, okay? How
1:25:35 should the skill hear a video? Uh oh,
1:25:39 it's about the sound. So how does it
1:25:41 understand sound? Um do we use a hosted
1:25:46 model uh or not? I guess uh yeah, I
1:25:51 guess this is probably right. Uh when
1:25:53 the user has a API key that has a better
1:25:56 model to understand audio, then that's
1:25:58 better. Oh, uh let's do that. Uh which
1:26:01 kinds of video gets their own guide and
1:26:04 test samples first? Oh. So, so see,
1:26:09 Fable is asking me all these nuanced
1:26:11 questions like what kind of videos are
1:26:13 we thinking about, right?
1:26:14 Um ads. Uh so these are the default it
1:26:18 think we should cover. Creator videos.
1:26:21 Uh yeah, like that's a very popular
1:26:24 format of videos. Short vertical videos,
1:26:26 yeah. Music videos, yeah.
1:26:30 Film, I don't think we want to do like
1:26:32 film. Motion graphics, yes.
1:26:35 Screen recordings and tutorials. Yeah,
1:26:37 not so much. Okay, so those are the
1:26:39 things I really care about. Uh this
1:26:41 skill needs to be really good at
1:26:43 analyzing this kind of videos.
1:26:45 Um what does a person walk away with? Uh
1:26:51 Yeah, so this is where we need to give
1:26:52 the feedback. Um
1:26:55 we should uh generate uh a an
1:27:00 interactive
1:27:02 artifact using Leverage Axi, another
1:27:06 project of mine.
1:27:08 Um my other project Vision uh does that.
1:27:14 Uh look at it as a reference, but don't
1:27:18 copy it exact.
1:27:20 Uh do what makes sense for this project,
1:27:24 okay? Um Okay. So, yeah. How do agents
1:27:29 reach it?
1:27:31 Uh a skill plus a command line tool with
1:27:34 no MCP server. Uh why do we need a
1:27:36 command line tool? Okay, so I question
1:27:39 this a little bit. Okay, so let's
1:27:41 annotate this uh command line tool.
1:27:44 Do we really need this? Um can't it be
1:27:49 just some uh scripts? All right? Um
1:27:53 queue this, okay? Uh what else? Um okay.
1:27:57 So yeah, that's all the questions Fable
1:27:59 asked. Uh so let's uh try to answer
1:28:02 these questions uh and give feedback to
1:28:04 uh Fable as the first round of feedback,
1:28:07 okay? Uh look at my feedback.
1:28:11 Uh I will send this. Okay. Next card.
1:28:16 Privacy. Uh explain basic hosting and
1:28:19 parent request handling.
1:28:21 Um okay. Um how did we explain basic
1:28:25 privacy? Oh, there's a privacy for
1:28:28 players and parents. Oh, nice. Um
1:28:31 privacy for players and parents. What
1:28:34 does the game remember? You can see your
1:28:36 streak and accuracy besides the typing
1:28:39 prompt. Reload the page. We don't save
1:28:42 progress on the server. Okay, good. Um
1:28:45 no accounts, online ranking, etc., etc.
1:28:48 Okay. Um yeah, emailed site operator. Um
1:28:52 okay. Okay, this one is still being
1:28:54 worked on, so we can dismiss it.
1:28:56 Um Okay. We actually have a lot of
1:28:59 agents working now. Uh we have a ton of
1:29:02 agents here, here. Oh, this is because
1:29:04 we started all those prototypes. Uh so
1:29:06 we have like 12 prototypes being done in
1:29:09 parallel. Uh that's why we have a lot of
1:29:10 agents. We can watch our um quota burn
1:29:13 here, right? Uh it's not too bad. Uh I
1:29:16 still have 92%.
1:29:17 Um so it's not like uh a um it's not
1:29:20 costing me too much. Um I think Astra uh
1:29:23 6.3
1:29:25 um is pretty efficient, right? Uh that's
1:29:27 one of the major selling points when
1:29:29 they announced the model.
1:29:30 Uh so I think this showing we did a lot
1:29:32 of work uh and it's not like burning the
1:29:34 tokens too fast. Uh 12 mini games each
1:29:37 in the style that inspired it. Okay. So
1:29:40 Block Miner is like Minecraft.
1:29:42 Uh this is like yeah. Okay. Okay, now
1:29:45 it's right. Uh when I gave Astra the
1:29:48 feedback, now Astra gets it. Um but
1:29:52 Astra didn't like realize this by
1:29:54 itself. Oh, this is very good. This arts
1:29:57 uh these are like pretty good. Um and uh
1:30:01 yeah. Yeah. I would say like these are
1:30:03 like matching my expectation. Um so
1:30:07 let's go with it. That's good. Done. Uh
1:30:10 so Astra made those mini game prototypes
1:30:12 um and um I think we will need to
1:30:14 actually get them integrated uh into the
1:30:17 game.
1:30:18 Um okay. So this is a prototype um of a
1:30:21 game, tile drop. Okay. So this is like
1:30:24 like Tetris, right? Um okay.
1:30:28 Um J O D K. Oh, this is nice. This is
1:30:34 actually pretty uh pretty good. Uh feels
1:30:37 pretty good to play.
1:30:38 Um J. Oh, I think my son Eddie will like
1:30:42 this. Um play again. Okay, that's good.
1:30:45 Um this is only the prototype. Now we
1:30:47 approve and build. Okay. Um yeah. So now
1:30:50 we have more and more of these um
1:30:52 prototypes uh like these mini games
1:30:53 being built uh into the real game uh
1:30:56 which is nice. Uh what are other cards?
1:30:57 Okay. This is another prototype. Um
1:30:59 these are actually like pretty good
1:31:01 prototypes. Uh all the climb. Okay. F uh
1:31:05 wait. F uh F J D K J F.
1:31:12 What if I press something wrong? Let's
1:31:14 see. Oh.
1:31:16 Oh, it doesn't work. Okay. So uh
1:31:19 basically just have to uh keep doing it.
1:31:21 Okay. Uh all right. Uh approve and
1:31:25 build. Okay. What's this? Rhythm duel.
1:31:28 Okay. Uh F
1:31:33 F
1:31:35 Oh.
1:31:38 Ooh.
1:31:43 Ooh, nice.
1:31:55 Cool. Uh ooh, plants and zombies.
1:32:00 Um
1:32:03 Ooh, ooh, root
1:32:05 root, mint, leaf, tear, rain. Ooh, cool.
1:32:12 Let's build this. Ooh, what's this? Uh
1:32:15 fishing.
1:32:16 Um tuna.
1:32:19 Uh caught a tuna. Okay. Puffer. Uh
1:32:23 caught a puffer. Okay. Ray. Uh snapper.
1:32:27 Cool.
1:32:28 Uh I like this. Uh caught a bass. Okay.
1:32:32 Catch your know. Okay. Uh I like it. So,
1:32:36 uh yeah, the prototypes just keep coming
1:32:38 back. Um and uh we just keep approving
1:32:40 them and get them built into the site.
1:32:43 Uh I'm really excited about this now.
1:32:46 I'm really looking forward to seeing all
1:32:47 this come together uh into a real typing
1:32:50 game.
1:32:50 Uh and uh tomorrow I'm going to show
1:32:52 this to my son and see if Eddie likes
1:32:55 it. Another prototype. Uh this one is
1:32:58 like an RPG or something.
1:33:01 Uh R
1:33:02 R what? Ring.
1:33:05 Ring.
1:33:06 Ring. Oh, oh, uppercase. Okay. Ring,
1:33:10 bell. Ooh.
1:33:13 This is dawn. Ooh. Okay. Yeah, it's
1:33:18 showing me the shift. Uh moon shine. So,
1:33:21 it's getting more advanced, right? Uh
1:33:24 vault. Wait. Vault open. Okay. Okay,
1:33:27 that's done. Uh approve.
1:33:30 Um now, after I played a few of these
1:33:33 games, um I realized one problem. Like,
1:33:37 uh are those difficulty levels actually
1:33:39 lining up uh to like a really nice
1:33:42 progression, right?
1:33:44 Uh we can't like have like too many easy
1:33:46 games. Uh what's this? Slurp. Slurp.
1:33:51 Oh.
1:33:52 Oh, okay.
1:33:55 Uh Oh, this is nice. This is nice.
1:33:59 Hatch. Cool. Clean. I really like these
1:34:02 games. Uh they're they're pretty
1:34:04 awesome. Uh what is this? F J Uh wait.
1:34:08 Oh, I need to focus on this first. J K D
1:34:13 K
1:34:19 Oh, cool. Um tile drop. Okay. Uh add a
1:34:25 standalone four row typing puzzle. Oh,
1:34:28 this is this one. Oh, yeah. So, so the
1:34:30 the real PR is that is here.
1:34:33 Uh this is uh like yeah, earlier it was
1:34:35 a prototype. Let's watch the video and
1:34:37 see if it's working correctly. Yeah,
1:34:39 okay. Yeah, it's working well. Let's
1:34:42 merge.
1:34:43 Uh this one. Oh, another prototype. Web
1:34:46 swing. Oh. Spider-Man
1:34:49 catch
1:34:51 the wind.
1:34:54 Oh, wow. That animation was good. Fly
1:34:58 past the train.
1:35:01 Wow. The rooftops
1:35:04 glow.
1:35:05 Wow.
1:35:07 Wow, wow, wow. This is nice. Um wow,
1:35:11 what is this? Uh poor dash. Ah, wow.
1:35:18 Wow.
1:35:20 That's so cool. Um so yeah, some of the
1:35:23 the mini games uh started coming back.
1:35:25 And now I need to make sure they are
1:35:27 like sequenced correctly.
1:35:29 Uh is any task making sure that all
1:35:33 those 24 mini games are um sequenced uh
1:35:37 correctly and lining up in terms of
1:35:39 difficulty level so that when a kid has
1:35:42 uh that has no experience uh starts from
1:35:45 this game can actually progress through
1:35:47 uh the entire journey very smoothly.
1:35:51 Uh if not, we need to bridge the gap.
1:35:55 Okay, this is just like making sure uh
1:35:57 the game remains cohesive uh after all
1:36:00 those like independent pieces coming
1:36:02 back, right? So, um that's a very
1:36:04 important thing to have.
1:36:08 Yeah, so this is like uh this is an uh
1:36:11 the jumping one already done.
1:36:13 Uh yeah, so I basically just like merge
1:36:15 these PRs. Uh you see like uh I am
1:36:18 clicking merge for every single one of
1:36:20 them, but I actually don't think uh I
1:36:22 need to like look at every one of them
1:36:24 because uh the implementation pretty
1:36:25 much just like match what we uh planned
1:36:28 as a prototype. Uh so I'm going to tell
1:36:30 FirstMate uh from now on uh the PRs that
1:36:35 are implementing a mini game that I
1:36:38 already approved uh as part of its plan
1:36:40 do not need to ask me for merge. Uh it
1:36:43 can just merge by itself.
1:36:46 Um yeah, so the nice thing about
1:36:47 Infinity is like all kinds of
1:36:49 preferences uh or this kind of uh
1:36:52 permission handling, etc, etc.
1:36:54 Everything I can just talk to FirstMate.
1:36:56 You see FirstMate sending signals to
1:36:58 every single one of those crewmates is
1:37:00 telling them, hey, you can merge the PR
1:37:03 by yourself now. You don't need to ask.
1:37:05 Um so that's basically how this uh
1:37:07 works. It's very flexible. There's no
1:37:09 like hard rules. A lot of those settings
1:37:12 and hard rules are uh something you can
1:37:14 override through instruction.
1:37:16 Um the real um uh thing that cannot be
1:37:19 overridden uh is usually related to
1:37:22 security, uh to secrets, uh this kind of
1:37:25 approvals uh that cannot be overridden.
1:37:28 Yeah, so here we can see, right? Uh
1:37:30 adding this uh this one, uh it said
1:37:33 merged on its own. So it's not asking me
1:37:35 to click anymore. Uh so now I can just
1:37:37 like go grab a coffee uh or do something
1:37:40 else and come back and all the PRs will
1:37:41 get merged.
1:37:44 Yeah, speaking of which, I'm actually
1:37:46 going to go get some coffee. Uh it's a
1:37:48 little bit late in the night. I need
1:37:50 some coffee. Uh so I'll come back in a
1:37:53 bit and hopefully by the time I come
1:37:54 back, everything is done.
1:37:56 Okay, I'm back. Uh we have a lot of
1:37:58 cards now. So, um when there are a lot
1:38:01 cards, uh an easy way to understand like
1:38:05 what what they are is to have this list
1:38:07 view. Uh so when you do this list view,
1:38:09 it's like becoming like a Gmail inbox
1:38:12 kind of view.
1:38:13 Uh so I can see like a lot of those are
1:38:15 just like those mini games being
1:38:16 completed, right? Uh so I can like just
1:38:18 check them off. Uh I don't need to look
1:38:20 at them. Um but I'm very excited about
1:38:22 this one uh because this is the video
1:38:23 skill.
1:38:24 Uh I want to see what that is now. Okay.
1:38:27 So this is uh Fable's uh response, okay?
1:38:31 Uh scripts are enough, okay? Um no need
1:38:35 to have a combine tool, okay.
1:38:37 Um
1:38:38 under what a person gets, uh
1:38:42 deliverable. Okay. Okay. Now there is
1:38:45 the lavish interactive artifact. Okay.
1:38:47 Okay. This is great. Uh this is the uh
1:38:51 the the the report that uh the Fable
1:38:54 created skill will get. Um so this is
1:38:58 looking better, right? This has got a
1:39:00 video timeline here uh to help uh the
1:39:03 user understand like how this video
1:39:05 breaks down into different parts. Uh
1:39:08 it's got like colors, uh structure,
1:39:11 color changes, detected car cuts,
1:39:15 loudness. Okay. Yeah, this is much
1:39:17 better. Um
1:39:20 this uh is much, much closer. So if if
1:39:23 we compare this, right? Uh this is
1:39:25 Fable's uh creation. Uh oh, it's got
1:39:29 closer looks as well. Okay. So this is
1:39:31 Fable's creation. Uh where is the
1:39:33 Astra's? Astra's? Yeah, this is Astra's.
1:39:37 This is uh just like not as good, right?
1:39:42 Uh so like sorry Astra, like this is uh
1:39:45 not the same thing. Um I think this one
1:39:48 is much, much more professional looking.
1:39:51 Um so I think I'm going to abandon the
1:39:53 Astra one and just like double down on
1:39:55 Fable and have Fable refine this, right?
1:39:58 So uh I'm going to give some feedback uh
1:40:00 to this one. Okay. Uh I am going say
1:40:06 I think your overall approach with um
1:40:09 the lavish artifact is right. Uh I like
1:40:11 the structure of that page, um but I
1:40:14 think we should do a more thoughtful um
1:40:17 UX design for this whole page layout.
1:40:20 Um and uh including the look and feel as
1:40:23 well. I want this to look clean and
1:40:26 elegant and minimal, um kind of like uh
1:40:29 a studio, um an Adobe product uh maybe,
1:40:32 um but not that complex, uh not like
1:40:35 overwhelming.
1:40:36 Um so yeah, think about uh how we create
1:40:39 a really clean look uh for this. And um
1:40:43 and make sure that users who are using
1:40:45 this skill do not have to recreate this
1:40:48 whole like studio interface every single
1:40:50 time they use the skill.
1:40:52 Um a lot of this should be built in
1:40:54 components that can be reused by the
1:40:55 skill, right? So, uh so the report uh is
1:40:58 very efficient to create.
1:41:01 Okay, um that's probably like the most
1:41:03 important feedback I'll give uh to Fable
1:41:06 on this.
1:41:07 Let's see whether Fable has other
1:41:08 questions, right? Uh so uh I think Fable
1:41:12 is really good at this. Um it nailed a
1:41:17 lot of these aspects. Uh so yeah, uh
1:41:20 I'll probably just like give the
1:41:21 feedback and let it iterate on this uh
1:41:23 on this interface
1:41:26 so that we can like make this a little
1:41:27 better. Um I think we're almost there.
1:41:29 Um I think once it's done, uh I will
1:41:31 have it build it and then we will use
1:41:34 the Apple YouTube video uh to test
1:41:36 whether this is actually working. Okay.
1:41:38 So this is uh Fable's thing.
1:41:41 Um this is another mini game. Uh it's
1:41:43 done. Uh a beginner's path through all
1:41:47 24 mini games. Okay. No earlier task
1:41:50 covered all 23 transitions. Uh so I
1:41:53 would connect 20 Yeah. Um untimed
1:41:56 practice before each new skill.
1:41:59 Uh okay.
1:42:04 Uh okay. Build the sixth chapter path.
1:42:08 Um
1:42:10 So it's trying to line up uh this the
1:42:12 difficulty level of every single mini
1:42:14 game. Um I think it's like an overkill
1:42:17 to do this uh like with so many
1:42:20 individual tasks though.
1:42:22 Um I think
1:42:24 uh we should uh like do this uh as a
1:42:28 single task.
1:42:30 Um
1:42:32 or
1:42:35 Yeah, I guess like individual task is
1:42:37 better because it they can paralyze uh
1:42:39 like all this can start at the same
1:42:40 time, right? Uh and once the first 13
1:42:43 finished, uh then the 14 one starts.
1:42:45 Okay, okay. So it's actually a good
1:42:47 plan. Uh I I was overthinking. Okay, and
1:42:50 uh we have these two cards here. Um one
1:42:53 is the Astra's version of the video
1:42:55 skill, which I don't think I need. Uh so
1:42:57 I'm going to tell Astra to abandon this
1:42:59 one. Uh abandon. Okay. Yeah, so uh now
1:43:04 uh the fable version uh is still being
1:43:06 worked on. Uh it's redesigning the board
1:43:08 uh with a more clean studio look. Uh so
1:43:12 we'll see what that looks like.
1:43:14 Actually, now I wonder has the website
1:43:17 already been published?
1:43:20 Have we already deployed the website? Uh
1:43:22 can I already visit it?
1:43:25 Yeah, let's see. Um because I think we
1:43:28 did the main branch CI pipeline, right?
1:43:30 And we did API keys etc. Uh it's not
1:43:34 public yet. Okay, okay. Uh okay, that's
1:43:37 good. Uh it took the right approach. Uh
1:43:39 don't make it public yet. Um
1:43:42 Can I try it? Oh, so there's no public
1:43:45 address yet. Okay. Uh so we'll wait.
1:43:47 We'll wait for the domain setup. Uh
1:43:51 garden grow.
1:43:53 Uh yeah, these are just the games. While
1:43:55 we wait for the work to finish, uh let
1:43:57 me maybe uh give you a tour around the
1:43:59 settings uh because this is where a lot
1:44:01 of the interesting capabilities uh live.
1:44:04 Yeah, so there are some general settings
1:44:05 here. Uh and there's like appearances.
1:44:08 Uh this is where you can change the
1:44:10 size, um like how cards show up, etc,
1:44:13 etc. And then there's like themes as
1:44:15 well. There's many, many built-in themes
1:44:17 and then you can describe your own. You
1:44:19 can just like prompt it and ask for your
1:44:21 own theme. Uh there's font as well. Uh
1:44:24 and it's also got a many languages
1:44:26 already translated. Uh there's music as
1:44:29 well. Uh so I'm probably not going to
1:44:31 demo it here, but uh you can turn on
1:44:33 ambient music uh and Infinity will
1:44:36 procedurally generate the music for you
1:44:38 as you work.
1:44:40 Uh and there's different styles. Uh you
1:44:41 can also ask for your own music, uh
1:44:43 which is really fun to play with. Um
1:44:45 there's panels. These are the panels
1:44:47 that we built ourselves and some of them
1:44:49 are built-in panels.
1:44:51 Uh so you can decide where they go and
1:44:53 whether to show them or not. Uh there's
1:44:55 key binds. Um so it comes with a few
1:44:58 presets. Uh so Vim, Emacs, VS Code,
1:45:01 Tmux. Uh so these common key binds come
1:45:04 with the uh their familiar presets, uh
1:45:07 but you can change any of them here uh
1:45:08 down below.
1:45:11 Um there's projects. Uh these are the
1:45:12 projects that we created, uh typing
1:45:14 game, uh video reverse engineer. Uh so
1:45:17 you can manage your projects in here. Uh
1:45:19 each project can have multiple repos,
1:45:22 which is really nice when you have a
1:45:24 collection of repos that belong to the
1:45:26 same domain. Uh so this is very
1:45:28 convenient when you manage all the repos
1:45:30 through the same set of settings. Uh you
1:45:32 can also have tags. Uh I'll probably
1:45:34 like do another video just to talk about
1:45:36 this because this is super useful.
1:45:39 Um and then there's the intelligence tab
1:45:41 where we look at the subscriptions uh
1:45:44 and models. Uh this is where we play
1:45:46 with model routing. Um we can change
1:45:48 different models uh to be used for
1:45:50 different type of tasks.
1:45:52 Um there is also um this decision
1:45:54 models. Um so um these are the use cases
1:45:57 that we can use uh with a decision
1:46:00 model. A decision model is like Jeff, uh
1:46:02 those kind of system one models. They
1:46:04 are really cheap, really fast, uh much,
1:46:07 much cheaper than LLMs, uh and they can
1:46:09 handle a lot of these uh important use
1:46:12 cases in the experience. Um there's
1:46:16 runbooks that I showed earlier. Uh this
1:46:18 control the behaviors of both the first
1:46:20 mate and crewmates uh in Infinitary.
1:46:23 Um you can create your own, uh so you
1:46:25 can just ask first mate to create
1:46:27 whatever runbook you think uh needs to
1:46:29 be a repeated behavior uh in your crew.
1:46:32 Uh there's the usage tab as well. Uh
1:46:34 this is where you can track your usage,
1:46:36 your token usage. Um and uh once I have
1:46:39 more data, once I do a little bit more
1:46:42 days, uh have more like things show up
1:46:44 here.
1:46:45 Um you can look at the breakdown of
1:46:46 different models, how how much they
1:46:48 cost. Uh so uh just this session, I used
1:46:51 most of them uh with Astra, right? Uh
1:46:53 that's what we asked. So most of the
1:46:55 cost is from Astra. Uh and there is like
1:46:58 first mate, uh how much first mate cost
1:47:01 uh and how much each project cost. Uh
1:47:03 and so far, typing game is the one that
1:47:05 cost the most.
1:47:07 Um and we can look at each individual
1:47:08 task as well. Uh so these are the recent
1:47:11 tasks. How much did they cost? Um this
1:47:13 is where you can identify some of the
1:47:15 bottlenecks uh in your work.
1:47:18 Uh so if something is costing a lot, uh
1:47:20 you should analyze uh this table and see
1:47:23 how you can avoid that. Um because it's
1:47:27 December, uh there is this wrapped uh
1:47:29 report uh which you can generate. Uh so
1:47:32 you can generate different types of
1:47:33 reports to showcase uh how you have been
1:47:36 uh running your crew in Infinitary, uh
1:47:39 which is really fun. Uh I shared this on
1:47:41 my X uh and there's a screenshot over
1:47:43 there.
1:47:44 Um and then there's automation. Uh these
1:47:46 are the like the loops uh that you can
1:47:48 set up to run. Uh I use this to triage
1:47:51 my open source uh issues and PRs,
1:47:54 self-improve efficiency, uh etc, etc uh
1:47:57 in my crew.
1:47:58 Uh I have maybe like 20 different uh
1:48:03 I have at least 20 automation rules here
1:48:05 uh set up on my uh work machine. Um
1:48:08 there's integrations. Uh so these are
1:48:10 like GitHub, uh Google. Uh you can
1:48:12 connect to any MCP server. Uh there's
1:48:15 few built-in ones uh like Notion,
1:48:17 Atlassian, Linear, uh Slack, uh etc. Uh
1:48:20 so these uh integrations, once they're
1:48:22 connected, uh you can just talk to your
1:48:24 first mate and they can access
1:48:26 everything there.
1:48:27 Um and there's uh secrets. Um this is
1:48:31 where you store the API tokens, etc.
1:48:33 safely. Uh so this will not get accessed
1:48:35 by anything else. And then there's
1:48:37 devices. Uh so right now, everything is
1:48:39 running on my MacBook right now, uh this
1:48:41 one single machine. But you can actually
1:48:43 uh connect more machines to this fleet.
1:48:46 Uh so you can have other machines that
1:48:48 can also take agents uh and do work.
1:48:50 Uh you can also have other machines
1:48:52 connect to this machine and control work
1:48:54 here. Uh you can also have your phone uh
1:48:56 connect to this machine as well. So
1:48:58 there's a lot of different
1:48:59 configurations you can do.
1:49:00 Uh you basically add more devices here.
1:49:03 You can add a phone and your phone scans
1:49:05 the QR code and get connected. Uh the
1:49:07 setup is very flexible. I see many
1:49:09 people having very different
1:49:10 configurations that work well for them.
1:49:12 Yeah, so this is something that's
1:49:14 different for everyone. Uh depends on
1:49:15 what devices you use. Yeah, so those are
1:49:18 like the high-level capabilities that
1:49:19 you can explore uh within Infinitary.
1:49:22 Okay, so now we have 11 cards waiting
1:49:25 for us. Let's see what they are. So most
1:49:27 of them are just the games, right? Like
1:49:28 all of them. All of them are just the
1:49:30 games, okay? So we got a lot of the work
1:49:32 done, uh which is great. Um Astra has
1:49:35 been hard at work.
1:49:37 Uh so yeah, a lot of these things are
1:49:40 getting into their place, uh which is
1:49:41 great. And we can see here in this task
1:49:44 panel, this parent task, right? This is
1:49:46 about the typing game. It's almost done.
1:49:49 It's got a lot of progress. Uh these
1:49:51 gray boxes are done and the remaining
1:49:53 steps are here. So we can just like very
1:49:56 quickly understand where are we.
1:49:58 Um and we can see here the crew, um the
1:50:00 animation, uh the crewmates are uh
1:50:02 becoming less and less, uh which is a
1:50:04 good thing. Uh so that means our work is
1:50:06 converging and we are uh almost there.
1:50:09 Oh, and I just remembered uh we had
1:50:11 these two research tasks, right? These
1:50:13 were like the original research that
1:50:15 were um exploring which mini games to
1:50:18 Uh I no longer need those, right? So,
1:50:22 um we still have two research tasks
1:50:24 about the mini game candidates uh
1:50:26 sitting there waiting for me. Uh those
1:50:27 are no longer needed because we already
1:50:29 have the mini games built, right? So,
1:50:31 let's close them. Uh there's this task
1:50:34 now, TYG73.
1:50:36 This one is fixing a timeout in the
1:50:38 worker side check. I didn't initiate
1:50:41 this. I didn't ask for it. I didn't know
1:50:43 even know what this fix is. Um this is
1:50:46 something that the workers uh the
1:50:47 crewmates found when they're doing work.
1:50:50 They found another bug that's unrelated
1:50:52 to their work, uh that's not blocking
1:50:54 their work, but it's something that's
1:50:56 worth fixing. So, they filed the task
1:50:58 and get this started. So now, this one
1:51:00 is first being reproduced and then it's
1:51:02 going to go through fix uh and verify
1:51:04 and deploy. Yeah, this is something that
1:51:06 uh happens in Infinitary. Uh when the
1:51:08 crewmates are discovering problems, they
1:51:11 don't let those problems fall through
1:51:12 the cracks. Um important problems will
1:51:15 get uh started right away.
1:51:16 Uh unimportant problems will get put
1:51:18 into the backlog uh so we can look at
1:51:21 them later. Okay, Fable came back with
1:51:24 uh an iteration on this uh visual
1:51:27 artifact.
1:51:28 Uh so this is the latest interface,
1:51:30 okay? Uh this is looking more
1:51:33 professional now. Um so it's got like
1:51:35 some uh choices uh
1:51:38 Uh yeah, these are the key choices made
1:51:41 by the original video. Uh so people can
1:51:43 quickly like uh walk through them to
1:51:45 understand uh the autistic choices. Uh
1:51:48 recipe evidence. Uh there's a timeline.
1:51:51 Good, good. Yeah, I think this is a good
1:51:52 starting point. Uh let's probably just
1:51:54 go with this. Uh there's other screens
1:51:56 as well. Um yeah, let's get this built
1:52:00 into the repo so we can start testing it
1:52:02 uh okay?
1:52:03 Um under what the person gets, that's a
1:52:05 new prototype. Yeah. Uh let's see
1:52:08 whether uh there's like more uh
1:52:11 questions Fable have for us. Uh nope.
1:52:14 Okay. So, let's see which parts uh do I
1:52:17 want to have a careful review uh to make
1:52:21 sure uh it's really robust. Uh measuring
1:52:24 scripts, uh this one I probably want a
1:52:26 careful review. Uh craft guides, these
1:52:29 are like instructions, usually don't
1:52:31 need a careful review because careful
1:52:33 review is more like detecting logical
1:52:36 errors. Uh this prompts are best uh
1:52:38 evaluated by real examples, real data.
1:52:41 Um add speech fallback. Uh no, that's
1:52:45 okay. Um this one was default already
1:52:48 checked.
1:52:49 Um optional hosted listener. Uh okay,
1:52:52 yeah. Um build the STDs
1:52:56 build the studio board kit. Uh yeah,
1:52:59 this one needs uh to be careful.
1:53:01 Um
1:53:03 okay. Publish the first showcases. I
1:53:06 think that's valuable, but I actually
1:53:09 want uh wanted to use the Apple video.
1:53:14 Um Okay, so I would just give it that. I
1:53:17 don't think we need public showcases. I
1:53:21 do want to use this as a real example to
1:53:26 walk through the skill
1:53:29 and see if it works well in practice.
1:53:34 Okay, now the proof and build. Uh that's
1:53:37 probably going to take a while um
1:53:39 because it has many steps. Some of the
1:53:41 steps have careful review and you can
1:53:44 see uh it's being like created here,
1:53:46 right? Uh so there is this parent task
1:53:48 now. Uh there's all these steps. Each
1:53:50 step has a dependency. So it's already
1:53:52 got a graph created. Um so once this is
1:53:55 done, this will start uh and this one
1:53:58 depends on those two ones. Uh so the
1:54:00 dependencies are all set up. So we don't
1:54:03 need to worry about that. I don't need
1:54:04 to think about when to start each task.
1:54:06 Uh they will automatically progress
1:54:08 through. Um so I'll collapse them uh
1:54:11 into this like progress view so I can
1:54:13 just like watch how they go.
1:54:14 Uh this is a test. Uh stop Wrangler
1:54:17 before deleting watched assets. Makes
1:54:21 sense. Uh it has no risk. Like this is
1:54:24 like really low risk change. Um yeah. So
1:54:28 I think the typing game is almost there.
1:54:31 Uh this video skill will likely take a
1:54:33 little while longer.
1:54:35 Um especially because the planning phase
1:54:37 we used Fable. Um I think by now you can
1:54:39 see a very clear difference in the speed
1:54:42 uh of response. Uh everything we ask
1:54:44 Fable to do is like really, really slow.
1:54:47 Uh everything we ask Astra to do is very
1:54:49 fast. Uh but on some of the uh like
1:54:52 nuanced problems, right? Uh what should
1:54:55 the video skill actually do?
1:54:56 Uh what should the video skill show to
1:54:58 the user? These are the things that
1:55:01 Fable I think still has better judgment.
1:55:03 And the results earlier that come uh
1:55:05 came back from Astra was just not as
1:55:08 good. So there's, yeah, still a pretty
1:55:10 big difference, I would say, uh in the
1:55:12 amount of wisdom and taste and judgment
1:55:15 between Fable and Astra right now. And
1:55:18 here there is something useful I want to
1:55:19 show you.
1:55:20 Um you can see there's a line here,
1:55:22 right? There's a line and an arrow. This
1:55:24 is a dependency line. This means this
1:55:27 crewmate depends on this one. Um if we
1:55:30 go into this uh crewmate and we can
1:55:33 actually look at uh the agent session.
1:55:36 Uh the last message from this agent is
1:55:38 saying privacy clearance is complete uh
1:55:40 and CloudFlare's HTTPS certificate is
1:55:43 active. The current homepage still shows
1:55:46 only the keyboard check.
1:55:47 I'm waiting for this other task to
1:55:49 connect the playable games before
1:55:51 requesting public launch approval. So
1:55:54 this uh task is about uh getting the
1:55:57 domain and hosting setup, right? Uh to
1:55:59 really launch the game. And it realized
1:56:02 this other task is working on the actual
1:56:04 like connecting the playable game uh
1:56:07 into the uh site. So it decided that it
1:56:09 needs to wait for this other task and it
1:56:12 used this uh dependency to model this
1:56:14 wait.
1:56:15 Um so we uh basically without like
1:56:17 looking into the details, I can just
1:56:19 immediately tell that this task is
1:56:22 blocking this one. Uh and this one needs
1:56:24 to um be the one that finishes sooner.
1:56:26 Sometimes what happens uh when I work is
1:56:28 that I will realize there's a lot of
1:56:30 crewmates all pointing arrows at the
1:56:33 same one. Uh that means there's a common
1:56:35 bottleneck. There's a blocker that's
1:56:37 like stopping everyone else from making
1:56:39 progress. And that's where I can start
1:56:41 to spend some time to dig in and see can
1:56:43 we actually accelerate that progress um
1:56:46 so that the blocker is not um
1:56:49 so that the uh blocker is not slowing
1:56:51 everyone down. Okay, uh this card is
1:56:54 ready. This is from the reverse engineer
1:56:57 video skill. Um and it's saying uh it's
1:57:00 the first change in the whole planet
1:57:02 chain.
1:57:03 Um this is turning video links and files
1:57:05 into time coded craft evidence, okay? Uh
1:57:08 so it's the script, I guess. Um it's
1:57:11 able to break down the video uh into
1:57:13 like individual frames, etc, etc.
1:57:17 Okay. Yeah, this is like just internal
1:57:19 details. I don't really care about this
1:57:21 too much. Uh what I will probably spend
1:57:23 more time looking is the uh the final
1:57:25 result.
1:57:26 Um there is this other one.
1:57:29 Uh connect 24 games. Okay, this is the
1:57:31 typing game. Uh from first F to J. Yeah,
1:57:35 so this is like connecting all the
1:57:36 everything together uh into this
1:57:39 journey. So there's like this uh
1:57:41 different part of the chapters.
1:57:44 Um yeah, so this is what we earlier um
1:57:48 we designed. Uh I guess uh I'll just
1:57:50 need to play through this to really
1:57:51 experience it.
1:57:53 Um I'll get emerged um and merging that
1:57:56 I think will unblock this dependency. Um
1:57:59 so once this is done, uh the dependency
1:58:03 uh this one, yeah, should also be able
1:58:05 to progress.
1:58:06 Uh so that's actually the final step
1:58:08 before we can get the site deployed. Um
1:58:11 so super excited. I think uh once this
1:58:15 task is closed, uh we will be able to
1:58:17 actually play this on the custom domain
1:58:19 we just bought.
1:58:21 Gemini API key. Uh okay. Uh this is for
1:58:25 testing uh the audio analysis, I guess.
1:58:28 A free tier project is sufficient. Uh
1:58:31 okay, I'll get the key.
1:58:34 All right, I got the key. Uh save this
1:58:37 into secret as well. Um
1:58:40 Download three models for local video
1:58:43 checks. Okay, what are we checking? Uh
1:58:46 to check accuracy and cost. Uh
1:58:50 Whisper. Okay, okay. It's um analyzing
1:58:53 the uh voice. Uh okay, OCR. Translate.
1:58:57 Okay. Uh total is this. Yeah, it's not
1:59:00 too big. Allow. Safari automation is
1:59:03 unavailable for the studio board.
1:59:06 Safari automation. Oh, so it's trying to
1:59:10 do live validation uh of the studio
1:59:13 page, I guess.
1:59:14 Um but it cannot automate Safari. Um I
1:59:18 think it's okay. We don't need Safari.
1:59:20 Uh we'll still test uh Chrome and
1:59:22 Firefox, right? Uh proceed without
1:59:25 Safari. Yeah. Um so yeah, whenever we do
1:59:29 a careful um change, uh use the careful
1:59:32 rigor level. The crewmate will try to
1:59:34 live validate every single thing end to
1:59:36 end.
1:59:37 Um so it's being very, very careful. Um
1:59:39 but sometimes we're okay with like
1:59:41 having some gaps in the validation. Uh
1:59:44 allow Gemini to analyze. Yeah. Uh use
1:59:47 the API key I just got. Okay, the card
1:59:50 is here. This one is asking us to uh
1:59:53 approve the publish, right? So it's
1:59:55 publishing on the website. Uh make the
1:59:58 game public. Yes, let's do it. Uh
2:00:01 permanently redirect HTTP uh and dub dub
2:00:04 dub there. Okay. It's got a lot of the
2:00:07 boilerplate setup uh done for us, which
2:00:09 is nice. Publish.
2:00:11 Let's go. Um Gemini API key. Yeah. Wow,
2:00:16 Strongtype is live. addstrongtype.org.
2:00:19 Okay. Uh it seems the game is now ready
2:00:22 to play, okay? Uh let's go check in our
2:00:25 browser.
2:00:26 strongtype.org.
2:00:28 Okay, uh the page is here. Um I think
2:00:31 want to make this page a little bit more
2:00:33 game-like. Uh okay, so I'll do more um
2:00:36 polishing. Uh let's start. Um and
2:00:39 there's a little like show me, okay? F
2:00:43 J, okay. Uh that's warm up. Uh this is
2:00:46 play. Play now. Ah, okay. Um so it's got
2:00:50 the finger um like colors and
2:00:52 everything.
2:00:54 Um it says left index tap F then lift.
2:00:57 Oh, okay. So it's pretty detailed. Uh
2:00:59 it's probably like uh it's probably okay
2:01:02 for someone who's never played before.
2:01:04 Uh let me zoom in so uh it's easier to
2:01:06 see. Um Okay. So F J F
2:01:13 J, okay. F uh F J J. Okay, nicely done.
2:01:20 Okay? Uh so it's got this like uh like
2:01:25 nice uh score when you're done.
2:01:27 Um but I think I will likely want to
2:01:29 have the achievement system be a little
2:01:32 bit more cohesive throughout the game.
2:01:34 Uh let's see what happens next. Uh this
2:01:37 one is Audi climb DK, okay.
2:01:41 Play now. Oh, it's the jump. Okay. F J D
2:01:46 K J F K D F K J D. Okay. Uh okay, when
2:01:54 it's done, it's like switching to this
2:01:56 screen. Um yeah, I feel like like some
2:01:59 of these pages definitely need more
2:02:01 polishing. Uh they can be a lot more
2:02:03 delightful. Um but the basic game loop
2:02:06 is there. Um basically you get one level
2:02:08 done, you switch to the next. Um and
2:02:10 there's some warm up you can do. Um
2:02:12 there's like show me free practice.
2:02:15 Um yeah, I think my son uh Eddie will
2:02:19 likely enjoy this uh when I show him
2:02:22 tomorrow. Uh so I'll probably just like
2:02:24 load up this website on his browser and
2:02:26 have him try this out uh and see what
2:02:28 happens. Uh it's really good. We got a
2:02:30 website up and running now. Um it's got
2:02:32 so many mini games. Uh each mini game
2:02:34 has its own art style. Uh what we made
2:02:37 uh was uh reasonable. Uh was pretty good
2:02:39 starting points. I'll do more polishing.
2:02:42 Um Now, the only thing left uh is the
2:02:45 video reverse engineer skill.
2:02:47 Um this one will likely take a little
2:02:50 bit more longer because uh I think uh
2:02:53 analyzing the real example, uh the real
2:02:55 Apple video will likely take some time.
2:02:58 I'll probably do this on my own time and
2:03:00 uh get this reverse engineer video skill
2:03:03 published once it's good. Hopefully
2:03:05 today, I have given you a good look into
2:03:07 how I work with my agents now.
2:03:09 Um how I articulate inputs uh to a
2:03:12 single orchestrator first mate. How I
2:03:15 apply my judgment uh and give feedback
2:03:18 to the agent uh one decision at a time.
2:03:20 And how I use Infinitary as a harness to
2:03:23 really make things easy for me. I hope
2:03:25 you all enjoyed this video. I will drop
2:03:28 links in the video description so you
2:03:29 can find everything I mentioned. Thank
2:03:31 you for watching and see you next time.
