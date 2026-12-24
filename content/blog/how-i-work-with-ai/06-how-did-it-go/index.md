---
title: How Did It Go?
slug: how-did-it-go
date: 2026-12-27
description: When an AI tells me something is fixed, I don't argue and I don't take its word. I ask for the next real run. Five days of a bug that kept getting fixed taught me why.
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
  alt: An alarm clock beside a small blank canvas on a wooden table, with the sun rising in the window behind them.
  caption: ''
  relative: true
draft: false
---

My AI artist ran on a schedule each morning and kept failing to produce any work. At least four times, Claude declared the issue resolved, only to be disproven by the next real scheduled run. Every fix worked when tested by hand, but failed in production.

## Your guesses have been wrong

For a little bit of background, this was an [AI artist agent](/blog/blind-feedback-to-an-ai-art-agent/) that I started running. Each day, it generates a piece of artwork with the freedom to select the subject and other aspects, then evaluates it.

It is scheduled to run, and it was supposed to be triggering the Mac drawing program [Draw Things](https://drawthings.ai/) in the background, which would use a local model to make an image.

Every day I would come in afterwards and look for the image. It wasn't there. I'd consult the LLM to diagnose what happened with the scheduling. It would say, "Oh, I found this thing, and it was this or that." Or, "I think it's this." One time it was like, "I have no idea." And I was like, "Okay, well, I think it's this or this."

That would have been, I guess, on day three. After the third time, it was manually running because it hadn't run the scheduled run that morning.

I felt like: hey, you're not really looking at all the options, and you are definitely not fixing the issue. That means you're not testing this very well. You're coming up with a guess, and your guesses have been wrong.

## They have some grace the first time

If I asked someone to schedule something and it didn't get scheduled, they have some grace the first time. It's like, okay, well, I didn't realize this thing. You kind of expect it to fail day one.

Then day two, and it fails again. And you're like, okay, give it another shot. But let's feel pretty solid about it this time.

With each successive time, you're going to maybe ask a few more questions, and ask for a little bit more proof as you go forward. There is similarity between both: in this case, the LLM doing the work, and [someone who might be working for me](/blog/i-got-tired-of-explaining-myself/).

The ask gets a little crisper as time goes on. As you are asking questions and asking for more and more detail, you get more and more specific. You're looking for the LLM to come up with the solution.

If it seems to be off track, when it says, "Well, it's this thing," you challenge it. "I've been trying this over and over again, but it hasn't worked." "But it's got to be this." Then you guide it. You say, "Okay, we've got these other alternatives that we've already discovered. I think it could have to do with this. Could you look into that?"

Again, that's somewhat like you would do with someone you're working with.

## It wasn't my area of expertise

I have used cron before. I've used Windows Scheduler, but I hadn't used `launchd` scheduling on a Mac. And I hadn't done it in conjunction with Draw Things.

A lot of the hypotheses that the LLM came up with had to do with some sort of powering down of the GPU that was happening in the background, because the Mac was on standby when it triggered. A lot of intricate details that I really wasn't familiar with.

So it wasn't my area of expertise, and [I let it make decisions](/blog/i-describe-the-goal-and-say-make-it-so/).

## I'm just going to check tomorrow

This isn't a high-priority project. It's not something that, if it fails to run for even a full month, anything's going to fall apart or break. It's more of a hobby, an experiment.

So I'm not going to go in and check all the details and make sure it's all working. I'm just going to check tomorrow. Did it run? Did it not? Were there any issues?

But also, you can put in things to check. I've got a number of hooks on my commits that run to ensure the integrity of the code and validation. There are tests, that sort of thing. You can utilize some of that as well to ensure that changes that the LLM makes are at least within certain guardrails.

And then, if it's not a high priority, see if it works. And if it doesn't, go diagnose it again. Rinse and repeat.

As for my AI artist, the LLM eventually ran out of guesses and gave up. I asked it to go investigate one more time, it figured it out from there, and it's all solid now.
