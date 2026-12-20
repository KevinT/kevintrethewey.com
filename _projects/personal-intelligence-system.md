---
layout: project
title: Personal Intelligence System
subject: agents
date: 30 Nov 2026
screenshot:
  src: /assets/img/projects/personal-intelligence-system@0,5x.jpg
  srcset:
    960w: /assets/img/projects/personal-intelligence-system.jpg
    480w: /assets/img/projects/personal-intelligence-system@0,5x.jpg
caption: My system for managing context, data and cognitive structures, and turning ideas into working software.
description: >
  A personal intelligence system that collects my daily timeline, keeps my context and mental models in version-controlled repos, and runs agents across several machines that reason over it on my behalf.
---

This is the system I use to manage context, data and cognitive structures, and to turn ideas into (digital) reality. It runs across a cloud VM, my workstation and my work laptop - I've definitely passed the point where I spend more time building it than using it.

Most of what I get from it reaches me as small apps on my phone, inside Telegram. So far it has given me things like...

- **A weekly mirror.** What I said mattered to me, set against what I actually did that week.
- **Recommendations that don't get lost.** Anything people point me at lands in one list I can work through.
- **Help staying in touch.** Who I've gone quiet with, and who I've met but not yet placed.
- **A view of the house.** How the home is running, from wherever I am, including the garden watering system.
- **Concept maps for what I'm learning.** Concepts, thinkers and how they relate, from Greek philosophy to world models.
- **Connections across subjects.** Philosophy and systems thinking side by side, with the links between them.
- **Spoiler-free reading companions.** A who's-who of people, places and ideas that only covers the chapters I've read.
- **Guided learning paths.** For example, building a world model from scratch, step by step.
- **A radar for my own field.** Which agent tools, agentic patterns and AI models are gaining or losing ground, mapped to what I am currently using.
- **Hacking my own dopamine.** My own versions of Twitter/X and YouTube, based on my interests and content from the people and topics I follow. Selected by my system instead of a platform's feed algorithm.
- **Watching the system itself.** All of this runs SaaS-free as custom code in my own system, so I need to be able to monitor it easily.

I've used the system to rapidly develop these sorts of things, including for example building a mechanism for non-technical goalkeeper coaches who train my son so that they can maintain and develop [their business website](https://goalkeeperscorner.co.za/) simply via Telegram conversations...

At a high level it is made up of:

- **Timelines.** Collectors gather what happens in my day - meetings, chats, commits, location, home sensors - into dated, version-controlled repos.
- **Context repos.** Curated knowledge, facts and mental models, split by audience along the lines of [FCP](/projects/federated-context-protocol/) (which I've paused for now).
- **A brain.** A self-hosted [GBrain][gbrain] instance indexes that content so agents can search and recall it.
- **Agents.** [Hermes][hermes] agents on each machine work from that context, and I reach them from the desktop, the terminal and Telegram.

Everything that runs can be rebuilt from its source repos and data, and the specifications for how it all fits together live in git alongside the code. I've found ways to use this system in both personal and work contexts whilst respecting the governance and privacy boundaries between and within them.

I wrote a little about what it has changed for me in [Lower floor, higher ceiling, same constraints](/blog/professional/2026-11-30-lower-floor-higher-ceiling/), and about the first version I threw away in [Pets or Generalists](/blog/professional/2026-12-20-pets-or-generalists/). This page is a marker for now; I'll write it up in more detail later.

At work I've been building the company-level equivalent, the [Sand Context Map](/projects/sand-context-map/) - a shared map of how Sand works, which a personal system like this one can sit on top of.

[gbrain]: https://github.com/garrytan/gbrain
[hermes]: https://github.com/NousResearch/hermes-agent
