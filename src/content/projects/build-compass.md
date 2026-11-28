---
title: "Build Compass"
summary: "An open, interactive framework for deciding whether to build software with AI or keep buying it, and how to build it so it survives production. Ten phases, seven gates, a TCO calculator and a scorecard."
status: "live"
startDate: 2026-11-22
stack: ["HTML", "CSS", "JavaScript", "GitHub Pages"]
links:
  demo: "https://sudharsan6295.github.io/Build-Compass/"
  repo: "https://github.com/sudharsan6295/Build-Compass"
featured: false
order: 12
---

## The Problem

Since AI coding tools arrived, "we can build that ourselves now" shows up in
more and more enterprise conversations. Sometimes it's exactly right.
Sometimes it's the start of the next decade's legacy problem. A working demo
in thirty minutes proves the screen can be drawn, not that the data, security
and support will hold up, and most organisations have no shared way to tell
the two apart. Build-or-buy was never really about writing code. It's about
who owns the software at 2 a.m., at the audit, and on the day its builder
leaves. I wanted one place that walks that decision end to end, and then
carries on into how to build safely if the answer is build.

## What it does

The page is organised like a compass. **Layer 0**, organisation readiness,
sits in the centre and is set up once: AI usage policy, approved tools and
contract terms, risk tiers 0 to 3 with promotion triggers, an AI app
register, a golden-path platform and a funding model. Around it run four
stages and ten phases: **Decide** (Spark & Intake, Discover & Analyse, Weigh
& Choose), **Prepare** (Govern & Guard, Design & Specify), **Deliver** (Build
& Review, Test & Assure, Deploy & Pilot) and **Run** (Operate & Support,
Measure & Evolve). Each phase has key questions, activities, outputs, AI and
vibe-coding watch-outs, and an exit checklist that remembers what you've
ticked.

Seven gates (G0 to G6) sit between the phases, each phrased as a question
("Worth exploring?", "Is the problem real?", "Ready to build?"), and funding
is staged: a first tranche at G2 for an MVP and pilot, scale funding only at
G5 once the pilot has proved value. Seven always-on rails (security,
governance, platform, AI harness, data, cost, people and change) run across
every phase.

The decision toolkit runs in the browser: an AI-build suitability filter
(good fit, build with extra rigour, or don't vibe-build at all), a
three-to-five-year TCO calculator with NPV and best/worst-case ranges, and a
weighted scorecard with knockout criteria. There is a buy track for when the
answer is buy (proof of concept, due diligence, exit clauses, price caps), an
illustrative worked example you can load into the toolkit, downloadable
templates, a RACI, a glossary and a mapping to ISO/IEC 42001, NIST AI RMF,
NIST SSDF, OWASP, SLSA, the EU AI Act and India's DPDP Act.

## How it is built

Plain HTML, CSS and JavaScript with no build step and no dependencies, hosted
on GitHub Pages. Every phase, check, role, criterion and glossary term lives
in a single data file, so anyone can fork the repository, edit that one file
and publish their own version. The page renders from that data, keeps
checklist progress in the browser's local storage, and has light and dark
blueprint-style themes. The framework credits the prior work it draws on
(Gartner's pace layers, Wardley Mapping, DORA, the Power Platform CoE,
Stage-Gate, spec-driven development) and is released under CC BY 4.0 for the
content and MIT for the code.

## A simple tech stack workflow to understand

```
A request: "can AI build us this?"
   → Layer 0 rules: policy, approved tools, risk tiers
   → Decide: intake → analysis → TCO + scorecard → G2: fund an MVP?
   → buy? → buy track (proof of concept, contract, exit clauses)
   → build? → Prepare: confirm tier, register, spec, threat model
   → Deliver: guided AI build → human review → test → pilot
   → Run: operate, support, measure → evolve or retire
```

The risk tier set early on decides how much review, testing and sign-off
every later step needs. That's what keeps a small team tool fast and an
identity or finance system careful.

## Where it stands

Version 0.10, published as a draft. It hasn't been tested inside a live
organisation yet, which is the next step and where feedback is most useful.
The changelog in the repository tracks each version, and issues on GitHub
are open for pushback. I also wrote up the thinking behind it in Notes:
[Build or buy in the age of AI](/blog/build-or-buy-in-the-age-of-ai).
