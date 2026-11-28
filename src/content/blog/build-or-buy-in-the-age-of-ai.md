---
title: "Build or Buy in the Age of AI"
description: "\"We can build that ourselves now\" is sometimes right and sometimes the next legacy problem. Three lessons behind Build Compass, a framework for when to own software and how to build it with AI."
pubDate: 2026-11-28
category: "AI Product Management"
tags: ["build vs buy", "vibe coding", "AI governance", "enterprise architecture", "TCO"]
featured: false
---

"We can build that ourselves now."

Since AI coding tools arrived, this sentence shows up in more and more enterprise conversations. Sometimes it's exactly right. Sometimes it's the start of the next decade's legacy problem.

After more than a decade delivering enterprise software, I've learned that build-or-buy was never really about writing code. It's about who owns the software at 2 a.m., at the audit, and on the day its builder leaves. AI makes the first version dramatically cheaper. It doesn't change any of those three moments.

That's why I built [Build Compass](/projects/build-compass): an open framework for deciding whether to own a piece of software and, if you do, how to build it with AI so it survives production.

## Lesson 1: not every product should be an AI product

Two different decisions often get blurred into one:

- **Using AI to build software**: coding assistants, agents, vibe-coding a first version.
- **Putting AI inside the software**: a feature that calls a model at runtime.

The first changes how you deliver. The second changes what you have to test, monitor and explain for as long as the product lives: eval sets, hallucination rates, prompt-injection checks. Decide them separately. Plenty of good internal tools are built with AI and contain no AI at all.

## Lesson 2: some things should never be vibe-coded

A thirty-minute demo proves the screen can be drawn. It doesn't prove the data, security or support will work.

So the framework starts with a suitability filter that sorts requests into three bands:

- **Good fit to build with AI**: workflow and approval apps, dashboards, integration glue, internal tools, prototypes and pilots.
- **Build with extra rigour, or blend**: customer-facing portals, apps that write to systems of record, complex pricing or planning rules, products with AI inside.
- **Don't vibe-build**: identity and cryptography, core ledgers and payroll, safety-critical systems, and anything with no accountable long-term owner. Buy those, or engineer them conventionally.

A risk tier (0 to 3) is assigned early, and it decides how much review, testing and sign-off every later step needs. That's what lets a Tier 0 personal tool move fast while a Tier 3 system gets an independent reviewer who isn't the builder.

## Lesson 3: AI doesn't remove the cost, it moves it

Writing the code gets cheaper. Owning it doesn't. Hosting, security patching, dependency updates, support, audits, the engineer who has to understand code nobody wrote by hand: all of that is still there, every year.

That's why the comparison has to run over three to five years, not just the build sprint. Build Compass includes a TCO calculator that compares each option cumulatively, in today's money (NPV), with best and worst cases, costed at the product's risk tier. A build that looks cheap in month one often isn't by year three.

## And sometimes the answer is still buy

A framework that always says "build" is just a sales pitch. Build Compass has a buy track for when buying wins: a proper proof of concept, security and AI due diligence on the vendor, contract protections like exit clauses and price caps, and a plan for managing the vendor afterwards. Funding is staged either way. A first tranche pays for an MVP and pilot, and scale funding is released only once the pilot proves value.

## How it fits together

```
A request: "can AI build us this?"
  → Decide: is the problem real? what does each option cost over 3–5 years?
  → Gate: fund an MVP?
      → buy → proof of concept, contract, exit clauses
      → build → confirm risk tier, spec, threat model
  → Deliver: AI-assisted build → human review → test → pilot
  → Run: operate, support, measure → evolve or retire
```

## Where it stands

It's version 0.10, built with AI assistance, credits the work it stands on (Gartner's pace layers, Wardley Mapping, DORA, NIST) and is free under CC BY 4.0. It hasn't been tested inside an organisation yet, and that's where I'd value pushback most.

One question I keep coming back to: what's the one thing your organisation would need before it trusted an AI-built app in production?

The full interactive framework, with templates and a worked example, is at [sudharsan6295.github.io/Build-Compass](https://sudharsan6295.github.io/Build-Compass/).
