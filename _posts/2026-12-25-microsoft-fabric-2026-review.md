---
title: "What Did 2026 Bring to Microsoft Fabric?"
title_fr: "Microsoft Fabric : que nous a apporté 2026 ?"
date: 2026-12-25 20:00:00 +0100
categories: [Data Platform, AI]
tags: [microsoft-fabric, onelake, real-time-intelligence, data-agent, finops, governance, year-in-review, francais]
description: "2026 in Microsoft Fabric, month by month: data agents, OneLake security, Runtime 2.0, Business Events, and a capacity bill that can now go up on its own."
description_fr: "2026 dans Microsoft Fabric, mois par mois : data agents, OneLake security, Runtime 2.0, Business Events, et une facture de capacité qui peut monter toute seule."
mermaid: false
image:
  path: /assets/img/posts/fabric-2026-0-metro-en.png
  alt: "2026 in Microsoft Fabric as a metro map: Data, Real-Time and AI agents lines, with milestones by month, meeting in March and September"
image_fr:
  path: /assets/img/posts/fabric-2026-0-metro-fr.png
  alt: "2026 dans Microsoft Fabric en plan de métro : lignes Data, Real-Time et Agents IA, des jalons mois par mois, qui se croisent en mars et en septembre"
---

{% include post-lang-switch.html %}

<style>
  /* Four columns: let the cells wrap instead of hiding the last one. */
  .post-lang .table-wrapper > table td { white-space: normal; }
</style>

<div class="post-lang" lang="en" markdown="1">

I reread a year of Microsoft Fabric release notes and drew them as a metro map: three lines, at most one milestone per line each month. It isn't a full list. I kept what changes a design decision, or a bill.

The three lines meet in the two FabCon months, Atlanta in March and Barcelona in September. This post walks through the milestones that matter most, what is closing along the way, and what 2026 didn't bring. It follows the same idea as my [review of Copilot Studio and Microsoft Foundry](/posts/copilot-studio-microsoft-foundry-2026-review/).

## How it works today: one lake, one capacity

![How Fabric works: several engines share one copy of the data in OneLake and one capacity, with bursting, smoothing and throttling](/assets/img/posts/fabric-2026-1-basics-en.png)

First, the baseline, so everyone starts from the same place.

**One lake.** Every Fabric engine (Spark, Warehouse, Eventhouse, Power BI) works with data in OneLake. You store a table once and several engines can read it.

**One capacity.** You buy a pool of compute, measured in capacity units (CU). An F64 gives you 64 CU, so 1,536 CU hours per day. All the workloads in its workspaces share that pool.

**Bursting and smoothing.** A job can use more than your capacity for a short time. Fabric then [spreads the consumption](https://learn.microsoft.com/fabric/enterprise/throttling): 5 to 64 minutes for interactive work, 24 hours for background jobs.

**Throttling.** If you have borrowed too much from the future, Fabric slows down, then refuses. Beyond 10 minutes of future capacity, interactive requests wait 20 seconds. Beyond 60 minutes they are rejected. Beyond 24 hours, everything is.

Keep that last point in mind. September changed it.

## The year, month by month

| Month | Data | Real-Time | AI agents |
|---|---|---|---|
| January | MERGE in Warehouse, GA | | |
| **March** | **Materialized lake views, GA** | **Eventstream SQL operator, GA** | **Fabric data agents, GA** |
| April | | Eventhouse remote MCP, preview | |
| May | OneLake security on by default, GA | | |
| June | | | Data agents in Microsoft 365 Copilot, GA |
| July | OneLake storage tiers, GA | Real-Time Dashboards, GA | |
| August | Runtime 2.0, GA | Eventstream MQTT connector, GA | Data source routing, GA |
| **September** | **Capacity overage, GA** | **Business Events, GA** | **Fabric IQ MCP Server, GA** |
| October | Project Osmos (data engineering agent), preview | | |
| November | New SQL analytics endpoint metadata sync, GA | | Advanced NL2SQL and DAX, GA |
| December | OneLake Catalog federation, GA | Schema-aware Eventstreams, preview | Data agent topics, GA |

An empty cell means I didn't pick anything, not that nothing shipped. Statuses are those at release, from [What's new in Microsoft Fabric](https://learn.microsoft.com/fabric/fundamentals/whats-new) and the Fabric blog.

## March: data agents, my milestone of the year

![Fabric data agents: what they do for you, and the limits to design around](/assets/img/posts/fabric-2026-2-data-agents-en.png)

[Fabric data agents](https://learn.microsoft.com/fabric/data-science/concept-data-agent) went GA in March. A business user asks a question in plain words. The agent writes the SQL, DAX or KQL query, runs it, and answers. In June they reached Microsoft 365 Copilot, where those users already work.

Two design choices reassure me. The queries are read-only, and they run with the permissions of the person asking. If a user can't see a row, the agent can't show it to them.

The limits deserve as much attention:

- **Five data sources at most** per agent. That is a good reason to build one agent per business domain.
- **25 rows and 25 columns** per answer. It answers questions; it doesn't export data.
- **English is the only officially supported language.** The agent may answer in another one, but Microsoft [doesn't support non-English languages](https://learn.microsoft.com/fabric/data-science/concept-data-agent#limitations) today and recommends English for questions, instructions and example queries. For a French-speaking team, test it before you promise it.
- **The evaluation SDK is [still in preview](https://learn.microsoft.com/fabric/data-science/evaluate-data-agent).** The agent is GA, the tool that proves it right isn't.

**My default:** no data agent in production without a set of questions and validated answers. I described how in [ground truth and release gates](/posts/fabric-data-agent-evaluation-ground-truth/).

## March and August: the data line gets simpler, then asks for a migration

![Materialized lake views: what decides the refresh mode. Runtime 2.0: what changes and what breaks](/assets/img/posts/fabric-2026-3-data-en.png)

**[Materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)** went GA in March. You describe a silver or gold table in SQL, and Fabric handles dependencies, refresh and data quality rules. A lot of orchestration code can go.

One setting decides the cost. The refresh can be incremental only if the Delta change data feed is on for the source tables. Without it, Fabric either skips the refresh or recomputes everything.

**[Runtime 2.0](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0)** followed in August, with Spark 4.1, Delta 4.2 and Python 3.13. It is now the default for new workspaces. The [migration guide](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0-migration-guide) is worth an hour of your time:

- JAR files built for Scala 2.12 must be rebuilt for 2.13.
- Many Python packages are no longer preinstalled.
- `EventHubConnector` is gone. Use the Kafka connector.

*Trade-off:* upgrading a table's Delta protocol generally can't be undone, and other engines or older runtimes may no longer read it. Test on a copy.

## May: security moves into the lake

![OneLake security: who is restricted by a role, who isn't, and the DefaultReader trap](/assets/img/posts/fabric-2026-4-security-en.png)

[OneLake security](https://learn.microsoft.com/fabric/onelake/security/get-started-security) is now on by default. You define access to tables, rows and columns once, on the data, for the Fabric engines to apply. Before, you often wrote the same rule in the warehouse, then in the semantic model, then somewhere else.

Three traps, all easy to miss:

- **`DefaultReader` stays open.** This role gives full access to everyone who has the ReadAll permission. If you add a restricted role and leave the user in `DefaultReader`, they still see everything. Access adds up.
- **The SQL analytics endpoint doesn't follow your roles at first.** A new endpoint starts in [delegated identity mode](https://learn.microsoft.com/fabric/onelake/security/sql-analytics-endpoint-onelake-security), where only SQL permissions count. Switch it to user identity mode to apply OneLake roles, and do it outside business hours: the change cuts running queries in the workspace.
- **Admins, Members and Contributors generally aren't restricted.** The [roles](https://learn.microsoft.com/fabric/onelake/security/data-access-control-model) only limit Viewers and people with Read permission. An analyst added as Contributor "to make things easier" usually sees every row. One documented exception: row-level rules on a SQL analytics endpoint in user identity mode apply to everyone.

**My default:** test with a real Viewer account, never with your own, and once per engine your users have.

## August and September: from signals to decisions

![Telemetry versus business event: what each one is, an example, and where it goes](/assets/img/posts/fabric-2026-5-events-en.png)

In August, the [MQTT connector](https://learn.microsoft.com/fabric/real-time-intelligence/event-streams/add-source-mqtt) went GA in Eventstream, so a device broker can feed Fabric directly. One detail for your design: a source subscribes to a single topic.

In September, [Business Events](https://learn.microsoft.com/fabric/real-time-hub/business-events/business-events-overview) went GA, and they change the conversation. A temperature reading isn't a business event. "Threshold exceeded on pump 12" is one: it has a name, a schema and someone who should act.

Each event follows a schema kept in a registry, which works as a contract between the team that publishes and the teams that react. Eventhouse also stores every event, so you can audit them later.

*Trade-off:* a contract means someone has to maintain it. Start with three events that already trigger a phone call today. And check your regions: the consumer must be in the same one as the event schema set.

## September: the bill can now go up on its own

![Capacity overage on an F64: 307 dollars a day normally, up to 230 dollars more at the default threshold](/assets/img/posts/fabric-2026-6-overage-en.png)

Remember throttling? With [capacity overage](https://learn.microsoft.com/fabric/enterprise/capacity-overage-overview), Fabric no longer has to refuse your requests. It lets them through and bills the excess at **three times the pay-as-you-go rate**.

It applies to F SKUs, and **it is on by default when you create a new capacity**. The [default threshold](https://learn.microsoft.com/fabric/enterprise/enable-capacity-overage) is 25% of your daily CU hours, over a rolling 24 hours.

Here is an F64 in France Central, at $0.20 per CU hour (Azure list price, December 2026):

| | CU hours | Cost |
|---|---|---|
| A normal day, pay-as-you-go | 1,536 | $307.20 |
| Maximum overage, 25% threshold | 384 | $230.40 |
| **Worst day** | **1,920** | **$537.60** |

That is 75% more. It can go slightly over, because operations already running are allowed to finish. With a one-year reservation, the F64 costs about $183 a day at list price, so the worst day more than doubles your bill.

It isn't a bad feature. A rejected report on closing day can cost far more than $230. But it should be a decision.

**My default:** on in production with a named owner and an alert (email notifications are still in preview), off in development. Keep the threshold under one third: at three times the price, a third of a day costs as much as a whole one, and the next SKU up gives you twice the compute for that money.

## What is closing along the way

![What closes: Runtime 1.3, standalone Power BI Copilot, embedded ODBC drivers, Purview data governance, Dataflow Gen1](/assets/img/posts/fabric-2026-7-closed-en.png)

These dates don't make headlines. They are the ones that break things.

- **15 Jan 2027:** the [standalone Copilot in Power BI](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric) retires. *Move to:* Microsoft Copilot. The Copilot pane inside reports stays.
- **March 2027:** [Runtime 1.3](https://learn.microsoft.com/fabric/data-engineering/lifecycle) reaches the end of its long-term support. *Move to:* Runtime 2.0. After that, jobs on 1.3 can't run.
- **Early 2027, planned:** [embedded ODBC drivers](https://learn.microsoft.com/power-query/transition-to-adbc) leave the service, then Power BI Desktop and the gateway by late Q2. *Move to:* ADBC, for Databricks, Snowflake and BigQuery among others.
- **12 Nov 2027:** support ends for [Microsoft Purview data governance](https://learn.microsoft.com/partner-center/announcements/2026-november#update-on-the-microsoft-data-governance-strategy), including Unified Catalog and Data Map. *Move to:* OneLake catalog. Purview data security and compliance continue.
- **No end date:** Dataflow Gen1 is legacy. It still works, without new investment. *Good to know:* the upgrade wizard to Gen2 works in place and can't be undone, so keep a copy.

Runtime 1.3 is the one I'd plan first. Three months is short if you have custom JARs.

## What 2026 didn't bring: someone who owns the bill

![Four steps: list your capacities, compute the worst day, name an owner, block what has none](/assets/img/posts/fabric-2026-8-owner-en.png)

Fabric can now absorb a peak, bill it and tell you about it. It can't tell you who agreed to pay.

You can start with a list. Here is a synthetic one, where a threshold of 0 means overage is off:

```text
capacity,sku,threshold,owner
finance-prod,F64,25,finance-data-lead
logistics-prod,F32,0,platform-team
sales-poc,F8,25,
marketing-prod,F16,50,marketing-bi-lead
```

This script needs nothing but Python:

```python
import csv, sys

# USD per CU hour, pay-as-you-go, France Central, December 2026
RATE = 0.20
# Overage is billed at 3x the pay-as-you-go rate
MULTIPLIER = 3

with open(sys.argv[1], newline="", encoding="utf-8") as f:
    capacities = list(csv.DictReader(f))

issues = 0
for c in capacities:
    cu_hours = int(c["sku"].removeprefix("F")) * 24  # per day
    threshold = float(c["threshold"]) / 100  # 0 = off
    normal = cu_hours * RATE
    extra = cu_hours * threshold * RATE * MULTIPLIER
    notes = []
    if threshold and not c["owner"].strip():
        notes.append("NO OWNER")
    if threshold > 1 / MULTIPLIER:
        notes.append("WORST DAY ABOVE NEXT SKU")
    issues += len(notes)
    cost = f"{normal:>7.2f} + up to {extra:>6.2f} USD/day"
    print(f"{c['capacity']:<15} {c['sku']:<4} {cost}  {', '.join(notes)}".rstrip())

print(f"{issues} issue(s)")
sys.exit(1 if issues or not capacities else 0)
```

```console
$ python overage.py capacities.csv
finance-prod    F64   307.20 + up to 230.40 USD/day
logistics-prod  F32   153.60 + up to   0.00 USD/day
sales-poc       F8     38.40 + up to  28.80 USD/day  NO OWNER
marketing-prod  F16    76.80 + up to 115.20 USD/day  WORST DAY ABOVE NEXT SKU
2 issue(s)
```

Two problems in four lines. The proof of concept has overage on, and nobody owns it. The marketing capacity has a 50% threshold: on its worst day, it costs more than an F32 would.

I ran this script locally on the sample above. It doesn't call Fabric: you fill in the list yourself, from the capacity settings in the admin portal. Replace the rate with the one for your region and currency.

## What would be great in 2027

![Five problems and five wishes for 2027: evaluation as a release gate, a way back after a failed deployment, data quality rules in OneLake catalog, one security rule for every engine, an overage limit in money](/assets/img/posts/fabric-2026-9-wishes-en.png)

This part is opinion. Each wish starts from a problem you can meet today.

**Evaluation as a release gate.** You can promote a data agent from test to production with a deployment pipeline, but nothing in it asks whether the answers are still right. The evaluation SDK is in preview, and connecting the two is your job. A simple rule would change a lot: below 90% right answers, no deployment. A wrong number would be stopped before a manager reads it.

**A way back when a deployment fails.** Fabric has [no one-click rollback](https://learn.microsoft.com/azure/well-architected/microsoft-fabric/operational-excellence#deploy-changes-safely). Even the new [deployment plans](https://learn.microsoft.com/fabric/cicd/deployment-plan/deployment-plan-overview), in preview, stop at the first failure and leave what is already deployed in place. You are left with half a release in production, on a Friday evening. One button to restore the last version that worked would make every release calmer. A first step is on the roadmap for the first quarter of 2027: [automatic rollback](https://www.fabric-gps.com/release/9185ea8e-342e-f111-88b4-000d3a376137), for Warehouse only.

**Data quality rules in OneLake catalog.** With Purview data governance retiring, the catalog becomes the place to govern Fabric data. But Microsoft architects write that data quality workflows have [no one-to-one replacement today](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422). It would be great to set a rule on a table, such as "no order without a customer", and see the result next to its name in the catalog. People would know whether to trust a table before they build on it.

**One security rule, for every engine, from day one.** You define a role in OneLake, then discover that a SQL analytics endpoint ignores it until someone changes its mode. It would be great to have the same rule everywhere by default, plus a "view as this user" button to check it in ten seconds. Part of the way is announced: [dynamic and multi-table row-level security](https://www.fabric-gps.com/release/dd026247-931f-f011-998a-0022480939f0) is on the roadmap as a preview for the first quarter of 2027.

**An overage limit in money, with a name on it.** The threshold is set in CU hours, and finance thinks in euros or dollars. When the bill arrives, the [Chargeback app](https://learn.microsoft.com/fabric/enterprise/chargeback-app) splits usage by workspace, but I found no view that splits the overage itself. A limit in currency, an owner field and one line per workspace would turn a surprise into a budget. The script above could then retire.

Apart from the row-level security and Warehouse items, I didn't find these on the public [Fabric roadmap](https://roadmap.fabric.microsoft.com/) in December 2026. Roadmap dates can move, so check before you plan around them.

## Pitfalls

- **Reading "GA" too broadly.** Data agents are GA; their evaluation SDK isn't. Materialized lake views are GA; writing them in PySpark is still in preview.
- **Adding a restricted role without cleaning `DefaultReader`.** The restriction does nothing.
- **Trusting OneLake roles on a SQL analytics endpoint in delegated mode.** They don't apply there.
- **Forgetting the change data feed.** Your incremental refresh is a full one.
- **Scaling a capacity down without looking at overage.** The threshold is a percentage, so your headroom shrinks too.
- **Calling every signal a business event.** If nobody acts on it, it's telemetry.

## Takeaways

1. **March is the date to remember:** data agents are GA. Bring your own tests, and check the language limit.
2. **Define security once, in OneLake**, check the mode of your SQL analytics endpoints, then test as a Viewer.
3. **Migrate to Runtime 2.0 before March 2027.** Start with custom JARs and Python packages.
4. **Publish decisions, not signals.** Three business events are enough to begin.
5. **Give every capacity an owner in January.** It's the part no release will do for you.

*Which of these milestones changed your year? Tell me on [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

</div>

<div class="post-lang" lang="fr" markdown="1">

J'ai relu un an de release notes de Microsoft Fabric, et je les ai dessinées comme un plan de métro : trois lignes, un jalon par ligne et par mois au maximum. Ce n'est pas une liste complète. J'ai gardé ce qui change une décision de conception, ou une facture.

Les trois lignes se croisent pendant les deux mois de FabCon, Atlanta en mars et Barcelone en septembre. Cet article parcourt les jalons qui comptent le plus, ce qui ferme en chemin, et ce que 2026 n'a pas apporté. Il suit la même idée que mon [bilan de Copilot Studio et Microsoft Foundry](/posts/copilot-studio-microsoft-foundry-2026-review/?lang=fr).

## Comment ça fonctionne aujourd'hui : un lac, une capacité

![Le fonctionnement de Fabric : plusieurs moteurs partagent une seule copie des données dans OneLake et une seule capacité, avec bursting, smoothing et throttling](/assets/img/posts/fabric-2026-1-basics-fr.png)

D'abord les bases, pour que tout le monde parte du même niveau.

**Un seul lac.** Tous les moteurs de Fabric (Spark, Warehouse, Eventhouse, Power BI) travaillent avec des données dans OneLake. Vous stockez une table une fois, et plusieurs moteurs peuvent la lire.

**Une seule capacité.** Vous achetez une réserve de calcul, mesurée en capacity units (CU). Une F64 donne 64 CU, soit 1 536 CU-heures par jour. Tous les workloads de ses workspaces partagent cette réserve.

**Bursting et smoothing.** Un traitement peut dépasser votre capacité pendant un court moment. Fabric [étale ensuite la consommation](https://learn.microsoft.com/fabric/enterprise/throttling) : sur 5 à 64 minutes pour l'interactif, sur 24 heures pour les traitements en arrière-plan.

**Throttling.** Si vous avez trop emprunté sur l'avenir, Fabric ralentit, puis refuse. Au-delà de 10 minutes de capacité future, les requêtes interactives attendent 20 secondes. Au-delà de 60 minutes, elles sont rejetées. Au-delà de 24 heures, tout l'est.

Gardez ce dernier point en tête. Septembre l'a changé.

## L'année, mois par mois

| Mois | Data | Real-Time | Agents IA |
|---|---|---|---|
| Janvier | MERGE dans Warehouse, GA | | |
| **Mars** | **Materialized lake views, GA** | **Eventstream SQL operator, GA** | **Fabric data agents, GA** |
| Avril | | Eventhouse remote MCP, preview | |
| Mai | OneLake security activé par défaut, GA | | |
| Juin | | | Data agents dans Microsoft 365 Copilot, GA |
| Juillet | OneLake storage tiers, GA | Real-Time Dashboards, GA | |
| Août | Runtime 2.0, GA | Eventstream MQTT connector, GA | Data source routing, GA |
| **Septembre** | **Capacity overage, GA** | **Business Events, GA** | **Fabric IQ MCP Server, GA** |
| Octobre | Project Osmos (data engineering agent), preview | | |
| Novembre | Nouveau metadata sync du SQL analytics endpoint, GA | | NL2SQL et DAX avancés, GA |
| Décembre | OneLake Catalog federation, GA | Schema-aware Eventstreams, preview | Data agent topics, GA |

Une case vide signifie que je n'ai rien retenu, pas que rien n'est sorti. Les statuts (GA pour disponibilité générale) sont ceux de la sortie, d'après [What's new in Microsoft Fabric](https://learn.microsoft.com/fabric/fundamentals/whats-new) et le blog Fabric.

## Mars : les data agents, mon jalon de l'année

![Fabric data agents : ce qu'ils font pour vous, et les limites à prévoir dans la conception](/assets/img/posts/fabric-2026-2-data-agents-fr.png)

Les [Fabric data agents](https://learn.microsoft.com/fabric/data-science/concept-data-agent) passent en GA en mars. Un utilisateur métier pose sa question avec ses mots. L'agent écrit la requête SQL, DAX ou KQL, l'exécute et répond. En juin, ils arrivent dans Microsoft 365 Copilot, là où ces utilisateurs travaillent déjà.

Deux choix de conception me rassurent. Les requêtes sont en lecture seule, et elles s'exécutent avec les permissions de la personne qui pose la question. Si un utilisateur n'a pas accès à une ligne, l'agent ne peut pas la lui montrer.

Les limites méritent autant d'attention :

- **Cinq sources de données au maximum** par agent. C'est une bonne raison de construire un agent par domaine métier.
- **25 lignes et 25 colonnes** par réponse. Il répond à des questions, il n'exporte pas de données.
- **L'anglais est la seule langue officiellement prise en charge.** L'agent peut répondre dans une autre langue, mais Microsoft [ne prend pas en charge les langues autres que l'anglais](https://learn.microsoft.com/fabric/data-science/concept-data-agent#limitations) aujourd'hui, et recommande l'anglais pour les questions, les instructions et les exemples de requêtes. Pour une équipe francophone, testez avant de promettre.
- **Le SDK d'évaluation est [toujours en preview](https://learn.microsoft.com/fabric/data-science/evaluate-data-agent).** L'agent est en GA, l'outil qui prouve qu'il a raison ne l'est pas.

**Mon choix par défaut :** pas de data agent en production sans un jeu de questions et de réponses validées. J'explique comment faire dans [ground truth et release gates](/posts/fabric-data-agent-evaluation-ground-truth/) (en anglais).

## Mars et août : la ligne Data se simplifie, puis demande une migration

![Materialized lake views : ce qui décide du mode de refresh. Runtime 2.0 : ce qui change et ce qui casse](/assets/img/posts/fabric-2026-3-data-fr.png)

Les **[materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)** passent en GA en mars. Vous décrivez une table silver ou gold en SQL, et Fabric gère les dépendances, le refresh et les règles de qualité. Beaucoup de code d'orchestration peut disparaître.

Un réglage décide du coût. Le refresh ne peut être incrémental que si le Delta change data feed est activé sur les tables sources. Sans lui, Fabric saute le refresh ou recalcule tout.

**[Runtime 2.0](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0)** suit en août, avec Spark 4.1, Delta 4.2 et Python 3.13. C'est désormais le choix par défaut des nouveaux workspaces. Le [guide de migration](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0-migration-guide) mérite une heure de votre temps :

- Les fichiers JAR compilés pour Scala 2.12 doivent être recompilés pour 2.13.
- De nombreux packages Python ne sont plus préinstallés.
- `EventHubConnector` disparaît. Utilisez le connecteur Kafka.

*Compromis :* la mise à niveau du protocole Delta d'une table est en général irréversible, et d'autres moteurs ou d'anciens runtimes risquent de ne plus pouvoir la lire. Testez sur une copie.

## Mai : la sécurité descend dans le lac

![OneLake security : qui est limité par un rôle, qui ne l'est pas, et le piège DefaultReader](/assets/img/posts/fabric-2026-4-security-fr.png)

[OneLake security](https://learn.microsoft.com/fabric/onelake/security/get-started-security) est désormais activé par défaut. Vous définissez une seule fois, sur la donnée, l'accès aux tables, aux lignes et aux colonnes, pour que les moteurs de Fabric l'appliquent. Avant, on écrivait souvent la même règle dans le warehouse, puis dans le modèle sémantique, puis encore ailleurs.

Trois pièges, faciles à manquer :

- **`DefaultReader` reste ouvert.** Ce rôle donne un accès complet à toute personne qui a la permission ReadAll. Si vous ajoutez un rôle restreint et laissez l'utilisateur dans `DefaultReader`, il voit toujours tout. Les accès s'additionnent.
- **Le SQL analytics endpoint ne suit pas vos rôles au départ.** Un nouvel endpoint démarre en [delegated identity mode](https://learn.microsoft.com/fabric/onelake/security/sql-analytics-endpoint-onelake-security), où seules les permissions SQL comptent. Passez-le en user identity mode pour appliquer les rôles OneLake, et faites-le hors des heures de travail : le changement coupe les requêtes en cours dans le workspace.
- **Les Admins, Members et Contributors ne sont en général pas limités.** Les [rôles](https://learn.microsoft.com/fabric/onelake/security/data-access-control-model) ne restreignent que les Viewers et les personnes avec la permission Read. Un analyste ajouté comme Contributor « pour simplifier » voit le plus souvent toutes les lignes. Une exception documentée : sur un SQL analytics endpoint en user identity mode, les règles au niveau des lignes s'appliquent à tout le monde.

**Mon choix par défaut :** tester avec un vrai compte Viewer, jamais avec le sien, et une fois par moteur que vos utilisateurs emploient.

## Août et septembre : des signaux aux décisions

![Télémétrie et business event : ce que c'est, un exemple, et où ça va](/assets/img/posts/fabric-2026-5-events-fr.png)

En août, le [MQTT connector](https://learn.microsoft.com/fabric/real-time-intelligence/event-streams/add-source-mqtt) passe en GA dans Eventstream : un broker d'équipements peut alimenter Fabric directement. Un détail pour votre conception : une source s'abonne à un seul topic.

En septembre, les [Business Events](https://learn.microsoft.com/fabric/real-time-hub/business-events/business-events-overview) passent en GA, et ils changent la discussion. Une mesure de température n'est pas un business event. « Seuil dépassé sur la pompe 12 » en est un : il a un nom, un schéma et quelqu'un qui doit agir.

Chaque événement suit un schéma conservé dans un registre, qui sert de contrat entre l'équipe qui publie et celles qui réagissent. Eventhouse conserve aussi chaque événement, ce qui permet un audit plus tard.

*Compromis :* un contrat, c'est quelqu'un qui le maintient. Commencez par trois événements qui déclenchent déjà un appel téléphonique aujourd'hui. Et vérifiez vos régions : le consommateur doit être dans la même que l'event schema set.

## Septembre : la facture peut désormais monter toute seule

![Capacity overage sur une F64 : 307 dollars par jour en temps normal, jusqu'à 230 dollars de plus au seuil par défaut](/assets/img/posts/fabric-2026-6-overage-fr.png)

Vous vous souvenez du throttling ? Avec [capacity overage](https://learn.microsoft.com/fabric/enterprise/capacity-overage-overview), Fabric n'est plus obligé de refuser vos requêtes. Il les laisse passer et facture l'excédent à **trois fois le tarif pay-as-you-go**.

Cela concerne les SKU F, et **c'est activé par défaut quand vous créez une nouvelle capacité**. Le [seuil par défaut](https://learn.microsoft.com/fabric/enterprise/enable-capacity-overage) est de 25 % de vos CU-heures quotidiennes, sur 24 heures glissantes.

Voici une F64 en France Central, à 0,20 $ par CU-heure (prix public Azure, décembre 2026) :

| | CU-heures | Coût |
|---|---|---|
| Une journée normale, en pay-as-you-go | 1 536 | 307,20 $ |
| Overage maximal, seuil de 25 % | 384 | 230,40 $ |
| **La pire journée** | **1 920** | **537,60 $** |

C'est 75 % de plus. Le montant peut dépasser légèrement ce plafond, car les opérations déjà lancées vont jusqu'au bout. Avec une réservation d'un an, la F64 revient à environ 183 $ par jour au prix public : la pire journée fait donc plus que doubler votre facture.

Ce n'est pas une mauvaise fonctionnalité. Un rapport refusé un jour de clôture peut coûter bien plus de 230 $. Mais ce doit être une décision.

**Mon choix par défaut :** activé en production avec un responsable désigné et une alerte (les notifications par e-mail sont encore en preview), désactivé en développement. Gardez le seuil sous un tiers : à trois fois le prix, un tiers de journée coûte autant qu'une journée entière, et le SKU supérieur vous donne deux fois plus de calcul pour cette somme.

## Ce qui ferme en chemin

![Ce qui ferme : Runtime 1.3, Copilot autonome de Power BI, drivers ODBC intégrés, gouvernance des données de Purview, Dataflow Gen1](/assets/img/posts/fabric-2026-7-closed-fr.png)

Ces dates ne font pas les gros titres. Ce sont pourtant elles qui cassent des choses.

- **15 janv. 2027 :** le [Copilot autonome de Power BI](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric) (standalone) s'arrête. *Alternative :* Microsoft Copilot. Le volet Copilot dans les rapports reste.
- **Mars 2027 :** [Runtime 1.3](https://learn.microsoft.com/fabric/data-engineering/lifecycle) arrive à la fin de son support long terme. *Alternative :* Runtime 2.0. Ensuite, les jobs sur 1.3 ne peuvent plus s'exécuter.
- **Début 2027, prévu :** les [drivers ODBC intégrés](https://learn.microsoft.com/power-query/transition-to-adbc) quittent le service, puis Power BI Desktop et la gateway d'ici la fin du deuxième trimestre. *Alternative :* ADBC, notamment pour Databricks, Snowflake et BigQuery.
- **12 nov. 2027 :** fin du support de la [gouvernance des données de Microsoft Purview](https://learn.microsoft.com/partner-center/announcements/2026-november#update-on-the-microsoft-data-governance-strategy), dont Unified Catalog et Data Map. *Alternative :* OneLake catalog. La sécurité des données et la conformité de Purview continuent.
- **Sans date de fin :** Dataflow Gen1 est legacy. Il fonctionne toujours, sans nouvel investissement. *Bon à savoir :* l'assistant de mise à niveau vers Gen2 travaille sur place et sans retour possible, donc gardez une copie.

Runtime 1.3 est celui que je planifierais en premier. Trois mois, c'est court si vous avez des JAR sur mesure.

## Ce que 2026 n'a pas apporté : un responsable de la facture

![Quatre étapes : lister les capacités, calculer la pire journée, nommer un responsable, bloquer ce qui n'en a pas](/assets/img/posts/fabric-2026-8-owner-fr.png)

Fabric sait désormais absorber un pic, le facturer et vous prévenir. Il ne peut pas vous dire qui a accepté de payer.

Vous pouvez commencer par une liste. En voici une, synthétique, où un seuil de 0 signifie que l'overage est désactivé :

```text
capacity,sku,threshold,owner
finance-prod,F64,25,finance-data-lead
logistics-prod,F32,0,platform-team
sales-poc,F8,25,
marketing-prod,F16,50,marketing-bi-lead
```

Ce script n'a besoin que de Python :

```python
import csv, sys

# USD per CU hour, pay-as-you-go, France Central, December 2026
RATE = 0.20
# Overage is billed at 3x the pay-as-you-go rate
MULTIPLIER = 3

with open(sys.argv[1], newline="", encoding="utf-8") as f:
    capacities = list(csv.DictReader(f))

issues = 0
for c in capacities:
    cu_hours = int(c["sku"].removeprefix("F")) * 24  # per day
    threshold = float(c["threshold"]) / 100  # 0 = off
    normal = cu_hours * RATE
    extra = cu_hours * threshold * RATE * MULTIPLIER
    notes = []
    if threshold and not c["owner"].strip():
        notes.append("NO OWNER")
    if threshold > 1 / MULTIPLIER:
        notes.append("WORST DAY ABOVE NEXT SKU")
    issues += len(notes)
    cost = f"{normal:>7.2f} + up to {extra:>6.2f} USD/day"
    print(f"{c['capacity']:<15} {c['sku']:<4} {cost}  {', '.join(notes)}".rstrip())

print(f"{issues} issue(s)")
sys.exit(1 if issues or not capacities else 0)
```

```console
$ python overage.py capacities.csv
finance-prod    F64   307.20 + up to 230.40 USD/day
logistics-prod  F32   153.60 + up to   0.00 USD/day
sales-poc       F8     38.40 + up to  28.80 USD/day  NO OWNER
marketing-prod  F16    76.80 + up to 115.20 USD/day  WORST DAY ABOVE NEXT SKU
2 issue(s)
```

Deux problèmes en quatre lignes. Le POC a l'overage activé, et personne n'en est responsable. La capacité marketing a un seuil de 50 % : lors de sa pire journée, elle coûte plus cher qu'une F32.

J'ai exécuté ce script en local sur l'exemple ci-dessus. Il n'appelle pas Fabric : vous remplissez la liste vous-même, à partir des réglages de capacité du portail d'administration. Remplacez le tarif par celui de votre région et de votre devise.

## Ce qui serait vraiment bien en 2027

![Cinq problèmes et cinq souhaits pour 2027 : l'évaluation comme condition de livraison, un retour arrière après un déploiement raté, des règles de qualité dans OneLake catalog, une seule règle de sécurité pour tous les moteurs, une limite d'overage en argent](/assets/img/posts/fabric-2026-9-wishes-fr.png)

Cette partie est une opinion. Chaque souhait part d'un problème que vous pouvez rencontrer aujourd'hui.

**L'évaluation comme condition de livraison.** Vous pouvez faire passer un data agent du test à la production avec un deployment pipeline, mais rien n'y demande si les réponses sont toujours justes. Le SDK d'évaluation est en preview, et c'est à vous de relier les deux. Une règle simple changerait beaucoup de choses : sous 90 % de bonnes réponses, pas de déploiement. Un chiffre faux serait arrêté avant qu'un manager ne le lise.

**Un retour arrière quand un déploiement échoue.** Fabric n'a [pas de rollback en un clic](https://learn.microsoft.com/azure/well-architected/microsoft-fabric/operational-excellence#deploy-changes-safely). Même les nouveaux [deployment plans](https://learn.microsoft.com/fabric/cicd/deployment-plan/deployment-plan-overview), en preview, s'arrêtent à la première erreur et laissent en place ce qui est déjà déployé. Vous vous retrouvez avec une moitié de version en production, un vendredi soir. Un bouton pour revenir à la dernière version qui marchait rendrait chaque livraison plus sereine. Un premier pas est sur la roadmap pour le premier trimestre 2027 : un [rollback automatique](https://www.fabric-gps.com/release/9185ea8e-342e-f111-88b4-000d3a376137), pour Warehouse uniquement.

**Des règles de qualité des données dans OneLake catalog.** Avec l'arrêt de la gouvernance des données de Purview, le catalogue devient l'endroit où gouverner les données de Fabric. Mais des architectes Microsoft écrivent que les workflows de qualité des données n'y ont [pas d'équivalent direct aujourd'hui](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422). Ce serait vraiment bien de poser une règle sur une table, par exemple « pas de commande sans client », et de voir le résultat à côté de son nom dans le catalogue. Chacun saurait s'il peut se fier à une table avant de construire dessus.

**Une seule règle de sécurité, pour tous les moteurs, dès le premier jour.** Vous définissez un rôle dans OneLake, puis vous découvrez qu'un SQL analytics endpoint l'ignore tant que personne n'a changé son mode. Ce serait vraiment bien d'avoir la même règle partout par défaut, avec un bouton « voir comme cet utilisateur » pour la vérifier en dix secondes. Une partie du chemin est annoncée : la [sécurité dynamique et multi-table au niveau des lignes](https://www.fabric-gps.com/release/dd026247-931f-f011-998a-0022480939f0) est sur la roadmap, en preview, pour le premier trimestre 2027.

**Une limite d'overage en argent, avec un nom en face.** Le seuil se règle en CU-heures, alors que la finance raisonne en euros ou en dollars. Quand la facture arrive, la [Chargeback app](https://learn.microsoft.com/fabric/enterprise/chargeback-app) répartit l'usage par workspace, mais je n'ai pas trouvé de vue qui répartit l'overage lui-même. Une limite en devise, un champ « responsable » et une ligne par workspace transformeraient une surprise en budget. Le script ci-dessus pourrait alors prendre sa retraite.

En dehors de la sécurité au niveau des lignes et du rollback de Warehouse, je n'ai pas trouvé ces sujets sur la [roadmap publique de Fabric](https://roadmap.fabric.microsoft.com/) en décembre 2026. Les dates d'une roadmap peuvent bouger : vérifiez avant de planifier.

## Les pièges

- **Lire « GA » trop largement.** Les data agents sont en GA, pas leur SDK d'évaluation. Les materialized lake views sont en GA, mais leur écriture en PySpark est encore en preview.
- **Ajouter un rôle restreint sans nettoyer `DefaultReader`.** La restriction ne sert à rien.
- **Compter sur les rôles OneLake dans un SQL analytics endpoint en delegated mode.** Ils ne s'y appliquent pas.
- **Oublier le change data feed.** Votre refresh incrémental devient un refresh complet.
- **Réduire une capacité sans regarder l'overage.** Le seuil est un pourcentage, donc votre marge diminue aussi.
- **Appeler business event le moindre signal.** Si personne n'agit, c'est de la télémétrie.

## À retenir

1. **Mars est la date à retenir :** les data agents sont en GA. Apportez vos propres tests, et vérifiez la limite de langue.
2. **Définissez la sécurité une seule fois, dans OneLake**, vérifiez le mode de vos SQL analytics endpoints, puis testez en tant que Viewer.
3. **Migrez vers Runtime 2.0 avant mars 2027.** Commencez par les JAR sur mesure et les packages Python.
4. **Publiez des décisions, pas des signaux.** Trois business events suffisent pour démarrer.
5. **Donnez un responsable à chaque capacité en janvier.** C'est la partie qu'aucune release ne fera pour vous.

*Lequel de ces jalons a changé votre année ? Dites-le-moi sur [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

</div>
