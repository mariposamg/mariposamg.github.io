---
title: "Power BI MCP arrive : ce que ça apporte au métier, et ce que les admins doivent décider avant le 15 janvier"
date: 2026-12-16 04:00:00 +0100
categories: [Data Platform, AI]
tags: [power-bi, microsoft-fabric, mcp, semantic-model, gouvernance, agentic-ai, fabric-iq, francais]
description: "Power BI MCP ouvre vos modèles sémantiques aux assistants IA. Usages, valeur métier, puis options et risques pour les admins avant l'activation par défaut."
lang: fr-FR
mermaid: false
image:
  path: /assets/img/posts/pbi-mcp-1-what-it-brings.png
  alt: "Power BI MCP : les clients MCP accèdent au modèle sémantique via les serveurs MCP Power BI, avec cinq bénéfices métier"
---

> 🇬🇧 English version: [Power BI MCP Is Here: Business Value and Admin Choices](/posts/power-bi-mcp-business-value-admin-guide/)
{: .prompt-tip }


Les modèles sémantiques Power BI parlent désormais **MCP**, le Model Context Protocol, le protocole qu'utilisent les assistants IA pour appeler des outils externes. Concrètement, GitHub Copilot, Claude, ChatGPT ou votre propre agent peuvent lire un modèle sémantique, écrire du DAX dessus, renvoyer une réponse et, pour les auteurs de modèles, modifier le modèle lui-même.

Et cela va concerner tous les tenants. Le 4 décembre 2026, Microsoft a annoncé (Message Center MC1579698) que le paramètre de tenant **Users can use the Power BI Model Context Protocol server endpoint** sera **activé par défaut** à partir de début janvier 2027 pour les tenants qui ne l'ont jamais configuré. Le déploiement doit se terminer mi-janvier, et la date limite d'action est le **15 janvier 2027**. Si un admin a déjà fait un choix, Microsoft le conserve ([MC1579698](https://mc.merill.net/message/MC1579698)).

Je le présente ici dans l'ordre que j'utiliserais devant un comité de direction : ce qui sort, à quoi ça sert, ce que ça apporte au métier, puis le côté admin : les options, et les risques derrière chacune.

## Ce que Microsoft a publié

« Power BI MCP » est en fait une famille de serveurs MCP. Tous s'appuient sur le modèle sémantique, et c'est tout l'intérêt.

| Serveur | Statut (16 déc. 2026) | Pour qui | Ce qu'il fait |
|---|---|---|---|
| **Power BI Authoring MCP, hébergé** | Preview | Auteurs de modèles, BI engineers | Créer et modifier tables, mesures, relations, groupes de calcul, rôles de sécurité, traductions, en langage naturel |
| **Power BI Authoring MCP, local** | GA | Les mêmes, sur leur poste | Mêmes outils, plus Power BI Desktop et les fichiers PBIP/TMDL sous Git |
| **Power BI Consumption MCP (endpoint)** | Preview | Toute personne avec la permission Build | Lire le schéma et les métadonnées de rapport, générer et exécuter du DAX |
| **Fabric IQ MCP** | GA | Tout utilisateur qui a accès à un rapport ou un modèle | Lecture seule : trouver rapports et modèles, lire le schéma, rechercher des valeurs, exécuter du DAX |

Sources : [Authoring MCP](https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp), [Consumption MCP](https://learn.microsoft.com/power-bi/developer/mcp/remote-mcp-server-get-started), [Fabric IQ MCP](https://learn.microsoft.com/fabric/iq/connectors/fabric-iq-mcp).

> Pour la consommation, Microsoft oriente désormais vers **Fabric IQ MCP**, présenté comme « le serveur MCP principal pour apporter aux clients IA les données métier fiables et le contexte des modèles sémantiques et rapports Power BI ». L'ancien endpoint de consommation reste en preview.
{: .prompt-info }

## À quoi ça sert

### Pour l'équipe BI : un copilote de modélisation à l'échelle du modèle

Le serveur d'authoring transforme des heures de modélisation répétitive en un seul prompt. Exemples tirés de la documentation Microsoft ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp#example-prompts)) :

- *« Ajoute des descriptions à toutes les mesures, colonnes et tables, qui expliquent leur rôle et la logique du DAX en termes métier. »*
- *« Génère une traduction française de mon modèle : tables, colonnes et mesures. »*
- *« Analyse la convention de nommage de la table 'Sales' et applique-la à tout le modèle. »*
- *« Refactorise les mesures 'Sales Amount 12M Avg' et 'Sales Amount 6M Avg' en groupe de calcul, et ajoute les variantes 24M et 3M. »*
- *« Crée un modèle sémantique Direct Lake sur le lakehouse 'LH_CorpData'... »*

Avec le serveur local et des fichiers PBIP sous Git, chaque modification de l'agent devient un diff que vous relisez avant de fusionner.

### Pour les utilisateurs métier : interroger le modèle depuis l'assistant qu'ils utilisent déjà

Côté consommation, l'agent lit le schéma du modèle, trouve la bonne mesure, écrit le DAX, l'exécute sous l'identité de l'utilisateur et explique le résultat. Une question comme *« À partir du rapport Sales Analytics, montre le total des ventes par région pour le dernier trimestre »* devient une chaîne d'appels d'outils : trouver le rapport, lire le schéma, rechercher la valeur « dernier trimestre », exécuter la requête ([Learn](https://learn.microsoft.com/fabric/iq/connectors/fabric-iq-mcp#run-an-end-to-end-data-test)).

_L'image de couverture montre le flux : n'importe quel client MCP atteint le modèle sémantique via les serveurs MCP Power BI, et les requêtes s'exécutent sous l'identité de l'utilisateur connecté._

## La valeur métier

C'est là que cette sortie dépasse la communauté des développeurs.

**1. Le modèle sémantique devient la source de vérité de l'IA.** La plupart des projets « discutez avec vos données » que je vois commencent par brancher un LLM sur des tables brutes et lui demander de reconstruire la logique métier en SQL. Les résultats divergent, parce que le « chiffre d'affaires » est recalculé différemment à chaque fois. Avec MCP, l'agent appelle *vos* mesures, avec *vos* filtres et *vos* règles de sécurité. Des années d'investissement dans des modèles sémantiques certifiés deviennent directement utilisables par l'IA.

**2. Une seule intégration, tous les assistants.** Fabric IQ MCP permet de « connecter n'importe quel client MCP compatible sans construire une intégration Fabric distincte pour chaque client » ([Learn](https://learn.microsoft.com/fabric/iq/connectors/fabric-iq-mcp)). Pas de connecteur sur mesure par outil, pas de copie des données dans un index vectoriel.

**3. La sécurité suit la donnée.** Les requêtes s'exécutent sous l'identité de l'utilisateur. Se connecter via MCP « ne donne accès à aucun rapport, modèle sémantique ou donnée auquel l'utilisateur n'a pas déjà accès », et la RLS et l'OLS continuent de filtrer les lignes (même source).

**4. Les équipes BI passent leur temps sur la conception, pas sur les corvées.** Documentation, conventions de nommage, traductions, refactoring : ce sont exactement les tâches sacrifiées sous la pression des livraisons. Ce sont aussi celles qui rendent un modèle lisible par l'IA. Le serveur d'authoring les rend peu coûteuses, ce qui améliore directement les réponses côté consommation. Pour les équipes francophones, la traduction du modèle en une commande n'est pas un détail.

**5. Des réponses plus rapides pour le métier, sans nouvel outil.** Les utilisateurs posent leur question dans l'assistant qu'ils utilisent déjà, et obtiennent des chiffres cohérents avec le rapport, parce qu'ils viennent des mêmes mesures.

La condition derrière ces cinq points : **le modèle doit être prêt**. Sur les projets « IA pour la BI », la première démo fonctionne toujours sur un modèle propre, et la première vraie question tombe sur un modèle conçu pour les auteurs de rapports, pas pour les lecteurs : noms de colonnes cryptiques, trois mesures appelées « CA », aucune description. L'agent en choisit une et répond avec assurance. Masquez les colonnes techniques, écrivez des descriptions métier, configurez [Prep data for AI](https://learn.microsoft.com/power-bi/create-reports/copilot-prepare-data-ai), et [mesurez la justesse des réponses](/posts/fabric-data-agent-evaluation-ground-truth/) sur vos questions clés avant d'ouvrir l'accès.

## Le point de vue admin : activer ou non ?

Place à la partie avec une échéance. D'abord, une précision que la plupart des annonces oublient : **le paramètre de tenant ne gouverne que les endpoints MCP Power BI hébergés.**

![L'interrupteur du 15 janvier ne gouverne qu'un chemin sur trois](/assets/img/posts/pbi-mcp-2-three-paths.png)
_Trois chemins vers le modèle sémantique, trois contrôles différents._

| Chemin | Contrôlé par |
|---|---|
| Endpoints hébergés (authoring et consommation) | **Le paramètre de tenant** qui change en janvier |
| Serveur d'authoring local | L'**endpoint XMLA**. « Aucun paramètre de tenant ne vous empêche d'utiliser le serveur local » ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp#considerations-and-limitations)) |
| Fabric IQ MCP (lecture seule) | Le **consentement utilisateur Entra** pour `Item.Read.All` / `Item.Execute.All`, plus le paramètre **par modèle** « Copilot and Microsoft's MCP tools ». Le paramètre de tenant « ne l'active ni ne le désactive » ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#tenant-settings)) |

Désactiver le paramètre ne retire donc pas MCP de votre tenant. Dans ce cadre, voici les trois options réalistes.

| Option | Quand elle convient | Compromis |
|---|---|---|
| **A. Laisser le défaut s'appliquer, ou activer pour tous** | Tenant mature, modèles certifiés et documentés, RLS solide | Adoption la plus rapide. Aucune trace d'un choix délibéré si vous laissez simplement le défaut s'appliquer |
| **B. Activer pour un groupe de sécurité** (ma recommandation par défaut) | La plupart des entreprises | Auteurs de modèles et BI engineers profitent tout de suite de l'authoring. On élargit avec les données d'usage du journal d'audit |
| **C. Désactiver** | Données réglementées, pas de marge de capacité, ou pas le temps d'analyser avant le 15 janvier | Ne bloque que les endpoints hébergés. Fabric IQ et l'authoring local gardent leurs propres contrôles |

Quel que soit votre choix, **configurez le paramètre explicitement avant mi-janvier**. Un paramètre configuré est conservé ; un paramètre non configuré devient le choix de Microsoft.

![Options admin A, B, C et six risques à examiner](/assets/img/posts/pbi-mcp-3-options-risks.png)
_Les trois options, et les risques à examiner quel que soit votre choix._

## Les risques, et que faire pour chacun

| Risque | Pourquoi il est réel | Réponse |
|---|---|---|
| **Des données sur-partagées deviennent faciles à trouver** | MCP n'ajoute pas d'accès, mais un agent qui écrit du DAX toute la journée trouve tout ce que la permission Build autorise déjà | Revoir les permissions Build, la RLS et l'OLS avant le déploiement. Désactiver « Copilot and Microsoft's MCP tools » sur les copies de dev et les modèles pas prêts ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#control-ai-access-to-a-semantic-model)) |
| **Les principaux de service contournent la RLS** | « Power BI n'applique pas la RLS avec une authentification par principal de service » ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/remote-mcp-server-get-started#limitations-and-considerations)) | Tenir **Service principals can call Fabric public APIs** à l'écart des agents exposés aux utilisateurs. Réserver les principaux de service à la CI sur le serveur local |
| **Les données sortent du périmètre Microsoft 365** | Les résultats partent vers le client MCP et son fournisseur de LLM. Microsoft prévient : ne supposez pas qu'un client MCP tiers hérite des étiquettes de confidentialité ou de la DLP de Microsoft 365 ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#sensitivity-labels-and-microsoft-purview)) | Traiter la liste des clients autorisés comme une décision de traitement des données. Restreindre le consentement utilisateur Entra ou passer par le workflow de consentement admin |
| **Modifications non voulues du modèle** | Les agents d'authoring écrivent dans les modèles, et Microsoft avertit que les changements « peuvent être irréversibles » | Sauvegarder d'abord. Travailler en PBIP sous Git. Réserver la permission Write aux propriétaires du modèle |
| **Pression sur la capacité** | Les requêtes des agents comptent comme charge interactive et ne se distinguent pas des requêtes de rapport ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#manage-capacity-utilization)) | Tester limite mémoire, timeout et nombre max de lignes avec du DAX type agent. Activer la surge protection sur les capacités Fabric |
| **Des réponses fausses mais assurées** | Un modèle mal décrit mène à la mauvaise mesure | Préparation du modèle et jeu d'évaluation, comme ci-dessus |

## En pratique : photographier son tenant, puis suivre l'usage

Avant de changer quoi que ce soit, enregistrez l'état actuel. Ce script appelle l'API d'admin Fabric [List Tenant Settings](https://learn.microsoft.com/rest/api/fabric/admin/tenants/list-tenant-settings), retrouve les paramètres derrière les trois chemins et écrit un instantané JSON daté avec des constats. Il compare sur le titre affiché dans le portail, car Microsoft ne documente pas tous les `settingName` internes.

```python
WATCHED = {
    "mcp_endpoint": "model context protocol server endpoint",
    "sp_public_apis": "service principals can call fabric public apis",
    "xmla": "allow xmla endpoints",
    "copilot_aoai": "users can use copilot and other features powered by azure openai",
    "execute_queries_api": "semantic model execute queries rest api",
}

def fetch_settings(token, session=None):
    s = session or requests.Session()
    headers = {"Authorization": f"Bearer {token}"}
    url, out = API, []
    while url:
        r = s.get(url, headers=headers, timeout=30)
        if r.status_code == 429:  # limite de l'API : 25 requêtes par minute
            time.sleep(int(r.headers.get("Retry-After", "10")))
            continue
        r.raise_for_status()
        body = r.json()
        out.extend(body.get("value", []))
        url = body.get("continuationUri")
    return out
```

```bash
export FABRIC_TOKEN=$(az account get-access-token \
  --resource https://api.fabric.microsoft.com --query accessToken -o tsv)
python pbi_mcp_audit.py --out mcp-settings-$(date +%F).json
```

Exemple de sortie (données de test, pas un vrai tenant ; le script produit ses constats en anglais) :

```text
mcp_endpoint         Enabled for the entire organization
sp_public_apis       Enabled for SP-Automation
xmla                 Enabled for the entire organization
copilot_aoai         (not found)
execute_queries_api  (not found)

Findings:
 - Hosted Power BI MCP endpoints are open to the whole tenant. Decide whether that is intended before 15 Jan 2027, or scope it to a security group.
 - Service principals can reach the MCP endpoint. RLS is not enforced for service principal queries: review which apps hold Build permission on RLS-protected models.
 - XMLA endpoints are enabled: the local Power BI Authoring MCP server works whatever the MCP tenant setting says.
 - Fabric IQ MCP (read-only, GA) is not controlled by the MCP tenant setting. ...
```

Script complet et tests : [dépôt compagnon](https://github.com/mariposamg/power-bi-mcp-governance).

Après le déploiement, le serveur d'authoring hébergé écrit `ReadByPowerBIMCP` et `ModifiedByPowerBIMCP` dans le journal d'audit Fabric. Les serveurs hébergé et local apparaissent tous deux dans le workspace monitoring Fabric :

```kusto
SemanticModelLogs
| where ApplicationName startswith "MCP-PBIModeling"   // hébergé : MCP-PBIModeling-Public, local : MCP-PBIModeling
| summarize Operations = count() by ApplicationName, OperationName, bin(Timestamp, 1d)
```

Pour tester vous-même le chemin en lecture seule, voici la configuration GitHub Copilot CLI documentée par Microsoft pour Fabric IQ MCP. N'ajoutez pas d'en-tête `Authorization` : le client gère la connexion Entra.

```json
{
  "mcpServers": {
    "FabricIQ": {
      "type": "http",
      "url": "https://fabriciq.svc.cloud.microsoft/v1/mcp/fabriciq",
      "tools": ["*"]
    }
  }
}
```

## Pièges

- **Le nom du paramètre n'est pas stable.** La plupart des pages disent « server endpoint », la page de gouvernance Fabric IQ dit « server endpoint**s** (preview) ». Cherchez « Model Context Protocol » dans le portail d'admin.
- **Une partie de la doc est en retard.** La page des paramètres d'intégration indique encore que les autres clients MCP « doivent être configurés avec des principaux de service ». La documentation plus récente enregistre une application Entra avec connexion déléguée pour des clients comme Claude Desktop ou ChatGPT ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/remote-mcp-server-external-clients)).
- **GitHub a son propre interrupteur.** Pour les comptes entreprise, l'option « MCP servers in Copilot » est désactivée par défaut sur GitHub.com tant qu'un administrateur ne l'active pas.
- **N'enregistrez pas les serveurs d'authoring local et hébergé en même temps.** Les outils en double brouillent le routage et consomment des tokens.
- **Les limites de lignes diffèrent.** Fabric IQ renvoie 250 lignes sauf demande explicite ; les outils DAX d'authoring s'arrêtent à 100 000.
- **La région compte.** Fabric IQ MCP exige une région d'origine qui propose toutes les charges de travail Fabric, et n'est pas disponible dans les clouds souverains.

## À retenir

1. **Power BI MCP fait du modèle sémantique la source de vérité de l'IA.** C'est l'argument métier : des mesures gouvernées, n'importe quel assistant, aucune intégration sur mesure.
2. **Les équipes BI en profitent en premier** : documentation, traductions et refactoring à l'échelle du modèle.
3. **La valeur dépend de la préparation du modèle.** Décrire, masquer, préparer pour l'IA, et évaluer avant d'ouvrir.
4. **Configurez vous-même le paramètre de tenant avant mi-janvier.** Le limiter à un groupe de sécurité est le choix raisonnable par défaut.
5. **Ce paramètre n'est pas un interrupteur général.** L'authoring local passe par XMLA ; Fabric IQ MCP est gouverné par le consentement Entra et l'accès IA par modèle.
6. **Les vrais risques sont le sur-partage existant, les principaux de service et les données qui partent vers des clients tiers.** Chacun a une réponse concrète.

Si vous concevez toute la chaîne d'agents au-dessus de ces modèles, l'[architecture de référence Agentic BI sur Microsoft Fabric](/posts/agentic-bi-microsoft-fabric/) (en anglais) montre où se placent MCP, les agents de données et Copilot Studio.

*Et votre tenant, ouvert, limité ou désactivé ? Dites-le-moi sur [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*
