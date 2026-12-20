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

**RAVL (Reflect-Act-Verify-Learn)** is a pattern I designed for work that takes more than one attempt, either because the outcome recurs (a report every week, a feed ingested every night) or because nobody can say how it will turn out until some of it has been tried. A loop holds one problem: an outcome somebody wants, and a way to tell whether it has been reached. Each run it reflects on what it knows, acts once, verifies the result against hard checks rather than its own say-so, and learns something addressed to its next run.

[ravl][github-repo] is the library that implements it. You write a loop in plain language, run it from the command line, and an agent you already have (Claude Code or Codex, for example) does the work inside each attempt. Once a loop has passed repeatedly, the working procedure is kept and runs without an LLM until it stops producing the outcome. When a loop is missing something only you know, it asks you a question and carries on with its best assumption. It is released under the MPL-2.0 license.

The idea I'm currently building it around is that a loop breaks a big problem into smaller problems, never into the steps of a big solution. Each smaller problem is a loop of its own, with a result that is useful by itself, and they are solved in the order of what they teach.

This is the second version. The first, [RavlGPT][ravlgpt], grew to about 30,000 lines of framework code in 2025 and taught me a lot about what doesn't work. I started again from the concepts in September 2026 and ported none of the code. I've written up [what I learned and why I rewrote it](/blog/professional/2026-12-20-ravl-what-i-learned-and-why-i-rewrote-it/).

I first wrote about the underlying idea in [Agents, Paradigms and Strange Loops][agents-post].

[agents-post]: /blog/professional/2025-09-19-agents/
[github-repo]: https://github.com/KevinT/ravl
[ravlgpt]: https://github.com/KevinT/RavlGPT
