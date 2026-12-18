---
layout: project
title: Sand Context Map
subject: organisations
date: 12 Mar 2026
caption: A shared map of how Sand works, owned by the company and kept current by the people who do the work.
description: >
  The Sand Context Map is Sand Technologies' shared map of how the company works. Every employee's agents work from it, it doesn't depend on any one model vendor, and anyone in the company can improve it by saying what should change in plain English.
---

Every agent your people use starts the day knowing nothing about your company. So each person re-explains who owns what, what we do for a client and where the latest deck lives, and the output still reads like it could have come from anyone. Multiply that by every person and every tool, and an organisation spends a lot of effort on agents that don't know where they work.

The Sand Context Map is how I've approached that problem at [Sand Technologies](https://www.sandtech.com/). It is one shared map of how the company works: its functions and teams, industries and clients, people, practices, the mental models we use to make decisions, and pointers to where the actual work lives in Drive, Notion, ClickUp and GitHub. People and agents work from the same map, so neither holds context the other can't reach.

Every Sand employee has it in their agent, with nothing to install, and with it they can...

- **Ask about the company and get a company answer.** Who owns this, what do we do for this client, where is the document, how do we approach this kind of problem.
- **Hand over a brief and get back work in context.** A tender response, a client deck or a delivery plan that reads like Sand wrote it, ready to edit and send.
- **Find their way in from day one.** New people, and new agents, can navigate the organisation without already knowing where things live.
- **See what the map doesn't know.** When it can't answer or can't verify something, it says so and logs the gap for the right owner to fill.
- **Know why things are the way they are.** Decisions are recorded with their reasoning, so they can be revisited later without starting the argument again.

## Vendor neutral

The map is plain text and structured files in a git repository that Sand owns. Today it reaches people through Claude, as a plugin every employee has (and another for developers), but nothing in the map depends on Claude. Any agent, model or tool that can read files can work from it, and each new way of using it is a thin layer over the same map.

This matters more than it first appears. Every agent vendor now offers a place to keep your company's knowledge - projects, memories, knowledge bases, workspaces. Each one is convenient, and each one quietly turns your organisation's understanding of itself into something you rent. When a better model or a better price comes along, and it will, you either rebuild that understanding from scratch or you stay where you are. Keeping the context in the company's own repository means the model is a component you can swap, and the context keeps its value whichever model reads it.

## Crowdsourced

No central team can keep a map of a few hundred people's work current. The people doing the work know what is true, so the map is built to be improved by all of them.

- **Anyone can suggest a change** by saying, in plain English, what should be true and why. They never see a file, a schema or a pull request.
- **Curators**, people working with agents, apply each suggestion to the current map, and ask the contributor a plain question if something has changed in the meantime.
- **Developers change it directly**, through the same kind of review as code.
- **Every part of the map has an owner**, and automated checks run on every change, so contributions from many hands (and many agents) stay consistent with each other.

## A map, with pointers

The map holds structure, purpose, ownership, reasoning and pointers. The documents themselves stay in the systems they were made in, with their own permissions. That keeps the map from turning into another wiki that slowly goes stale, and it never becomes a way around those permissions.

It is organised along the three axes I wrote about in [Time, Truth, and Ontology](/blog/professional/2026-03-05-optimal-strategy-recording-sharing-information/): what happened, what is currently true, and how the concepts relate to each other.

## Why every organisation needs one

Organisations are about to have far more agents doing work than they have today, and those agents will only be as good as the context they work from. A context map that the company owns, that any vendor's agents can use, and that everyone keeps current, is the part of that future you can start building now - and it gets more valuable with every contribution.
