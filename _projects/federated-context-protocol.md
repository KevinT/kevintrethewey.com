---
layout: project
title: Federated Context Protocol
subject: agents
date: 30 Jun 2026
screenshot:
  src: /assets/img/projects/fcp@0,25x.jpg
  srcset:
    1920w: /assets/img/projects/fcp.jpg
    960w: /assets/img/projects/fcp@0,5x.jpg
    480w: /assets/img/projects/fcp@0,25x.jpg
caption: A protocol for reasoning across all of your context while sharing only what each audience should see.
description: >
  FCP (Federated Context Protocol) lets a person, or an AI agent acting for them, reason over every context they hold - work, family, mentorship, friendships - while guaranteeing that each audience only ever sees the slice meant for it.
links:
  - title: GitHub
    url: https://github.com/KevinT/federatedcontextprotocol
---

You're many things at once - an employee, a parent, a mentor, a friend - and each of those contexts needs its own way of thinking and its own boundary. Pour everything into one shared place and it leaks: your employer shouldn't see your private journal, your friends shouldn't sit inside your family's logistics. But you still want an intelligent system that can reason over as much of your context as possible.

[FCP][github-fcp] handles this with a few structural rules:

- **Knowledge lives in version-controlled repos.** Sharing happens at the repo boundary - many small repos, each scoped to exactly one audience.
- **Reasoning happens at the workspace boundary.** An agent mounts several repos at once and reasons over their union, without content leaking between audiences.
- **The shape is hub-and-spoke.** A private *root* you never share, collaborative *domain* repos for each long-running context, and *constituent* repos beneath them - some yours, some shared.
- **Crossing is one-way and deliberate.** Context only ever crosses a boundary as a published projection, never by reference.
- **Every part carries provenance.** A curation marker says whether it's actively stewarded, a proxy, inferred, or unowned.

Inside each context unit, the content is meant to be an ontology map rather than raw data: the mental models, relationships and skills needed to reason about that context, each with its own curation marker. FCP deliberately says nothing about how raw ingestion, entity extraction or answer synthesis happen underneath that map. It covers boundaries and provenance, and leaves the knowledge processing to other tools.

That makes it complementary to tools like [GBrain][gbrain], which build a self-wiring knowledge graph and do synthesis and gap analysis over a body of ingested data:

- **GBrain is a natural fit *inside* a single FCP context unit** - doing the ingestion, entity extraction and graph-building it's good at.
- **FCP handles what GBrain's model of one shared brain scoped by login doesn't attempt** - keeping reasoning isolated per audience, as separate context units, rather than as access-controlled rows inside one shared store.

The same problem exists inside a single organisation. Every person in it sits inside their own set of trust boundaries: what a manager can see isn't what a peer can see, what one team shares with another isn't what either shares with a client, and no two people's boundaries line up the same way. Any system that doesn't treat that as a first-level design constraint - one that, for example, requires everyone to pour their context or prompts into one central store to get value from it - is solving the wrong problem, and the people whose trust it depends on will work around it or stop using it.

I started designing FCP after running into the limits of a single personal folder bolted onto an employer's context and data systems, which hard-codes one orientation and physically co-locates content that belongs to different audiences.

[v0.1 is out now][github-fcp], specified as a set of tool-agnostic principles plus a canonical implementation (git repos, event-sourced context streams, folded views) that adopters can implement however suits them, and versioned like any other protocol via semantic versioning and decision records.

I've paused work on FCP for now. Its ideas shape how the context repos in my [personal intelligence system](/projects/personal-intelligence-system/) are split by audience.

At Sand, the [Sand Context Map](/projects/sand-context-map/) is the company layer of the same idea: one shared map that everyone's agents work from, which I think personal and team maps should sit on top of, each inside its own boundary.

[github-fcp]: https://github.com/KevinT/federatedcontextprotocol
[gbrain]: https://github.com/garrytan/gbrain