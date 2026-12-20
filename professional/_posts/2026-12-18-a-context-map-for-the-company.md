---
layout: post
title: >
  A context map for the company
tags: [ai, agentic-ai, knowledge-management, organisational-design]
comments: true
description: >
  Why I think every organisation should own a shared map of how it works, independent of any AI vendor and kept current by its own people.
---

![A raked gravel garden: straight and wave-shaped lines in the sand around a cluster of stones, edged by boulders and grasses](/assets/img/blog/context-map.jpg)

For most of this year I've been building a shared context map for [Sand Technologies](https://www.sandtech.com/). It is a map of how the company works, not a filing cabinet: it describes the parts of the company and how they relate - functions and teams, industries and clients, practices, the mental models we use to make decisions - and points to where the actual work lives. Everyone at Sand can use it from their AI tools, and anyone can improve it by saying in plain English what should change.

I've written it up as a project page: [Sand Context Map](/projects/sand-context-map/).

The parts I'd most want other leaders to look at are:

- **Make it a map.** It describes the company and points to the work, and holds none of the documents themselves. That keeps it small enough for people to keep current, and the documents keep their own permissions in the systems they were made in.
- **Own the context.** The map is plain text in a git repository the company owns. It currently reaches people through Claude, but any model or agent that can read files can use it. Every AI vendor now offers a place to keep your company's knowledge, and each one makes it harder to move when a better model or price comes along.
- **Let everyone keep it current.** No central team can keep a map of a few hundred people's work up to date. The people doing the work know what is true, so the map is built for all of them to contribute to, with owners and automated checks keeping the contributions consistent.
- **Layer it.** I expect the company map to become the base layer, with team maps and personal intelligence systems (like [mine](/projects/personal-intelligence-system/)) on top, each inside its own trust boundary. I think that combination is what will make agents useful at scale inside organisations.

If you're working on something similar, or thinking about starting, I'd like to compare notes.
