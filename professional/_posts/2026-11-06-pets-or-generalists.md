---
layout: post
title: >
  Pets or Generalists: An experience report from a year of trying to think with AI
tags: [ai, agentic-ai, knowledge-management, personal-infrastructure]
comments: true
description: >
  Everyone has a heaven and a hell version of where AI adoption lands us. This is not a prediction - it is a report on what actually happened when I built the hell version for myself by accident, threw it away, and started again.
---

![image](/assets/img/blog/pets-or-generalists.jpg)

This started as a check-in call with a colleague that was supposed to be about org structure and hiring. Instead we spent the first fifteen minutes on the AI bubble, because he'd been listening to a podcast about it and I was in the middle of a week-long, heavily AI-assisted RFP response that I was finding genuinely miserable to work on.

There is no shortage of posts predicting where AI adoption ends up. I don't want to add another one. What I can add is what has actually happened to me over the last year or so of trying to use this stuff seriously - at work, and in building a system for myself at home - and what that experience says about the heaven and hell versions of the story.

## The RFP that nobody wanted to read

Two years ago, turning an RFP around in a week would have been madness. Now we assume we can, because the competition can, and if we don't we get out-competed.

That is the first thing I've noticed from the inside. The argument for AI at the level of a single company is that it makes you faster than the other guy. But everybody has it. So nobody is faster relative to anybody else - the whole field has just sped up. We are doing more things, not better things, and there is no attrition. The fittest aren't surviving because nobody is being selected out. Everyone is just running harder.

The second thing is that competition happens at two levels that have come apart. One is perception: can we produce a document that convinces a buyer we can do the thing? AI has made that cheap. The other is reality: can we actually do the thing? AI has not changed that much at all. If we win that RFP, we will have to deploy software into a regulated environment with real compliance obligations, and the capability to do that lives in people and organisational muscle, not in a document. Reality catches up, but only after the perception has already committed you.

I wrote about the general version of this in [When Symbols Become Cheap and Reality Does Not](/blog/professional/2026-02-13-when-symbols-become-cheap/). The RFP was me living inside it.

The part my colleague put his finger on, which I had not quite articulated, was that we are now generating content faster than we can comprehend it. He was reading the AI-generated documents through an LLM because there was too much to read. So the intent goes in through a model and comes out through a model, and the humans on both ends have breadth but no depth. His question was whether, in three or four years, we will still be able to have a deep conversation about anything, or whether the process - the learning of how we got to an answer - will simply be gone.

I think that is the right thing to be worried about. The constraint on an organisation was never how much knowledge it could generate. It was how much it could absorb and apply. Accelerating generation does not help with absorption. It may make it worse, because now there is too much going around and the system is saturated.

## Hell

The hell version, for me, is that we become pets.

Not oppressed, not unemployed in a dramatic way - pets. A dog has a good life. It is fed, it is comfortable, it is pretty happy. It also has no idea what is going on. The complexity of the world it lives in is far above its level, and it has stopped trying to understand it because it doesn't need to.

I think this is already inevitable in some domains. If AI can make more money in the financial system than humans can, it will be let loose there, and the result will be a system no human understands. The financial system is arguably already past that point. It will get much worse.

## I built hell for myself first

Here is the uncomfortable part of the experience report.

About nine months ago I started, in earnest, trying to build augmented cognition for myself. The reasoning was straightforward: the models were smarter than me and getting smarter, with better memory and better context mapping. So could I extend my own brain out into digital space and have access to all of that?

It made me stupider.

Not in a dramatic way. In the pet way. The system would spin off little islands of work and understanding that floated away from me. I had outputs I could not account for. When I needed to think about something, I found I did not have the mental model for it, because the model lived in the system, not in my head. I was being fed, and I did not understand what was going on.

A couple of months ago I threw the whole thing away.

## What I built instead

The second version is oriented around me, not around the AI.

I wrote down my own cognitive architecture - the stack of layers I use to decide what matters, how I know things, how I categorise the world, and only then what tools and technology to apply. Every agent in the system is told to use that stack. The rule is literal: they use it or they get switched off.

The agents carry my values, my perspective on how things are organised, and my mental models. That changes what they are. They are not an external brain I am outsourcing thinking to. They are intelligent automation. They take big steps, and they take them intelligently, but the steps are in a direction I set and in a frame I understand.

The paradoxical result is that I have stopped trying to not think. I am being far more intentional about how I think, precisely so the AI can replicate it. And it is far more productive than the first version was.

A concrete example of what this looks like day to day. I now have a personal timeline, in my own data and under my own keys - it lives on my own machines and in my own cloud account, not with a SaaS provider. Every day it snapshots my Garmin health data, my phone's location, transcripts of calls, my Slack interactions, and any email I actually read or responded to. Anything I paid attention to or produced. There is a system of record underneath and an agent interface on top. I can ask "have I ever told Oscar about this?" and within a second get a date and a summary. I can say "I'm feeling tired today" and get back that my body battery has been dropping for a week and I have not been sleeping enough.

That is not a demo. It is the thing I actually use. It is still running on Anthropic's models, which I am not entirely comfortable with - the goal is to move most of it to self-hosted models as local hardware catches up and online costs come down. I am preparing for that rather than waiting for it.

I am now at the point of trying to package it so somebody else can set it up. It is currently spread across three machines - a personal desktop, a work laptop, and a VM in my own GCP account - and I want to get to where I can hand it over and become a customer of it myself. I don't have enough time to work on it, which is its own kind of evidence about how much it has already changed what I can do.

## Heaven

The argument that people won't be able to get jobs is the one I keep hearing, and I think it quietly assumes something I disagree with: that humans are valued for their productive output.

I think humans are intrinsically more valuable than that. Being a better father or mother. Bringing up kids well. Playing music. Making things. That capacity exists regardless of whether it fits in a job description.

So the heaven version, for me, is de-specialisation. Right now, most of us specialise narrowly in one task, perform that task for money, and try to be a whole human on the weekends. If the AI can do the specialising, I can be a generalist. I can try more things, and be more capable at each of them, because I have the specialist on call.

This is what I am actually experiencing, in a small way. I spend a few evenings a week watching my son's goalkeeper training. In that time, on a laptop, I have been building the software his coach runs his business on. Two years ago that would not have been a thing I could do in the margins of a week. Now it is. The AI is not going to replace the goalkeeper coach any time soon. It has let me solve a real problem for him that otherwise would have gone unsolved.

I do feel a loss in there. I have a robot that writes code now, and I enjoyed writing code. But if I had a robot that cleaned the toilet, I would not mourn it, and the honest position is that the closer I can get to solving the real-world problem, the better. There are more real-world problems within my reach than there were.

## Where I actually land

Nobody knows how this plays out. What I have found useful is listening to a lot of different people - a colleague's hell scenario, a podcast about ARR accounting, my own failed first attempt - and treating it like echolocation. No single signal tells you the shape of the thing. Enough of them, from different angles, start to.

It will be a mix. Some domains will go to the pets version and we should be clear-eyed about which ones. But the version I have direct experience of is this: the first time I built a system to think for me, I became a pet of it. The second time I built a system to think the way I think, I got more human, not less. The difference was not the model. It was whose mental models the system was running on.

The practical lesson from the trenches is simpler than the futures debate suggests. Vet the context, not the output. Decide what you think and how you think before you hand it to the machine. And if you find yourself with outputs you cannot account for, you are already the dog.

---

*A note on how this was written, because it would be dishonest to leave it out. The raw material for this post is a transcript of the call, captured by the timeline system described above. The first draft was produced by one of my agents, running on my cognitive stack, from that transcript. I then edited it. That is the workflow I am describing in use, with all the questions about depth and intent that come with it.*
