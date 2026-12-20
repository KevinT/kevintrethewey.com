---
layout: project
title: Sand Context Map
subject: organisations
date: 12 Mar 2026
screenshot:
  src: /assets/img/projects/sand-context-map@0,5x.jpg
  srcset:
    1200w: /assets/img/projects/sand-context-map.jpg
    600w: /assets/img/projects/sand-context-map@0,5x.jpg
caption: A shared map of how Sand works, owned by the company and kept current by the people who do the work.
description: >
  The Sand Context Map is Sand Technologies' shared map of how the company works. Everyone's agents work from it, it doesn't depend on any one model vendor, and anyone in the company can improve it by saying what should change in plain English.
---

Out of the box, the LLM tools and agents people use have no context about the company they're being used in. So each person re-explains who owns what, what we do for a client and where the latest deck lives, and still gets output that could have come from any company. Across every person and every tool, that adds up to a lot of repeated effort for generic results.

The Sand Context Map is how I've approached that problem at [Sand Technologies](https://www.sandtech.com/). It is a map of how the company works, not a filing cabinet. It describes the parts of the company and how they relate to each other - functions and teams, industries and clients, people, practices and the mental models we use to make decisions - and points to where the actual work lives in Drive, Notion, ClickUp and GitHub. People and agents use the same map, so there is one version of the context for both.

Everyone at Sand has it available in Claude, with nothing to install, and so far it has given us things like...

- **Answers grounded in how Sand works.** Who owns this, what do we do for this client, where is the document, how do we approach this kind of problem.
- **Work produced in Sand's context.** Hand over a brief and get back a tender response, a client deck or a delivery plan that uses our own context, ready to edit and send.
- **A way in from day one.** New people (and new agents) can navigate the organisation without already knowing where things live.
- **Visible gaps.** When the map has no answer, or the answer can't be verified, the response says so and the gap is logged for the right owner to fill.
- **The reasoning behind decisions.** Decisions are recorded with their reasoning, so they can be revisited later without starting the argument again.

## A map, not a filing cabinet

The map holds structure, relationships, purpose, ownership, reasoning and pointers. The documents, decks and plans themselves stay in the systems they were made in, with their own permissions. That keeps the map small enough for people to keep current, stops it turning into another wiki that slowly goes stale, and means it is never a way around those permissions. Like any map, it is only useful while it matches the territory, which is why the way it is kept current matters as much as what is in it.

It is organised along the three axes I wrote about in [Time, Truth, and Ontology](/blog/professional/2026-03-05-optimal-strategy-recording-sharing-information/): what happened, what is currently true, and how the concepts relate to each other.

## Vendor neutral

The map is plain text and structured files in a git repository that Sand owns. Today people use it through Claude, as a plugin everyone has (and another for developers), but nothing in the map depends on Claude. Any agent, model or tool that can read files can work from it, and each new way of using it is a thin layer over the same map.

Every agent vendor now offers a place to keep your company's knowledge - projects, memories, knowledge bases, workspaces. Each one is convenient, and each one puts your organisation's understanding of itself inside a product you rent. When a better model or a better price comes along (and it will), you either rebuild that understanding from scratch or you stay where you are. Keeping the map in the company's own repository means the model is a component you can swap, and the map keeps its value whichever model reads it.

## Crowdsourced

No central team can keep a map of a few hundred people's work current. The people doing the work know what is true, so the map is built to be improved by all of them.

- **Anyone can suggest a change** by saying, in plain English, what should be true and why. They never see a file, a schema or a pull request.
- **Curators** (people working with agents) apply each suggestion to the current map, and ask the contributor a plain question if something has changed in the meantime.
- **Developers change it directly**, through the same kind of review as code.
- **Every part of the map has an owner**, and automated checks run on every change, so contributions from many hands (and many agents) stay consistent with each other.

## Personal and team maps

My forecast is that the company map is the first layer of something bigger. Everyone in an organisation sits inside their own set of trust boundaries - what a team shares internally isn't what it shares with the rest of the company, and what I keep for myself isn't what I share with my team. A single central store can't respect that, and people end up working around it (this is the problem I was working on with [FCP](/projects/federated-context-protocol/)).

So I believe the real superpower is a personal digital intelligence system (like [mine](/projects/personal-intelligence-system/)) sitting on top of the company map, with local team maps in between. Each person gets the shared context they need from the company and their teams, and keeps their own context in their own system, with every layer staying inside its own boundary. That balances the need for shared context with the need to work within trust and context boundaries, and I think it is what will make agents useful at scale inside organisations.

Organisations are about to have far more agents doing work than they have today, and the output will only be as good as the context behind it. If you lead an organisation, the company map is the part you can start building now, and it gets more valuable with every contribution.
