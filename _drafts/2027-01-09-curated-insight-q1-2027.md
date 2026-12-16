---
layout: post
title: "Curated insight Q1 2027"
description: ""
comments: false
category: "Curated Insights"
keywords: ""
---
<!-- markdownlint-disable MD033 MD020 MD025-->
# My favorites<a name="favorites"></a>
- [A well-organized reading list covering architecture patterns, trade-offs, and evolutionary design, with Richards and Ford's new antipatterns book up top. Handy if you're building a team's architecture bookshelf.](https://www.workingsoftware.dev/the-ultimate-list-of-software-architecture-books/?utm_source=brevo&utm_medium=email&utm_campaign=Level%20Up%20-%20Issue%20382){:target="_blank"}
- [Drew DeVault scrutinizes Rex, a new closed-source terminal from Hashimoto's Superlogical, and the investors behind it. Useful food for thought on who funds the tools you adopt.](https://drewdevault.com/blog/A-weird-little-terminal/){:target="_blank"}
- [Eighteen months on, Euclid revisits its Vertical AI moat framework. Agents make migrations take days, not months, so switching pain no longer protects you. Essential reading for anyone building or buying vertical software.](https://insights.euclid.vc/p/dude-who-moved-my-moat?utm_source=www.founderweekly.com&utm_medium=newsletter&utm_campaign=founder-weekly-issue-758-december-9-2026&_bhlid=c5affb3a3c15eb1d63e760aaa032c15cc3616f7e){:target="_blank"}
- [Spreadsheets are where businesses discover the software they need, and Swizec argues vibe coding is the next incarnation. Useful framing for anyone turning messy one-off tools into real software.](https://swizec.com/blog/vibe-coding-is-the-new-spreadsheet){:target="_blank"}
- [Security teams are often the 'department of no', and Atlassian's fix is co-owning change with the business and making engagement the path of least resistance. Useful if you lead teams.](https://www.atlassian.com/blog/how-we-build/security-you-want-to-go-to){:target="_blank"}

## Agile, Leadership and Product<a name="agile"></a>
- [A founder admits how fast AI hype and agent wins and flops swing their sense of self-worth. Useful reframes for staying steady, which matter if you lead a team through this.](https://yewjin.substack.com/p/staying-calm-in-the-age-of-ai){:target="_blank"}
- [Stuck in circular meetings? Steal these staff engineer phrases, like “What does done look like?”, and learn the move behind each. Only works if you mean it.](https://louisedeason.substack.com/p/seven-phrases-i-stole-from-staff){:target="_blank"}
- [A director's practical filter for which management rituals to keep now that code is cheap: if a practice rests on coordination, trust or verification, it still stands. Useful for auditing your own team's habits.](https://karimjedda.com/engineering-management-after-cost-of-code-collapse/?utm_source=brevo&utm_medium=email&utm_campaign=Level%20Up%20-%20Issue%20383){:target="_blank"}

## Architecture, Development & Software development practices <a name="development"></a>
- [Callstack and Margelo's NitroUI runs React directly on the UI thread and renders native UIKit and Android views synchronously. Worth a look if you've hit React Native's cross-thread friction with gestures or inputs.](https://www.callstack.com/blog/nitroui-puts-react-on-the-ui-thread){:target="_blank"}
- [Performance is evidence of mastery, not a feature. Drawing on 100+ Microsoft engagements, Alex Russell argues for simpler systems your team can truly understand, over frameworkism. Worth reading before your next architecture decision.](https://infrequently.org/2026/12/contemporary-web-architecture-guidance/){:target="_blank"}
- [Luke Murphy ran ~1,000 agent runs against design system docs to see where they fail. If you're wiring up an MCP server, check whether your docs are machine-readable first.](https://www.smashingmagazine.com/2026/12/how-make-design-system-documentation-ai-ready/){:target="_blank"}
- [GPUI is the Rust GPU-accelerated UI framework behind the Zed editor. This intro goes from a Hello World window to a clickable counter. Worth a look if you're curious about native UIs beyond Electron.](https://gpui.rs/docs/){:target="_blank"}
- [MCP and A2A are moving under Linux Foundation governance, with rivals shipping the same interfaces. Worth reading if you're deciding what to build on: agent integration is becoming infrastructure, so expect spec churn.](https://stackoverflow.blog/2026/12/11/dispatches-from-o-reilly-the-interfaces-are-arriving/){:target="_blank"}

## AI, LLM & Machine Learning<a name="ai"></a>
- [Qwen4-35B-A3B is an Apache-2.0 multimodal MoE with 1M context and only ~3.8B active parameters. Day-0 support in llama.cpp, vLLM and MLX makes on-device runs worth testing.](https://huggingface.co/blog/qwen4){:target="_blank"}
- [Microsoft bets frontier models need less harness, not more: one bash tool and a tiny prompt. Try it in a container, since there's no sandbox, and rethink your workflows.](https://github.com/microsoft/FreeHand){:target="_blank"}
- [An honest before-and-after on LLM workflows: agents now draft whole PRs, yet plenty of attempts still get binned. Great for calibrating your own habits and your team's.](https://www.seangoedecke.com/how-i-use-llms-in-2026/?utm_source=brevo&utm_medium=email&utm_campaign=Level%20Up%20-%20Issue%20383){:target="_blank"}
- [Block's self-hostable workspace where humans and AI agents share rooms on a Nostr relay you own. Worth a look if you're wondering what agent-native team collaboration looks like without vendor lock-in.](https://github.com/block/buzz){:target="_blank"}
- [Open source engine that wires coding agents, source control, CI and review into a YAML-defined workflow with verification loops. Worth a look if you're figuring out how to make agent-written code shippable.](https://github.com/superplanehq/superplane){:target="_blank"}

## DevOps, Observability & Security<a name="devops"></a>
- [Operation ShadowCloud ran C2 through public GitHub repos for two years, and the commit history became the operators' own task list. A good reminder that your trusted SaaS domains are an attack surface too.](https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html){:target="_blank"}
- [Cloudflare open-sourced the security-audit skill they run internally, and it works with any frontier model for roughly $15 to $100 per service. The key idea is to fix the invariant the code relies on, not only the bug.](https://blog.cloudflare.com/new-security-audit-skill/){:target="_blank"}
- [Lethain lays out how Imprint is planning for a world where security findings keep accelerating. Cheap attackers, shifting defenses, and defenders who hold the context. It's a useful frame if you're setting security strategy now.](https://lethain.com/security-strategy/){:target="_blank"}
- [Netflix lays out how they sandbox AI agents, trace what they do, and enforce guardrails at runtime. If you're giving agents real access to production systems, this is a practical blueprint.](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7){:target="_blank"}

## Tools and things from Github <a name="tools"></a>
- [GTKX lets you build native GTK/Adwaita Linux apps with React and TypeScript, plus Vite, Vitest and Storybook. Worth a look if you miss web-style DX on the desktop.](https://gtkx.dev/blog/gtkx-2-0){:target="_blank"}
- [GPUI is the Rust GPU-rendered UI framework behind Zed, with a React-and-Tailwind feel and no virtual DOM. Worth a look if you're weighing native Rust over Electron for fast desktop apps.](https://gpui.rs/){:target="_blank"}
- [From the Zed team: a forge that stores agent conversations alongside code, so 'agent blame' takes you past git blame to the why. Worth a look if agents ship your code.](https://delta.dev/){:target="_blank"}
- [A library of 167 animated React components for Tailwind v4 and Motion that you install via shadcn registry URLs. It also publishes llms.txt, so your coding agent can pick and install components itself.](https://github.com/codse/animata){:target="_blank"}
- [Open-source TypeScript engine for PDFs and XRechnung/ZUGFeRD e-invoices, with no headless Chrome or Java. If Germany's 2027 e-invoicing mandate is on your roadmap, this is worth a look.](https://jasy.dev/){:target="_blank"}
