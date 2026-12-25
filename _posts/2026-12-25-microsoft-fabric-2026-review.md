---
title: "Fabric: What We'd Love in 2027, and What Really Changed in 2026"
title_fr: "Fabric : ce qu'on aimerait avoir en 2027, et ce qui a vraiment changé en 2026"
date: 2026-12-25 20:00:00 +0100
categories: [Data Platform, AI]
tags: [microsoft-fabric, onelake, real-time-intelligence, data-agent, finops, governance, year-in-review, francais]
description: "Five wishes for Microsoft Fabric in 2027, from rollback to data quality, then 2026 month by month: data agents, OneLake security, Runtime 2.0 and capacity overage."
description_fr: "Cinq souhaits pour Microsoft Fabric en 2027, du rollback à la data quality, puis 2026 mois par mois : data agents, OneLake security, Runtime 2.0 et capacity overage."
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

I reread a year of Microsoft Fabric release notes, and I ended up with two lists: what really changed in 2026, and what is still missing. I'm starting with the second one, because that is where your plans for 2027 begin.

You will find five wishes first, each with the problem behind it. Then comes 2026 itself, drawn as a metro map: how Fabric works, the milestones that matter most, what is closing, and a small script to check who pays for your capacities. It follows the same idea as my [review of Copilot Studio and Microsoft Foundry](/posts/copilot-studio-microsoft-foundry-2026-review/).

## What we'd love in 2027 {#wishes-2027}

![Five problems and five wishes for 2027: evaluation as a release gate, a way back after a failed deployment, data quality rules in OneLake catalog, one security rule for every engine, an overage limit in money](/assets/img/posts/fabric-2026-9-wishes-en.png)

This part is opinion. Each wish starts from a problem you can meet today.

### Evaluation as a release gate

A Fabric data agent answers business questions in plain words, straight from your data. You can promote one from test to production with a deployment pipeline, but nothing in it asks whether the answers are still right. The evaluation SDK is in preview, and connecting the two is your job.

A simple rule would change a lot: below 90% right answers, no deployment. A wrong number would be stopped before a manager reads it. *The 2026 side: [data agents are GA, with limits](#data-agents).*

### A way back when a deployment fails

Fabric has [no one-click rollback](https://learn.microsoft.com/azure/well-architected/microsoft-fabric/operational-excellence#deploy-changes-safely). Even the new [deployment plans](https://learn.microsoft.com/fabric/cicd/deployment-plan/deployment-plan-overview), in preview, stop at the first failure and leave what is already deployed in place. You are left with half a release in production, on a Friday evening.

One button to restore the last version that worked would make every release calmer. A first step is on the roadmap for the first quarter of 2027: [automatic rollback](https://www.fabric-gps.com/release/9185ea8e-342e-f111-88b4-000d3a376137), for Warehouse only.

### Data quality rules in OneLake catalog

Microsoft is retiring the data governance part of Purview, so OneLake catalog becomes the place to govern Fabric data. But Microsoft architects write that data quality workflows have [no one-to-one replacement today](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422).

It would be great to set a rule on a table, such as "no order without a customer", and see the result next to its name in the catalog. People would know whether to trust a table before they build on it. *The 2026 side: [what is closing, and when](#closing).*

### One security rule for every engine, from day one

OneLake security lets you define once who can see which tables, rows and columns. Then you discover that a SQL analytics endpoint, the SQL door to your lakehouse, ignores your roles until someone changes its mode.

It would be great to have the same rule everywhere by default, plus a "view as this user" button to check it in ten seconds. Part of the way is announced: [dynamic and multi-table row-level security](https://www.fabric-gps.com/release/dd026247-931f-f011-998a-0022480939f0) is on the roadmap as a preview for the first quarter of 2027. *The 2026 side: [security moves into the lake](#onelake-security).*

### An overage limit in money, with a name on it

Since September, a Fabric capacity can go past its limit instead of refusing requests, and bill the excess at three times the normal rate. This is capacity overage, and it is on by default on new F capacities. You cap it in CU hours, the compute unit of Fabric, while finance thinks in euros or dollars.

When the bill arrives, the [Chargeback app](https://learn.microsoft.com/fabric/enterprise/chargeback-app) splits usage by workspace, but I found no view that splits the overage itself. A limit in currency, an owner field and one line per workspace would turn a surprise into a budget. *The 2026 side: [the bill can now go up on its own](#overage), and [a script to find capacities without an owner](#owner).*

### Is any of this announced?

Apart from the row-level security and Warehouse items, I didn't find these on the public [Fabric roadmap](https://roadmap.fabric.microsoft.com/) in December 2026. Roadmap dates can move, so check before you plan around them.

## What really changed in 2026 {#changed-2026}

Now the year itself, the one on the metro map at the top of this page: three lines, at most one milestone per line each month. It isn't a full list. I kept what changes a design decision, or a bill. The three lines meet in the two FabCon months, Atlanta in March and Barcelona in September.

### How it works today: one lake, one capacity

![How Fabric works: several engines share one copy of the data in OneLake and one capacity, with bursting, smoothing and throttling](/assets/img/posts/fabric-2026-1-basics-en.png)

First, the baseline, so everyone starts from the same place.

**One lake.** Every Fabric engine (Spark, Warehouse, Eventhouse, Power BI) works with data in OneLake. You store a table once and several engines can read it.

**One capacity.** You buy a pool of compute, measured in capacity units (CU). An F64 gives you 64 CU, so 1,536 CU hours per day. All the workloads in its workspaces share that pool.

**Bursting and smoothing.** A job can use more than your capacity for a short time. Fabric then [spreads the consumption](https://learn.microsoft.com/fabric/enterprise/throttling): 5 to 64 minutes for interactive work, 24 hours for background jobs.

**Throttling.** If you have borrowed too much from the future, Fabric slows down, then refuses. Beyond 10 minutes of future capacity, interactive requests wait 20 seconds. Beyond 60 minutes they are rejected. Beyond 24 hours, everything is.

Keep that last point in mind. September changed it.

### The year, month by month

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

### March: data agents, my milestone of the year {#data-agents}

![Fabric data agents: what they do for you, and the limits to design around](/assets/img/posts/fabric-2026-2-data-agents-en.png)

[Fabric data agents](https://learn.microsoft.com/fabric/data-science/concept-data-agent) went GA in March. A business user asks a question in plain words. The agent writes the SQL, DAX or KQL query, runs it, and answers. In June they reached Microsoft 365 Copilot, where those users already work.

Two design choices reassure me. The queries are read-only, and they run with the permissions of the person asking. If a user can't see a row, the agent can't show it to them.

The limits deserve as much attention:

- **Five data sources at most** per agent. That is a good reason to build one agent per business domain.
- **25 rows and 25 columns** per answer. It answers questions; it doesn't export data.
- **English is the only officially supported language.** The agent may answer in another one, but Microsoft [doesn't support non-English languages](https://learn.microsoft.com/fabric/data-science/concept-data-agent#limitations) today and recommends English for questions, instructions and example queries. For a French-speaking team, test it before you promise it.
- **The evaluation SDK is [still in preview](https://learn.microsoft.com/fabric/data-science/evaluate-data-agent).** The agent is GA, the tool that proves it right isn't.

**My default:** no data agent in production without a set of questions and validated answers. I described how in [ground truth and release gates](/posts/fabric-data-agent-evaluation-ground-truth/).

### March and August: the data line gets simpler, then asks for a migration

![Materialized lake views: what decides the refresh mode. Runtime 2.0: what changes and what breaks](/assets/img/posts/fabric-2026-3-data-en.png)

**[Materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)** went GA in March. You describe a silver or gold table in SQL, and Fabric handles dependencies, refresh and data quality rules. A lot of orchestration code can go.

One setting decides the cost. The refresh can be incremental only if the Delta change data feed is on for the source tables. Without it, Fabric either skips the refresh or recomputes everything.

**[Runtime 2.0](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0)** followed in August, with Spark 4.1, Delta 4.2 and Python 3.13. It is now the default for new workspaces. The [migration guide](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0-migration-guide) is worth an hour of your time:

- JAR files built for Scala 2.12 must be rebuilt for 2.13.
- Many Python packages are no longer preinstalled.
- `EventHubConnector` is gone. Use the Kafka connector.

*Trade-off:* upgrading a table's Delta protocol generally can't be undone, and other engines or older runtimes may no longer read it. Test on a copy.

### May: security moves into the lake {#onelake-security}

![OneLake security: who is restricted by a role, who isn't, and the DefaultReader trap](/assets/img/posts/fabric-2026-4-security-en.png)

[OneLake security](https://learn.microsoft.com/fabric/onelake/security/get-started-security) is now on by default. You define access to tables, rows and columns once, on the data, for the Fabric engines to apply. Before, you often wrote the same rule in the warehouse, then in the semantic model, then somewhere else.

Three traps, all easy to miss:

- **`DefaultReader` stays open.** This role gives full access to everyone who has the ReadAll permission. If you add a restricted role and leave the user in `DefaultReader`, they still see everything. Access adds up.
- **The SQL analytics endpoint doesn't follow your roles at first.** A new endpoint starts in [delegated identity mode](https://learn.microsoft.com/fabric/onelake/security/sql-analytics-endpoint-onelake-security), where only SQL permissions count. Switch it to user identity mode to apply OneLake roles, and do it outside business hours: the change cuts running queries in the workspace.
- **Admins, Members and Contributors generally aren't restricted.** The [roles](https://learn.microsoft.com/fabric/onelake/security/data-access-control-model) only limit Viewers and people with Read permission. An analyst added as Contributor "to make things easier" usually sees every row. One documented exception: row-level rules on a SQL analytics endpoint in user identity mode apply to everyone.

**My default:** test with a real Viewer account, never with your own, and once per engine your users have.

### August and September: from signals to decisions

![Telemetry versus business event: what each one is, an example, and where it goes](/assets/img/posts/fabric-2026-5-events-en.png)

In August, the [MQTT connector](https://learn.microsoft.com/fabric/real-time-intelligence/event-streams/add-source-mqtt) went GA in Eventstream, so a device broker can feed Fabric directly. One detail for your design: a source subscribes to a single topic.

In September, [Business Events](https://learn.microsoft.com/fabric/real-time-hub/business-events/business-events-overview) went GA, and they change the conversation. A temperature reading isn't a business event. "Threshold exceeded on pump 12" is one: it has a name, a schema and someone who should act.

Each event follows a schema kept in a registry, which works as a contract between the team that publishes and the teams that react. Eventhouse also stores every event, so you can audit them later.

*Trade-off:* a contract means someone has to maintain it. Start with three events that already trigger a phone call today. And check your regions: the consumer must be in the same one as the event schema set.

### September: the bill can now go up on its own {#overage}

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

### What is closing along the way {#closing}

![What closes: Runtime 1.3, standalone Power BI Copilot, embedded ODBC drivers, Purview data governance, Dataflow Gen1](/assets/img/posts/fabric-2026-7-closed-en.png)

These dates don't make headlines. They are the ones that break things.

- **15 Jan 2027:** the [standalone Copilot in Power BI](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric) retires. *Move to:* Microsoft Copilot. The Copilot pane inside reports stays.
- **March 2027:** [Runtime 1.3](https://learn.microsoft.com/fabric/data-engineering/lifecycle) reaches the end of its long-term support. *Move to:* Runtime 2.0. After that, jobs on 1.3 can't run.
- **Early 2027, planned:** [embedded ODBC drivers](https://learn.microsoft.com/power-query/transition-to-adbc) leave the service, then Power BI Desktop and the gateway by late Q2. *Move to:* ADBC, for Databricks, Snowflake and BigQuery among others.
- **12 Nov 2027:** support ends for [Microsoft Purview data governance](https://learn.microsoft.com/partner-center/announcements/2026-november#update-on-the-microsoft-data-governance-strategy), including Unified Catalog and Data Map. *Move to:* OneLake catalog. Purview data security and compliance continue.
- **No end date:** Dataflow Gen1 is legacy. It still works, without new investment. *Good to know:* the upgrade wizard to Gen2 works in place and can't be undone, so keep a copy.

Runtime 1.3 is the one I'd plan first. Three months is short if you have custom JARs.

### What 2026 didn't bring: someone who owns the bill {#owner}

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

J'ai relu un an de release notes de Microsoft Fabric, et j'en ai tiré deux listes : ce qui a vraiment changé en 2026, et ce qui manque encore. Je commence par la seconde, car c'est elle qui compte pour préparer 2027.

Vous trouverez donc d'abord cinq souhaits, avec le problème concret derrière chacun. Ensuite, je reviens sur 2026 sous la forme d'un plan de métro : le fonctionnement de Fabric, les jalons les plus importants, ce qui s'arrête bientôt, et un petit script pour vérifier qui paie vos capacités. C'est le pendant de mon [bilan 2026 de Copilot Studio et Microsoft Foundry](/posts/copilot-studio-microsoft-foundry-2026-review/?lang=fr).

## Ce qu'on aimerait avoir en 2027 {#souhaits-2027}

![Cinq problèmes et cinq souhaits pour 2027 : l'évaluation comme release gate, un vrai rollback, des règles de data quality dans OneLake catalog, une seule règle de sécurité pour tous les moteurs, une limite d'overage en euros](/assets/img/posts/fabric-2026-9-wishes-fr.png)

Ici, je donne mon avis. Chaque souhait part d'un problème que vous pouvez rencontrer dès aujourd'hui.

### L'évaluation comme release gate

Un Fabric data agent répond aux questions des métiers en langage naturel, directement à partir de vos données. Un deployment pipeline le fait passer de test en production sans jamais vérifier que ses réponses sont toujours bonnes. L'evaluation SDK existe, en preview, mais c'est à vous de le brancher sur le pipeline.

Une règle simple suffirait : moins de 90 % de bonnes réponses, pas de déploiement. Un chiffre faux serait bloqué avant d'arriver sous les yeux d'un manager. *Côté 2026 : [les data agents en GA, et leurs limites](#data-agents-fr).*

### Un vrai rollback quand un déploiement échoue

Fabric [ne propose pas de rollback en un clic](https://learn.microsoft.com/azure/well-architected/microsoft-fabric/operational-excellence#deploy-changes-safely). Même les nouveaux [deployment plans](https://learn.microsoft.com/fabric/cicd/deployment-plan/deployment-plan-overview), en preview, s'arrêtent à la première erreur sans annuler ce qui est déjà déployé. Résultat : une release à moitié passée en production, un vendredi soir.

Avec un bouton pour revenir à la dernière version stable, on déploierait plus sereinement. La roadmap prévoit un premier pas au premier trimestre 2027, avec un [rollback automatique](https://www.fabric-gps.com/release/9185ea8e-342e-f111-88b4-000d3a376137), mais uniquement pour Warehouse.

### Des règles de data quality dans OneLake catalog

Microsoft arrête la partie data governance de Purview, et c'est OneLake catalog qui prend le relais pour gouverner les données de Fabric. Or, de l'aveu même d'architectes Microsoft, les workflows de data quality n'y ont [pas encore d'équivalent direct](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422).

L'idéal serait de définir une règle sur une table, par exemple « pas de commande sans client », et d'afficher le résultat dans le catalog, à côté du nom de la table. On saurait tout de suite si on peut s'appuyer dessus. *Côté 2026 : [ce qui s'arrête, et quand](#fin-de-support-fr).*

### Une seule règle de sécurité pour tous les moteurs, dès le départ

Avec OneLake security, vous définissez une seule fois qui a accès à quelles tables, lignes et colonnes. Puis vous découvrez que le SQL analytics endpoint, qui permet d'interroger votre lakehouse en SQL, ignore vos rôles tant que personne n'a changé son mode.

Il faudrait que la même règle s'applique partout par défaut, avec un bouton « view as » pour vérifier en dix secondes ce que voit un utilisateur. Une partie arrive : la [row-level security dynamique et multi-table](https://www.fabric-gps.com/release/dd026247-931f-f011-998a-0022480939f0) est annoncée en preview au premier trimestre 2027. *Côté 2026 : [la sécurité se définit dans OneLake](#onelake-security-fr).*

### Une limite d'overage en euros, avec un owner

Depuis septembre, une capacité Fabric peut dépasser sa limite au lieu de rejeter les requêtes, et le dépassement est facturé trois fois le tarif normal. C'est le capacity overage, activé par défaut sur toute nouvelle capacité F. Son plafond se règle en CU-heures, l'unité de calcul de Fabric, alors que la finance raisonne en euros ou en dollars.

Et quand la facture arrive, la [Chargeback app](https://learn.microsoft.com/fabric/enterprise/chargeback-app) ventile bien la consommation par workspace, mais je n'ai trouvé aucune vue qui ventile l'overage lui-même. Un plafond en euros, un champ owner et le détail par workspace : la mauvaise surprise deviendrait une ligne de budget. *Côté 2026 : [une facture qui peut augmenter toute seule](#overage-fr), et [un script pour repérer les capacités sans owner](#owner-fr).*

### Est-ce que c'est annoncé ?

À part la row-level security et le rollback de Warehouse, je n'ai rien trouvé de tout cela sur la [roadmap publique de Fabric](https://roadmap.fabric.microsoft.com/) en décembre 2026. Les dates peuvent bouger, donc vérifiez-les avant de vous organiser autour.

## Ce qui a vraiment changé en 2026 {#bilan-2026}

Place à l'année 2026, celle du plan de métro en haut de page : trois lignes, avec un seul jalon par ligne et par mois. La liste n'est pas exhaustive. J'ai retenu ce qui a un impact sur vos choix d'architecture, ou sur votre facture. Les trois lignes se croisent deux fois, pendant les FabCon d'Atlanta en mars et de Barcelone en septembre.

### Comment ça fonctionne aujourd'hui : un seul OneLake, une seule capacité

![Le fonctionnement de Fabric : plusieurs moteurs partagent les mêmes données dans OneLake et la même capacité, avec bursting, smoothing et throttling](/assets/img/posts/fabric-2026-1-basics-fr.png)

Quelques bases d'abord, pour que tout le monde parte du même niveau.

**Un seul OneLake.** Spark, Warehouse, Eventhouse, Power BI : tous les moteurs de Fabric travaillent sur des données stockées dans OneLake. Une table est stockée une seule fois, et plusieurs moteurs peuvent la lire.

**Une seule capacité.** Vous achetez de la puissance de calcul, exprimée en capacity units (CU). Une F64, c'est 64 CU, soit 1 536 CU-heures par jour, partagées entre tous les workloads des workspaces rattachés.

**Bursting et smoothing.** Un job peut consommer plus que votre capacité pendant un court moment. Fabric [lisse ensuite cette consommation](https://learn.microsoft.com/fabric/enterprise/throttling) : sur 5 à 64 minutes pour les opérations interactives, sur 24 heures pour les jobs en background.

**Throttling.** Si vous consommez trop par avance, Fabric ralentit vos requêtes, puis les refuse. Au-delà de 10 minutes de capacité consommée d'avance, les requêtes interactives sont retardées de 20 secondes. Au-delà de 60 minutes, elles sont rejetées. Au-delà de 24 heures, tout est rejeté.

Retenez bien ce dernier point, car il a changé en septembre.

### L'année, mois par mois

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
| Novembre | Nouveau metadata sync du SQL analytics endpoint, GA | | Advanced NL2SQL et DAX, GA |
| Décembre | OneLake Catalog federation, GA | Schema-aware Eventstreams, preview | Data agent topics, GA |

Une case vide veut dire que je n'ai rien retenu ce mois-là, pas qu'il n'y a eu aucune release. Le statut indiqué, preview ou GA (general availability), est celui du jour de la sortie, d'après [What's new in Microsoft Fabric](https://learn.microsoft.com/fabric/fundamentals/whats-new) et le blog Fabric.

### Mars : les data agents, mon jalon de l'année {#data-agents-fr}

![Fabric data agents : ce qu'ils savent faire, et les limites à connaître avant de se lancer](/assets/img/posts/fabric-2026-2-data-agents-fr.png)

Les [Fabric data agents](https://learn.microsoft.com/fabric/data-science/concept-data-agent) sont en GA depuis mars. Un utilisateur métier pose sa question en langage naturel, l'agent génère la requête SQL, DAX ou KQL, l'exécute et donne la réponse. Depuis juin, il est aussi disponible dans Microsoft 365 Copilot, donc directement là où les métiers travaillent.

Deux points me rassurent côté sécurité. Les requêtes sont en read-only, et elles s'exécutent avec les droits de l'utilisateur qui pose la question. S'il n'a pas accès à une ligne, l'agent ne la lui montrera pas.

Il faut aussi connaître les limites :

- **Cinq sources de données maximum** par agent. Raison de plus pour prévoir un agent par domaine métier.
- **25 lignes et 25 colonnes** par réponse. L'agent répond à des questions, il ne remplace pas un export.
- **Seul l'anglais est officiellement supporté.** L'agent peut répondre dans une autre langue, mais Microsoft [ne supporte officiellement que l'anglais](https://learn.microsoft.com/fabric/data-science/concept-data-agent#limitations) à ce jour, et le recommande pour les questions, les instructions et les example queries. Si vos utilisateurs sont francophones, testez avant de vous engager.
- **L'evaluation SDK est [encore en preview](https://learn.microsoft.com/fabric/data-science/evaluate-data-agent).** L'agent est en GA, mais pas l'outil qui permet de vérifier ses réponses.

**Ma règle par défaut :** pas de data agent en production sans un ground truth, c'est-à-dire un jeu de questions et de réponses validées par le métier. J'explique comment le construire dans [cet article sur le ground truth et les release gates](/posts/fabric-data-agent-evaluation-ground-truth/) (en anglais).

### Mars et août : moins de code à maintenir, mais une migration à prévoir

![Materialized lake views : ce qui détermine le mode de refresh. Runtime 2.0 : ce qui change et ce qui casse](/assets/img/posts/fabric-2026-3-data-fr.png)

Les **[materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)** sont en GA depuis mars. Vous décrivez votre table silver ou gold en SQL, et Fabric s'occupe des dépendances, du refresh et des règles de data quality. De quoi supprimer pas mal de code d'orchestration.

Côté coût, tout se joue sur un paramètre : le refresh ne peut être incrémental que si le Delta change data feed est activé sur les tables sources. Sinon, Fabric ne lance pas de refresh ou recalcule toute la table.

**[Runtime 2.0](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0)** arrive en août avec Spark 4.1, Delta 4.2 et Python 3.13. C'est maintenant le runtime par défaut des nouveaux workspaces. Prenez une heure pour lire le [guide de migration](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0-migration-guide), en particulier ces trois points :

- Les JAR compilés en Scala 2.12 sont à recompiler en 2.13.
- Beaucoup de packages Python ne sont plus préinstallés.
- `EventHubConnector` est supprimé. Il faut passer au connecteur Kafka.

*Point d'attention :* l'upgrade du protocole Delta d'une table est en général irréversible, et la table peut devenir illisible pour d'autres moteurs ou pour d'anciens runtimes. Testez d'abord sur une copie.

### Mai : la sécurité se définit dans OneLake {#onelake-security-fr}

![OneLake security : quels utilisateurs un rôle limite vraiment, et le piège DefaultReader](/assets/img/posts/fabric-2026-4-security-fr.png)

[OneLake security](https://learn.microsoft.com/fabric/onelake/security/get-started-security) est maintenant activé par défaut. Vous définissez les accès aux tables, aux lignes et aux colonnes une seule fois, au niveau de la donnée, et les moteurs de Fabric les appliquent. Avant, on se retrouvait souvent à réécrire la même règle dans le warehouse, puis dans le modèle sémantique, puis ailleurs.

Trois pièges à connaître :

- **`DefaultReader` donne toujours accès à tout.** Ce rôle ouvre toutes les données aux utilisateurs qui ont la permission ReadAll. Si vous créez un rôle restreint sans retirer l'utilisateur de `DefaultReader`, il continue à tout voir, car les droits se cumulent.
- **Par défaut, le SQL analytics endpoint n'applique pas vos rôles OneLake.** Un nouvel endpoint démarre en [delegated identity mode](https://learn.microsoft.com/fabric/onelake/security/sql-analytics-endpoint-onelake-security), où seules les permissions SQL sont prises en compte. Passez-le en user identity mode pour appliquer les rôles OneLake, de préférence en dehors des heures de travail : la bascule interrompt les requêtes en cours dans le workspace.
- **Les Admins, Members et Contributors ne sont en général pas concernés.** Les [rôles](https://learn.microsoft.com/fabric/onelake/security/data-access-control-model) ne limitent que les Viewers et les utilisateurs qui ont la permission Read. L'analyste passé Contributor « pour faire simple » voit donc le plus souvent toutes les lignes. Il y a une exception documentée : sur un SQL analytics endpoint en user identity mode, la row-level security s'applique à tout le monde.

**Ma règle par défaut :** toujours tester avec un vrai compte Viewer, jamais avec le sien, et sur chacun des moteurs utilisés par vos équipes.

### Août et septembre : du signal à la décision

![Télémétrie et business event : la définition, un exemple et la destination](/assets/img/posts/fabric-2026-5-events-fr.png)

En août, le [MQTT connector](https://learn.microsoft.com/fabric/real-time-intelligence/event-streams/add-source-mqtt) d'Eventstream passe en GA. Vous pouvez donc connecter directement à Fabric le broker qui reçoit les données de vos équipements. À savoir pour votre design : une source ne s'abonne qu'à un seul topic.

En septembre, c'est au tour des [Business Events](https://learn.microsoft.com/fabric/real-time-hub/business-events/business-events-overview), et là on change de sujet. Un relevé de température n'est pas un business event. « Seuil dépassé sur la pompe 12 » en est un : il a un nom, un schéma, et quelqu'un doit intervenir.

Chaque event respecte un schéma enregistré dans un registry. Ce schéma sert de contrat entre l'équipe qui publie et celles qui consomment. Les events sont aussi conservés dans Eventhouse, ce qui est utile en cas d'audit.

*Point d'attention :* un contrat, ça se maintient. Commencez par trois events, ceux pour lesquels quelqu'un décroche déjà son téléphone aujourd'hui. Vérifiez aussi vos régions : le consumer doit être dans la même région que l'event schema set.

### Septembre : votre facture peut maintenant augmenter toute seule {#overage-fr}

![Capacity overage sur une F64 : 307 dollars par jour en temps normal, jusqu'à 230 dollars de plus avec le seuil par défaut](/assets/img/posts/fabric-2026-6-overage-fr.png)

Revenons au throttling. Avec le [capacity overage](https://learn.microsoft.com/fabric/enterprise/capacity-overage-overview), Fabric n'est plus obligé de rejeter vos requêtes : il les laisse passer et facture le dépassement **trois fois le tarif pay-as-you-go**.

L'overage concerne les SKU F et **il est activé par défaut sur toute nouvelle capacité**. Le [seuil par défaut](https://learn.microsoft.com/fabric/enterprise/enable-capacity-overage) est fixé à 25 % de vos CU-heures quotidiennes, sur 24 heures glissantes.

Prenons une F64 en France Central, à 0,20 $ la CU-heure (prix public Azure, décembre 2026) :

| | CU-heures | Coût |
|---|---|---|
| Journée normale, en pay-as-you-go | 1 536 | 307,20 $ |
| Overage maximum, avec un seuil de 25 % | 384 | 230,40 $ |
| **Pire journée** | **1 920** | **537,60 $** |

Soit 75 % de plus. Le total peut même dépasser un peu ce plafond, car les opérations en cours vont jusqu'au bout. Et si vous avez une réservation d'un an, votre F64 revient à environ 183 $ par jour au prix public : la pire journée fait alors plus que doubler la facture.

Je ne dis pas que l'overage est une mauvaise idée. Un rapport bloqué un jour de clôture peut coûter bien plus que 230 $. Mais il faut que quelqu'un l'ait décidé.

**Ma règle par défaut :** en production, overage activé avec un owner identifié et une alerte (les notifications par e-mail sont encore en preview). En développement, overage désactivé. Et un seuil toujours sous les 33 % : comme l'overage coûte trois fois plus cher, un tiers de journée en overage revient au prix d'une journée complète. À ce prix-là, autant passer au SKU supérieur, qui double votre capacité.

### Ce qui s'arrête bientôt {#fin-de-support-fr}

![Ce qui s'arrête : Runtime 1.3, standalone Copilot de Power BI, drivers ODBC intégrés, data governance de Purview, Dataflow Gen1](/assets/img/posts/fabric-2026-7-closed-fr.png)

On parle peu de ces dates, alors que ce sont elles qui risquent de casser vos projets.

- **15 janvier 2027 :** fin du [standalone Copilot de Power BI](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric). *À la place :* Microsoft Copilot. Le volet Copilot dans les rapports ne change pas.
- **Mars 2027 :** fin du support long terme (LTS) de [Runtime 1.3](https://learn.microsoft.com/fabric/data-engineering/lifecycle). *À la place :* Runtime 2.0. Passé cette date, les jobs en 1.3 ne pourront plus tourner.
- **Début 2027 (prévu) :** les [drivers ODBC intégrés](https://learn.microsoft.com/power-query/transition-to-adbc) sont retirés du service, puis de Power BI Desktop et de la gateway d'ici fin juin. *À la place :* ADBC, notamment pour Databricks, Snowflake et BigQuery.
- **12 novembre 2027 :** fin du support de la partie [data governance de Microsoft Purview](https://learn.microsoft.com/partner-center/announcements/2026-november#update-on-the-microsoft-data-governance-strategy), dont Unified Catalog et Data Map. *À la place :* OneLake catalog. Les parties data security et compliance de Purview restent en place.
- **Pas de date annoncée :** Dataflow Gen1 est désormais legacy. Il fonctionne encore, mais Microsoft n'y investit plus. *À savoir :* l'assistant d'upgrade vers Gen2 modifie directement votre dataflow, sans retour possible. Gardez une copie.

À votre place, je commencerais par Runtime 1.3. Si vous avez des JAR custom, trois mois passent vite.

### Ce qui manque encore : un owner pour la facture {#owner-fr}

![Quatre étapes : lister les capacités, calculer la pire journée, désigner un owner, bloquer les capacités sans owner](/assets/img/posts/fabric-2026-8-owner-fr.png)

Fabric sait absorber un pic, le facturer et vous alerter. Mais il ne vous dira pas qui a donné son accord pour payer.

Commencez par une simple liste. En voici un exemple fictif, où un seuil à 0 signifie que l'overage est désactivé :

```text
capacity,sku,threshold,owner
finance-prod,F64,25,finance-data-lead
logistics-prod,F32,0,platform-team
sales-poc,F8,25,
marketing-prod,F16,50,marketing-bi-lead
```

Un petit script Python suffit, sans aucune dépendance :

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

Quatre capacités, deux problèmes. Le POC a l'overage activé, mais pas d'owner. Et la capacité marketing a un seuil à 50 % : sur sa pire journée, elle coûte plus cher qu'une F32.

J'ai testé ce script en local avec l'exemple ci-dessus. Il ne se connecte pas à Fabric : à vous de remplir le fichier à partir des paramètres de capacité de l'admin portal, puis d'adapter le tarif à votre région et à votre devise.

## Les pièges à éviter

- **Croire que GA veut dire que tout est en GA.** Les data agents sont en GA, pas leur evaluation SDK. Les materialized lake views aussi, mais pas leur écriture en PySpark, encore en preview.
- **Créer un rôle restreint sans nettoyer `DefaultReader`.** Votre restriction n'a alors aucun effet.
- **Compter sur les rôles OneLake avec un SQL analytics endpoint en delegated mode.** Ils n'y sont pas appliqués.
- **Oublier le change data feed.** Pas de refresh incrémental sans lui.
- **Réduire une capacité sans revoir l'overage.** Le seuil est un pourcentage : votre marge baisse en même temps que le SKU.
- **Voir des business events partout.** Si personne ne doit agir, c'est de la télémétrie.

## À retenir

1. **Le grand jalon de 2026, c'est mars**, avec les data agents en GA. Prévoyez vos propres tests et vérifiez la question de la langue.
2. **Définissez la sécurité une seule fois, dans OneLake.** Vérifiez le mode de vos SQL analytics endpoints, puis testez avec un compte Viewer.
3. **Passez à Runtime 2.0 avant mars 2027**, en commençant par vos JAR custom et vos packages Python.
4. **Publiez des décisions, pas des signaux.** Trois business events suffisent pour commencer.
5. **Dès janvier, désignez un owner pour chaque capacité.** Aucune release ne le fera à votre place.

*Et vous, quel jalon a le plus changé votre année ? Venez en parler sur [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

</div>
