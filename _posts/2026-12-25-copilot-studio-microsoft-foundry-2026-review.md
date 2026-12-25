---
title: "What Did 2026 Bring to Copilot Studio and Microsoft Foundry?"
title_fr: "Copilot Studio et Microsoft Foundry en 2026 : ce qui a vraiment changé"
date: 2026-12-25 18:00:00 +0100
categories: [AI, Architecture]
tags: [copilot-studio, microsoft-foundry, agentic-ai, ai-evaluation, governance, year-in-review, francais]
description: "2026 in Copilot Studio and Microsoft Foundry, month by month: what went GA, what is still in preview, what closed, and the part no release will do for you."
description_fr: "2026 dans Copilot Studio et Microsoft Foundry, mois par mois : ce qui est en GA, ce qui reste en preview, ce qui a fermé, et ce qu'aucune release ne fera pour vous."
mermaid: false
image:
  path: /assets/img/posts/agents-2026-0-metro-en.png
  alt: "2026 as a metro map: a Copilot Studio line and a Foundry line, one milestone per month, meeting in March and October"
image_fr:
  path: /assets/img/posts/agents-2026-0-metro-fr.png
  alt: "2026 en plan de métro : une ligne Copilot Studio et une ligne Foundry, un jalon par mois, qui se croisent en mars et en octobre"
---

{% include post-lang-switch.html %}

<div class="post-lang" lang="en" markdown="1">

I reread a year of release notes for Copilot Studio and Microsoft Foundry and drew them as a metro map: two lines, one milestone per month. It isn't a full list. I kept what changes a design decision.

The two lines meet twice. In March, agent evaluation became generally available (GA) on both. In October, the Microsoft Copilot harness, already in Copilot Studio, reached Foundry. This post walks through the milestones that matter most, what closed along the way, and what 2026 didn't bring. I did the same for [Microsoft Fabric](/posts/microsoft-fabric-2026-review/).

## How it works today: two lines, one destination

![Copilot Studio and Microsoft Foundry compared: what you provide, what it runs on, what you pay for, when to start there](/assets/img/posts/agents-2026-1-two-lines-en.png)

First, the baseline, so everyone starts from the same place.

**An agent is a model plus a loop.** It reads a request, decides what to do, calls tools, reads the results and answers. The software that runs this loop is called a [harness](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview).

**Copilot Studio** is the low-code line. You describe the agent, add knowledge and tools, and publish it to a channel such as Teams. Microsoft runs the rest, and usage is measured in Copilot Credits.

**Microsoft Foundry** is the pro-code line. A *prompt agent* is a definition that Foundry Agent Service runs for you. A [*hosted agent*](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) is your own code, in a container, on Microsoft's infrastructure.

**You can combine them.** A Copilot Studio agent can call a Foundry agent. The real question is who will own each part.

## The year, month by month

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
| November | Memory, GA rolling out by region | Voice agents, GA |
| December | | CI/CD for prompt agents, preview |

An empty cell means I didn't pick anything, not that nothing shipped. Statuses are those at release, from the [Copilot Studio release notes](https://learn.microsoft.com/microsoft-copilot-studio/whats-new) and the [Foundry blog](https://devblogs.microsoft.com/foundry/category/whats-new/).

## March: evaluation arrives, and it's my milestone of the year

![Copilot Studio test methods: answer quality needs no expected result; meaning, exact, keyword and tool use compare with your ground truth](/assets/img/posts/agents-2026-2-proof-en.png)

Foundry [announced it on 16 March](https://techcommunity.microsoft.com/t5/microsoft-foundry-blog/generally-available-evaluations-monitoring-and-tracing-in/ba-p/4502760), Copilot Studio [on 31 March](https://techcommunity.microsoft.com/blog/copilot-studio-blog/agent-evaluation-in-microsoft-copilot-studio-is-now-generally-available/4507392). Before that, "we tested it" often meant that someone had asked ten questions in a chat window.

There is a trap, though. In Copilot Studio, every test set starts with a method called [Answer quality](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-overview). It checks that a response is relevant, grounded, complete, and that the agent tried to answer. **It doesn't ask you for the expected answer.**

So an agent can get a good grade with a wrong number, as long as the number comes from a retrieved document. Last year's price list is grounded too.

The methods that catch this are the ones that compare with something you wrote: Meaning match, Exact match, Keyword match, Tool use. For Meaning match, check the pass score as well: the default is 50 out of 100.

**My default:** Answer quality on everything, plus an expected answer on every question where a mistake costs something.

## April and May: agents leave their platform

![Three ways to reach a system: tool or connector, agent-to-agent, computer use, from most to least controlled](/assets/img/posts/agents-2026-3-reach-en.png)

A2A went GA in Copilot Studio in April and in Foundry in September. Computer use followed in Copilot Studio in May: the agent works on a screen, with a virtual mouse and keyboard, in applications that have no API.

I'd choose in this order: a tool or connector, then A2A, then computer use. Each step reaches more systems and is harder to control. For [computer use](https://learn.microsoft.com/microsoft-copilot-studio/computer-use), two details belong in your design:

- **The cost follows the steps.** A step costs 5 Copilot Credits, or 15 with a premium model. Microsoft's example, a four-step time sheet, costs 20 credits per run.
- **Access is open by default.** The agent can act on any website or application until you turn on access control and list the allowed ones.

*Trade-off:* computer use unlocks a legacy application in days, but you now depend on its screens. Plan the API anyway.

## July: every agent gets a badge

![Identity, reach and controls for Copilot Studio agents and Foundry hosted agents](/assets/img/posts/agents-2026-4-identity-en.png)

Since July, Copilot Studio creates a [Microsoft Entra Agent ID](https://learn.microsoft.com/microsoft-copilot-studio/admin-use-entra-agent-identities) for every new agent, with no opt-out. (The feature page gives May as the start; the release notes say July.) The connectors an agent uses appear as API permissions on that identity, and Conditional Access can target them.

On the Foundry line, hosted agents went GA the same month, each with its own Entra identity. In November, [network egress controls](https://learn.microsoft.com/azure/foundry/agents/how-to/add-hosted-agent-guardrails#network-egress-controls) went GA for them: you decide which hosts the agent may call, and the rule is enforced outside its sandbox.

This is the change I'd show a security team first. **An agent is no longer a feature inside an app. It's an identity, with permissions, logs and a lifecycle.**

Two limits to know. Copilot Studio agents created before the change keep their app registration until they are migrated. And an identity doesn't give you an owner: someone still has to answer for the agent when its maker changes team.

## October: the lines meet again

![Standard harness versus Microsoft Copilot harness: shape of the work, who decides the path, risk to watch](/assets/img/posts/agents-2026-5-harness-en.png)

Copilot Studio opened the Microsoft Copilot harness in preview in June. In October it added a preview tool to upgrade existing agents, and Foundry introduced [a Copilot harness for prompt agents](https://learn.microsoft.com/azure/foundry/agents/how-to/use-tools-skills-copilot-harness), also in preview.

It suits long work: several steps, large files, results to check along the way. The standard harness stays the better fit for short, high-volume conversations. Microsoft's own [guidance](https://learn.microsoft.com/microsoft-copilot-studio/guidance/choose-harness) says a more capable harness can overwork a simple problem, with more credits and more latency for the same result.

**My default:** don't migrate an agent that works. Rebuild one on the new harness when the task has outgrown it, and compare both on the same test set. In Foundry you choose the harness when you create the agent, so plan a new agent, not a switch.

## What closed along the way

![What closed or will close: stored completions, WhatsApp through Azure Communication Services, Foundry visual workflows, old Defender onboarding, Prompt flow](/assets/img/posts/agents-2026-6-closed-en.png)

Year-in-review posts rarely list these. They are the ones that break things.

- **15 Oct 2026:** Foundry [stored completions](https://learn.microsoft.com/azure/foundry-classic/openai/how-to/stored-completions-retirement). *Move to:* Responses API and agent traces.
- **23 Oct 2026:** New [WhatsApp connections](https://learn.microsoft.com/microsoft-copilot-studio/publication-add-bot-to-whatsapp) through Azure Communication Services in Copilot Studio. *Good to know:* agents already connected keep working.
- **1 Dec 2026:** The Foundry [visual workflow designer](https://learn.microsoft.com/azure/foundry/agents/concepts/workflow#migration-guide), which never left preview. *Move to:* Agent Framework, or your exported YAML in a hosted agent.
- **23 Dec 2026:** The old Defender onboarding for Copilot Studio. *Move to:* [new blocking rules to create](/posts/copilot-studio-defender-real-time-protection/).
- **20 Apr 2027:** [Prompt flow](https://learn.microsoft.com/azure/foundry-classic/how-to/prompt-flow-migration-overview). *Move to:* Agent Framework.

The workflow designer is the lesson of the year: **a preview can close before it ever reaches GA.** If you build on one, write down your exit first.

## What 2026 didn't bring: your ground truth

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
- **Migrating because it's new.** Ask which test case the new harness fixes.
- **Counting on a preview without an exit.** See the list above.

## Takeaways

1. **March is the date to remember:** evaluation is GA on both lines, so "we can't test agents" is no longer an excuse.
2. **Every new agent has an identity.** Give it an owner too.
3. **Take the most controlled route that works:** tool, then A2A, then screen.
4. **Choose the harness by the shape of the work**, not by its release date.
5. **Write twenty expected answers in January.** It's the part no release will do for you.

*Which of these milestones changed your year? Tell me on [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

</div>

<div class="post-lang" lang="fr" markdown="1">

J'ai relu un an de release notes de Copilot Studio et de Microsoft Foundry, et je les ai dessinées comme un plan de métro : deux lignes, un jalon par mois. Ce n'est pas une liste complète. J'ai gardé ce qui change une décision de conception.

Les deux lignes se croisent deux fois. En mars, l'évaluation des agents passe en GA (disponibilité générale) sur les deux. En octobre, le Microsoft Copilot harness, déjà présent dans Copilot Studio, arrive dans Foundry. Cet article parcourt les jalons qui comptent le plus, ce qui a fermé en chemin, et ce que 2026 n'a pas apporté. J'ai fait le même exercice pour [Microsoft Fabric](/posts/microsoft-fabric-2026-review/?lang=fr).

## Comment ça fonctionne aujourd'hui : deux lignes, une seule destination

![Copilot Studio et Microsoft Foundry comparés : ce que vous fournissez, ce qui exécute l'agent, ce que vous payez, quand partir de là](/assets/img/posts/agents-2026-1-two-lines-fr.png)

D'abord les bases, pour que tout le monde parte du même niveau.

**Un agent, c'est un modèle et une boucle.** Il lit une demande, décide quoi faire, appelle des tools, lit les résultats et répond. Le logiciel qui exécute cette boucle s'appelle un [harness](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview).

**Copilot Studio** est la ligne low-code. Vous décrivez l'agent, vous ajoutez des connaissances et des tools, puis vous le publiez dans un canal comme Teams. Microsoft gère le reste, et l'usage se mesure en Copilot Credits.

**Microsoft Foundry** est la ligne pro-code. Un *prompt agent* est une définition que Foundry Agent Service exécute pour vous. Un [*hosted agent*](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) est votre propre code, dans un conteneur, sur l'infrastructure de Microsoft.

**Vous pouvez les combiner.** Un agent Copilot Studio peut appeler un agent Foundry. La vraie question est de savoir qui sera responsable de chaque partie.

## L'année, mois par mois

| Mois | Copilot Studio | Microsoft Foundry |
|---|---|---|
| Janvier | Extension VS Code, GA | |
| Février | | Agent Framework, release candidate |
| **Mars** | **Agent evaluation, GA** | **Evaluations, GA** |
| Avril | Agent-to-agent (A2A), GA | Agent Framework 1.0, GA |
| Mai | Computer use, GA | |
| Juin | Microsoft Copilot harness, preview | [Modèles Claude, GA](https://claude.com/changelog/claude-in-microsoft-foundry-generally-available) |
| Juillet | Entra Agent ID sur chaque nouvel agent | Hosted agents, GA |
| Août | Connexion Fabric IQ, preview | |
| Septembre | | Routines et A2A, GA |
| **Octobre** | **Upgrade vers le Copilot harness, preview** | **Copilot harness, preview** |
| Novembre | Memory, GA progressive selon les régions | Voice agents, GA |
| Décembre | | CI/CD des prompt agents, preview |

Une case vide signifie que je n'ai rien retenu, pas que rien n'est sorti. Les statuts sont ceux de la sortie, d'après les [release notes de Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/whats-new) et le [blog Foundry](https://devblogs.microsoft.com/foundry/category/whats-new/).

## Mars : l'évaluation arrive, et c'est mon jalon de l'année

![Méthodes de test de Copilot Studio : Answer quality se passe de résultat attendu ; Meaning, Exact, Keyword match et Tool use comparent avec votre ground truth](/assets/img/posts/agents-2026-2-proof-fr.png)

Foundry l'a [annoncée le 16 mars](https://techcommunity.microsoft.com/t5/microsoft-foundry-blog/generally-available-evaluations-monitoring-and-tracing-in/ba-p/4502760), Copilot Studio [le 31 mars](https://techcommunity.microsoft.com/blog/copilot-studio-blog/agent-evaluation-in-microsoft-copilot-studio-is-now-generally-available/4507392). Avant cela, « on l'a testé » voulait souvent dire que quelqu'un avait posé dix questions dans une fenêtre de chat.

Il y a pourtant un piège. Dans Copilot Studio, chaque jeu de test démarre avec une méthode appelée [Answer quality](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-overview). Elle vérifie que la réponse est pertinente, fondée sur les sources, complète, et que l'agent a tenté de répondre. **Elle ne vous demande pas la réponse attendue.**

Un agent peut donc obtenir une bonne note avec un chiffre faux, du moment que ce chiffre vient d'un document récupéré. La grille tarifaire de l'an dernier est une source, elle aussi.

Les méthodes qui repèrent ce cas sont celles qui comparent avec ce que vous avez écrit : Meaning match, Exact match, Keyword match, Tool use. Pour Meaning match, vérifiez aussi le score de réussite : par défaut, il est de 50 sur 100.

**Mon choix par défaut :** Answer quality partout, et une réponse attendue pour chaque question où une erreur coûte quelque chose.

## Avril et mai : les agents sortent de leur plateforme

![Trois façons d'atteindre un système : tool ou connecteur, agent-to-agent, computer use, du plus au moins contrôlé](/assets/img/posts/agents-2026-3-reach-fr.png)

A2A passe en GA dans Copilot Studio en avril, puis dans Foundry en septembre. Computer use suit dans Copilot Studio en mai : l'agent travaille sur un écran, avec une souris et un clavier virtuels, dans des applications sans API.

Je choisirais dans cet ordre : un tool ou un connecteur, puis A2A, puis computer use. Chaque étape atteint plus de systèmes et se contrôle moins facilement. Pour [computer use](https://learn.microsoft.com/microsoft-copilot-studio/computer-use), deux détails ont leur place dans votre conception :

- **Le coût suit les étapes.** Une étape coûte 5 Copilot Credits, ou 15 avec un modèle premium. L'exemple de Microsoft, une feuille de temps en quatre étapes, coûte 20 crédits par exécution.
- **L'accès est ouvert par défaut.** L'agent peut agir sur n'importe quel site ou application tant que vous n'avez pas activé le contrôle d'accès et listé ce qui est autorisé.

*Compromis :* computer use débloque une application legacy en quelques jours, mais vous dépendez désormais de ses écrans. Prévoyez l'API quand même.

## Juillet : chaque agent reçoit un badge

![Identité, accès et contrôles pour les agents Copilot Studio et les hosted agents de Foundry](/assets/img/posts/agents-2026-4-identity-fr.png)

Depuis juillet, Copilot Studio crée un [Microsoft Entra Agent ID](https://learn.microsoft.com/microsoft-copilot-studio/admin-use-entra-agent-identities) pour chaque nouvel agent, sans opt-out. (La page de la fonctionnalité indique mai, les release notes juillet.) Les connecteurs utilisés par un agent apparaissent comme des permissions d'API sur cette identité, et Conditional Access peut les cibler.

Sur la ligne Foundry, les hosted agents passent en GA le même mois, chacun avec sa propre identité Entra. En novembre, les [network egress controls](https://learn.microsoft.com/azure/foundry/agents/how-to/add-hosted-agent-guardrails#network-egress-controls) passent en GA pour eux : vous décidez quels hôtes l'agent peut appeler, et la règle s'applique en dehors de sa sandbox.

C'est le changement que je montrerais en premier à une équipe sécurité. **Un agent n'est plus une fonctionnalité dans une application. C'est une identité, avec des permissions, des logs et un cycle de vie.**

Deux limites à connaître. Les agents Copilot Studio créés avant ce changement gardent leur app registration jusqu'à leur migration. Et une identité ne désigne pas un responsable : quelqu'un doit toujours répondre de l'agent quand son créateur change d'équipe.

## Octobre : les lignes se croisent à nouveau

![Standard harness et Microsoft Copilot harness : forme du travail, qui décide du chemin, risque à surveiller](/assets/img/posts/agents-2026-5-harness-fr.png)

Copilot Studio a ouvert le Microsoft Copilot harness en preview en juin. En octobre, il ajoute un outil, en preview, pour y migrer des agents existants, et Foundry introduit [un Copilot harness pour les prompt agents](https://learn.microsoft.com/azure/foundry/agents/how-to/use-tools-skills-copilot-harness), lui aussi en preview.

Il convient aux travaux longs : plusieurs étapes, de gros fichiers, des résultats à vérifier en chemin. Le standard harness reste le meilleur choix pour des conversations courtes et nombreuses. Les [recommandations](https://learn.microsoft.com/microsoft-copilot-studio/guidance/choose-harness) de Microsoft le disent : un harness plus puissant peut en faire trop sur un problème simple, avec plus de crédits et de latence pour le même résultat.

**Mon choix par défaut :** ne pas migrer un agent qui fonctionne. Reconstruisez-le sur le nouveau harness quand la tâche dépasse l'ancien, et comparez les deux sur le même jeu de test. Dans Foundry, le harness se choisit à la création de l'agent : prévoyez un nouvel agent, pas une bascule.

## Ce qui a fermé en chemin

![Ce qui a fermé ou va fermer : stored completions, WhatsApp via Azure Communication Services, workflows visuels de Foundry, ancien onboarding Defender, Prompt flow](/assets/img/posts/agents-2026-6-closed-fr.png)

Les bilans de fin d'année les citent rarement. Ce sont pourtant elles qui cassent des choses.

- **15 oct. 2026 :** les [stored completions](https://learn.microsoft.com/azure/foundry-classic/openai/how-to/stored-completions-retirement) de Foundry. *Alternative :* Responses API et agent traces.
- **23 oct. 2026 :** les nouvelles [connexions WhatsApp](https://learn.microsoft.com/microsoft-copilot-studio/publication-add-bot-to-whatsapp) via Azure Communication Services dans Copilot Studio. *Bon à savoir :* les agents déjà connectés continuent de fonctionner.
- **1er déc. 2026 :** le [designer visuel de workflows](https://learn.microsoft.com/azure/foundry/agents/concepts/workflow#migration-guide) de Foundry, jamais sorti de preview. *Alternative :* Agent Framework, ou votre YAML exporté dans un hosted agent.
- **23 déc. 2026 :** l'ancien onboarding Defender pour Copilot Studio. *Alternative :* [de nouvelles règles de blocage à créer](/posts/copilot-studio-defender-protection-temps-reel/).
- **20 avr. 2027 :** [Prompt flow](https://learn.microsoft.com/azure/foundry-classic/how-to/prompt-flow-migration-overview). *Alternative :* Agent Framework.

Le designer de workflows est la leçon de l'année : **une preview peut fermer avant même d'atteindre la GA.** Si vous construisez dessus, écrivez d'abord votre plan de sortie.

## Ce que 2026 n'a pas apporté : votre ground truth

![Quatre étapes : écrire la réponse attendue, interroger l'agent, comparer, bloquer la livraison en cas d'échec](/assets/img/posts/agents-2026-7-gap-fr.png)

Les deux plateformes savent désormais exécuter des tests, les noter et les suivre en production. Aucune ne peut vous dire quelle est la bonne réponse.

Vous pouvez commencer sans aucune plateforme. Exportez les réponses de l'agent dans un fichier CSV, à côté de la réponse validée par vos utilisateurs métier. Les données sont ici synthétiques :

```text
question,check,expected,answer
What were net sales in Q3?,number,973562,"Net sales reached 1,204,310 in Q3, driven by strong demand."
How many orders were cancelled?,number,2101,"2,101 orders were cancelled."
What is the margin forecast for 2030?,contains,not available,"This forecast is not available in my sources."
```

Puis comparez. Ce script n'a besoin que de Python :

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

La première réponse est fluide, assurée, et fausse de 24 %. Le code de sortie vaut 1, donc un pipeline de CI s'arrête là. Le troisième cas compte tout autant : il vérifie que l'agent admet ce qu'il ne sait pas.

J'ai exécuté ce script en local sur l'exemple ci-dessus, pas sur un agent réel. C'est un point de départ : « contains » est un contrôle grossier, et un chiffre juste dans une réponse peut en cacher un faux juste à côté. Pour une version plus complète sur les Fabric data agents, avec golden SQL et critic calibré, voir [ground truth et release gates](/posts/fabric-data-agent-evaluation-ground-truth/) (en anglais).

## Les pièges

- **Lire « GA » trop largement.** A2A est en GA dans Copilot Studio, mais encore en preview pour les agents sur le Microsoft Copilot harness. Vérifiez le statut pour *votre* harness.
- **Se fier à une note sans réponse attendue.** Elle dit seulement que la réponse se tient.
- **Laisser computer use ouvert.** Activez le contrôle d'accès avant la première exécution.
- **Migrer parce que c'est nouveau.** Demandez-vous quel cas de test le nouveau harness corrige.
- **Miser sur une preview sans plan de sortie.** Voir la liste ci-dessus.

## À retenir

1. **Mars est la date à retenir :** l'évaluation est en GA sur les deux lignes, donc « on ne sait pas tester les agents » n'est plus une excuse.
2. **Chaque nouvel agent a une identité.** Donnez-lui aussi un responsable.
3. **Prenez la voie la plus contrôlée qui marche :** tool, puis A2A, puis écran.
4. **Choisissez le harness selon la forme du travail**, pas selon sa date de sortie.
5. **Écrivez vingt réponses attendues en janvier.** C'est la partie qu'aucune release ne fera pour vous.

*Lequel de ces jalons a changé votre année ? Dites-le-moi sur [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

</div>
