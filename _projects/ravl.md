---
layout: project
title: RAVL
subject: agents
date: 23 Sep 2026
redirect_from:
  - /projects/ravlgpt/
screenshot:
  src: /assets/img/projects/ravlgpt@0,25x.jpg
  srcset:
    1920w: /assets/img/projects/ravlgpt.jpg
    960w: /assets/img/projects/ravlgpt@0,5x.jpg
    480w: /assets/img/projects/ravlgpt@0,25x.jpg
caption: A small open-source library for loops that run once, check their own result, and leave guidance for their next run.
description: >
  RAVL (Reflect, Act, Verify, Learn) is a small open-source library and protocol for loops that hold a problem, run once, check their own result against declared criteria, and get cheaper and more reliable with each run.
links:
  - title: GitHub
    url: https://github.com/KevinT/ravl
---

**RAVL (Reflect-Act-Verify-Learn)** is a pattern I designed for iterating on a problem statement in an emergent, self-learning and auto-federated way, using the power of agentic tooling. 

I can be applied to scenarios where an outcome is desirable, but the mechanisms to achieve it might need to be discovered, or what worked in previous attempts stops working because of a change in the systems being depended on.

A RAVL loop starts with one goal: a desirable outcome, and (optionally) criteria to tell whether it has been achieved. Each run of the loop starts by **reflecting** on what it knows, **acts** once, **verifies** the result against any provided checks (or creates it's own), and learns something addressed to its next run. 

A RAVL loop is able to generate code, including writing and executing sub-loops, and it learns from it's child and sibling loop's runs. It can never start or rerun it's own loop itself.

[ravl][github-repo] is the library that implements it. You write a loop in plain language, run it from the command line, and the configured agent (Claude, Gemini etc) does the work inside each attempt. By default, loops inheret configuration from their parents, but you can configure each loop independently.

Unless configured otherwise, once a loop has met its success criteria, the working procedure is kept and runs deterministically until it stops producing the desired outcome, at which point it will go back into a learning mode and rewrite it's implementation.

When a loop is missing something it can't figure out on it's own, it asks you a question and carries on with its best assumption.

RAVL is released under the MPL-2.0 license.

The idea I'm currently building it around is that a loop breaks a big problem into smaller problems, never into the steps of a big solution. Each smaller problem is a loop of its own, with a result that is useful by itself, and they are solved in the order of what they teach.

This is the second version. The first, [RavlGPT][ravlgpt], grew to about 30,000 lines of framework code in 2025 and taught me a lot about what doesn't work. It also didn't make the most of what modern agents are now capable of.

I started again from the foundational concepts in September 2026, porting none of the v1 code. I've written up [what I learned and why I rewrote it](/blog/professional/2026-12-20-ravl-what-i-learned-and-why-i-rewrote-it/).

I first wrote about the underlying idea in [Agents, Paradigms and Strange Loops][agents-post].

[agents-post]: /blog/professional/2025-09-19-agents/
[github-repo]: https://github.com/KevinT/ravl
[ravlgpt]: https://github.com/KevinT/RavlGPT
