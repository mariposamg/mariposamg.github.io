---
title: "Standalone Power BI Copilot Retires on 15 January: Your Models Stay Open by Default"
title_fr: "Le Copilot autonome de Power BI s'arrête le 15 janvier : vos modèles restent ouverts par défaut"
date: 2026-12-30 13:00:00 +0100
categories: [Data Platform, AI]
tags: [power-bi, microsoft-fabric, copilot, fabric-iq, semantic-model, governance, francais]
description: "Standalone Power BI Copilot retires on 15 January 2027. What replaces it, the five settings to check, and a script to decide which models Copilot can use."
description_fr: "Le Copilot autonome de Power BI s'arrête le 15 janvier 2027. Ce qui le remplace, cinq réglages à vérifier et un script pour choisir les modèles ouverts."
mermaid: false
image:
  path: /assets/img/posts/pbi-copilot-1-button-checkbox-en.png
  alt: "Standalone Copilot retires on 15 January. The Approved for Copilot checkbox will retire too, and the setting that remains is on by default."
image_fr:
  path: /assets/img/posts/pbi-copilot-1-button-checkbox-fr.png
  alt: "Le Copilot autonome s'arrête le 15 janvier. La case Approved for Copilot disparaîtra aussi, et le réglage qui reste est activé par défaut."
---

{% include post-lang-switch.html %}

<div class="post-lang" lang="en" markdown="1">

On 15 January, standalone Copilot in Power BI retires and Microsoft Copilot replaces it. **What it changes:** more people can query your semantic models, even without a Fabric capacity, and that access is open by default.

Today, a model owner can tick **Approved for Copilot** to say "this semantic model is ready". Microsoft is retiring that checkbox too, at a date still to be announced. The setting that remains works the other way round: **every model is open to Copilot for its readers until someone closes it.**

So the question isn't only "what replaces standalone Copilot?". It's "who decided which models Copilot can use?". In many tenants, the honest answer is nobody. This post covers what changes, the five settings behind the new button, my recommendation, and a script that lists the models nobody has decided on.

## How it works today: three Copilots, one name

First, the baseline, so everyone starts from the same place. Power BI has had three Copilot experiences for people who read reports:

| Experience | What it answers from | After 15 January |
|---|---|---|
| **Report pane** | The report you have open | Stays |
| **Standalone Copilot** (preview): left navigation, Home, Teams, mobile | Any report or model you can access | Retired |
| **App-scoped Copilot** (preview) | The content of one workspace app | Retired |

They all needed a paid Fabric or Premium capacity. The quality signal was **Approved for Copilot**: without it, standalone Copilot [warned the user](https://learn.microsoft.com/power-bi/explore-reports/copilot-chat-with-data-standalone#prep-data-for-ai-and-mark-as-approved-for-copilot) that the answer might be low quality. Admins could go further and limit its search to approved items.

## What changes, and when

The replacement is [Microsoft Copilot in Power BI and Fabric](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric). It opens inside Power BI, answers from your semantic models through Fabric IQ, and shares its history with the rest of Microsoft Copilot. **It is still in preview.**

| Date | What happens |
|---|---|
| December 2026 | The new Copilot goes on by default, the standalone one goes off by default. [Microsoft's blog](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/retiring-standalone-power-bi-copilot-in-favor-of-microsoft-copilot-preview/5454486) says 18 December, Microsoft Learn says 8 December. A choice your admin had already made stays in effect |
| **15 January 2027** | Standalone and app-scoped Copilot retire. Turning the old setting back on doesn't extend the date |
| To be announced | **Approved for Copilot** retires, with its tenant and workspace settings |
| To be announced | A [tenant-level default](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-december-2026-feature-summary/5452242) arrives for Copilot access to semantic models |

The last two lines are why I'd look at the models now, and not only at the new button.

## The business value

**More people can ask.** The new entry point needs neither a Fabric capacity nor a Copilot (Premium) license. A tenant with only Pro workspaces can have it, which wasn't possible before.

**The number meets its context.** With Copilot (Premium), a sales manager can ask which regions are behind plan, then bring in the related emails and meetings, in one conversation. Basic users get the Power BI data, not the Microsoft 365 content.

**One place to learn.** One Copilot to explain to users instead of three.

The first benefit is also the first risk. If your tenant never had a capacity, you may never have had to think about Copilot on your models. Now you do.

## Five settings, three owners

![Five settings stand between a question and an answer. Four are on by default, and they belong to three different owners](/assets/img/posts/pbi-copilot-2-five-settings-en.png)

| # | Setting | Owner | Default |
|---|---|---|---|
| 1 | Users can use Copilot and other features powered by Azure OpenAI | Fabric admin | On |
| 2 | Users can access Microsoft Copilot available in Power BI and Fabric | Fabric admin | On since December |
| 3 | Data sent to Azure OpenAI can be processed outside your capacity's geographic region… | Fabric admin | **Off** |
| 4 | Fabric data in Microsoft Copilot | **Microsoft 365 admin** | On |
| 5 | Copilot and Microsoft's MCP tools, on each semantic model | **Model owner** | On |

Two of them cause most of the confusion:

- **Setting 3 matters outside the United States and the EU data boundary.** What counts is your tenant's region, not where your users sit. With a tenant in the UK, the UAE or South Africa, for example, Copilot can't answer data questions until it's on. That's a data residency decision, so take it with your compliance team. In [regions that only offer Power BI](https://learn.microsoft.com/fabric/admin/region-availability), the new Copilot isn't supported at all.
- **Setting 4 isn't in the Fabric portal.** If the Microsoft 365 admin has turned it off, the button can still show, but Copilot can't use Fabric data. Your users will report a bug that isn't one.

## Three options, and my recommendation

| Option | When it fits | What you accept |
|---|---|---|
| **A. Leave the defaults** | Few models, all documented, access rights reviewed | Nobody can say who decided |
| **B. New Copilot ON for a pilot group, explicit choice on each model** | Most organizations | One or two days of review |
| **C. New Copilot OFF** | Regulated data, or access rights you don't trust | Standalone users lose cross-report questions on 15 January |

**My recommendation is B:**

- **Microsoft Copilot in Power BI and Fabric: ON for a security group**, not for the whole organization, while it's in preview.
- **Copilot access ON, explicitly, for the models you certify.** Start with those already marked Approved for Copilot.
- **Copilot access OFF for development copies, duplicates and models with no owner.**
- **Report pane: no change.** Tell users it's still there.

Option C isn't a kill switch. It removes the button in Power BI and Fabric, but people with Copilot (Premium) can still ask about Power BI data in the Microsoft Copilot app. Setting 4 and setting 5 control that path.

## Find the models nobody decided on

![A semantic model can be Enabled, Disabled or Default. Default means nobody decided, and it will follow the future tenant setting](/assets/img/posts/pbi-copilot-3-three-states-en.png)

Since December, the Power BI REST API can [read](https://learn.microsoft.com/rest/api/power-bi/datasets/get-dataset-in-group) and [write](https://learn.microsoft.com/rest/api/power-bi/datasets/update-dataset) setting 5, under the name `allowCopilotForReaders`. It has three values: `Enabled`, `Disabled` and `Default`.

**`Default` is the interesting one: nobody chose.** Today it means open. When the tenant-level default arrives, those models will follow it. If an admin turns that default off, they all close at once, including the ones your business relies on. Microsoft's advice is to enable them explicitly first.

The list call doesn't return the setting, so the script reads each model:

```python
def audit(session):
    rows = []
    for ws in workspaces(session):
        base = f"{API}/groups/{ws['id']}/datasets"
        for ds in call(session, "GET", base).json()["value"]:
            # copilotSettings is not in the list call: read each model.
            detail = call(session, "GET", f"{base}/{ds['id']}").json()
            state = (detail.get("copilotSettings") or {}).get("allowCopilotForReaders", "NotReadable")
            ...
```

```bash
export POWERBI_TOKEN=$(az account get-access-token \
  --resource https://analysis.windows.net/powerbi/api --query accessToken -o tsv)
python copilot_access_audit.py audit --out models.csv
# fill the "decision" column with Enabled or Disabled
python copilot_access_audit.py apply models.csv         # dry run
python copilot_access_audit.py apply models.csv --yes   # writes
```

Output on the test data:

```text
Default      2
Enabled      1
Disabled     1
NotReadable  1
To review    1
BI Prod / Finance copy: Default -> Disabled
1 change(s) planned, nothing written (add --yes)
```

"To review" counts open models whose name or workspace contains words like *dev*, *test* or *copy*. The CSV is the useful part: model owners fill in one column, and you keep a record of who decided what.

> **What I tested.** The script passes 7 automated tests against a simulated API built from Microsoft's documentation. I haven't run it on a real tenant. Start with `audit`, which only reads.
{: .prompt-warning }

It's in the [companion repo](https://github.com/mariposamg/power-bi-mcp-governance).

## Pitfalls

- **You only see what you can write to.** The API returns the setting only if you have Write permission on the model. The others come back as `NotReadable`, so workspace owners may need to run it too.
- **There's no way back to `Default` through the API.** Sending it returns a 400 error. Once a model is explicit, it stays explicit.
- **OFF doesn't mean invisible to everyone.** It blocks people with read-only access and removes the model from Copilot search for all. Someone with Build or Write permission can still paste the link and ask.
- **It isn't inherited.** A model built on another model needs its own choice.
- **It isn't security.** RLS and OLS still decide who sees which rows and columns. Copilot makes over-shared data easier to find, so review access rights first.
- **Your capacity still works.** Writing the DAX costs no capacity units. Running it on a model hosted in your capacity does, as interactive usage.
- **Check what your users really asked.** For Copilot Chat, Microsoft lists [content it doesn't support](https://learn.microsoft.com/fabric/iq/connectors/microsoft-365-copilot-overview#considerations-and-limitations): paginated reports, dashboards, and data agents that haven't been published to Microsoft 365. Test these in the new entry point before promising a like-for-like replacement.

## Before 15 January

1. **Check the five settings**, with the Microsoft 365 admin in the room.
2. **Limit the new Copilot to a pilot group.**
3. **Run the audit** and give each owner their list.
4. **Test with three accounts:** a reader with RLS, a user with Build permission, and someone outside the pilot group.
5. **Tell your users.** For example: *"From 15 January, the Power BI Copilot button in the menu, in Teams and on mobile goes away. Copilot inside reports doesn't change. If you're in the pilot, use the new Copilot button in the left menu."*

## Takeaways

- **Standalone Copilot retires on 15 January. Approved for Copilot will go too**, at a date still to be announced.
- **The logic flips:** from "approved models are flagged" to "every model is open unless someone closes it".
- **`Default` isn't a decision.** Make the choice explicit on every model that matters, before the tenant-level default arrives.
- **My recommendation:** new Copilot ON for a pilot group, access ON for certified models, OFF for copies.

15 January is also the date to settle the [Power BI MCP tenant setting](/posts/power-bi-mcp-business-value-admin-guide/). Setting 5 covers both subjects, so one review of your models does the work twice.

*How many of your models are still on `Default`? Tell me on [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

## Sources

Checked on 29 December 2026.

- **The retirement:** [Power BI blog announcement](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/retiring-standalone-power-bi-copilot-in-favor-of-microsoft-copilot-preview/5454486), [Microsoft Copilot in Power BI and Fabric](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric)
- **The settings:** [Governance for Fabric IQ integrations](https://learn.microsoft.com/fabric/iq/connectors/governance), [Copilot tenant settings](https://learn.microsoft.com/fabric/admin/service-admin-portal-copilot), [Fabric data in Microsoft Copilot](https://learn.microsoft.com/copilot/manage/copilot-powerbi-copilot-chat)
- **Access per model:** [Control Copilot access for semantic models](https://learn.microsoft.com/power-bi/create-reports/copilot-semantic-models#control-copilot-access-for-semantic-models), [December 2026 feature summary](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-december-2026-feature-summary/5452242)

</div>

<div class="post-lang" lang="fr" markdown="1">

Le 15 janvier, le Copilot autonome de Power BI (*standalone*) s'arrête et Microsoft Copilot le remplace. **Ce que ça change :** plus de personnes peuvent interroger vos modèles sémantiques, même sans capacité Fabric, et cet accès est ouvert par défaut.

Aujourd'hui, le owner d'un modèle sémantique peut cocher **Approved for Copilot** pour dire « ce modèle est prêt ». Microsoft va aussi supprimer cette case, à une date qui reste à annoncer. Et le réglage qui reste fonctionne à l'envers : **tous les modèles sont ouverts à Copilot pour leurs lecteurs, tant que personne ne les ferme.**

La question n'est donc pas seulement « qu'est-ce qui remplace le Copilot autonome ? », mais « qui a décidé des modèles que Copilot peut utiliser ? ». Dans beaucoup de tenants, la réponse honnête est : personne. Voici ce qui change, les cinq réglages derrière le nouveau bouton, ma recommandation, et un script qui liste les modèles pour lesquels personne n'a tranché.

## Comment ça fonctionne aujourd'hui : trois Copilot, un seul nom

On part tous du même point. Pour ceux qui consultent des rapports, Power BI proposait jusqu'ici trois expériences Copilot :

| Expérience | Sur quoi elle répond | Après le 15 janvier |
|---|---|---|
| **Volet Copilot du rapport** | Le rapport ouvert | Reste |
| **Copilot autonome** (preview) : menu de gauche, Home, Teams, mobile | Tous les rapports et modèles auxquels vous avez accès | Supprimé |
| **Copilot des apps** (preview) | Le contenu d'une workspace app | Supprimé |

Toutes demandaient une capacité payante, Fabric ou Premium. Le signal de qualité, c'était **Approved for Copilot** : sans lui, le Copilot autonome [prévenait l'utilisateur](https://learn.microsoft.com/power-bi/explore-reports/copilot-chat-with-data-standalone#prep-data-for-ai-and-mark-as-approved-for-copilot) que la réponse pouvait être de mauvaise qualité. Un admin pouvait aller plus loin et limiter la recherche aux contenus approuvés.

## Ce qui change, et quand

Le remplaçant s'appelle [Microsoft Copilot in Power BI and Fabric](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric). Il s'ouvre dans Power BI, répond à partir de vos modèles sémantiques grâce à Fabric IQ, et partage son historique avec le reste de Microsoft Copilot. **Il est encore en preview.**

| Date | Ce qui se passe |
|---|---|
| Décembre 2026 | Le nouveau Copilot passe à ON par défaut, l'ancien à OFF. [Le blog de Microsoft](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/retiring-standalone-power-bi-copilot-in-favor-of-microsoft-copilot-preview/5454486) annonce le 18 décembre, Microsoft Learn le 8. Si votre admin avait déjà fait un choix, il est conservé |
| **15 janvier 2027** | Fin du Copilot autonome et du Copilot des apps. Réactiver l'ancien réglage ne repousse pas la date |
| Date à venir | Fin d'**Approved for Copilot**, avec ses réglages au niveau du tenant et du workspace |
| Date à venir | Arrivée d'un [réglage par défaut au niveau du tenant](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-december-2026-feature-summary/5452242) pour l'accès de Copilot aux modèles sémantiques |

Ce sont les deux dernières lignes qui me font dire qu'il faut regarder les modèles dès maintenant, et pas seulement le nouveau bouton.

## La valeur métier

**Plus de monde peut poser une question.** Le nouveau bouton ne demande ni capacité Fabric, ni licence Copilot (Premium). Un tenant qui n'a que des workspaces Pro peut l'avoir, ce qui n'était pas possible avant.

**Le chiffre retrouve son contexte.** Avec Copilot (Premium), une direction commerciale peut demander quelles régions sont en retard sur le plan, puis faire remonter les emails et les réunions liés au sujet, dans la même conversation. Avec une licence basic, on a les données Power BI, mais pas le contenu Microsoft 365.

**Un seul outil à expliquer.** Un Copilot à présenter aux utilisateurs, au lieu de trois.

Le premier bénéfice est aussi le premier risque. Si votre tenant n'a jamais eu de capacité, vous n'avez peut-être jamais eu à vous demander ce que Copilot ferait de vos modèles. Maintenant, si.

## Cinq réglages, trois responsables

![Cinq réglages séparent la question de la réponse. Quatre sont activés par défaut, et ils dépendent de trois responsables différents](/assets/img/posts/pbi-copilot-2-five-settings-fr.png)

| # | Réglage | Qui le gère | Par défaut |
|---|---|---|---|
| 1 | Users can use Copilot and other features powered by Azure OpenAI | Admin Fabric | ON |
| 2 | Users can access Microsoft Copilot available in Power BI and Fabric | Admin Fabric | ON depuis décembre |
| 3 | Data sent to Azure OpenAI can be processed outside your capacity's geographic region… | Admin Fabric | **OFF** |
| 4 | Fabric data in Microsoft Copilot | **Admin Microsoft 365** | ON |
| 5 | Copilot and Microsoft's MCP tools, sur chaque modèle sémantique | **Owner du modèle** | ON |

Deux d'entre eux vont créer de la confusion :

- **Le réglage 3 compte hors des États-Unis et de l'EU data boundary.** C'est la région du tenant qui joue, pas le pays où se trouvent vos utilisateurs. Avec un tenant au Royaume-Uni, aux Émirats ou en Afrique du Sud, par exemple, Copilot ne peut pas répondre aux questions sur les données tant que ce réglage est à OFF. C'est une décision de résidence des données : prenez-la avec votre équipe conformité. Et dans les [régions qui ne proposent que Power BI](https://learn.microsoft.com/fabric/admin/region-availability), le nouveau Copilot n'est pas pris en charge du tout.
- **Le réglage 4 n'est pas dans le portail Fabric.** Si l'admin Microsoft 365 l'a désactivé, le bouton peut s'afficher quand même, mais Copilot n'a pas accès aux données Fabric. Vos utilisateurs vont signaler un bug qui n'en est pas un.

## Trois options, et ma recommandation

| Option | Dans quel cas | Ce que vous acceptez |
|---|---|---|
| **A. Garder les réglages par défaut** | Peu de modèles, tous documentés, des droits d'accès déjà revus | Personne ne pourra dire qui a décidé |
| **B. Nouveau Copilot à ON pour un groupe pilote, et un choix explicite sur chaque modèle** | La plupart des entreprises | Un ou deux jours de revue |
| **C. Nouveau Copilot à OFF** | Données réglementées, ou des droits d'accès auxquels vous ne faites pas confiance | Le 15 janvier, les utilisateurs du Copilot autonome ne pourront plus interroger plusieurs rapports à la fois |

**Je recommande la B :**

- **Microsoft Copilot in Power BI and Fabric : ON pour un security group**, pas pour toute l'entreprise, tant qu'il est en preview.
- **Accès Copilot à ON, de façon explicite, sur les modèles que vous certifiez.** Commencez par ceux qui sont déjà Approved for Copilot.
- **Accès Copilot à OFF sur les copies de dev, les doublons et les modèles sans owner.**
- **Volet Copilot des rapports : rien à changer.** Dites-le aux utilisateurs.

L'option C ne coupe pas tout. Elle retire le bouton de Power BI et de Fabric, mais ceux qui ont Copilot (Premium) peuvent toujours interroger les données Power BI depuis l'application Microsoft Copilot. Ce chemin-là dépend des réglages 4 et 5.

## Trouver les modèles pour lesquels personne n'a tranché

![Un modèle sémantique peut être Enabled, Disabled ou Default. Default veut dire que personne n'a décidé, et il suivra le futur réglage du tenant](/assets/img/posts/pbi-copilot-3-three-states-fr.png)

Depuis décembre, l'API REST de Power BI permet de [lire](https://learn.microsoft.com/rest/api/power-bi/datasets/get-dataset-in-group) et de [modifier](https://learn.microsoft.com/rest/api/power-bi/datasets/update-dataset) le réglage 5, sous le nom `allowCopilotForReaders`. Il a trois valeurs : `Enabled`, `Disabled` et `Default`.

**La plus intéressante, c'est `Default` : personne n'a choisi.** Aujourd'hui, ça veut dire ouvert. Quand le réglage par défaut du tenant arrivera, ces modèles le suivront. Si un admin le met à OFF, ils se ferment tous d'un coup, y compris ceux dont le métier se sert tous les jours. Microsoft conseille donc de les activer explicitement avant.

L'appel qui liste les modèles ne renvoie pas ce réglage. Le script lit donc chaque modèle, un par un :

```python
def audit(session):
    rows = []
    for ws in workspaces(session):
        base = f"{API}/groups/{ws['id']}/datasets"
        for ds in call(session, "GET", base).json()["value"]:
            # copilotSettings is not in the list call: read each model.
            detail = call(session, "GET", f"{base}/{ds['id']}").json()
            state = (detail.get("copilotSettings") or {}).get("allowCopilotForReaders", "NotReadable")
            ...
```

```bash
export POWERBI_TOKEN=$(az account get-access-token \
  --resource https://analysis.windows.net/powerbi/api --query accessToken -o tsv)
python copilot_access_audit.py audit --out models.csv
# remplir la colonne "decision" avec Enabled ou Disabled
python copilot_access_audit.py apply models.csv         # dry run
python copilot_access_audit.py apply models.csv --yes   # écrit les changements
```

Résultat sur les données de test :

```text
Default      2
Enabled      1
Disabled     1
NotReadable  1
To review    1
BI Prod / Finance copy: Default -> Disabled
1 change(s) planned, nothing written (add --yes)
```

« To review » compte les modèles ouverts dont le nom, ou celui du workspace, contient un mot comme *dev*, *test* ou *copy*. Le plus utile reste le CSV : chaque owner remplit une colonne, et vous gardez une trace de qui a décidé quoi.

> **Ce que j'ai testé.** Le script passe 7 tests automatisés sur une API simulée, construite à partir de la documentation Microsoft. Je ne l'ai pas encore lancé sur un vrai tenant. Commencez par `audit`, qui ne fait que lire.
{: .prompt-warning }

Il est dans le [repo compagnon](https://github.com/mariposamg/power-bi-mcp-governance).

## Les pièges

- **Vous ne voyez que les modèles que vous pouvez modifier.** L'API ne renvoie le réglage que si vous avez la permission Write. Les autres sortent en `NotReadable` : les owners de workspace devront peut-être lancer le script aussi.
- **Pas de retour à `Default` par l'API.** L'envoyer renvoie une erreur 400. Une fois le choix fait, il reste explicite.
- **OFF ne veut pas dire invisible pour tous.** Le réglage bloque les utilisateurs en lecture seule et retire le modèle de la recherche Copilot pour tout le monde. Mais quelqu'un qui a la permission Build ou Write peut encore coller le lien et poser sa question.
- **Pas d'héritage.** Un modèle construit sur un autre a besoin de son propre réglage.
- **Ce n'est pas de la sécurité.** RLS et OLS décident toujours de qui voit quelles lignes et quelles colonnes. Copilot rend les données trop partagées plus faciles à trouver : revoyez d'abord les droits d'accès.
- **Votre capacité travaille toujours.** Écrire le DAX ne consomme pas de CU. L'exécuter sur un modèle hébergé dans votre capacité, si, en usage interactif.
- **Regardez ce que vos utilisateurs demandaient vraiment.** Pour Copilot Chat, Microsoft liste [des contenus non pris en charge](https://learn.microsoft.com/fabric/iq/connectors/microsoft-365-copilot-overview#considerations-and-limitations) : rapports paginés, dashboards, et data agents non publiés dans Microsoft 365. Testez-les avec le nouveau bouton avant de promettre un remplacement à l'identique.

## Avant le 15 janvier

1. **Vérifiez les cinq réglages**, avec l'admin Microsoft 365 autour de la table.
2. **Limitez le nouveau Copilot à un groupe pilote.**
3. **Lancez l'audit** et donnez à chaque owner sa liste.
4. **Testez avec trois comptes :** un lecteur soumis à la RLS, un utilisateur avec la permission Build, et quelqu'un hors du groupe pilote.
5. **Prévenez les utilisateurs.** Par exemple : *« À partir du 15 janvier, le bouton Power BI Copilot disparaît du menu, de Teams et du mobile. Copilot dans les rapports ne change pas. Si vous faites partie du pilote, utilisez le nouveau bouton Copilot dans le menu de gauche. »*

## À retenir

- **Le Copilot autonome s'arrête le 15 janvier. Approved for Copilot disparaîtra aussi**, à une date qui reste à annoncer.
- **La logique s'inverse :** on passe de « les modèles approuvés sont signalés » à « tout est ouvert, sauf si quelqu'un ferme ».
- **`Default` n'est pas une décision.** Faites un choix explicite sur chaque modèle important, avant l'arrivée du réglage par défaut du tenant.
- **Ma recommandation :** nouveau Copilot à ON pour un groupe pilote, accès à ON sur les modèles certifiés, à OFF sur les copies.

Le 15 janvier est aussi la date pour trancher sur le [tenant setting de Power BI MCP](/posts/power-bi-mcp-valeur-metier-admin/). Le réglage 5 concerne les deux sujets : une seule revue de vos modèles sert deux fois.

*Combien de vos modèles sont encore sur `Default` ? Dites-le-moi sur [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*

## Sources

Vérifiées le 29 décembre 2026.

- **Le retrait :** [annonce sur le blog Power BI](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/retiring-standalone-power-bi-copilot-in-favor-of-microsoft-copilot-preview/5454486), [Microsoft Copilot in Power BI and Fabric](https://learn.microsoft.com/fabric/iq/connectors/copilot-power-bi-fabric)
- **Les réglages :** [gouvernance des intégrations Fabric IQ](https://learn.microsoft.com/fabric/iq/connectors/governance), [tenant settings de Copilot](https://learn.microsoft.com/fabric/admin/service-admin-portal-copilot), [Fabric data in Microsoft Copilot](https://learn.microsoft.com/copilot/manage/copilot-powerbi-copilot-chat)
- **L'accès par modèle :** [Control Copilot access for semantic models](https://learn.microsoft.com/power-bi/create-reports/copilot-semantic-models#control-copilot-access-for-semantic-models), [nouveautés Power BI de décembre 2026](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-december-2026-feature-summary/5452242)

</div>
