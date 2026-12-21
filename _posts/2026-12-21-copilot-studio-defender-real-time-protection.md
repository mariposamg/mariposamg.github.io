---
title: "Copilot Studio Agents and Defender: What Changes on 23 December, and What Admins Must Decide Before"
date: 2026-12-21 04:00:00 +0100
categories: [AI, Governance]
tags: [copilot-studio, microsoft-defender, agentic-ai, ai-security, governance, power-platform]
description: "Defender's Copilot Studio onboarding retires on 23 December 2026 and blocking doesn't migrate. What changes, what it covers, the admin options and the gaps."
mermaid: false
image:
  path: /assets/img/posts/cs-def-1-what-changes.png
  alt: "On 23 December, Copilot Studio agents go from block to audit only unless a new blocking rule is enabled"
---

> 🇫🇷 Version française : [Agents Copilot Studio et Defender : ce qui change le 23 décembre](/posts/copilot-studio-defender-protection-temps-reel/)
{: .prompt-tip }

If you turned on **Microsoft Defender real-time protection** for your Copilot Studio agents, there is a date to put in your calendar this week: **23 December 2026**.

On that day, Microsoft retires the current Defender onboarding experience for Copilot Studio. Existing blocking settings don't migrate automatically. **Any agent that isn't covered by an enabled blocking rule falls back to audit mode: Defender raises alerts, but blocks nothing** ([Microsoft Learn](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection)).

This post takes it in the order I'd present it to a leadership team: how it works today, the change, why it matters, what admins should decide, and the gaps to review whatever you pick.

## How it works today

![Before every tool call, the agent asks the threat detection provider to allow or block](/assets/img/posts/cs-def-0-how-it-works.png)

First, a quick baseline, so everyone starts from the same place.

**1. Every Copilot Studio agent has built-in protection.** Agents block user prompt injection (UPIA) and cross-domain prompt injection (XPIA) attacks at runtime, with no configuration.

**2. Admins can add an external threat detection system on top.** In the Power Platform admin center (Security › Threat detection › Additional threat detection), per environment, an admin connects a provider: Microsoft Defender, a third-party product, or your own service. From then on, every time the orchestrator is about to call a tool, Copilot Studio sends the provider the context: the user's recent prompt and chat history, the outputs of previous tools, the agent and user identity, and the proposed tool with its inputs and the agent's reasoning.

**3. The provider answers "allow" or "block" within one second.** If it blocks, the agent stops and tells the user the message was blocked. If it doesn't answer in time, the tool runs by default (an admin can change this with "Set error behavior"). It only applies to agents that use generative orchestration.

**4. Defender was plugged in through a dedicated onboarding** in the Defender portal (Settings › Security for AI › Get started › Copilot Studio), on top of those Power Platform settings. That's the setup that retires on 23 December.

Source: [Enable external threat detection and protection for Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/external-security-provider).

## The change: from an onboarding switch to real-time protection rules

![From the onboarding switch to real-time protection rules](/assets/img/posts/cs-def-4-change-paths.png)

Until now, blocking for Copilot Studio agents was set up through a dedicated onboarding in the Defender portal and, for some tenants, by declaring Defender as the threat detection provider in the Power Platform admin center.

From 23 December, real-time protection is managed **only** through rules in the Defender portal, under **Settings › Security for AI › Policies & rules › Real-time protection**:

| Rule | What it does |
|---|---|
| **Default rule** (built in) | Audits all agents. Generates security alerts, blocks nothing. |
| **Custom rules** | Block matching actions before they execute, and log them as behaviors in Advanced Hunting (`BehaviorInfo` table) for investigation, custom detections and automation. |

Automatic tenant-level onboarding of supported Copilot Studio agents started rolling out in public preview on 22 November 2026, for tenants with Security for AI agents enabled. What doesn't follow is the blocking you had configured.

> Real-time protection for Copilot Studio agents is in **preview**. Check the [Learn page](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection) before acting: this area moves fast.
{: .prompt-warning }

## Why it matters for the business

![Four threat scenarios Defender can block before they run](/assets/img/posts/cs-def-5-threat-scenarios.png)

**An agent that calls tools is an agent that acts.** Copilot Studio agents send emails, update records and call APIs through connectors, flows and MCP servers. Real-time protection is the control that stops a risky action *before* it runs.

Defender covers four threat scenarios today:

| Scenario | Example | When blocking is on |
|---|---|---|
| **Malicious content propagation** | A malicious URL in a user request or tool response that the agent would pass along | The request, response or tool call carrying it is blocked |
| **Secret exfiltration** | An API key or token the agent would disclose or send to a tool | The disclosure or the tool call is blocked |
| **Evasion techniques** | Encoded or obfuscated instructions meant to slip past controls | The interaction is blocked where it's detected |
| **Unsafe email domain** | The agent is about to email a domain flagged as untrusted | The tool call is blocked before it runs |

**Audit mode tells you about the incident. Blocking mode prevents it.** For a pilot, alerts are fine. For an agent in production with write actions, the difference is the incident itself.

But coverage isn't the same for every agent type:

![What Defender real-time protection inspects for each agent type](/assets/img/posts/cs-def-2-coverage.png)

| Agent type | Status | What's inspected |
|---|---|---|
| Foundry agents | Preview | User requests, agent responses, tool calls and tool responses |
| Agent 365 tooling servers (Work IQ, custom MCP) | GA | Tool calls and responses |
| **Copilot Studio agents** | **Preview** | **Tool calls only, and only for agents built on the [standard harness](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview)** |

## The admin side: what to do before Wednesday

![Three admin steps across two portals before 23 December](/assets/img/posts/cs-def-6-admin-steps.png)

The steps, per [Microsoft Learn](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection):

1. **Disable the old onboarding**: Defender portal › Settings › Security for AI › Get started › Copilot Studio.
2. **If Defender is your threat detection provider** in the Power Platform admin center (Security › Threat detection › Additional threat detection and protection for Copilot Studio agents): for each environment or environment group, clear the endpoint link and the Entra app ID registered for Defender, then save.
3. **Re-create and enable your blocking rules**: Settings › Security for AI › Policies & rules › Real-time protection › **Create rule**. Choose the scope (all agents or specific ones), the exclusions, and the detection types.

Prerequisites: Security for AI agents enabled, including the **Microsoft 365 connector**, and the Security Administrator role or higher ([Learn](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai)).

Then the real decision: what do you block, and for whom?

![Admin options A, B, C and six gaps to review](/assets/img/posts/cs-def-3-options-risks.png)

| Option | Fits | Watch |
|---|---|---|
| **A. Block for all agents** | Few agents, mostly in production, a SOC ready for the alerts | Test it on makers' dev agents too, or exclude them on purpose |
| **B. Block for production agents** *(my default)* | Most enterprises | Keep the Default rule auditing the rest, and widen with what the alerts teach you |
| **C. Audit only, on purpose** | Pilots with no write actions, while you learn the alert volume | Write the decision down, with a date to revisit |

If you just let 23 December happen, there's no record that anyone decided. And whichever you pick, **check that the rule really blocks**: the Default rule only audits, and an unchecked status toggle looks exactly like protection.

## The gaps to review, whatever you choose

![Six questions to answer before calling agents protected](/assets/img/posts/cs-def-7-gaps.png)

- **Agents outside the scope.** Only standard-harness Copilot Studio agents are covered. Agents built on the newer harnesses aren't. Inventory them, and know which of your production agents sit where.
- **Tool calls only.** For Copilot Studio, Defender doesn't inspect the user's prompt or the agent's answer. Keep Prompt Shields, DLP and sensitivity labels in the picture. Prompt Shields block events are also recorded as behaviors.
- **No connector, no alerts.** Without the Microsoft 365 connector, alerts and incidents for Copilot Studio agents don't appear in the Defender portal.
- **Exclusions need an identity.** Only agents with a **Microsoft Entra agent ID** appear in the rule's agent picker.
- **Prompts end up in alerts.** By default, suspicious prompt snippets are attached to alerts as evidence. Secrets are redacted, but conversations can still be sensitive. Decide on *prompt evidence collection* (Settings › Security for AI) with your privacy team.
- **Nobody owns the rule.** Based on my recent experience with agents moving from pilot to production, **agent security tends to fall between two chairs**. The maker thinks it's the admin's job; the admin thinks Defender has it covered. Name an owner per rule, and test the block before go-live.

## Pitfalls

- **"Onboarded" isn't "protected".** Automatic tenant-level onboarding gives you visibility and audit. Blocking still needs an enabled custom rule.
- **Two places to clean.** The Defender onboarding *and* the Power Platform threat detection provider settings, per environment or environment group.
- **Licensing is a separate topic.** Agent security for Copilot Studio and Foundry is moving under Microsoft Agent 365 ([transition guide](https://learn.microsoft.com/defender-xdr/security-for-ai/transition-agent-security-to-agent-365)). Check your entitlements with your Microsoft contact rather than assuming.

## Takeaways

1. **On 23 December 2026, the Defender onboarding for Copilot Studio retires**, and blocking settings don't migrate.
2. **Without an enabled blocking rule, your agents run in audit mode**: alerts, no blocking.
3. **Disable the old onboarding, clean the Power Platform provider settings, and re-create your rules** before Wednesday.
4. **Block production agents first.** Audit the rest on purpose, not by default.
5. **Know the limits**: preview, tool calls only, standard harness only, no alerts without the Microsoft 365 connector.
6. **Every blocking rule needs an owner and a test.**

Governing what agents can reach is the same discipline as governing what they can read: see [Power BI MCP: business value and admin choices](/posts/power-bi-mcp-business-value-admin-guide/), and the [Agentic BI reference architecture](/posts/agentic-bi-microsoft-fabric/) for where Copilot Studio sits in the stack.

*Who owns the blocking rules for your agents today: the maker, the Power Platform admin, or the SOC? Tell me on [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*
