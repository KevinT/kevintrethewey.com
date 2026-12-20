---
layout: post
title: >
  Why I rewrote RAVL, and what I learned
tags: [ai, agentic-ai, software-development]
comments: true
redirect_from:
  - /blog/professional/2026-12-20-why-i-rewrote-ravl/
description: >
  The first version of my agent loop library taught me a lot, but a lot of the functionality became available in general purpose agents, so I started again from scratch. These are the lessons I took with me.
---

Through 2025 I built [RavlGPT](https://github.com/KevinT/RavlGPT) in my spare time, as a learning and exploration project. The first version of [RAVL](/projects/ravl/) - my library for loops that run, check their own result, and learn something for the next run. It taught me a lot, and was already practically useful for things like self-healing data ingestion nodes. But it had also become quite complex, and many of the use cases can now be better satisfied using tool-using agent capabilities like hermes or openclaw. 

But these agent capabilities still lack some of the emergent behaviours I could get in RAVL, so in September 2026 I started again from scratch.

I've learned more from that first version not working than from most of what I've built with agents, so this is me writing it down, as a marker for myself and in case it helps anyone building something similar.

## What the first version did

A loop was a markdown file in plain English. The framework expanded that into a fuller specification with its own steps and criteria, turned it into an intermediate DSL, generated Python from the DSL, ran it, and then asked an LLM to judge each criterion. If a run failed, the code was regenerated for the next run.

It grew to about 30,000 lines, and a lot of that code was there to work around the models of the time - inferring structure from keywords because a model couldn't be trusted to read a plain description, squeezing prompts into small context windows, and several layers of execution paths.

## What happened when I used it

I used it for a few months in late 2025 and wrote many loops, including some in a work context, but never in a fully production system:

- **Undesirable degradation.** Because code was regenerated after a failure, a loop rewrite might meet its criteria but not as well as the previously passing loop.
- **The model was marking its own homework.** It wrote the criteria from my intent, the number of criteria changed from run to run, and then it judged them. 
- **A lot of the failures were the framework's own.** For example, generated code reaching for a library that wasn't on the allowed list.
- **The loops wrote questions for me,** and most of them were never answered - the system wasn't able to help itself.
- **It wrote lessons down and then ignored them.** Its own health check would find an execution learning after a failure and then ignore it in the next code generation.

Many of these problems could simply go away if a loop was able to delegate some of the work to modern agentic capabilities, rather than use bare LLM calls only.  

## Why I started again instead of refactoring

Mostly because the models had changed. Agents with good reasoning and tool use can now do most of what that framework code was doing, if you give them a clear contract, so most of the code needed removing rather than fixing. On top of that, the tests didn't cover the core and some were failing, run artefacts from real use had piled up inside what was supposed to be a generic library, and "GPT" in the name tied the idea to one vendor's product.

So in September 2026 I started a new repository, carried the concepts over as written documents (a mental model, principles and decision records), and didn't port any code. RavlGPT is still on GitHub, unchanged, as a record of how far the idea got the first time.

## What I learned

### Checking results

**The model shouldn't write or grade its own test.** If the model writes the criteria and then judges them, a pass rate doesn't tell you much. In ravl the checks are part of the loop's definition, and the model doesn't write or judge them. If a loop has no checks, ravl suggests a set that the owner can edit and the loop can't.

That leaves a tension I haven't resolved yet. I moved to short, plain-language intents on purpose, because letting a model expand a one-line purpose gave me less to think about than writing out full specifications. Asking the owner to write mechanical checks puts some of that thinking back on me.

**When you check matters.** In one of my benchmark cases a loop looks after greenhouse beds, and the customer cares about each bed's reading every morning. The check the loop came up with looked at the beds straight after watering. The beds dried out overnight and read low almost every morning, while the loop passed its own check every day.

**A score only tells you something went wrong.** Every useful explanation I've had came from reading the traces: what the loop assessed, what its check looked at, what it did and what it decided to learn.

### Learning from one run to the next

**A lesson has to change the next attempt.** The first version showed that writing it down isn't enough. In ravl, what's learned about execution is passed to the next attempt as a constraint on what it may do.

**Problems in the world and problems in the solution need different responses.** An expired login, a service that's down or missing data needs a different response from code that's wrong. If you mix them up, the loop rewrites working code to fix something it can't fix, or waits for something to change that never will.

**Once something works, stop regenerating it.** When an attempt has passed a few times in a row, ravl keeps the procedure and runs it without an LLM until it stops producing the outcome. In the simplest benchmark case every build switched to code at run 4 and made no model calls after that. Some loops should never be fixed down to a procedure, so the owner can choose that, and a loop that never settles suggests it.

### Acting without all the facts

**Ask about guesses early.** In another benchmark case a loop has to reorder stock, and the customer has a delivery deadline that isn't in the brief. Earlier builds assumed "cheapest", picked a supplier that couldn't deliver in time, and reported PASS on every run. The build that asked, as soon as it made that assumption, whether anything besides price mattered was told about the deadline and chose correctly on its second run. The fix was simply asking the question.

**Don't act on a guess you can't undo.** In the greenhouse case, two builds watered every bed towards a moisture level they had assumed, before the customer had answered. One bed held succulents, you can't take water back out, and it stayed out of range for eight days. Carrying on with a guess while you wait for an answer is fine if the result is a file you can rewrite. It isn't if you're watering plants.

**Plans made from the description alone are usually too optimistic.** When a loop assesses a problem before trying it, without using any tools, it usually decides that one attempt will do - even when its own reasoning lists the things it doesn't know.

### Building it

**Break a problem into smaller problems, not into steps.** This is the idea I'm now building the library around. Each smaller problem has a result that's useful and can be judged on its own, and they're tackled in the order of what they'll teach you. To be honest, my benchmark doesn't show yet that this helps. In six runs the assessment broke a problem down only once, and in the latest build the one case with something to find out was treated as a single attempt.

**Decide what good looks like before you run anything.** I keep a small benchmark of invented cases, each with its desired outcome written down in advance and a customer played by a small model. A full set takes about six minutes and costs about $2. One run per build is an observation rather than a result, and it's worth checking that you're comparing like with like: an older build scored better on one case partly because a bug made it ask the same question every day, and the customer's answers kept repeating the requirement.

**Try it alongside what you already have.** I moved six of my own scheduled jobs onto ravl and moved them back within an hour. They'd gone live on too little testing, and a failing loop showed up as a successful job, so failures stopped reaching the alerts I already had. Now the plan is to run one or two loops next to the existing jobs, writing somewhere separate, and compare the results before anything changes.

**Keep the core small.** Most of the code I threw away was working around the limits of the models at the time, and those limits kept moving. Anything a capable model can do at run time from a clear contract doesn't belong in the framework, and every feature has to be justified by a loop someone actually runs.

**Stay in the design yourself.** I wrote these rules for myself while building the first version, and they still hold: 

1. When a loop doesn't converge, get a more specific version working and then generalise it back
2. Keep a simple system working and improve it in small steps
3. Work backwards from a real problem, not from capabilities that "will definitely be useful"
4. Read the designs yourself even when you're confident the agent is heading the right way, otherwise it will get there without you.

These are rules I recommend you generalise and apply in any agentic development work.

## Where it is now

The library is on [GitHub](https://github.com/KevinT/ravl) and installs as `ravl-cli` from PyPI. The problem-first version is on a branch while I work through what the benchmark is telling me. The next real test is a loop for my garden's watering, which will start in shadow mode: it records what it would have done, and I compare that with what actually happened before it's allowed to do anything.

If you're building something similar, I'd like to compare notes.