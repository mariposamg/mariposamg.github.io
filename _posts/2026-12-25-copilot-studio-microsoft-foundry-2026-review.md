---
title: "Copilot Studio and Microsoft Foundry: What We'd Love in 2027, and What Really Changed in 2026"
title_fr: "Copilot Studio et Microsoft Foundry : ce qu'on aimerait avoir en 2027, et ce qui a vraiment changé en 2026"
date: 2026-12-25 18:00:00 +0100
categories: [AI, Architecture]
tags: [copilot-studio, microsoft-foundry, agentic-ai, ai-evaluation, governance, year-in-review, francais]
description: "Four things I'd love to have in Copilot Studio and Microsoft Foundry in 2027, then 2026 month by month: what went GA, what is still in preview and what closed."
description_fr: "Quatre choses qu'on aimerait avoir dans Copilot Studio et Microsoft Foundry en 2027, puis 2026 mois par mois : ce qui est en GA, ce qui reste en preview, ce qui s'est arrêté."
mermaid: false
image:
  path: /assets/img/posts/agents-2026-0-metro-en.png
  alt: "2026 as a metro map: a Copilot Studio line and a Foundry line, with milestones month by month, meeting in March and October"
image_fr:
  path: /assets/img/posts/agents-2026-0-metro-fr.png
  alt: "2026 en plan de métro : la ligne Copilot Studio et la ligne Foundry, avec leurs jalons mois par mois, se croisent en mars et en octobre"
---

{% include post-lang-switch.html %}

<div class="post-lang" lang="en" markdown="1">

I'll start with the end: four things I'd love to have in Copilot Studio and Microsoft Foundry in 2027. None of them is a new model. They're what I miss when an agent has to go live and stay under control.

Then comes what 2026 really brought. I reread a year of release notes and drew them as a metro map: two lines, with the milestones of each month. It isn't a full list. I kept what changes a design decision, what is generally available (GA), what is still in preview, and what closed along the way. I did the same for [Microsoft Fabric](/posts/microsoft-fabric-2026-review/).

## What we'd love in 2027

![Four problems and four wishes for 2027: a built-in release gate, gradual rollout with rollback, computer use closed by default, one spending limit per agent](/assets/img/posts/agents-2026-8-wishes-en.png)

This part is opinion. Each wish starts from how things work today, and links to the 2026 milestone behind it.

### A built-in release gate that reads the answers

Since [March](#march-2026), both platforms can test an agent. But a bad result stops nothing by itself. Copilot Studio warns you when an agent has no evaluation, but [the warning doesn't block publishing](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-results). To block a release, you assemble the gate yourself with the [Copilot Agent Kit](https://learn.microsoft.com/microsoft-copilot-studio/guidance/alm#establish-a-testing-strategy-and-quality-gates). In Foundry, the default CI/CD workflow deploys the agent, sends it a greeting and [doesn't read the reply](https://devblogs.microsoft.com/foundry/cicd-for-microsoft-foundry-prompt-agents/). I'd love one setting in the pipeline: below 90% right answers, nothing ships. Every team would have a gate, including those with nobody to build one.

### Gradual rollout and a real rollback

A [hosted agent](#july-2026) is your own code, running on Foundry. Today, one version takes 100% of the traffic: [traffic splitting isn't supported](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent-production#roll-out-a-production-version). In Copilot Studio, going back after a model change means [redeploying the last validated version](https://learn.microsoft.com/microsoft-copilot-studio/guidance/manage-agent-model-migration#migration-phases) of the solution. It would be great to open a new version to 5% of users, look at the results, then continue or go back in one click. A regression would reach a few people, not the whole company.

### Computer use closed by default, everywhere

With [computer use](#april-may-2026), a Copilot Studio agent clicks and types on a screen, like a person. What it can open depends on the harness, the software that runs the agent. The new [Copilot harness](#october-2026) shows the way: no website opens until an admin says so. But its version of computer use is in preview (GA is [planned for January 2027](https://www.microsoft.com/microsoft-365/roadmap?featureid=576272)) and limited to public websites without sign-in. On the standard harness, where computer use is already GA and can also drive desktop applications, everything is open by default and the agent uses the maker's credentials. I'd like the same rule on both: an allow list that starts empty. Security would no longer depend on a box someone has to remember to tick.

### One spending limit per agent, everything included

An agent spends in several places: the model, the tools, the flows it calls, the compute it runs on. Copilot Studio can turn off an agent that goes over its monthly limit, but [not the agent flows it calls](https://learn.microsoft.com/power-platform/admin/manage-copilot-studio-copilot-credits-capacity#manage-monthly-consumption-limits-for-copilot-studio-agents). In Foundry, [cost controls](https://learn.microsoft.com/azure/foundry/concepts/cost-controls), in preview, count model tokens only, and not those of Claude. Compute and tools stay outside. It would be great to set one amount, in euros or dollars, for all of it. You could finally announce a budget per agent, and keep it.

I looked for these four in the Copilot Studio entries of the Microsoft 365 roadmap and in Foundry's Ignite 2026 announcements. Apart from computer use going GA, I found nothing (as of November 2026). If you've seen something, tell me.

## What really changed in 2026

Now the year itself: how things work today, then the milestones, month by month.

### How it works today: two lines, one destination

![Copilot Studio and Microsoft Foundry compared: what you provide, what it runs on, what you pay for, when to start there](/assets/img/posts/agents-2026-1-two-lines-en.png)

First, the baseline, so everyone starts from the same place.

**An agent is a model plus a loop.** It reads a request, decides what to do, calls tools, reads the results and answers. The software that runs this loop is called a [harness](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview).

**Copilot Studio** is the low-code line. You describe the agent, add knowledge and tools, and publish it to a channel such as Teams. Microsoft runs the rest, and usage is measured in Copilot Credits.

**Microsoft Foundry** is the pro-code line. A *prompt agent* is a definition that Foundry Agent Service runs for you. A [*hosted agent*](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) is your own code, in a container, on Microsoft's infrastructure.

**You can combine them.** A Copilot Studio agent can call a Foundry agent. The real question is who will own each part.

### The year, month by month

| Month | Copilot Studio | Microsoft Foundry |
|---|---|---|
| January | VS Code extension, GA | |
| February | | Agent Framework, release candidate |
| **March** | **Agent evaluation, GA** | **Evaluations, GA** |
| April | Agent-to-agent (A2A), GA | Agent Framework 1.0, GA |
| May | Computer use, GA | |
| June | Microsoft Copilot harness, preview | [Claude models, GA](https://claude.com/changelog/claude-in-microsoft-foundry-generally-available) |
| July | Entra Agent ID on every new agent | Hosted agents, GA |
| August | Fabric IQ connection, preview | |
| September | | Routines and A2A, GA |
| **October** | **Upgrade to the Copilot harness, preview** | **Copilot harness, preview** |
| November | Memory, GA rolling out by region | Voice agents and Managed Compute, GA |
| December | | CI/CD for prompt agents, preview |

The two lines meet twice: in March, when agent evaluation went GA on both, and in October, when the Microsoft Copilot harness, already in Copilot Studio, reached Foundry.

An empty cell means I didn't pick anything, not that nothing shipped. Statuses are those at release, from the [Copilot Studio release notes](https://learn.microsoft.com/microsoft-copilot-studio/whats-new) and the [Foundry blog](https://devblogs.microsoft.com/foundry/category/whats-new/).

### March: evaluation arrives, and it's my milestone of the year {#march-2026}

![Copilot Studio test methods: answer quality needs no expected result; meaning, exact, keyword and tool use compare with your ground truth](/assets/img/posts/agents-2026-2-proof-en.png)

Foundry [announced it on 16 March](https://techcommunity.microsoft.com/t5/microsoft-foundry-blog/generally-available-evaluations-monitoring-and-tracing-in/ba-p/4502760), Copilot Studio [on 31 March](https://techcommunity.microsoft.com/blog/copilot-studio-blog/agent-evaluation-in-microsoft-copilot-studio-is-now-generally-available/4507392). Before that, "we tested it" often meant that someone had asked ten questions in a chat window.

On the same day, the new [Foundry Agent Service](https://devblogs.microsoft.com/foundry/foundry-agent-service-ga/) went GA, now built on the Responses API. It's the base that almost everything on the Foundry line runs on: prompt agents from March, hosted agents from July.

There is a trap, though. In Copilot Studio, every test set starts with a method called [Answer quality](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-overview). It checks that a response is relevant, grounded, complete, and that the agent tried to answer. **It doesn't ask you for the expected answer.**

So an agent can get a good grade with a wrong number, as long as the number comes from a retrieved document. Last year's price list is grounded too.

The methods that catch this are the ones that compare with something you wrote: Meaning match, Exact match, Keyword match, Tool use. For Meaning match, check the pass score as well: the default is 50 out of 100.

**My default:** Answer quality on everything, plus an expected answer on every question where a mistake costs something.

### April and May: agents leave their platform {#april-may-2026}

![Three ways to reach a system: tool or connector, agent-to-agent, computer use, from most to least controlled](/assets/img/posts/agents-2026-3-reach-en.png)

A2A went GA in Copilot Studio in April and in Foundry in September. Computer use followed in Copilot Studio in May: the agent works on a screen, with a virtual mouse and keyboard, in applications that have no API.

I'd choose in this order: a tool or connector, then A2A, then computer use. Each step reaches more systems and is harder to control. For [computer use](https://learn.microsoft.com/microsoft-copilot-studio/computer-use), two details belong in your design:

- **The cost follows the steps.** A step costs 5 Copilot Credits, or 15 with a premium model. Microsoft's example, a four-step time sheet, costs 20 credits per run.
- **On the standard harness, access is open by default.** The agent can act on any website or application until you turn on access control and list the allowed ones. The version for the Copilot harness, in preview, does the opposite: [no website opens](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/computer-use-overview#manage-website-access) until an admin decides so.

*Trade-off:* computer use unlocks a legacy application in days, but you now depend on its screens. Plan the API anyway.

### July: every agent gets a badge {#july-2026}

![Identity, reach and controls for Copilot Studio agents and Foundry hosted agents](/assets/img/posts/agents-2026-4-identity-en.png)

Since July, Copilot Studio creates a [Microsoft Entra Agent ID](https://learn.microsoft.com/microsoft-copilot-studio/admin-use-entra-agent-identities) for every new agent, with no opt-out. (The feature page gives May as the start; the release notes say July.) The connectors an agent uses appear as API permissions on that identity, and Conditional Access can target them.

On the Foundry line, hosted agents went GA the same month, each with its own Entra identity. In November, [network egress controls](https://learn.microsoft.com/azure/foundry/agents/how-to/add-hosted-agent-guardrails#network-egress-controls) went GA for them: you decide which hosts the agent may call, and the rule is enforced outside its sandbox.

This is the change I'd show a security team first. **An agent is no longer a feature inside an app. It's an identity, with permissions, logs and a lifecycle.**

Two things to check in your tenant:

- **Older agents.** Copilot Studio agents created before the change keep their app registration until they are migrated.
- **The sponsor.** Copilot Studio records the agent's owner as the [sponsor](https://learn.microsoft.com/microsoft-copilot-studio/govern-agents-identities-overview#work-with-agent-identities) of its identity. When that person changes team or leaves, Entra can [pass the role to their manager](https://learn.microsoft.com/entra/id-governance/agent-sponsor-tasks), but only if you set up a lifecycle workflow and have the license for it. Without that, it's on you to remember.

### October: the lines meet again {#october-2026}

![Standard harness versus Microsoft Copilot harness: shape of the work, who decides the path, risk to watch](/assets/img/posts/agents-2026-5-harness-en.png)

Copilot Studio opened the Microsoft Copilot harness in preview in June. In October it added a preview tool to upgrade existing agents, and Foundry introduced [a Copilot harness for prompt agents](https://learn.microsoft.com/azure/foundry/agents/how-to/use-tools-skills-copilot-harness), also in preview.

It suits long work: several steps, large files, results to check along the way. The standard harness stays the better fit for short, high-volume conversations. Microsoft's own [guidance](https://learn.microsoft.com/microsoft-copilot-studio/guidance/choose-harness) says a more capable harness can overwork a simple problem, with more credits and more latency for the same result.

*Watch out:* since October, [Work IQ](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/add-work-iq) is GA and added by default to every new agent on the Copilot harness. It connects the agent to Outlook mail, calendar, Teams, SharePoint and OneDrive, and **write operations are on by default**, within your organization's permissions and policies. Before you publish, keep only the workloads the agent needs.

In November, a third harness went GA: the [Customer Conversation harness](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/overview-customer-conversation), for customer service over voice and chat. Specialized sub-agents each handle a topic and can pass the conversation to a person. If your agent talks to customers, on a website or by phone, look at this one first.

**My default:** don't migrate an agent that works. Rebuild one on the new harness when the task has outgrown it, and compare both on the same test set. In Foundry you choose the harness when you create the agent, so plan a new agent, not a switch.

### November: open models on dedicated GPUs, without the infrastructure

![Three ways to deploy a model in Foundry: pay-per-token, provisioned throughput and Managed Compute, with what each one bills and when to choose it](/assets/img/posts/agents-2026-9-compute-en.png)

[Managed Compute went GA on 20 November](https://devblogs.microsoft.com/foundry/managed-compute-ga/), after a preview in June. It runs open models from the Hugging Face collection on GPUs dedicated to you. There's no virtual machine to size and no Kubernetes to operate, and Microsoft patches the runtime. Your application calls the same Foundry endpoint as for the other models.

The question isn't whether it's better. It's what you want to pay for:

- **Pay-per-token:** you pay for what you use. Good for starting, and for traffic that goes up and down.
- **[Provisioned throughput](https://learn.microsoft.com/azure/foundry/openai/concepts/provisioned-throughput):** you pay for reserved capacity, on the models sold by Azure. Good for a steady load that needs stable latency.
- **[Managed Compute](https://learn.microsoft.com/azure/foundry/concepts/managed-compute-overview):** you pay by the hour for each GPU. Good when you need a specific open model, or a private network with no outbound access.

An order of magnitude: one H100 costs $7.91 an hour on a Global deployment (Azure public price, December 2026). Left on all month, that's about **$5,800, even if nobody asks a question**. A deployment that keeps data in the EU costs 20% more.

*Watch out:* the built-in content filters of Azure AI Content Safety [aren't applied](https://learn.microsoft.com/azure/foundry/concepts/managed-compute-overview#limitations) to these deployments. If your agent faces users, call that service from your own code.

**My default:** start with pay-per-token, measure for a month, then compare with the monthly price of the GPU. Move only for the volume, or for a model you can't get any other way.

### What closed along the way

![What closed or will close: stored completions, WhatsApp through Azure Communication Services, Foundry visual workflows, old Defender onboarding, Prompt flow](/assets/img/posts/agents-2026-6-closed-en.png)

Year-in-review posts rarely list these. They are the ones that break things.

- **26 Aug 2026:** The Azure OpenAI [Assistants API](https://learn.microsoft.com/azure/foundry/how-to/navigate-from-classic) and the `azure-ai-inference` package. *Move to:* [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/migrate) for the agents, and the `openai` package for model calls.
- **15 Oct 2026:** Foundry [stored completions](https://learn.microsoft.com/azure/foundry-classic/openai/how-to/stored-completions-retirement). *Move to:* Responses API and agent traces.
- **23 Oct 2026:** New [WhatsApp connections](https://learn.microsoft.com/microsoft-copilot-studio/publication-add-bot-to-whatsapp) through Azure Communication Services in Copilot Studio. *Good to know:* agents already connected keep working.
- **1 Dec 2026:** The Foundry [visual workflow designer](https://learn.microsoft.com/azure/foundry/agents/concepts/workflow#migration-guide), which never left preview. *Move to:* Agent Framework, or your exported YAML in a hosted agent.
- **23 Dec 2026:** The old Defender onboarding for Copilot Studio. *Move to:* [new blocking rules to create](/posts/copilot-studio-defender-real-time-protection/).
- **31 Mar 2027:** [Foundry classic agents](https://learn.microsoft.com/azure/foundry-classic/agents/whats-new), the previous version of Agent Service. *Move to:* the new agents, with the [migration guide](https://learn.microsoft.com/azure/foundry/agents/how-to/migrate). Threads become conversations, and runs become responses.
- **20 Apr 2027:** [Prompt flow](https://learn.microsoft.com/azure/foundry-classic/how-to/prompt-flow-migration-overview). *Move to:* Agent Framework.

If you still have classic agents, start there: March is three months away.

The workflow designer is the lesson of the year: **a preview can close before it ever reaches GA.** If you build on one, write down your exit first.

### What 2026 didn't bring: your ground truth

![Four steps: write the expected answer, ask the agent, compare, block the release if it fails](/assets/img/posts/agents-2026-7-gap-en.png)

Both platforms can now run tests, score them and follow them in production. Neither can tell you what the right answer is.

You can start without any platform. Export the agent's answers to a CSV file, next to the answer your business users agreed on. The data here is synthetic:

```text
question,check,expected,answer
What were net sales in Q3?,number,973562,"Net sales reached 1,204,310 in Q3, driven by strong demand."
How many orders were cancelled?,number,2101,"2,101 orders were cancelled."
What is the margin forecast for 2030?,contains,not available,"This forecast is not available in my sources."
```

Then compare. This script needs nothing but Python:

```python
import csv, re, sys

def numbers(text):
    return [float(n.replace(",", "")) for n in re.findall(r"\d[\d,]*(?:\.\d+)?", text)]

def is_right(case):
    answer, expected = case["answer"], case["expected"]
    if case["check"] == "number":      # right value, within 0.5%
        target = float(expected)
        return any(abs(n - target) <= 0.005 * abs(target) for n in numbers(answer))
    if case["check"] == "contains":    # the word the business requires
        return expected.lower() in answer.lower()
    raise ValueError(f"unknown check: {case['check']}")

with open(sys.argv[1], newline="", encoding="utf-8") as f:
    cases = list(csv.DictReader(f))

failed = [c for c in cases if not is_right(c)]
for c in failed:
    print(f"FAIL  {c['question']}\n      expected {c['expected']}, got: {c['answer']}")
print(f"{len(cases) - len(failed)}/{len(cases)} right")
sys.exit(1 if failed or not cases else 0)
```

```console
$ python gate.py answers.csv
FAIL  What were net sales in Q3?
      expected 973562, got: Net sales reached 1,204,310 in Q3, driven by strong demand.
2/3 right
```

The first answer is fluent, confident and 24% off. The exit code is 1, so a CI pipeline stops there. The third case matters just as much: it checks that the agent admits what it doesn't know.

I ran this script locally on the sample above, not against a live agent. It's a starting point: "contains" is a blunt check, and one right number in an answer can hide a wrong one next to it. For a fuller version on Fabric data agents, with golden SQL and a calibrated critic, see [ground truth and release gates](/posts/fabric-data-agent-evaluation-ground-truth/).

## Pitfalls

- **Reading "GA" too broadly.** A2A is GA in Copilot Studio, but it's still in preview for agents on the Microsoft Copilot harness. Check the status for *your* harness.
- **Trusting a grade without an expected answer.** It tells you that the answer reads well.
- **Leaving computer use open.** Turn on access control before the first run.
- **Forgetting what Work IQ can write.** Check the workloads before you publish.
- **Migrating because it's new.** Ask which test case the new harness fixes.
- **Counting on a preview without an exit.** See the list above.

## Takeaways

1. **March is the date to remember:** evaluation is GA on both lines, so "we can't test agents" is no longer an excuse.
2. **Every new agent has an identity.** Check that its sponsor is the right person, and plan who takes over.
3. **Take the most controlled route that works:** tool, then A2A, then screen.
4. **Choose the harness by the shape of the work**, not by its release date.
5. **Write twenty expected answers in January.** Even the release gate I'd love to have in 2027 would need them.

*What would you love to have in 2027, and which milestone changed your 2026? Tell me on [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

</div>

<div class="post-lang" lang="fr" markdown="1">

Je commence par la fin : quatre choses que j'aimerais avoir dans Copilot Studio et Microsoft Foundry en 2027. Pas un nouveau modèle, mais ce qui manque encore pour mettre un agent en production et garder la main dessus.

Ensuite, je reviens sur ce que 2026 a vraiment apporté. J'ai relu un an de release notes et j'en ai fait un plan de métro : deux lignes, avec les jalons de chaque mois. La liste n'est pas exhaustive. J'ai retenu ce qui peut changer vos choix de design : ce qui est en GA (general availability), ce qui reste en preview et ce qui s'est arrêté en route. C'est le pendant de mon [bilan 2026 de Microsoft Fabric](/posts/microsoft-fabric-2026-review/?lang=fr).

## Ce qu'on aimerait avoir en 2027

![Quatre problèmes et quatre souhaits pour 2027 : une release gate intégrée, un déploiement progressif avec rollback, computer use fermé par défaut, une seule limite de dépense par agent](/assets/img/posts/agents-2026-8-wishes-fr.png)

Ici, je donne mon avis. Je pars à chaque fois de ce qui se passe aujourd'hui, avec un lien vers le jalon de 2026 concerné.

### Une release gate intégrée, qui lit les réponses

Depuis [mars](#mars-2026), on peut évaluer un agent sur les deux plateformes. Mais un mauvais résultat ne bloque rien tout seul. Copilot Studio vous prévient quand un agent n'a pas été évalué, mais [cela ne vous empêche pas de publier](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-results). Pour bloquer vraiment, il faut monter la gate soi-même avec le [Copilot Agent Kit](https://learn.microsoft.com/microsoft-copilot-studio/guidance/alm#establish-a-testing-strategy-and-quality-gates). Côté Foundry, le workflow CI/CD proposé par défaut déploie l'agent, lui dit bonjour, et [ne lit pas sa réponse](https://devblogs.microsoft.com/foundry/cicd-for-microsoft-foundry-prompt-agents/). J'aimerais un simple paramètre dans le pipeline : sous 90 % de bonnes réponses, on ne publie pas. Toutes les équipes auraient une release gate, y compris celles qui n'ont personne pour la construire.

### Un déploiement progressif et un vrai rollback

Un [hosted agent](#juillet-2026), c'est votre propre code qui tourne dans Foundry. Aujourd'hui, 100 % de son trafic va vers une seule version : [le traffic splitting n'est pas supporté](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent-production#roll-out-a-production-version). Dans Copilot Studio, revenir en arrière après un changement de modèle oblige à [redéployer la dernière version validée](https://learn.microsoft.com/microsoft-copilot-studio/guidance/manage-agent-model-migration#migration-phases) de la solution. J'aimerais ouvrir une nouvelle version à 5 % des utilisateurs, regarder les résultats, puis continuer ou revenir en arrière en un clic. Une régression toucherait quelques personnes, pas toute l'entreprise.

### Computer use fermé par défaut, partout

Avec [computer use](#avril-mai-2026), un agent Copilot Studio clique et tape au clavier comme le ferait une personne. Ce qu'il peut ouvrir dépend du harness, le logiciel qui fait tourner l'agent. Le nouveau [Copilot harness](#octobre-2026) montre la voie : aucun site accessible sans l'accord d'un admin. Mais computer use y est encore en preview (la GA est [annoncée pour janvier 2027](https://www.microsoft.com/microsoft-365/roadmap?featureid=576272)) et se limite aux sites publics, sans connexion. Avec le standard harness, où computer use est déjà en GA et pilote aussi des applications desktop, tout reste ouvert par défaut, et l'agent utilise les credentials du maker. J'aimerais la même règle des deux côtés : une allow list vide au départ. La sécurité ne dépendrait plus d'une case que quelqu'un doit penser à cocher.

### Une seule limite de dépense par agent, tout compris

Un agent dépense à plusieurs endroits : le modèle, les tools, les flows qu'il appelle, le compute sur lequel il tourne. Copilot Studio peut couper un agent qui dépasse sa limite mensuelle, mais [pas les agent flows qu'il appelle](https://learn.microsoft.com/power-platform/admin/manage-copilot-studio-copilot-credits-capacity#manage-monthly-consumption-limits-for-copilot-studio-agents). Dans Foundry, les [cost controls](https://learn.microsoft.com/azure/foundry/concepts/cost-controls), en preview, ne comptent que les tokens des modèles, et pas ceux de Claude. Le compute et les tools restent en dehors. J'aimerais fixer un seul montant, en euros, pour l'ensemble. On pourrait enfin annoncer un budget par agent, et le tenir.

J'ai cherché ces quatre sujets dans les entrées Copilot Studio de la roadmap Microsoft 365 et dans les annonces Foundry d'Ignite 2026. En dehors de la GA de computer use, je n'ai rien trouvé (état à novembre 2026). Si vous avez vu passer quelque chose, dites-le-moi.

## Ce qui a vraiment changé en 2026

Place à l'année elle-même : comment ça fonctionne aujourd'hui, puis les jalons, mois par mois.

### Comment ça fonctionne aujourd'hui : deux lignes, une même destination

![Copilot Studio et Microsoft Foundry comparés : ce que vous apportez, ce qui fait tourner l'agent, ce que vous payez, quand choisir l'un ou l'autre](/assets/img/posts/agents-2026-1-two-lines-fr.png)

Quelques bases d'abord, pour que tout le monde parte du même niveau.

**Un agent, c'est un modèle qui tourne en boucle.** Il lit la demande, décide quoi faire, appelle des tools, lit les résultats, puis recommence ou répond. Le logiciel qui pilote cette boucle s'appelle un [harness](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview).

**Copilot Studio**, c'est la ligne low-code. Vous décrivez l'agent, vous lui donnez des sources et des tools, puis vous le publiez dans un canal comme Teams. Microsoft s'occupe du reste, et la consommation se compte en Copilot Credits.

**Microsoft Foundry**, c'est la ligne pro-code. Avec un *prompt agent*, vous écrivez la définition et Foundry Agent Service l'exécute. Avec un [*hosted agent*](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents), vous apportez votre propre code, dans un container, et il tourne sur l'infrastructure de Microsoft.

**Les deux se combinent.** Un agent Copilot Studio peut appeler un agent Foundry. La vraie question, c'est de savoir qui sera l'owner de chaque morceau.

### L'année, mois par mois

| Mois | Copilot Studio | Microsoft Foundry |
|---|---|---|
| Janvier | Extension VS Code, GA | |
| Février | | Agent Framework, release candidate |
| **Mars** | **Agent evaluation, GA** | **Evaluations, GA** |
| Avril | Agent-to-agent (A2A), GA | Agent Framework 1.0, GA |
| Mai | Computer use, GA | |
| Juin | Microsoft Copilot harness, preview | [Modèles Claude, GA](https://claude.com/changelog/claude-in-microsoft-foundry-generally-available) |
| Juillet | Entra Agent ID pour chaque nouvel agent | Hosted agents, GA |
| Août | Connexion à Fabric IQ, preview | |
| Septembre | | Routines et A2A, GA |
| **Octobre** | **Upgrade vers le Copilot harness, preview** | **Copilot harness, preview** |
| Novembre | Memory, GA en cours de déploiement selon les régions | Voice agents et Managed Compute, GA |
| Décembre | | CI/CD des prompt agents, preview |

Les deux lignes se croisent deux fois : en mars, quand l'évaluation des agents passe en GA des deux côtés, et en octobre, quand le Microsoft Copilot harness, déjà disponible dans Copilot Studio, arrive dans Foundry.

Une case vide veut dire que je n'ai rien retenu ce mois-là, pas qu'il n'y a eu aucune release. Le statut indiqué est celui du jour de la sortie, d'après les [release notes de Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/whats-new) et le [blog Foundry](https://devblogs.microsoft.com/foundry/category/whats-new/).

### Mars : on peut enfin évaluer ses agents, et c'est mon jalon de l'année {#mars-2026}

![Les méthodes de test de Copilot Studio : Answer quality fonctionne sans réponse attendue ; Meaning match, Exact match, Keyword match et Tool use comparent avec votre ground truth](/assets/img/posts/agents-2026-2-proof-fr.png)

Foundry l'a [annoncé le 16 mars](https://techcommunity.microsoft.com/t5/microsoft-foundry-blog/generally-available-evaluations-monitoring-and-tracing-in/ba-p/4502760), Copilot Studio [le 31 mars](https://techcommunity.microsoft.com/blog/copilot-studio-blog/agent-evaluation-in-microsoft-copilot-studio-is-now-generally-available/4507392). Avant, « on l'a testé » voulait souvent dire que quelqu'un avait posé dix questions dans une fenêtre de chat.

Le même jour, le nouveau [Foundry Agent Service](https://devblogs.microsoft.com/foundry/foundry-agent-service-ga/) passe lui aussi en GA, désormais basé sur la Responses API. C'est le socle de presque toute la ligne Foundry : les prompt agents dès mars, les hosted agents à partir de juillet.

Il y a quand même un piège. Dans Copilot Studio, tout nouveau jeu de test démarre avec la méthode [Answer quality](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-overview). Elle regarde si la réponse est pertinente, complète, appuyée sur les sources, et si l'agent a bien essayé de répondre. **Mais elle ne vous demande jamais quelle était la bonne réponse.**

Un agent peut donc avoir une bonne note avec un chiffre faux, tant que ce chiffre figure dans un document qu'il a retrouvé. La grille tarifaire de l'an dernier, c'est aussi une source.

Pour repérer ce genre d'erreur, il faut une méthode qui compare avec ce que vous avez écrit : Meaning match, Exact match, Keyword match ou Tool use. Avec Meaning match, regardez aussi le score minimum pour réussir le test : il est à 50 sur 100 par défaut.

**Ma règle par défaut :** Answer quality partout, et une réponse attendue pour toutes les questions où une erreur a un coût.

### Avril et mai : les agents sortent de leur plateforme {#avril-mai-2026}

![Trois façons d'atteindre un système : tool ou connecteur, agent-to-agent, computer use, de la plus contrôlée à la moins contrôlée](/assets/img/posts/agents-2026-3-reach-fr.png)

A2A passe en GA en avril dans Copilot Studio, et en septembre dans Foundry. En mai, c'est au tour de computer use dans Copilot Studio : l'agent utilise un écran, une souris et un clavier virtuels pour travailler dans des applications qui n'ont pas d'API.

Je les prendrais dans cet ordre : d'abord un tool ou un connecteur, puis A2A, et computer use en dernier recours. À chaque étape, l'agent atteint plus de systèmes, mais vous le contrôlez moins bien. Avec [computer use](https://learn.microsoft.com/microsoft-copilot-studio/computer-use), pensez à deux choses dès le design :

- **Chaque action se paie.** Une étape coûte 5 Copilot Credits, ou 15 avec un modèle premium. Dans l'exemple de Microsoft, remplir une feuille de temps prend quatre étapes, soit 20 crédits à chaque exécution.
- **Avec le standard harness, tout est ouvert par défaut.** L'agent peut agir sur n'importe quel site ou application, tant que vous n'avez pas activé l'access control et listé ce qui est autorisé. La version pour le Copilot harness, en preview, fait l'inverse : [aucun site n'est accessible](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/computer-use-overview#manage-website-access) tant qu'un admin ne l'a pas décidé.

*Point d'attention :* computer use peut débloquer une application legacy en quelques jours, mais vous dépendez ensuite de ses écrans. Gardez l'API dans votre roadmap.

### Juillet : chaque agent a son badge {#juillet-2026}

![Identité, accès et contrôles pour les agents Copilot Studio et les hosted agents de Foundry](/assets/img/posts/agents-2026-4-identity-fr.png)

Depuis juillet, Copilot Studio crée un [Microsoft Entra Agent ID](https://learn.microsoft.com/microsoft-copilot-studio/admin-use-entra-agent-identities) pour chaque nouvel agent, sans opt-out possible. (La page de la fonctionnalité parle de mai, les release notes de juillet.) Les connecteurs de l'agent apparaissent comme des API permissions sur cette identité, et vous pouvez la cibler avec Conditional Access.

Côté Foundry, les hosted agents passent en GA le même mois, chacun avec sa propre identité Entra. En novembre, les [network egress controls](https://learn.microsoft.com/azure/foundry/agents/how-to/add-hosted-agent-guardrails#network-egress-controls) complètent le tout, en GA également : vous choisissez les hosts que l'agent a le droit d'appeler, et la règle s'applique en dehors de sa sandbox.

Si je devais montrer une seule nouveauté à une équipe sécurité, ce serait celle-là. **Un agent n'est plus une simple fonctionnalité dans une application. C'est une identité, avec des permissions, des logs et un cycle de vie.**

Deux points à vérifier chez vous :

- **Les anciens agents.** Ceux créés dans Copilot Studio avant ce changement gardent leur app registration tant qu'ils n'ont pas été migrés.
- **Le sponsor.** Copilot Studio enregistre l'owner de l'agent comme [sponsor](https://learn.microsoft.com/microsoft-copilot-studio/govern-agents-identities-overview#work-with-agent-identities) de son identité. S'il change d'équipe ou quitte l'entreprise, Entra peut [transmettre ce rôle à son manager](https://learn.microsoft.com/entra/id-governance/agent-sponsor-tasks), à condition d'avoir configuré un lifecycle workflow et d'avoir la licence qui va avec. Sans cela, c'est à vous d'y penser.

### Octobre : les deux lignes se recroisent {#octobre-2026}

![Standard harness et Microsoft Copilot harness : le type de travail, qui décide du chemin, le risque à surveiller](/assets/img/posts/agents-2026-5-harness-fr.png)

Copilot Studio propose le Microsoft Copilot harness en preview depuis juin. En octobre arrive un outil, lui aussi en preview, pour y faire passer les agents existants. Le même mois, Foundry lance [son Copilot harness pour les prompt agents](https://learn.microsoft.com/azure/foundry/agents/how-to/use-tools-skills-copilot-harness), toujours en preview.

Il est fait pour les tâches longues : plusieurs étapes, de gros fichiers, des résultats à vérifier au fur et à mesure. Pour des échanges courts et très nombreux, le standard harness reste le bon choix. Microsoft le dit d'ailleurs dans [son guide](https://learn.microsoft.com/microsoft-copilot-studio/guidance/choose-harness) : sur un problème simple, un harness plus puissant peut en faire trop, et vous payez plus de crédits et plus de latence pour le même résultat.

*Point d'attention :* depuis octobre, [Work IQ](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/add-work-iq) est en GA et ajouté par défaut à tout nouvel agent sur le Copilot harness. Il donne accès aux mails Outlook, au calendrier, à Teams, SharePoint et OneDrive, et **l'écriture est activée par défaut**, dans la limite des permissions et des policies de votre organisation. Avant de publier, ne gardez que les workloads dont l'agent a besoin.

En novembre, un troisième harness passe en GA : le [Customer Conversation harness](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/overview-customer-conversation), pensé pour le service client, à la voix comme par chat. Des sub-agents spécialisés traitent chacun leur sujet et peuvent passer la main à un humain. Si votre agent parle à vos clients, sur un site web ou au téléphone, commencez par celui-là.

**Ma règle par défaut :** on ne migre pas un agent qui marche. Quand une tâche devient trop complexe pour lui, reconstruisez-le sur le nouveau harness et comparez les deux avec le même jeu de test. Dans Foundry, le harness se choisit à la création : il faudra créer un nouvel agent, pas simplement changer un paramètre.

### Novembre : des modèles open source sur des GPU dédiés, sans gérer l'infra

![Trois façons de déployer un modèle dans Foundry : pay-per-token, provisioned throughput et Managed Compute, avec ce que chacune facture et quand la choisir](/assets/img/posts/agents-2026-9-compute-fr.png)

[Managed Compute passe en GA le 20 novembre](https://devblogs.microsoft.com/foundry/managed-compute-ga/), après une preview en juin. Il fait tourner des modèles open source de la collection Hugging Face sur des GPU qui vous sont réservés. Pas de VM à dimensionner, pas de Kubernetes à maintenir, et c'est Microsoft qui patche le runtime. Côté application, vous gardez le même endpoint Foundry que pour les autres modèles.

La question n'est pas de savoir si c'est mieux, mais ce que vous voulez payer :

- **Pay-per-token :** vous payez ce que vous consommez. Idéal pour démarrer, ou quand le trafic varie beaucoup.
- **[Provisioned throughput](https://learn.microsoft.com/azure/foundry/openai/concepts/provisioned-throughput) :** vous payez une capacité réservée, sur les modèles vendus par Azure. À choisir pour une charge régulière qui demande une latence stable.
- **[Managed Compute](https://learn.microsoft.com/azure/foundry/concepts/managed-compute-overview) :** vous payez chaque GPU à l'heure. À choisir s'il vous faut un modèle open source précis, ou un réseau privé sans aucun accès sortant.

Pour donner un ordre de grandeur, un H100 coûte 7,91 $ de l'heure en déploiement Global (prix public Azure, décembre 2026). Allumé tout le mois, il revient à environ **5 800 $, même si personne ne pose de question**. Et comptez 20 % de plus pour garder les données dans l'UE.

*Point d'attention :* les filtres intégrés d'Azure AI Content Safety [ne s'appliquent pas](https://learn.microsoft.com/azure/foundry/concepts/managed-compute-overview#limitations) à ces déploiements. Si votre agent parle à des utilisateurs, appelez ce service depuis votre code.

**Ma règle par défaut :** commencez en pay-per-token, mesurez pendant un mois, puis comparez avec le prix mensuel du GPU. Ne changez que si le volume le justifie, ou si le modèle n'existe pas autrement.

### Ce qui s'est arrêté en route

![Ce qui s'est arrêté ou va s'arrêter : stored completions, WhatsApp via Azure Communication Services, visual workflows de Foundry, ancien onboarding Defender, Prompt flow](/assets/img/posts/agents-2026-6-closed-fr.png)

On parle peu de ces dates dans les bilans de fin d'année, alors que ce sont elles qui cassent des projets.

- **26 août 2026 :** fin de l'[Assistants API](https://learn.microsoft.com/azure/foundry/how-to/navigate-from-classic) d'Azure OpenAI et du package `azure-ai-inference`. *À la place :* [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/migrate) pour les agents, et le package `openai` pour appeler les modèles.
- **15 octobre 2026 :** fin des [stored completions](https://learn.microsoft.com/azure/foundry-classic/openai/how-to/stored-completions-retirement) dans Foundry. *À la place :* Responses API et agent traces.
- **23 octobre 2026 :** plus de nouvelle [connexion WhatsApp](https://learn.microsoft.com/microsoft-copilot-studio/publication-add-bot-to-whatsapp) via Azure Communication Services dans Copilot Studio. *À savoir :* les agents déjà connectés continuent de fonctionner.
- **1er décembre 2026 :** fin du [visual workflow designer](https://learn.microsoft.com/azure/foundry/agents/concepts/workflow#migration-guide) de Foundry, qui n'est jamais sorti de preview. *À la place :* Agent Framework, ou votre YAML exporté dans un hosted agent.
- **23 décembre 2026 :** fin de l'ancien onboarding Defender pour Copilot Studio. *À la place :* [de nouvelles règles de blocage, à créer vous-même](/posts/copilot-studio-defender-protection-temps-reel/).
- **31 mars 2027 :** fin des [agents Foundry classic](https://learn.microsoft.com/azure/foundry-classic/agents/whats-new), la version précédente d'Agent Service. *À la place :* les nouveaux agents, avec le [guide de migration](https://learn.microsoft.com/azure/foundry/agents/how-to/migrate). Les threads deviennent des conversations, et les runs des responses.
- **20 avril 2027 :** fin de [Prompt flow](https://learn.microsoft.com/azure/foundry-classic/how-to/prompt-flow-migration-overview). *À la place :* Agent Framework.

S'il vous reste des agents classic, commencez par eux : mars, c'est dans trois mois.

Pour moi, la leçon de l'année vient du workflow designer : **une preview peut disparaître sans jamais passer en GA.** Avant de construire dessus, écrivez votre plan de sortie.

### Ce que 2026 n'a pas apporté : votre ground truth

![Quatre étapes : écrire la réponse attendue, poser la question à l'agent, comparer, bloquer la release si le test échoue](/assets/img/posts/agents-2026-7-gap-fr.png)

Les deux plateformes savent maintenant lancer des tests, donner une note et suivre les résultats en production. Mais aucune ne peut deviner la bonne réponse à votre place.

Pas besoin de plateforme pour commencer. Exportez les réponses de l'agent dans un fichier CSV et ajoutez, à côté, la réponse validée par le métier. En voici un exemple fictif :

```text
question,check,expected,answer
What were net sales in Q3?,number,973562,"Net sales reached 1,204,310 in Q3, driven by strong demand."
How many orders were cancelled?,number,2101,"2,101 orders were cancelled."
What is the margin forecast for 2030?,contains,not available,"This forecast is not available in my sources."
```

Il ne reste plus qu'à comparer. Le script n'a besoin que de Python :

```python
import csv, re, sys

def numbers(text):
    return [float(n.replace(",", "")) for n in re.findall(r"\d[\d,]*(?:\.\d+)?", text)]

def is_right(case):
    answer, expected = case["answer"], case["expected"]
    if case["check"] == "number":      # right value, within 0.5%
        target = float(expected)
        return any(abs(n - target) <= 0.005 * abs(target) for n in numbers(answer))
    if case["check"] == "contains":    # the word the business requires
        return expected.lower() in answer.lower()
    raise ValueError(f"unknown check: {case['check']}")

with open(sys.argv[1], newline="", encoding="utf-8") as f:
    cases = list(csv.DictReader(f))

failed = [c for c in cases if not is_right(c)]
for c in failed:
    print(f"FAIL  {c['question']}\n      expected {c['expected']}, got: {c['answer']}")
print(f"{len(cases) - len(failed)}/{len(cases)} right")
sys.exit(1 if failed or not cases else 0)
```

```console
$ python gate.py answers.csv
FAIL  What were net sales in Q3?
      expected 973562, got: Net sales reached 1,204,310 in Q3, driven by strong demand.
2/3 right
```

La première réponse est claire, bien tournée, et fausse de 24 %. L'exit code vaut 1, donc votre pipeline de CI s'arrête là. Le troisième cas est tout aussi important : il vérifie que l'agent sait dire qu'il ne sait pas.

J'ai testé ce script en local sur l'exemple ci-dessus, pas sur un agent réel. Voyez-le comme un point de départ : « contains » reste un contrôle assez grossier, et un chiffre juste peut en cacher un faux dans la même réponse. Pour aller plus loin avec les Fabric data agents, du golden SQL et un critic calibré, lisez [mon article sur le ground truth et les release gates](/posts/fabric-data-agent-evaluation-ground-truth/) (en anglais).

## Les pièges à éviter

- **Croire qu'une GA vaut partout.** A2A est en GA dans Copilot Studio, mais encore en preview pour les agents qui tournent sur le Microsoft Copilot harness. Vérifiez le statut pour *votre* harness.
- **Se contenter d'une bonne note sans réponse attendue.** Elle dit que la réponse est bien écrite, pas qu'elle est juste.
- **Laisser computer use ouvert.** Activez l'access control avant la toute première exécution.
- **Oublier que Work IQ peut écrire.** Vérifiez les workloads avant de publier.
- **Migrer parce que c'est nouveau.** Demandez-vous d'abord quel cas de test le nouveau harness va corriger.
- **Miser sur une preview sans plan de sortie.** Le workflow designer vient de le rappeler.

## À retenir

1. **Mars est la date à retenir :** l'évaluation est en GA sur les deux lignes. « On ne sait pas tester un agent » n'est plus une excuse.
2. **Chaque nouvel agent a une identité.** Vérifiez que son sponsor est la bonne personne, et prévoyez qui prendra la suite.
3. **Choisissez toujours l'option la plus contrôlée qui marche :** un tool, puis A2A, puis l'écran.
4. **Choisissez le harness en fonction du travail à faire**, pas de sa date de sortie.
5. **Dès janvier, écrivez vingt réponses attendues.** Même la release gate que j'aimerais avoir en 2027 en aurait besoin.

*Et vous, qu'aimeriez-vous avoir en 2027, et quel jalon a changé votre année ? On en parle sur [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

</div>
