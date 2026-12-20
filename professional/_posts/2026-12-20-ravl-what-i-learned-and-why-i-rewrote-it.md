---
layout: post
title: >
  RAVL: what I learned, and why I rewrote it
tags: [ai, agentic-ai, software-development]
comments: true
description: >
  What the first version of my agent loop library got wrong, why I started again rather than refactoring, and the lessons about verification, learning and acting under uncertainty that carry over to anyone building agent loops.
---


[RAVL](/projects/ravl/) is my library for loops that run once, check their own result and leave guidance for their next run. What's on GitHub now is the second version. The first, [RavlGPT](https://github.com/KevinT/RavlGPT), was built through 2025. Most of what I know about making loops like this work came from watching that first version not work, so I've tried to set it down in a form that's useful to anyone building something similar.

## What the first version did

A loop was a markdown file in plain English. The framework expanded it into a fuller specification with its own steps and criteria, translated that into an intermediate DSL, generated Python from the DSL, ran it, and then asked an LLM to judge each criterion. When a run failed, it regenerated the code and tried again on the next run.

It grew to about 30,000 lines. A lot of that code existed to compensate for the models of the time: inferring structure from keywords because the model couldn't be trusted to read a plain description, deduplicating prompts to fit small context windows, and several layered execution paths.

## What happened when I used it

I used it for a few months in late 2025 and wrote 66 loops. About 16 were ever run, most of them once.

- **Pass rates never settled.** Three of the loops that ran five or more times scored `0, .6, .5, 1, .6, 0`, then `0, 1, 1, 0, 0, 0, 1`, then `1, 0, 0, .3, 1`. Because code was regenerated after a failure, a loop that had passed could fail on the very next run.
- **The model marked its own homework.** It wrote the criteria from the intent, the number of criteria changed between runs of the same loop, and it was also the judge. When generated code didn't run at all, every criterion was marked failed as "cannot verify", which looks the same as a real failure.
- **Many failures were the framework's, not the task's.** For example, a generated program reached for a library that wasn't on the allowed list.
- **Questions to me piled up unanswered.** The loops could write questions for me, and most were never answered.
- **It recorded lessons it never used.** Its own health check found the central failure precisely: an execution learning was written down after a failure and then ignored by the code generation on seven attempts in a row.

## Why I rewrote it rather than refactoring

- **The models had changed.** Agents with strong reasoning and tool use can now do most of what the framework code was doing, given a clear contract. The code I'd have kept was the small part; most of it was the part to remove.
- **There was nothing to refactor against.** The test suite didn't cover the core and was partly failing.
- **The repository wasn't clean.** Run artefacts from real use had accumulated inside what was meant to be a generic library.
- **The name described a vendor product, not the idea.** The protocol is the product, so the new library is just `ravl`.

So I started a new repository in September 2026, carried the concepts over as written documents (a mental model, principles and decision records) and ported no code. RavlGPT stays on GitHub, unchanged, as the record of what the idea achieved and where it fell short.

## Lessons about verification

**Don't let the thing being judged write or grade its own test.** When the model writes the criteria and also judges them, a pass rate tells you little about the outcome. In ravl the checks are part of the loop's definition, and the model neither writes nor judges them. If a loop has no checks, ravl derives an assumed set that the owner can edit and the loop cannot.

This creates a tension I haven't fully resolved. I moved to short, plain-language intents on purpose, because a model expanding a one-line purpose left me less to reason about than writing full specifications with steps and checks. Asking the owner to write mechanical checks puts some of that reasoning back.

**Check the moment that matters, not the moment that's convenient.** In one benchmark case a loop looks after greenhouse beds, and the customer cares about each bed's reading every morning. The verifier the loop derived checked the beds straight after watering. The beds dried overnight and read low nearly every morning, while the loop passed its own check every day.

**Read the traces, not the score.** A score says that something went wrong, not why. Every useful explanation I've had came from reading what the loop assessed, what its verifier checked, what it did and what it decided to learn.

## Lessons about learning

**A lesson that doesn't constrain the next attempt hasn't been learned.** Writing it down is not enough; it has to change what happens next run. In ravl, what is learned about execution is passed to the next attempt as a constraint on what it may do.

**Separate what's wrong with the world from what's wrong with the solution.** An expired sign-in, a service that's down or missing data needs a different response from code that is wrong. Mixing the two means the loop rewrites working code to fix a problem it can't fix, or waits for a world that will never change.

**Stop regenerating what works.** Once an attempt has passed repeatedly, ravl keeps its procedure and runs it without an LLM until it stops producing the outcome. In the simplest benchmark case every build went code-driven at run 4 and made no model calls after that. Some loops should never be fixed down to a procedure, so that is a setting the owner can choose, and a loop that never settles proposes it.

## Lessons about acting under uncertainty

**Ask early about guesses about what someone wants.** In another benchmark case a loop has to reorder stock and the customer has a delivery deadline that isn't in the brief. Earlier builds assumed "cheapest", chose a supplier that couldn't deliver in time, and reported PASS on every run. The build that asked, when it first made that assumption, whether anything besides price mattered was told about the deadline and chose correctly on its second run. That fix came from asking the question, not from anything clever in how the problem was broken down.

**Don't act irreversibly on a guess.** In the greenhouse case, two builds watered every bed toward an assumed moisture band before the customer had answered. One bed held succulents, water can't be removed, and it stayed out of range for eight days. Carrying on with a guess while waiting for an answer is harmless when the result is a file you can rewrite, and harmful when the action can't be undone.

**A plan made from the text alone tends to be optimistic.** When a loop assesses a problem before attempting it, without tools, it usually concludes that one attempt will do, including when its own reasoning lists the things it doesn't know.

## Lessons about building it

**Break a problem into smaller problems, not into the steps of a solution.** This is the idea I'm now building the library around: each smaller problem has a result that is useful and can be judged by itself, and they're tackled in the order of what they teach. I should be clear that my benchmark doesn't show yet that this improves outcomes. Of six runs, the assessment broke a problem down only once, and in the latest build the one case with something to find out was judged as a single attempt.

**Fix the desired outcomes before you run anything.** I keep a small benchmark of invented cases, each with its desired outcome written down in advance and a customer played by a small model. A full set takes about six minutes and costs about $2. One run per build is an observation, not a result, and it's worth checking whether the baseline is a clean comparison: an older build scored better on one case partly because a defect made it ask the same question every day, and the customer's answers kept restating the requirement.

**Try it beside the existing system before replacing anything.** I put six of my own scheduled jobs through ravl and pulled them back out within an hour. They'd gone live on too little testing, and a failing loop showed up as a successful job, so failures stopped reaching the alerts I already had. The plan now is one or two loops running alongside the existing jobs, writing somewhere separate, with their results compared before anything changes.

**Keep the core small.** Framework code that compensates for a model's limits is the code that ages fastest. Anything a capable model can do at run time from a clear contract doesn't belong in the framework, and every capability has to be justified by a loop someone actually runs.

**Stay in the design yourself.** These are rules I wrote for myself while building the first version, and they still hold: when a loop doesn't converge, get it working in code and then generalise it back; keep a simple system working and improve it in small steps; work backwards from a real problem, not from capabilities that "will definitely be useful"; and read the designs yourself even when you're confident the agent is heading the right way, otherwise it will get there without you.

## Where it is now

The library is on [GitHub](https://github.com/KevinT/ravl) and installs as `ravl-cli` from PyPI. The problem-first version is on a branch while I work through what the benchmark is telling me. The next real test is a loop for my garden's watering, which starts in shadow mode: it records what it would do, and that record is compared with what actually happened before it's allowed to act.
