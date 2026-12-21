---
title: "Agents Copilot Studio et Defender : ce qui change le 23 décembre, et ce que les admins doivent décider avant"
date: 2026-12-21 04:00:00 +0100
categories: [AI, Governance]
tags: [copilot-studio, microsoft-defender, agentic-ai, ai-security, gouvernance, power-platform, francais]
description: "L'onboarding Defender pour Copilot Studio est retiré le 23 décembre 2026 et le blocage ne migre pas. Ce qui change, la couverture, les options admin et les angles morts."
lang: fr-FR
mermaid: false
image:
  path: /assets/img/posts/cs-def-1-what-changes.png
  alt: "Le 23 décembre, les agents Copilot Studio passent du blocage à l'audit seul sans nouvelle règle de blocage"
---

> 🇬🇧 English version: [Copilot Studio Agents and Defender: What Changes on 23 December](/posts/copilot-studio-defender-real-time-protection/)
{: .prompt-tip }

Si vous avez activé **Microsoft Defender real-time protection** pour vos agents Copilot Studio, une date est à noter cette semaine : **le 23 décembre 2026**.

Ce jour-là, Microsoft retire l'expérience d'onboarding Defender actuelle pour Copilot Studio. Les réglages de blocage existants ne migrent pas automatiquement. **Tout agent qui n'est pas couvert par une règle de blocage activée passe en mode audit : Defender lève des alertes, mais ne bloque rien** ([Microsoft Learn](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection)).

Je le présente comme devant un comité de direction : le fonctionnement actuel, le changement, pourquoi il compte, ce que les admins doivent décider, et les angles morts à vérifier quel que soit le choix.

## Comment ça fonctionne aujourd'hui

![Avant chaque appel d'outil, l'agent demande au fournisseur de threat detection d'autoriser ou de bloquer](/assets/img/posts/cs-def-0-how-it-works.png)

D'abord, un rappel rapide, pour que tout le monde parte du même niveau.

**1. Chaque agent Copilot Studio a une protection intégrée.** Les agents bloquent à l'exécution les attaques par prompt injection de l'utilisateur (UPIA) et par prompt injection indirecte (XPIA), sans aucune configuration.

**2. Les admins peuvent ajouter un système de threat detection externe.** Dans le Power Platform admin center (Security › Threat detection › Additional threat detection), environnement par environnement, un admin connecte un fournisseur : Microsoft Defender, un produit tiers ou votre propre service. Dès lors, chaque fois que l'orchestrateur s'apprête à appeler un outil, Copilot Studio envoie le contexte au fournisseur : le prompt récent de l'utilisateur et l'historique de la conversation, les sorties des outils précédents, l'identité de l'agent et de l'utilisateur, et l'outil envisagé avec ses paramètres et le raisonnement de l'agent.

**3. Le fournisseur répond « allow » ou « block » en moins d'une seconde.** S'il bloque, l'agent s'arrête et indique à l'utilisateur que son message est bloqué. S'il ne répond pas à temps, l'outil s'exécute par défaut (modifiable avec « Set error behavior »). Cela ne concerne que les agents en generative orchestration.

**4. Defender était branché via un onboarding dédié** dans le portail Defender (Settings › Security for AI › Get started › Copilot Studio), en plus de ces réglages Power Platform. C'est ce dispositif qui est retiré le 23 décembre.

Source : [Enable external threat detection and protection for Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/external-security-provider).

## Le changement : d'un onboarding à des real-time protection rules

![De l'onboarding aux real-time protection rules](/assets/img/posts/cs-def-4-change-paths.png)

Jusqu'ici, le blocage des agents Copilot Studio passait par un onboarding dédié dans le portail Defender et, pour certains tenants, par la déclaration de Defender comme threat detection provider dans le Power Platform admin center.

À partir du 23 décembre, la real-time protection se gère **uniquement** par des règles dans le portail Defender, sous **Settings › Security for AI › Policies & rules › Real-time protection** :

| Règle | Ce qu'elle fait |
|---|---|
| **Default rule** (intégrée) | Audite tous les agents. Génère des alertes, ne bloque rien. |
| **Custom rules** | Bloquent les actions concernées avant leur exécution et les enregistrent comme behaviors dans Advanced Hunting (table `BehaviorInfo`), pour l'investigation, les custom detections et l'automatisation. |

L'onboarding automatique au niveau du tenant des agents Copilot Studio pris en charge a commencé à se déployer en public preview le 22 novembre 2026, pour les tenants où Security for AI agents est activé. Ce qui ne suit pas, c'est le blocage que vous aviez configuré.

> La real-time protection des agents Copilot Studio est en **preview**. Vérifiez la [page Learn](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection) avant d'agir : le sujet bouge vite.
{: .prompt-warning }

## Pourquoi c'est important pour le métier

![Quatre scénarios de menace que Defender peut bloquer avant exécution](/assets/img/posts/cs-def-5-threat-scenarios.png)

**Un agent qui appelle des outils est un agent qui agit.** Les agents Copilot Studio envoient des e-mails, mettent à jour des enregistrements et appellent des API via des connecteurs, des flows et des serveurs MCP. La real-time protection est le contrôle qui arrête une action risquée *avant* qu'elle ne s'exécute.

Defender couvre aujourd'hui quatre scénarios de menace :

| Scénario | Exemple | Quand le blocage est actif |
|---|---|---|
| **Malicious content propagation** | Une URL malveillante dans une requête ou une réponse d'outil que l'agent relaierait | La requête, la réponse ou l'appel d'outil qui la porte est bloqué |
| **Secret exfiltration** | Une clé d'API ou un token que l'agent divulguerait ou enverrait à un outil | La divulgation ou l'appel d'outil est bloqué |
| **Evasion techniques** | Des instructions encodées ou obfusquées pour passer sous les contrôles | L'interaction est bloquée là où elle est détectée |
| **Unsafe email domain** | L'agent s'apprête à écrire à un domaine jugé non fiable | L'appel d'outil est bloqué avant son exécution |

**Le mode audit vous informe de l'incident. Le mode blocage l'empêche.** Pour un pilote, des alertes suffisent. Pour un agent en production avec des actions en écriture, la différence, c'est l'incident lui-même.

Mais la couverture n'est pas la même pour tous les types d'agents :

![Ce que Defender real-time protection inspecte pour chaque type d'agent](/assets/img/posts/cs-def-2-coverage.png)

| Type d'agent | Statut | Ce qui est inspecté |
|---|---|---|
| Agents Foundry | Preview | Requêtes utilisateur, réponses de l'agent, appels et réponses d'outils |
| Agent 365 tooling servers (Work IQ, custom MCP) | GA | Appels et réponses d'outils |
| **Agents Copilot Studio** | **Preview** | **Appels d'outils uniquement, et seulement pour les agents construits sur le [standard harness](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview)** |

## Côté admin : quoi faire avant mercredi

![Trois étapes admin dans deux portails avant le 23 décembre](/assets/img/posts/cs-def-6-admin-steps.png)

Les étapes, d'après [Microsoft Learn](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection) :

1. **Désactiver l'ancien onboarding** : portail Defender › Settings › Security for AI › Get started › Copilot Studio.
2. **Si Defender est votre threat detection provider** dans le Power Platform admin center (Security › Threat detection › Additional threat detection and protection for Copilot Studio agents) : pour chaque environnement ou groupe d'environnements, effacer l'endpoint link et l'Entra app ID enregistré pour Defender, puis enregistrer.
3. **Recréer et activer vos règles de blocage** : Settings › Security for AI › Policies & rules › Real-time protection › **Create rule**. Choisir le périmètre (tous les agents ou certains), les exclusions et les detection types.

Prérequis : Security for AI agents activé, avec le **Microsoft 365 connector**, et le rôle Security Administrator ou supérieur ([Learn](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai)).

Vient ensuite la vraie décision : que bloque-t-on, et pour qui ?

![Options admin A, B, C et six angles morts à vérifier](/assets/img/posts/cs-def-3-options-risks.png)

| Option | Convient à | Attention |
|---|---|---|
| **A. Bloquer pour tous les agents** | Peu d'agents, surtout en production, un SOC prêt à absorber les alertes | Testez aussi sur les agents de dev des makers, ou excluez-les volontairement |
| **B. Bloquer pour les agents en production** *(mon choix par défaut)* | La plupart des entreprises | Gardez la Default rule en audit pour le reste, et élargissez avec ce que les alertes vous apprennent |
| **C. Audit seul, assumé** | Pilotes sans actions en écriture, le temps de mesurer le volume d'alertes | Écrivez la décision, avec une date de révision |

Si vous laissez simplement passer le 23 décembre, rien ne trace que quelqu'un a décidé. Et quel que soit le choix, **vérifiez que la règle bloque vraiment** : la Default rule ne fait qu'auditer, et un toggle de statut non vérifié ressemble exactement à une protection.

## Les angles morts à vérifier, quel que soit le choix

![Six questions à trancher avant de dire que les agents sont protégés](/assets/img/posts/cs-def-7-gaps.png)

- **Des agents hors périmètre.** Seuls les agents Copilot Studio du standard harness sont couverts. Ceux construits sur les nouveaux harness ne le sont pas. Faites l'inventaire, et sachez où se trouve chacun de vos agents en production.
- **Les appels d'outils seulement.** Pour Copilot Studio, Defender n'inspecte ni le prompt de l'utilisateur ni la réponse de l'agent. Gardez Prompt Shields, la DLP et les sensitivity labels dans le dispositif. Les blocages de Prompt Shields sont aussi enregistrés comme behaviors.
- **Pas de connecteur, pas d'alertes.** Sans le Microsoft 365 connector, les alertes et incidents des agents Copilot Studio n'apparaissent pas dans le portail Defender.
- **Les exclusions exigent une identité.** Seuls les agents dotés d'un **Microsoft Entra agent ID** apparaissent dans le sélecteur d'agents de la règle.
- **Des prompts dans les alertes.** Par défaut, les extraits de prompts suspects sont joints aux alertes comme éléments de preuve. Les secrets sont masqués, mais les conversations peuvent rester sensibles. Décidez de la *prompt evidence collection* (Settings › Security for AI) avec votre équipe données personnelles.
- **Personne ne porte la règle.** D'après mon expérience récente sur des agents qui passent du pilote à la production, **la sécurité des agents a tendance à tomber entre deux chaises**. Le maker pense que c'est le travail de l'admin ; l'admin pense que Defender s'en charge. Nommez un propriétaire par règle, et testez le blocage avant la mise en production.

## Pièges

- **« Onboardé » ne veut pas dire « protégé ».** L'onboarding automatique au niveau du tenant donne de la visibilité et de l'audit. Le blocage exige toujours une custom rule activée.
- **Deux endroits à nettoyer.** L'onboarding Defender *et* les réglages du threat detection provider dans Power Platform, par environnement ou groupe d'environnements.
- **Les licences sont un sujet à part.** La sécurité des agents Copilot Studio et Foundry passe sous Microsoft Agent 365 ([guide de transition](https://learn.microsoft.com/defender-xdr/security-for-ai/transition-agent-security-to-agent-365)). Vérifiez vos droits avec votre contact Microsoft plutôt que de supposer.

## Ce qu'il faut retenir

1. **Le 23 décembre 2026, l'onboarding Defender pour Copilot Studio est retiré**, et les réglages de blocage ne migrent pas.
2. **Sans règle de blocage activée, vos agents tournent en mode audit** : des alertes, aucun blocage.
3. **Désactivez l'ancien onboarding, nettoyez les réglages du provider dans Power Platform et recréez vos règles** avant mercredi.
4. **Bloquez d'abord les agents en production.** Auditez le reste par choix, pas par défaut.
5. **Connaissez les limites** : preview, appels d'outils uniquement, standard harness uniquement, pas d'alertes sans le Microsoft 365 connector.
6. **Chaque règle de blocage a besoin d'un propriétaire et d'un test.**

Gouverner ce que les agents peuvent faire relève de la même discipline que gouverner ce qu'ils peuvent lire : voir [Power BI MCP : valeur métier et choix admin](/posts/power-bi-mcp-valeur-metier-admin/), et l'[architecture de référence Agentic BI](/posts/agentic-bi-microsoft-fabric/) pour la place de Copilot Studio dans la pile.

*Qui porte aujourd'hui les règles de blocage de vos agents : le maker, l'admin Power Platform ou le SOC ? Dites-le-moi sur [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*
