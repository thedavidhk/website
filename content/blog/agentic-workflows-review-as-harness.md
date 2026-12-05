+++
title = "Agents Write the Code. Who Understands It?"
date = 2026-11-28
description = "Better harnesses improve the code agents write. They can't keep your team understanding it. Lessons from agentic coding in a large, established codebase."
draft = false

[taxonomies]
tags = ["agentic-coding", "code-review"]
+++

*Part 1 of a series on agentic workflows. Next: [Stop Clicking 'Allow'](@/blog/agentic-workflows-safe-and-fast.md).*

Picture the merge request.

3,800 lines across 46 files. CI is green. The description was written by the same agent that wrote the code, and it
sounds very confident.

Now you're the reviewer. If you're honest: you skim. You look closely at the two files you know are dangerous, trust
the tests for the rest, and approve—because the branch has been open for a week and someone is waiting on it.

I've been on both sides of that merge request. For the past year, I've been coordinating the adoption of agentic coding
in our team, which works on a large, pre-existing codebase with strict quality standards. A big part of that job has been
building tooling: sandboxing agents so they can run safely, and designing an ergonomic way to declare harnesses—rules,
skills, guidelines—for our projects and those of other teams in the company.

So I'm the last person to downplay the harness. But the most important lesson so far isn't about harnesses, models, or
prompts. It's about *when* humans look at the code—and what happens if they don't.

## The Harness Raises Quality, Not Understanding

By now, there's a broad consensus on how to get good results from coding agents: invest in the inputs. A clear plan, a
precise spec, and a solid harness mean fewer rounds of trial and error and better results. Simon Willison
[puts it simply](https://simonwillison.net/2025/Oct/7/vibe-engineering/): iterate on the plan first, then hand it off
to the agent.

It works. When we started encoding our coding conventions and architecture guidelines as rules and skills, the generated
code got noticeably better. Fewer misplaced abstractions, fewer style debates, fewer "why did it do *that*" moments.

But there's a problem no harness solves: **the code still has to be understood by the people who maintain it.**

Why does that matter, if agents can maintain the code too? Two reasons.

First, accountability doesn't transfer. An agent can't be responsible for anything—when something breaks in
production or fails an audit, a person and a company answer for it. Being accountable for code you don't understand
isn't accountability, it's hope.

Second, in a complex system, it's only a matter of time until a bug shows up that the agent can't solve: a subtle
interaction between components, a timing issue, a historical quirk nobody wrote down. Some bugs only appear in places
the agent doesn't have access to—and shouldn't: real customer data, a production cloud deployment. Having spent a good
part of the last year sandboxing agents, I consider that a feature, not a gap. But it means that when those bugs
surface, often during an incident, a human has to reason about the code with limited help from the agent. At that point,
someone on the team has to understand it. Starting from zero is the most expensive way to get there.

One of [Lehman's laws of software evolution](https://en.wikipedia.org/wiki/Lehman%27s_laws_of_software_evolution) is
"conservation of familiarity": as a system grows, the team has to keep up its understanding of it, or it loses its
grip. Code review has always played a big role in that. Microsoft's classic study
[*Expectations, Outcomes, and Challenges of Modern Code Review*](https://www.microsoft.com/en-us/research/publication/expectations-outcomes-and-challenges-of-modern-code-review/)
found that reviews are "less about defects than expected"—only 14% of the comments they analyzed were about defects.
The real value was knowledge transfer, team awareness, and understanding.

Now let agents write most of the code, and let humans only skim the result. Every merge nobody seriously read is a piece
of the codebase nobody understands. Quality may be fine for a while. But the code drifts away from the team's mental
model, and GitClear's
[analysis of 211 million changed lines](https://www.gitclear.com/ai_assistant_code_quality_2025_research) hints at the
direction: refactoring-related changes dropped from 25% to under 10% between 2021 and 2024, while copy-pasted code
rose. Agents happily add; they rarely consolidate.

That's tech debt of a particularly nasty kind. Better models make each change look better. They don't stop the team's
capacity to maintain the system from quietly shrinking. In a long-lived codebase that has to meet strict quality
standards, that capacity is the whole point.

The question I've started asking is simple: **would we want to own this in two years?** And would anyone on the team be
able to?

## Why Review at the End Fails

The usual answer is "that's what code review is for." But most agentic workflows put that review at the very end, when
the diff is as large as it will ever get—and human review doesn't scale that way.

SmartBear's [study at Cisco](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) found that
"beyond 400 LOC, the ability to find defects diminishes." Meanwhile, agents push change sizes up: Faros AI's
[telemetry across 10,000+ developers](https://www.faros.ai/blog/ai-software-engineering) associates AI adoption with a
154% increase in average PR size, and Google's
[DORA reports](https://dora.dev/research/2025/dora-report/) keep linking AI adoption to lower delivery stability. A
recent Microsoft study on [AI and code review](https://arxiv.org/html/2611.18939v1) (preprint) names PR size and a lack
of author stewardship as the main sources of reviewer burden. One interviewee: "lots of people just rubber stamp PRs."

On top of that sits *automation bias*: the tendency to accept machine output instead of checking it yourself.
[Research on decision support systems](https://pmc.ncbi.nlm.nih.gov/articles/PMC3240751/) shows it gets worse with
workload, complexity, and time pressure—a large AI-generated diff with a green pipeline checks all three boxes. The most
effective mitigation is feeling personally accountable. Simon Willison is blunt about it: dumping giant, untested PRs on
your coworkers and expecting review to handle the rest is
["a dereliction of duty"](https://simonwillison.net/2025/Dec/18/code-proven-to-work/).

That said, I don't think size alone is the enemy. We still sometimes work with very large merge requests—for example,
fundamental refactorings that rewrite large parts of the implementation without changing external behavior. Splitting
those into artificial slices often creates more overhead than it saves. But they only work under two conditions: good
test coverage that pins the behavior down *before* the refactoring starts, and a reviewer who already agreed on the
approach.

A large diff whose shape the reviewer has seen before is a very different thing from a large diff that's the first time
anyone sees the design. The problem isn't size. It's surprise.

## Steer Early, Not Late

Birgitta Böckeler [classifies AI missteps by impact radius](https://www.martinfowler.com/articles/exploring-gen-ai/13-role-of-developer-skills.html):
"The bigger the impact radius, the longer the feedback loop," and maintainability problems are "the most insidious."
Her conclusion matches my experience exactly: agents fail when they don't have a developer "watching them work and
intervening at the beginning, rather than at the end." Kent Beck
[found the same](https://tidyfirst.substack.com/p/augmented-coding-beyond-the-vibes): things only got better once he
"intruded more on the design" and kept the agent from "coding ahead."

(You've probably seen the chart claiming bugs cost 100× more to fix in production. It's
[mostly folklore](https://modelviewculture.com/pieces/the-making-of-myths). But the late problems that *are* expensive
tend to be design problems—exactly what early supervision catches.)

The mechanism is mundane. An agent faithfully executes on a wrong decision—the wrong layer, a duplicated abstraction, an
unnecessary dependency—and every following step builds on it. Caught early, that decision costs one comment. Caught in
a 4,000-line diff, it costs a rewrite. Or, far more likely, it gets merged, because nobody wants to pay for the rewrite.

## Supervising the Session

So the shift we're making is less about "smaller PRs" and more about **when and how closely humans supervise the agent
while it works.** Here's what that looks like for us.

**Review the plan's touch points.** Before the agent writes code, have it list what it intends to change: which
modules, which interfaces, which tests. The plan can be a few bullet points—its most valuable part is that list. In a
large codebase, the moment you see the agent planning to modify a core module that half the system depends on is the
moment to step in.

**Review the skeleton before the flesh.** This is the practice we're converging on, and the one I'd recommend most. The
agent first lays out structure: modules, types, signatures, and empty or failing tests. The developer reviews that
interactively, right in the IDE or agent session, and corrects course before letting the agent fill in the
implementation.

It's not a fixed process for us yet, but it already works remarkably well, for three reasons:

* **It's cheap.** A skeleton is small enough to actually read, and changing it costs almost nothing.
* **It's real code, not prose.** Reviewing interfaces and test names beats reviewing a markdown spec about them.
* **It keeps the developer engaged with the design.** This is the important one. Someone on the team actually thinks
  through how the change fits into the system—which is exactly the understanding that end-of-pipeline review loses.

**Declare stop-and-ask boundaries in the harness.** Some decisions should never be made silently: new dependencies,
public API changes, shared core modules, schema changes—and above all, deleting or weakening tests, which Beck lists
among his key warning signs. These belong in the harness rules, so the agent pauses and asks instead of deciding.

**Pin behavior before changing it.** Michael Feathers
[defines legacy code](https://ptgmedia.pearsoncmg.com/images/9780131177055/samplepages/0131177052.pdf) as "simply code
without tests." Before a larger refactoring, have the agent write characterization tests first and review *those*.
They're easy to read, and they're what makes a large merge request trustworthy later on.

**Make the author the first reviewer.** The developer who ran the agent owns the result and reviews it before anyone
else does. In the Microsoft study, a pre-review step like this was the single most helpful strategy reported. Where it's
natural, slice the work into separately mergeable pieces—but don't force it.

None of this applies uniformly. A one-file bug fix doesn't need a plan review. Calibrate by blast radius: the more of the
system a change touches, the more closely the session deserves to be supervised.

Something we haven't tried yet, but probably will next: having a peer review the plan, and maybe the skeleton, of
larger changes before the agent starts implementing. It's cheap, it spreads the understanding beyond a single
developer, and it means the final review is no longer the first time anyone else sees the design.

## The Honest Part

None of this is free. But the alternative isn't free either—it just sends the bill later. Every change nobody understood
gets paid for eventually: in debugging sessions, in refactorings nobody dares to start, in onboarding that takes months.
Supervision moves part of that cost to the front, where it's smaller.

**Supervision costs interrupts.** Someone has to be available while the agent waits. DORA's
[AI capabilities model](https://services.google.com/fh/files/misc/2025_dora_ai_capabilities_model.pdf) even found that
working in small batches slightly *reduces* the productivity gains people perceive from AI. That's the point: you give
up some speed you can feel now for maintenance costs you won't have to pay later.

**It must not turn into paperwork or babysitting.** Böckeler is
[skeptical of heavy up-front specs](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)—"I'd rather
review code than all these markdown files"—and so am I. And if a senior engineer has to watch every agent session, you
have just built a very expensive pair-programming setup. The goal is the right checkpoints, not more of them.

**Supervising is a skill that can atrophy.** Lisanne Bainbridge's
[*Ironies of Automation*](https://en.wikipedia.org/wiki/Ironies_of_Automation) observed decades ago that automating most
of the work erodes the very skills humans need for the rare, crucial interventions. Design judgment still comes from
experience, and juniors who mostly review agent output get less of it. Mentoring matters more now, not less.

These are real costs, and they need managing. But they're the cheaper ones.

## Review Is Harness Design

The best plan, the best rules, and the best test suite still leave a gap if the only human checkpoint is a huge diff at
the end. Harnesses make agents write better code. Supervision keeps the team able to own it. And over the lifetime of a
codebase, owning it is where most of the cost lives.

So treat *when* humans get involved as a first-class part of your harness—as carefully designed as what the agent is
allowed to do.

A question I've found useful to bring to the team: looking at the last big agent-generated change, **what would we have
said no to on day one if we'd seen it?** Whatever the answer is, that's where your next checkpoint belongs.
