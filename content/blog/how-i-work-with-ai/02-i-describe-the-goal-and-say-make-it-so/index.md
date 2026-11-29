---
title: I Describe the Goal and Say "Make It So"
slug: i-describe-the-goal-and-say-make-it-so
description: I asked for an AI artist by describing what making art means to me and what I wanted it to learn. Then two words.
author:
- Jamal Hansen
tags:
- ai
- working-with-ai
- how-i-work
series:
- How I Work With AI
cover:
  image: cover.jpg
  alt: A woodblock print of a surveyor with a staff and pack looking out over a canyon at dawn
  caption: ''
  relative: true
draft: false
date: 2026-11-29
---

## Practice, feedback, repetition

I wouldn't call myself an artist, but I've made art in the past, and I've spent a lot of time drawing and painting and whatnot. For me, I found it's a practice. Everyone can do it. Some people think that some people can make art and other people can't, but I don't agree. It's practice, feedback, repetition, discovering style, discovering different ways of doing things, and then building on that and improving (hopefully).

I decided to put that to the test with a project that uses AI and [Draw Things](https://drawthings.ai/). The project gives [blind feedback to an AI art agent](/blog/blind-feedback-to-an-ai-art-agent/). The point was to see if an LLM could practice and improve by making one image a day, evaluating it, then repeating. I described how I wanted the system built and the reasoning behind it: "My goal when I sit down as an artist is to make something and learn something," rather than saying I just want to have a painting every day. I felt that that was really the whole experiment. The whole reason that I was doing it was to do it in the right way. Then once I explained the high-level reasoning behind it, I just asked the LLM to build it.

## Rather than please make me a box

I still will write a long, specific prompt at times. But now, I will not prompt in the same way, because of my [vaults](/blog/i-got-tired-of-explaining-myself/). A lot of the context is already there, so I don't have to repeat how I like to work every time. What I tell it is what's special about the project, what makes it unique, rather than please make me a box to put things in.

## Leave the door open

When working on a project with people, I will try to give some background, give the ask, give the expected outcome, but then let the person fill in the blanks and ask the questions. When you're handing off a project, you don't always necessarily have all the answers yourself, and the person you're handing it to doesn't have all the questions you have. So I try to have a conversation at the beginning to be able to level set and give the high-level picture, and give some context and the expectations. Then leave the door open for further conversation, once more is known. With the art project, the AI had a few questions, but ultimately the background changed the way it had originally coded the project. It didn't understand why I wanted it the way I did, so I suppose the background raised and answered unasked questions.

## Make it so

Saying, "Make it so", is kind of tongue-in-cheek, going back to a little Star Trek reference with Captain Picard. I wrote this draft before Sir Patrick Stewart, who played Picard, passed, and the line feels different now. So sad that he's gone. But it felt like the right thing to say at the time. I described how I wanted the art project to work, and why. Gave the command and left the implementation details up to the LLM. It came back picking a theme, palette, medium, and technique for each piece, and keeping a practice file of what it's stretching toward. I described what I do; how it would do that wasn't in my ask. It's [vibe coding](/series/i-vibe-coded-and-lived-to-tell/), and it's low stakes. I would be more careful if the code was going to be used for something mission critical rather than a pet project.

## It didn't listen at first

I was kind of surprised that the LLM missed on the art project at first. When I first started out, I hadn't explained my thoughts and why I wanted it the way I wanted it. I just asked for a new picture each day and gave some requirements about reviewing, scoring, and storing metadata, etc. But then when I asked about features, or pointed back at the initial requirements that I laid out, the LLM was like, "Oh yeah, that's pretty interesting. I like that. I'll go make the updates." It hadn't followed all of the instructions, and didn't until I laid out my reasoning.

For someone starting out, I think that there'd be a lot of iteration and learning when interacting with AI. There'd be a lot of maybe false starts or wrong directions. Like learning to draw, wherever you start, if you keep going, you get there eventually.

## We're still in the early days

So far, the art agent has been an interesting project. The output hasn't been, yet: the first week's pieces scored a 2 and a 1. But it's a long-term project, and I'm trying to see if it will grow and learn and find some sort of style based on feedback. We're still in the early days.

I think that's the whole point, right? When we start out something, we're not good at it. And the point of the experiment was to get feedback and improve, and see if an LLM that's generating art could do the same thing.
