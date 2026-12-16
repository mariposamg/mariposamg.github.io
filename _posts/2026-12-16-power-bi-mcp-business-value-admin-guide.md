---
title: "Power BI MCP Is Here: What It Brings to the Business, and What Admins Must Decide by 15 January"
date: 2026-12-16 04:00:00 +0100
categories: [Data Platform, AI]
tags: [power-bi, microsoft-fabric, mcp, semantic-model, governance, agentic-ai, fabric-iq]
description: "Power BI MCP lets AI assistants use your semantic models. What it's for, the business value, and the admin options and risks before it turns on by default."
mermaid: false
image:
  path: /assets/img/posts/pbi-mcp-1-what-it-brings.png
  alt: "Power BI MCP: MCP clients reach the semantic model through Power BI MCP servers, with five business benefits"
---

> 🇫🇷 Version française : [Power BI MCP arrive : valeur métier et choix admin](/posts/power-bi-mcp-valeur-metier-admin/)
{: .prompt-tip }


Power BI semantic models now speak **MCP**, the Model Context Protocol that AI assistants use to call external tools. In practice, GitHub Copilot, Claude, ChatGPT or your own agent can read a semantic model, write DAX against it, return an answer, and, for model authors, change the model itself.

And it's about to reach every tenant. On 4 December 2026, Microsoft announced (Message Center MC1579698) that the tenant setting **Users can use the Power BI Model Context Protocol server endpoint** will be **enabled by default** starting in early January 2027 for tenants that never configured it. Rollout should finish by mid-January, and the "act by" date is **15 January 2027**. If an admin already made a choice, Microsoft keeps it ([MC1579698](https://mc.merill.net/message/MC1579698)).

This post takes it in the order I'd present it to a leadership team: what was released, what it's for, what it brings to the business, and then the admin side: the options, and the risks behind each one.

## What Microsoft released

"Power BI MCP" is in fact a family of MCP servers. They all sit on top of the semantic model, which is the point.

| Server | Status (16 Dec 2026) | For whom | What it does |
|---|---|---|---|
| **Power BI Authoring MCP, hosted** | Preview | Model authors, BI engineers | Create and change tables, measures, relationships, calculation groups, security roles, translations, through natural language |
| **Power BI Authoring MCP, local** | GA | Same, on their own machine | Same tools, plus Power BI Desktop and PBIP/TMDL files under Git |
| **Power BI Consumption MCP endpoint** | Preview | Anyone with Build permission | Read schema and report metadata, generate and run DAX |
| **Fabric IQ MCP** | GA | Any user with access to a report or model | Read-only: find reports and models, read schema, search values, run DAX |

Sources: [Authoring MCP](https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp), [Consumption MCP](https://learn.microsoft.com/power-bi/developer/mcp/remote-mcp-server-get-started), [Fabric IQ MCP](https://learn.microsoft.com/fabric/iq/connectors/fabric-iq-mcp).

> Microsoft now points consumption scenarios to **Fabric IQ MCP** as "the primary MCP server for bringing trusted business data and context from Power BI semantic models and reports into AI clients". The older consumption endpoint remains in preview.
{: .prompt-info }

## What it's for

### For the BI team: a modeling co-pilot that works at model scale

The authoring server turns hours of repetitive modeling work into one prompt. Microsoft's own examples ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp#example-prompts)):

- *"Add descriptions to all measures, columns, and tables that explain their purpose and the logic behind the DAX in plain business terms."*
- *"Generate a French translation for my model, including tables, columns, and measures."*
- *"Analyze the naming convention of the 'Sales' table and apply the same pattern across the entire model."*
- *"Refactor measures 'Sales Amount 12M Avg' and 'Sales Amount 6M Avg' into a calculation group, and add 24M and 3M variants."*
- *"Create a Direct Lake semantic model against lakehouse 'LH_CorpData'..."*

With the local server and PBIP files under Git, every change the agent makes becomes a diff you review before merging.

### For business users: ask the model, from the assistant they already use

On the consumption side, the agent reads the model's schema, finds the right measure, writes the DAX, runs it under the user's identity, and explains the result. A request like *"Using the Sales Analytics report, show total sales by region for the latest quarter"* becomes a chain of tool calls: discover the report, read the schema, search the value "latest quarter", run the query ([Learn](https://learn.microsoft.com/fabric/iq/connectors/fabric-iq-mcp#run-an-end-to-end-data-test)).

_The cover image above shows the flow: any MCP client reaches the semantic model through the Power BI MCP servers, and queries run as the signed-in user._

## The business value

This is where the release matters beyond the developer community.

**1. The semantic model becomes the AI's source of truth.** Most "chat with your data" projects I see start by pointing an LLM at raw tables and asking it to rebuild business logic in SQL. Results drift because "revenue" gets recomputed differently every time. With MCP, the agent calls *your* measures, with *your* filters and *your* security rules. Years of investment in certified semantic models become directly usable by AI.

**2. One integration, every assistant.** Fabric IQ MCP lets you "connect any compatible MCP client without building a separate Fabric integration for each client" ([Learn](https://learn.microsoft.com/fabric/iq/connectors/fabric-iq-mcp)). No custom connector per tool, no copy of the data into a vector store.

**3. Security travels with the data.** Queries run as the signed-in user. "Connecting through MCP doesn't grant access to reports, semantic models, or data that the caller can't otherwise access", and RLS and OLS still filter the rows (same source).

**4. BI teams spend time on design, not on chores.** Documentation, naming standards, translations and refactoring are exactly the tasks that get skipped under delivery pressure. They're also the tasks that make a model readable by AI. The authoring server makes them cheap, which feeds directly into better answers on the consumption side.

**5. Faster answers for the business, without a new tool.** People ask in the assistant they already use and get numbers that match the report, because they come from the same measures.

The condition behind all five: **the model has to be ready**. On "AI for BI" projects, the first demo always works on a clean model, and the first real question hits a model built for report authors, not for readers: cryptic column names, three measures called "Revenue", no descriptions. The agent picks one and sounds confident. Hide technical columns, write business descriptions, configure [Prep data for AI](https://learn.microsoft.com/power-bi/create-reports/copilot-prepare-data-ai), and [measure answer accuracy](/posts/fabric-data-agent-evaluation-ground-truth/) on your top questions before you open it up.

## The admin angle: enable or not?

Now the part with a deadline. First, a precision that most announcements skip: **the tenant setting governs only the hosted Power BI MCP endpoints.**

![The 15 January switch governs one MCP path out of three](/assets/img/posts/pbi-mcp-2-three-paths.png)
_Three paths to the semantic model, three different controls._

| Path | Controlled by |
|---|---|
| Hosted authoring and consumption endpoints | **The tenant setting** that changes in January |
| Local authoring server | The **XMLA endpoint**. "No tenant setting blocks you from using the local server" ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp#considerations-and-limitations)) |
| Fabric IQ MCP (read-only) | **Entra user consent** for `Item.Read.All` / `Item.Execute.All`, plus the **per-model** setting "Copilot and Microsoft's MCP tools". The tenant setting "doesn't enable or disable" it ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#tenant-settings)) |

So turning the setting off doesn't remove MCP from your tenant. With that in mind, here are the three realistic options.

| Option | When it fits | Trade-off |
|---|---|---|
| **A. Let the default apply, or enable for everyone** | Mature tenant, models already certified and documented, strong RLS | Fastest adoption. No record of a deliberate choice if you just let the default apply |
| **B. Enable for a security group** (my default recommendation) | Most enterprises | Model authors and BI engineers get the authoring gains now. Widen once you have usage data from the audit log |
| **C. Disable** | Regulated data, or no capacity headroom, or no time to review before 15 Jan | Blocks only the hosted endpoints. Fabric IQ and local authoring still need their own controls |

Whichever you pick, **configure it explicitly before mid-January**. A configured setting is kept; an unconfigured one becomes Microsoft's choice.

![Admin options A, B, C and six risks to review](/assets/img/posts/pbi-mcp-3-options-risks.png)
_The three options and the risks to review whatever you choose._

## The risks, and what to do about each

| Risk | Why it's real | Mitigation |
|---|---|---|
| **Over-shared data becomes easy to find** | MCP doesn't add access, but an agent that writes DAX all day finds everything a user's Build permission already allows | Review Build permissions, RLS and OLS before rollout. Turn off "Copilot and Microsoft's MCP tools" on dev copies and unready models ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#control-ai-access-to-a-semantic-model)) |
| **Service principals bypass RLS** | "Power BI doesn't enforce RLS when you use service principal authentication" ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/remote-mcp-server-get-started#limitations-and-considerations)) | Keep **Service principals can call Fabric public APIs** away from user-facing agents. Use principals only for CI on the local server |
| **Data leaves the Microsoft 365 boundary** | Query results go to the MCP client and its LLM provider. "Don't assume that a separate MCP client inherits Microsoft 365 conversation labels or DLP enforcement" ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#sensitivity-labels-and-microsoft-purview)) | Treat the approved-client list as a data-handling decision. Restrict Entra user consent or use the admin consent workflow |
| **Unintended model changes** | Authoring agents write to models, and Microsoft warns changes "might be irreversible" | Back up first. Work in PBIP under Git. Give Write permission only to people who own the model |
| **Capacity pressure** | Agent queries count as interactive load and can't be told apart from report queries ([Learn](https://learn.microsoft.com/fabric/iq/connectors/governance#manage-capacity-utilization)) | Test query memory limit, timeout and max rows with agent-style DAX. Use surge protection on Fabric capacities |
| **Confident wrong answers** | Poorly described models lead to the wrong measure | Model readiness and an evaluation set, as above |

## Hands-on: snapshot your tenant, then watch usage

Before changing anything, record the current state. This script calls the Fabric admin API [List Tenant Settings](https://learn.microsoft.com/rest/api/fabric/admin/tenants/list-tenant-settings), finds the settings behind the three paths, and writes a dated JSON snapshot with findings. It matches on the portal title, because Microsoft doesn't document every internal `settingName`.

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
        if r.status_code == 429:  # API limit: 25 requests per minute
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

Sample output (test fixtures, not a real tenant):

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

Full script and tests: [companion repo](https://github.com/mariposamg/power-bi-mcp-governance).

After rollout, the hosted authoring server writes `ReadByPowerBIMCP` and `ModifiedByPowerBIMCP` to the Fabric audit log. Both hosted and local servers show up in Fabric workspace monitoring:

```kusto
SemanticModelLogs
| where ApplicationName startswith "MCP-PBIModeling"   // hosted: MCP-PBIModeling-Public, local: MCP-PBIModeling
| summarize Operations = count() by ApplicationName, OperationName, bin(Timestamp, 1d)
```

To try the read-only path yourself, Microsoft's documented GitHub Copilot CLI configuration for Fabric IQ MCP is below. Don't add an `Authorization` header: the client handles the Entra sign-in.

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

## Pitfalls

- **The setting name isn't stable.** Most pages say "server endpoint", the Fabric IQ governance page says "server endpoint**s** (preview)". Search the admin portal for "Model Context Protocol".
- **Some docs lag.** The Integration tenant settings page still says other MCP clients "should be configured with service principals". Newer guidance registers an Entra app with delegated sign-in for clients like Claude Desktop or ChatGPT ([Learn](https://learn.microsoft.com/power-bi/developer/mcp/remote-mcp-server-external-clients)).
- **GitHub has its own switch.** For enterprise accounts, "MCP servers in Copilot" is off by default on GitHub.com until an administrator enables it.
- **Don't register local and hosted authoring servers together.** Overlapping tools confuse routing and burn tokens.
- **Row limits differ.** Fabric IQ returns 250 rows unless asked for more; authoring DAX tools stop at 100,000.
- **Region matters.** Fabric IQ MCP needs a home region with all Fabric workloads, and isn't available in sovereign clouds.

## Takeaways

1. **Power BI MCP makes the semantic model the AI's source of truth.** That's the business case: governed measures, any assistant, no custom integration.
2. **BI teams gain the most first**: documentation, translations and refactoring at model scale.
3. **Value depends on model readiness.** Describe, hide, prepare for AI, and evaluate before opening up.
4. **Configure the tenant setting yourself before mid-January.** Scoping it to a security group is the sensible default.
5. **The setting isn't a kill switch.** Local authoring rides on XMLA; Fabric IQ MCP is governed by Entra consent and per-model AI access.
6. **The real risks are existing over-sharing, service principals and data leaving for third-party clients.** Each has a concrete mitigation.

If you're designing the full agent stack on top of these models, the [Agentic BI reference architecture on Microsoft Fabric](/posts/agentic-bi-microsoft-fabric/) shows where MCP, data agents and Copilot Studio fit together.

*How is your tenant handling it: open, scoped, or off? Tell me on [LinkedIn](https://www.linkedin.com/in/aminata-marietou-gueye/).*
