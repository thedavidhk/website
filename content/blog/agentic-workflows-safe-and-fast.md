+++
title = "Stop Clicking 'Allow'"
date = 2026-12-05
description = "Most of us approve permission prompts without reading them. That's neither fast nor safe. Here's how to make your coding agent both faster and safer."
draft = false

[taxonomies]
tags = ["agentic-coding", "sandboxing"]
+++

*Part 2 of a series on agentic workflows. Previous: [Agents Write the Code. Who Understands It?](@/blog/agentic-workflows-review-as-harness.md)*

Picture the twentieth permission prompt of the hour. The agent wants to run something with a pipe and a `sed` in it that
you don't fully parse. You click "Allow." Of course you do—Anthropic's telemetry showed that users
[approved roughly 93%](https://www.anthropic.com/research/how-we-contain-claude) of Claude Code's permission prompts.

The usual framing is that you have to choose: safe and slow, or fast and risky. Over the past year, I've come to think
that this trade-off is false. In my [previous post](@/blog/agentic-workflows-review-as-harness.md), I wrote about *when*
humans should look at the code agents write. This one is about the environment agents run in—and where it stops
protecting you.

The first part applies to anyone running a coding agent, from hobby projects to large teams: who wouldn't want to
protect their machine? The rest is about agentic coding in organizations, where many developers, projects, and policies
meet.

A quick note: most of this comes from a sandboxing and harness tool I built at work. It's proprietary, so I can't share
code, configuration, or internal details. What I can share is the design problem, the principles, and what we
learned—which is also the part you can reuse without the tool.

## Approving Commands Is Slow, Annoying, and Unsafe

Out of the box, most coding agents protect you by asking. Every prompt is an interrupt, and an agent waiting for you
isn't working. Simon Willison points out that this
["dramatically reduces their effectiveness at solving problems through brute force"](https://simonwillison.net/2025/Sep/30/designing-agentic-loops/).

It isn't even very safe. "The more approvals a user sees, the less attention they pay to each," Anthropic writes. It's
the same automation bias that makes us rubber-stamp a large diff with a green pipeline.

So people look for a way out, and the most common one is worse. Willison lists three options for running agents without
prompts: a proper sandbox, someone else's computer, or to "take a risk." His verdict: "Most people choose option 3."

## Set Boundaries, Not Checkpoints

The better approach is to stop judging every action and constrain the environment instead. Saltzer and Schroeder called
this [*fail-safe defaults*](https://www.mit.edu/~Saltzer/publications/protection/Basic.html) back in 1975: "the default
situation is lack of access." For a coding agent, that means the workspace, not your home directory. An allowlist of
hosts, not the internet. The credentials the task needs, not the ones in your shell profile.

The network matters most. Willison's
[*lethal trifecta*](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/)—private data, untrusted content, and
external communication—describes how prompt injection steals data. A coding agent reading your code and a random issue
already has the first two. Cut the third, and the stolen data has nowhere to go.

Here's what makes the trade-off false: inside the boundary, most commands no longer need approval. Anthropic found that
sandboxing ["safely reduces permission prompts by 84%."](https://www.anthropic.com/research/claude-code-sandboxing) And
unlike instructions to the model, which "shape only what the agent tends to do," a boundary holds no matter how
persuasive the injected prompt is.

## In an Organization, Centralize

There's a catch, and Anthropic [names it themselves](https://www.anthropic.com/research/claude-code-auto-mode):
"Sandboxing is safe but high-maintenance." For a solo developer, that's an afternoon of tinkering with mounts and
network allowlists. In an organization, it also means credentials, and knowing which company policies apply to which
project—a lot to ask of someone who just wants to try an agent on a bug fix. If protection isn't easy to use, people
choose option 3.

But in an organization, that cost mostly comes from every developer, in every project, solving the same problem on
their own. So we solve it once. The sandbox—code and configuration—is maintained centrally, by people who understand both the tooling and the
policies. Developers declare a profile, per user or in a project-local file in the repository, instead of building their
own setup. The investment pays off in every project that uses it, and the total maintenance effort drops dramatically.

This is also where compliance comes in—not as an afterthought, but as a main reason to build it this way. Data
protection policies stop being guidelines in a wiki and become boundaries in shared profiles. Some of our restricted
projects, for example, must use on-prem models, while others may use cloud-hosted ones. The profile decides which
endpoints are reachable at all, so the wrong choice is hard to make by accident.

## Share the Harness, Too

Once the environment is shared, the same mechanism can distribute the harness: the rules and skills that shape how
agents work. They live in their own repositories, are included by reference, and are versioned and reviewed like any
other code. Central defaults, personal preferences, and project-specific additions layer on top of each other.

Good practices spread quickly—a better code-review skill written by one team is a one-line change away for everyone
else. Projects stay consistent, regardless of who set them up. Process rules like coding standards and security
guidelines reach every project that declares them. And the same profile works whether a developer prefers Cursor,
OpenCode, or Vibe; open standards like [Agent Skills](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)
and AGENTS.md make that much easier than it was a year ago.

Just keep in mind: rules are guidance, the sandbox is enforcement. Anything that *must* hold belongs in the boundary.

## The Result: An Easy Start and Real Confidence

We all know colleagues who are reluctant to spend hours on tooling, configuration, and compliance rules before they can
even try agentic coding. Who can blame them? With a shared setup, getting started is choosing a profile, and newcomers
start from a good baseline instead of an ad-hoc setup copied from a colleague.

The bigger change is confidence. Developers know the boundaries hold, so they can let the agent run. They don't have to
wonder whether they're about to violate a policy. That's what turns cautious experimenting into a productive workflow.

## What the Sandbox Can't Contain

There's one limit no sandbox can fix: it contains what the agent *does*, not what it *writes*.

The code leaves the sandbox the moment you push it, and some of it runs in places with far more privileges than the
agent ever had. CI/CD pipelines hold deployment credentials and publishing tokens, and they usually have network
access. A change to `.gitlab-ci.yml`, a GitHub Actions workflow, a build script, or an integration test that runs in CI
can do exactly what the sandbox prevented locally: read secrets and send them somewhere. Whether it got there through a
prompt injection or an honest mistake doesn't matter.

The [Nx supply chain attack](https://nx.dev/blog/s1ngularity-postmortem) in 2025 shows how far a single CI change can
reach. A merged GitHub Actions workflow with an injection flaw let attackers steal the npm publishing token and ship
malicious packages. Those packages then ran the coding agents installed on victims' machines with their permission
checks disabled to search for secrets. Humans wrote that workflow, not an agent—but agents produce exactly this kind of
change, at a volume that makes it easy to wave through.

Only diligent review catches this. You can make it harder to miss: a harness rule that makes the agent stop and ask
before touching pipeline files, and code owners so those changes go to someone who knows the pipeline. But in the end,
someone has to actually read the diff. That's where this post meets the [last one](@/blog/agentic-workflows-review-as-harness.md):
the sandbox protects your machine, but only review protects everything the code reaches next.

## The Honest Part

**It's still an investment.** Someone has to build and maintain the shared setup. It's far less work than everyone doing
it on their own, but it only pays off with enough people and projects to share it. For a solo developer or a small team
with a single project, an off-the-shelf sandbox will do.

**Provider independence has a price.** Differences between agents don't have to leak through to users, but preventing
that adds real complexity to the implementation. If your organization uses only
one provider, this isn't an issue for you though.

**Boundaries need care.** Permitted paths can leak, too: Anthropic describes data exfiltrated through an allowlisted
API—"The sandbox worked perfectly, and yet the data was exfiltrated."

## Stop Approving, Start Constraining

Approval prompts make agents neither safe nor fast. Boundaries make them both, for anyone running an agent. In an
organization, sharing them—together with rules and skills—makes them cheap to maintain and easy to start with. Just don't let a working sandbox lull you into skimming the
diff.

So, a question for tomorrow: **how many permission prompts did you approve today—and how many did you actually read?**
