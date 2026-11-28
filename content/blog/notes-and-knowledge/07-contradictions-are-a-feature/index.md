---
title: Contradictions Are a Feature
slug: contradictions-are-a-feature
date: 2026-11-28
description: When a new source disagrees with an old note, my wiki files the argument instead of overwriting it. One of the ones it settled taught me that temperature=0 is not deterministic.
author:
- Jamal Hansen
tags:
- obsidian
- ai
- learning
series:
- Notes and Knowledge
cover:
  image: cover.jpg
  alt: Coastal sunset over rocky shoreline with cypress trees framing a dramatic cloudy sky
  caption: ''
  relative: true
draft: false
---

*Last time I wrote about [the 614 notes my wiki kept that I didn't want](/blog/six-months-of-an-llm-maintained-wiki/). Same six months, same system, opposite result: here's the part that worked.*

## What I used to do when a source disagreed with me

It depends on what it was. I might just take the old source at face value and say the new source doesn't know what it's talking about. Obviously, that's challenging my assumptions, so I don't believe it. It has to be wrong.

Or maybe I look into it and find out that my old assumptions were wrong and the new ones were actually right. And then I changed. An example of this would be how to release Python software. I used to do pip, requirements.txt, and virtual environments all manually, but then uv came along. And hey, that's better.

But then there's a third category as well where there's just some nuance between the two. One is sometimes right, the other's sometimes right. You need to understand the nuance and do some research to choose the right one, because you oversimplified the concept.

## What the vault does instead

When there is a contradiction, the process will create a tension note. The tension note will point to the two contradictory things. And then it can go and look for supporting evidence for either claim, or it can find out that maybe there's some nuance there, and then understand which one's correct. It tries to resolve the tension in a good way, either through learning and better understanding or correcting errors that were there.

Opening a tension note can be interesting. Because maybe it's something that you didn't realize had some contradiction to it. Maybe you didn't realize there was some tension there. And then you can dig into it and learn something.

## The one that got me: temperature=0

When learning about LLMs, I'd read the book *Hands-On Large Language Models*. It is a really good book that taught me about a lot of things, like the concept of temperature. Temperature controls how often an LLM picks something other than its single most likely next word. At zero, it always picks the top one. I believed that temperature equals zero meant that it would return the same answer if you asked the same question multiple times. Based on the same context, the output of the same prompt would be the same each time that you asked it.

When a tension related to temperature came up, the vault researched it, and I found out that temperature equals zero doesn't mean the same text will be generated each time. The same prompt can produce different outputs depending on how the server batches requests. It's a server-side behavior, not a setting you control. I called it out and said, "Are you sure?" And it said, "Yes," and then I learned something. I thought it was surprising, because I thought that was the entire intent of temperature zero.

I'm grateful that I learned something, but at the same time, the concepts that I was building my knowledge on were a little shaken, and I didn't feel like I knew as much as I did before, even though technically I knew more.

Clearly, I didn't know everything there is to know about temperature or LLMs, and I still don't.

## The one that's still open

One tension that I'm still not sure of the answer to has to do with populating a vault, and what goes in vs. what stays out. When populating a vault, is it best to capture everything and actively prune or to be selective with your entries? I think maybe both are valid, just at different points in your phase. You want to capture everything first and process later, but then go through and clean it up once you know what you're looking at and once you have a little bit more knowledge. Do you spend the extra tokens to capture things you don't need so that you know what you do need? I'm unclear. Maybe you still should capture everything first. So I don't know that that tension is closed. Maybe it's not even really a tension. There's more nuance there than seems to be at first glance.

## Why the tensions worked and the pipeline didn't

The tensions worked. The pipeline, the steps each new source goes through before it becomes notes, didn't.

When starting, I didn't understand the process, for the most part. I thought that I was capturing everything and making the claims, and that was what I needed to do, and that the additional steps weren't really necessary, or only needed to be run periodically. And I didn't have any feedback telling me that I needed to run the additional steps of the pipeline until at one point it said, "Oh my, you have so much stuff that you need to change." And that's when I realized I hadn't been doing it correctly.

## What's next

Contradictions aren't necessarily a bad thing. Tensions aren't a bad thing, and it doesn't necessarily mean that there's a right or a wrong answer. Sometimes it can, and sometimes it just means that there's more to discover and more to understand.

I find that "it depends" is the software developer's answer, because when you ask black-and-white questions, you end up with gray answers in a lot of cases. There's just more than black and white in reality. You can have an answer that is both correct and incorrect, depending on the circumstances and how simply you're answering. Are you answering in complete depth with absolute certainty? Or are you just answering the 95% of the time case, or the 80% of the time case?

Things have slowed down. I'm not putting as much in there as I used to. I'm focusing mostly on ideas, concepts, and where things are going, rather than actual implementations. I've also started feeding it some things that are less AI-based, from other disciplines like philosophy. We'll see what happens in another six months, maybe my process will have changed again.
