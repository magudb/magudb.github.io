---
layout: post
title: "Q4 2026 Tech Links: AI Agents & Engineering Leadership"
description: "Explore Q4 2026 tech links on AI agents, local LLMs, engineering leadership, code reviews, DevOps, and open-source developer tools, curated by Magnus Udbjørg."
date: 2026-10-05
permalink: /2026/10/q4-2026-tech-links
comments: false
category: "Curated Insights"
keywords: "AI agents, local LLMs, engineering leadership, code reviews, DevOps, open-source developer tools"
---

## My favorites<a name="favorites"></a>
- [Flipper Devices is back with an open Linux multi-tool for hardware hackers and tinkerers. Worth a look if you like poking at devices, prototyping, or security testing on the bench.](https://www.kickstarter.com/projects/flipper-devices/flipper-one/?ref=flipper_site&utm_source=flipper_site&utm_medium=referral&utm_campaign=flipper_one_launch){:target="_blank"}
- [Uber, Pinterest and AT&T are cutting AI costs with open models. Useful roadmap for when to leave frontier APIs, and how to size dedicated GPUs and KV cache.](https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers?utm_source=post-email-title&publication_id=458709&post_id=225360725&utm_campaign=email-post-title&isFreemail=true&r=1kb8np&triedRedirect=true&utm_medium=email){:target="_blank"}
- [Humans and AI reviewers catch different bugs: together they found 82.1%, versus roughly half for humans and 71.9% for the best agent. Worth reading before you hand review to an agent.](https://rdel.substack.com/p/rdel-165-can-ai-review-agents-take?utm_source=substack&utm_medium=email){:target="_blank"}



## Agile, Leadership and Product<a name="agile"></a>
- [Spotify looks at AI product management from three angles: how PMs work with AI, build AI features, and rethink the role. A useful read if you're reshaping product practice around AI.](https://engineering.atspotify.com/2026/11/ai-product-management-at-spotify-a-view-from-three-angles){:target="_blank"}
- [Building got easy; defining the right work and knowing it's good is the hard part now. Three Managing Partners said it unprompted. Worth reading before you measure velocity again.](https://spin.atomicobject.com/software-speed-vs-quality/){:target="_blank"}
- [Influence isn't a title, it's a habit. Practical advice on earning trust upward, empowering your team instead of directing it, and working across peers. Great reminder for any tech lead.](https://www.smartbrief.com/original/build-leadership-influence-up-down-and-across-your-organization){:target="_blank"}
- [Etienne asks whether CTOs should be shipping code again now that agents make building cheap. His answer: yes, but go to the customer first. A good read for tech leaders staying close to the work.](https://ctosub.com/p/the-ctos-forward-deployment?utm_source=post-email-title&publication_id=1951306&post_id=225388216&utm_campaign=email-post-title&isFreemail=true&r=6hw23p&triedRedirect=true&utm_medium=email){:target="_blank"}
- [A short manifesto on what humans still own as models get good: breaking rules on purpose, designing for delight over correctness, shipping prototypes, and owning the output. Worth reading before your next AI-assisted sprint.](https://www.human-md.ai/){:target="_blank"}
- [Most AI rollouts hand out licenses, then wonder why results are so uneven. This five-stage model argues you must let chaos run, find what works, and codify it before scaling. Worth reading before your next mandate.](https://stackoverflow.blog/2026/11/19/chaos-then-control/){:target="_blank"}
- [Engineers aren't prompt operators. Trindade's story about refusing to build a system that wakes him up every night shows why owning the quality bar matters more now that AI makes shipping easy.](https://franciscotrindade.me/blog/engineering-still-matters/?utm_source=substack&utm_medium=email){:target="_blank"}
- [Will Larson argues that when code and designs are nearly free, you should build a working prototype first and reconcile with other teams afterward. Rework is cheap now; late alignment is the real cost.](https://lethain.com/explorer-pattern/){:target="_blank"}
- [Before you pick a side in an engineering argument, work out what each person is protecting. Ponomarev's sequence for finding the real conflict is a good one, and it starts with asking "why?" instead of challenging an estimate.](https://thrivinginengineering.substack.com/p/conflict-resolution-for-engineering-managers){:target="_blank"}
- [Kevin Goldsmith explains how to redesign team structure from a blank whiteboard instead of shuffling existing boxes, and how to spot "junk drawer teams" and organizational drift before agentic development exposes them.](https://kevingoldsmith.substack.com/p/work-first-names-last){:target="_blank"}



## Architecture & Software Development Practices<a name="development"></a>
- [Eventual consistency is easy to accept and hard to verify. This one uses a restaurant floor-manager analogy to show why you need reconciliation, clear data ownership, and a concrete deadline for what 'eventually' means.](https://devblog.kogan.com/blog/eventually-consistent-how-do-we-know-the-systems-eventually-agree){:target="_blank"}
- [You and I don't need the same interfaces. We need the same interface behaviors - A TypeScript library of 50+ headless UI behaviors (focus, keyboard nav, popups, ARIA) that you or your agent compose into components, with ready-made versions for React, Vue, Svelte and Solid. Worth a look if accessibil](https://ui-sdk.dev/docs/core/changelog/introducing-ui-sdk){:target="_blank"}
- [Every architecture decision holds in some contexts and breaks in others. Worth a read if your team's ADRs record what you chose but not the conditions where it applies.](https://www.oreilly.com/radar/when-architecture-decisions-actually-apply/){:target="_blank"}
- [Nudeps lets you keep npm install and bare imports like "vue" in the browser, vendoring dependencies without a bundler and never touching your own code. Worth a look if build tooling fatigue is real.](https://lea.verou.me/blog/2026/nudeps/){:target="_blank"}
- [The State of HTML survey is a good excuse to see what browsers can do natively now. With frameworks consolidating and AI code happily skipping them, it's worth knowing the platform basics.](https://2026.stateofhtml.com/en-US/){:target="_blank"}
- [With LLMs writing more of our code, your real job becomes judgment and comprehension. Schuster makes the case for designing for understandability with contracts, invariants, and modularity — worth sharing with your team.](https://jschuster.org/blog/2026/11/19/design-for-understandability/){:target="_blank"}



## AI, LLMs & Machine Learning<a name="ai"></a>
- [NVIDIA's open-source context layer that gives agents certified business definitions, lineage and provenance before they write SQL. Worth a look if wrong numbers are blocking your agentic analytics.](https://github.com/NVIDIA/auto-ontology){:target="_blank"}
- [Atlassian swapped a slow 20B reasoning model for a fine-tuned 4B one on content moderation, cutting latency 53%. A solid look at synthetic data, adversarial evals, and when prompt engineering stops being enough.](https://www.atlassian.com/blog/how-we-build/teaching-a-4b-model-to-think-like-a-policy-expert){:target="_blank"}
- [Cloudflare open-sourced the skill that seeded their vulnerability-discovery harness. It splits a security audit into isolated agents that hunt, then independently verify findings. Worth stealing for the verifier-tries-to-disprove pattern alone.](https://github.com/cloudflare/security-audit-skill){:target="_blank"}
- [GitHub's Spec Kit walks you through spec-driven development with coding agents: constitution, specify, plan, tasks, implement. Worth a read if you're tired of vibe-coding drift and want agents working from a real spec.](https://github.github.io/spec-kit/quickstart.html){:target="_blank"}
- [Legora's CTO on building LLM agents for lawyers when you can't inspect the data they work on. Useful if you're shipping AI into regulated, confidential domains and need to evaluate quality blind.](https://www.youtube.com/watch?v=bJBEFzlKPoQ){:target="_blank"}
- [Chrome's team tested frontier coding agents and found they pass only ~50% of web best-practice checks unguided, ~90% with Modern Web Guidance. Worth skimming before trusting AI-generated frontend code.](https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev){:target="_blank"}
- [Naresh Jain ran 10 coding-agent runs per condition: a behavioral harness made a cheap model 10-for-10 reliable at 33% less than the frontier model. Worth reading before you default to the biggest model.](https://martinfowler.com/articles/are-harnesses-worth-the-cost.html){:target="_blank"}
- [A study found ChatGPT's utm_source tag in 298 federal court filings and 133 SEC filings. It's a cheap tell that nobody checked the AI's links. Strip them, and verify every citation.](https://www.lawnext.com/2026/11/study-finds-chatgpt-tracking-tag-in-298-federal-court-cases-and-133-sec-filings.html){:target="_blank"}
- [Open-source (Apache-2.0) framework for durable, long-running agents. Worth a look for the templates — a company-brain Slack bot and an issue-to-reviewed-PR pipeline show what production agents look like beyond demos.](https://eve.dev/){:target="_blank"}
- [Netflix's engineers walk through the challenges and trade-offs behind shipping an AI-powered discovery feature at scale. Worth a read if you're weighing the build decisions for your own LLM product.](https://netflixtechblog.com/engineering-ai-discover-e244944cdc38){:target="_blank"}
- [Expedia compressed a two-year iOS modularization into three months by engineering the loop around coding agents, not just prompting them. Worth reading for how they sustained eight-hour autonomous runs.](https://medium.com/expedia-group-tech/beyond-the-prompt-engineering-the-loop-for-software-change-at-scale-9ac26e3b2706){:target="_blank"}
- [GitHub saw 1.2B commits in a week, but PRs spent 441% longer in review. A practical Plan-Build-Verify-Observe walkthrough for making agents help beyond just generating code.](https://github.blog/ai-and-ml/github-copilot/beyond-code-generation-a-developers-guide-to-agentic-engineering/){:target="_blank"}
- [Four practical architecture patterns for deploying AI where compliance isn't optional. Useful if you're building LLM systems in finance or healthcare and need guardrails, governance, and auditability designed in from day one.](https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries){:target="_blank"}
- [Spotify digs into when offline evals alone are enough to ship an ML change, and when you still need an online A/B test. Handy if you're tired of slow experiment cycles.](https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone){:target="_blank"}
- [Salesforce found that stuffing agents with more data wasn't the fix. They prejoined customer context into a data graph and got lookups under 200ms. Worth a read if your agents keep rebuilding relationships at query time.](https://engineering.salesforce.com/5-lessons-in-ai-context-engineering-why-more-context-is-not-better/){:target="_blank"}
- [Tests, scans and AI judges tell you what they found, never that they found everything. Formal verification with Lean and AI proofs is a promising answer to the slop problem in generated code.](https://latent.space/p/formal-verification/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv&_bhlid=4fb6969a22c26f6a75b922d2d183cfd9083605a4){:target="_blank"}
- [A Go-based coding harness tuned for open models, with one window to hand off work across projects. It claims #1 on DeepSWE at the lowest cost per solved issue, so it's worth benchmarking against your own stack.](https://github.com/Agent-Field/CodeAF){:target="_blank"}
- [Agents have to discover capabilities and plan their own sequence of calls, and a callable endpoint doesn't make that easy. A practical look at how MCP tool schemas close the gap, with Canva and Stripe as examples.](https://www.amitmerchant.com/apis-for-systems-that-make-their-own-plans/){:target="_blank"}



## DevOps, Observability & Security<a name="devops"></a>
- [A Prometheus-compatible time series database that ships as a single small binary with no dependencies. Worth a look if your Prometheus storage costs or query speed are starting to hurt at scale.](https://github.com/VictoriaMetrics/VictoriaMetrics){:target="_blank"}
- [A solid primer on the gap between watching a CI/CD dashboard and understanding why builds slow down or fail. Useful framework for choosing observability tooling if your pipelines have outgrown simple monitoring.](https://blog.jetbrains.com/teamcity/2026/10/cicd-pipeline-observability-tools/){:target="_blank"}
- [McDonald's security team learned that more detections just meant more overhead. Their fix: formal intake, metrics, and a detection lifecycle. A solid read if your security backlog runs on email and chat.](https://medium.com/mcdonalds-technical-blog/beyond-detection-engineering-building-security-engineering-at-scale-360451a03222){:target="_blank"}
- [A BPF platform where Linux targets only run operator-signed BPF, every change is measured into the TPM, and micropatches ship from OCI registries. Worth a look if kernel live patching feels too slow.](https://shirudo.dev/){:target="_blank"}
- [Troy Hunt shares what hundreds of emails with breached companies taught him about disclosure. Read it before you need a security contact page and an incident response plan, not after.](https://www.troyhunt.com/heres-why-data-breach-disclosure-is-so-hard-lessons-from-hundreds-of-emails-with-hacked-companies/){:target="_blank"}
- [An open-source attempt to turn an AI governance policy into tested, deployed safety controls with an audit trail. It's early and ambitious, but the traceability idea is worth watching if compliance lands on your desk.](https://asago.ai/#mission){:target="_blank"}
- [A Claude Code plugin with 84 security skills and 15 slash commands built from 681 disclosed HackerOne reports. Worth a look for AppSec work, but only run it against systems you're authorized to test.](https://github.com/elementalsouls/Claude-BugHunter){:target="_blank"}
- [Arcane is a Docker management UI you can stand up with one Compose file. I like the socket-proxy and remote-agent options, since handing any tool the raw Docker socket deserves a second thought.](https://getarcane.app/docs/get-started/installation){:target="_blank"}



## Developer Tools & Open Source<a name="tools"></a>
- [A relinker that converts PS5 executables into native Linux and Windows binaries, no emulation involved. Worth browsing for the architecture alone: shader recompiler to SPIR-V, reimplemented system libraries.](https://github.com/boykopovar/AnyPS5){:target="_blank"}
- [Cloudflare open-sourced Kitesurf, a stateless browser for AI agents that runs on Workers with CDP support, so Puppeteer connects as usual. Worth a look if you're tired of paying for full Chromium.](https://blog.cloudflare.com/kitesurf-open-source/){:target="_blank"}
- [A cycle-accurate NES emulator in JS that runs in the browser and Node, and passes all 134 AccuracyCoin tests. Drop-in embed, React example included. Great retro-hacking study material.](https://github.com/bfirsh/jsnes){:target="_blank"}
- [Google Chrome, Edge, Firefox and MDN maintain this skill set that nudges your coding agent off legacy web patterns. Try the legacy-scan CLI on an old codebase to see what it flags.](https://github.com/GoogleChrome/modern-web-guidance-src){:target="_blank"}
- [A community-maintained catalog of terminal UIs, from system monitors to AWS, Nomad and Airflow dashboards. If you live in the terminal, skim it. You'll probably find a few keepers.](https://github.com/rothgar/awesome-tuis){:target="_blank"}
- [A local browser UI where you annotate agent plans, specs and diffs, then send the feedback straight back to Claude Code, Codex or Gemini CLI. Worth a look if you're tired of copy-pasting review comments into chat.](https://github.com/backnotprop/plannotator){:target="_blank"}
- [Alibaba's internal AI code reviewer, now open source. Their benchmark claims higher precision than Claude Code at roughly 1/9 the tokens, trading recall for fewer false alarms. Worth trying in CI.](https://github.com/alibaba/open-code-review){:target="_blank"}
- [A community fork keeping the abandoned Maybe Finance app alive after roughly $1M of development. It's a self-hostable Rails personal finance app, and it ships CLAUDE.md and AGENTS.md files, which are worth reading to see how a real repo sets up agent guidance.](https://github.com/we-promise/sure){:target="_blank"}
- [A handy reference for anyone building on Danish open banking: 93 banks via Enable Banking, with consent caps, personal vs. business coverage and beta flags. Check it before promising a bank integration.](https://bankmcp.dk/banks/dk/){:target="_blank"}
- [Jimp is image processing in pure JavaScript, with no native dependencies to compile. It runs in Node, browsers and Cloudflare Workers. The live playground is a nice touch, and v2 adds WASM plugins for WEBP and AVIF.](https://jimp-dev.github.io/jimp/){:target="_blank"}
- [A macOS menu bar app that tracks every dev server you have running across projects, with one-click open and kill. Handy if you juggle several localhost ports and keep hunting for the stray process.](https://www.portmenu.dev/){:target="_blank"}
