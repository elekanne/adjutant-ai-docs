---
sidebar_position: 11
---

# Extending Adjutant AI — MCP servers and custom tools

**App version:** 2.8.4
**Last updated:** 2026-12-03
**Audience:** Splunk administrators connecting Adjutant AI to systems outside
Splunk, or exposing Adjutant AI's governed agents to other AI agents.

Out of the box the assistant can reach Splunk and the tools this app ships with.
This manual covers the three ways to widen that reach — and, just as importantly,
which of the three to choose.

---

## Contents

1. [Three ways to extend, and when to use each](#1-three-ways-to-extend-and-when-to-use-each)
2. [Connecting to an MCP server](#2-connecting-to-an-mcp-server)
3. [Choosing which tools to import](#3-choosing-which-tools-to-import)
4. [Keeping imported tools honest](#4-keeping-imported-tools-honest)
5. [Credentials](#5-credentials)
6. [Reaching a server the search head cannot](#6-reaching-a-server-the-search-head-cannot)
7. [Custom HTTP tools](#7-custom-http-tools)
8. [Publishing your agents over MCP](#8-publishing-your-agents-over-mcp)
9. [What a tool call leaves behind](#9-what-a-tool-call-leaves-behind)
10. [Limits](#10-limits)

---

## 1. Three ways to extend, and when to use each

They sound similar and solve different problems.

| | What it is | Reach for it when |
|---|---|---|
| **MCP client** (§2) | Adjutant connects **out** to a Model Context Protocol server someone else runs, and imports its tools | The system you want already has an MCP server — Confluence, GitHub, a vendor's, or one your platform team runs |
| **Custom HTTP tool** (§7) | You describe one REST call, and the assistant can make it | There is no MCP server, just an API. One endpoint, one job |
| **MCP server** (§8) | Adjutant publishes **your agents** so other AI agents can run them | Another agent, or Splunk's own MCP Server, should be able to run your investigations |

The first two bring capability **in**. The third sends it **out**. They are
independent; most estates use one or two, and nothing breaks if you use all three.

> Everything here is **administrator-only** and **off until you configure it**.
> No connection is made, and no tool is offered to the model, until you say so.

### Licensing

MCP servers and custom HTTP tools both need an **Enterprise** licence. Below
that, the sections still appear in the **Tools** tab with an upgrade note, and
nothing activates.

---

## 2. Connecting to an MCP server

**Tools → MCP servers → + Register MCP server.** The editor has four tabs (**General**, **Authentication**,
**Network**, **Tools**) and is left only through **Cancel** or **Register** (**Save changes** when editing): a
click beside it or Escape does nothing. A missing name or endpoint marks **General** with **has errors** and keeps
**Register** disabled.

### What you will need

| Field | Meaning |
|---|---|
| **Name** | Yours to choose. Use one that is unique within the Org: it is how the server is named in lists, warnings and the audit trail. The short name below is the one Adjutant holds unique. |
| **Short** | 1–8 characters. Becomes the prefix on every imported tool name, so two servers offering `search_pages` do not collide. From 2.8.0 it is unique within the Org: a duplicate is refused. |
| **Transport** | **Streamable HTTP** (current) or **HTTP + SSE** (legacy). Both work — Streamable HTTP is a superset, so one code path serves them and a server that replies with either single JSON or an event stream is handled. Pick what the server documents; if in doubt, leave it on Streamable HTTP. |
| **Endpoint URL** | The server's address. |
| **Org / BU** | Who may use it. Imported tools can be narrowed further, never widened beyond this. |
| **Credential** | See §5. |

**Network transports only.** A server that offers nothing but stdio is out of
scope — the search head does not spawn long-lived child processes for this. If
that is all you have, put a small HTTP adapter in front of it.

**Addresses (2.8.0).** Every request is checked before it is sent. A private
address is allowed; a link-local or cloud metadata address is always refused;
a loopback address (127.0.0.1, ::1, localhost) only with **Allow loopback**
ticked on the **Network** tab, which a Splunk MCP Server on the same search head
needs. A redirect is followed only to the same host, and never from https to
http. The detail is in [the tool catalogue](./tool-catalogue.md#mcp-server-addresses-280).

### The connection test

**Test connection + list tools**, on the editor's **Tools** tab, runs a real handshake and asks the server for
its tool list, using the credential and proxy you configured, saved or not. The result appears inline; tick the
tools to import and **Save** imports them. Changing the endpoint, transport, authentication or network after a
test clears the result and the ticks, so tools are only ever imported from the server you tested. A failure tells
you which step failed — reaching the host, the TLS handshake, authentication, or
the tool listing — so you are not guessing between a firewall and a bad token.

---

## 3. Choosing which tools to import

The test leaves you looking at everything the server advertises, each with a
checkbox. **Nothing is imported until you tick it.**

That is deliberate. An MCP server can advertise dozens of tools. Every one you
import is described to the model on every turn, which costs tokens and dilutes
its attention. Import the three you need, not the forty on offer.

Imported MCP tools run when the assistant calls them, without asking you first for each call. Import
only tools you are happy for the assistant to run.

From 2.8.0 the list says so beside each tool that may change data: **destructive** when the server
marks it destructive, **not marked read-only** when the server does not say it is read-only. The
warning never stops an import; it is there so you decide with it in view.

For each tool you keep:

| Setting | What it does |
|---|---|
| **Exposed name** | What the model sees. Prefilled as `<short>_<upstream name>`. Editable, but unique wherever its Org and BU overlap another tool's (a BU of `*` overlaps every BU): a duplicate is refused. Tools that shared a name before 2.8.0 keep working and are flagged **duplicate name** until one is renamed. |
| **Description addendum** | Your text, appended to the server's own description when the model reads it. Use it to say when *your* people should reach for this tool. |
| **Short description** | For you, in the admin table. The model never sees it. |
| **Category** | Groups the tool in the Tools tab. Grouping only — it changes nothing about behaviour. |
| **Tags** | Free-form, for filtering a long list. No functional role. |
| **Org / BU** | Narrower than the server's scope, or equal to it. |

### Trying one before you trust it

Expand any imported tool and use **Run**. It calls the real server with the
stored credential and shows you the raw response. That is how you confirm a tool
does what its description claims, before the assistant starts calling it on
someone's behalf.

---

## 4. Keeping imported tools honest

An upstream server can change under you. Adjutant checks in two ways: when you press
**Refresh** on a server in **Tools → MCP servers**, and, from 2.8.0, once a day by itself.
Only a tool list the server returned successfully counts; a server that fails or cannot be
reached changes nothing.

| What changed | What happens |
|---|---|
| A tool's description or input schema | Flagged with a **drift** badge. **The change is not applied silently**: the model keeps seeing the description and schema you imported. To take the new version, un-import the tool and import it again (see the next row); re-enter your addendum, category and tags afterwards. |
| A tool disappeared upstream | **Refresh** disables it at once and marks it *removed upstream*, because you are looking at the result. The daily check is slower to act: a tool missing from one daily list is marked **missing upstream** and stays enabled; missing from the next day's list too, it is disabled. If it comes back it is enabled again, with a system message; a tool you disabled yourself stays disabled. Past audit records stay valid. |
| A new tool appeared | Not imported. To add it, **Edit** the server, press **Test connection + list tools**, tick the new tool and save. |

Agent templates whose allowed tools include a missing, removed or disabled tool are listed on
the **Tools** tab and in one system message. `[mcp] daily_refresh = 0` in
`itmip_ai_workbench.conf` turns the daily check off.

Your edits survive all of this. The addendum, category, tags, exposed name and
visibility are yours and are never overwritten by a refresh.

**Unreachable servers drop out quietly.** If a server is down, its tools are
simply not offered to the model that turn — no error in the middle of somebody's
question. A degraded server still offers its tools and logs a warning.

---

## 5. Credentials

Two models for MCP servers, chosen per server.

| Model | The server sees | Use it when |
|---|---|---|
| **Global** | One identity, for everybody | The upstream system does its own authorisation, or every user should look the same to it |
| **Per tenant** | One identity per Org/BU | Different business units must not read each other's data upstream |

With per-tenant credentials, an Org/BU that has no credential stored simply does not see those
tools. They are dropped before the model is told about them, rather than failing
mid-answer.

**How the credential is sent** is yours to specify — an auth header template such
as `Bearer {token}` puts the stored secret where the server expects it.

### Headers (2.8.0)

- **Auth header name** is the header the credential goes in. Most servers use
  `Authorization`; some take a token in a header of their own, such as `X-API-Key`.
- **Static headers** are sent on every request: an instance URL, a read-only switch.
  Their values are kept in Splunk's credential store, never in the KV Store; the editor
  shows each stored header by name, with **Remove**, and never shows a value again. Type
  a header with its value to add it or to replace its value.
- `Authorization`, `Cookie`, `Host`, `Proxy-Authorization` and the credential's own
  header cannot be static headers, and a credential typed into any static header is
  refused: put it in the credential field.
- Where an operator creates the secrets (`[stateless] secrets_write = operator`), the
  save keeps the header names only and lists the secrets the operator must create; the
  server's calls fail until they exist.

### OAuth-protected servers

For servers that require OAuth 2.1 rather than a static token, Adjutant acts as a
confidential OAuth client: it runs the PKCE authorisation-code exchange itself,
stores and refreshes tokens encrypted, and resolves a valid bearer token at call
time. The browser is used only for the human login and consent step. See
[the MCP OAuth guide](./mcp-oauth.md).

### Setting credentials without leaving the UI

Credentials for MCP servers and ServiceNow connections are set in the Tools tab.
Rotating one does not mean a trip to the backend.

---

## 6. Reaching a server the search head cannot

Search heads in real datacentres rarely have open egress. Each MCP server
connection can therefore carry its own:

- **Proxy** — an outbound HTTP proxy, with optional proxy credentials, used for
  this server only.
- **Private CA** — a PEM certificate, if the server presents one your search head
  would otherwise reject.
- **Customer authorisation hook** — for estates where an IAM gateway mints
  short-lived headers per call. The hook is told it is being asked for an MCP
  target, so it can behave differently from an LLM call. From 2.8.0 the server
  can name a **Hook credential ref**, a secret the platform reads and hands to the
  hook, and a hook that returns an expiry has its headers cached until shortly
  before they expire. See
  [the customer authorisation hook guide](../security/customer-authorisation-hook.md).

---

## 7. Custom HTTP tools

**Tools → Custom tools.** When the system you want has an API but no MCP server,
describe the call and the assistant can make it.

You provide the method and URL, a JSON Schema for the arguments the model may
supply, how to authenticate, and how to shape the response. The credential models
are the same idea as §5, with one more option:

| Model | Identity used |
|---|---|
| **Global** | One, for everybody |
| **Per tenant** | One per Org/BU |
| **Per user** | The calling user's own |

> **Per-user tools are not finished.** The configuration saves and loads
> correctly, but a call returns `no_user_credential` because the interactive
> sign-in that would obtain each user's token has not shipped. Use global or
> per-tenant for anything you need working today.

Two things worth knowing before you write one:

- **Response shaping matters.** A tool that returns a 2 MB JSON document will
  swamp the model. Cap the size and trim to the fields that answer the question.
- **Redact what should not travel.** Named fields can be stripped from the
  response before the model ever sees them.

The full authoring guide (schema, worked examples, testing, attaching a tool to
an agent) is [the custom-tools guide](./custom-tools-authoring.md).

---

## 8. Publishing your agents over MCP

The other direction. Another AI agent discovers your governed agents and runs
them, without being given the keys to Splunk.

**Six tools are exposed, plus one for each flow published to MCP, and no more:**

| Tool | Does |
|---|---|
| `adjutantai_list_agents` | Lists the agents published to MCP for one Org/BU |
| `adjutantai_start_agent` | Starts an agent run, returns a run id immediately; if the agent is already running, returns that run's id |
| `adjutantai_list_flows` | Lists the integration flows published to MCP for one Org/BU |
| `adjutantai_start_flow` | Starts a flow run, returns a run id immediately; if the flow is already running, returns that run's id |
| `adjutantai_get_agent_status` | `queued` / `running` / `completed` / `failed` |
| `adjutantai_get_agent_results` | The verdict, once finished |
| `adjutantai_flow_…` | One per flow published to MCP: starts that flow (see below) |

Before 2.7.0 the tools were called `adjutantai_*_playbook*`. The old names no longer
work and are removed from Splunk's MCP Server on upgrade, so reconfigure any MCP client
that used them.

Start-then-poll rather than one long call, so every request finishes well inside
the timeouts an MCP client expects.

### Making an agent available

An agent is published to MCP **only** when its **Published to MCP** agent mode is on:
**Agents** tab → **Edit** → **Agent modes**. Switching on an agent mode is what makes an
agent template an agent. Nothing else is exposed, however many agents you have.

Two more things must be true before a run will start:

1. **`[mcp_server] enabled = 1`** in `local/itmip_ai_workbench.conf`. It ships
   off, and changing it needs a Splunk restart.
2. **Unattended runs (called the Backend Ask Service in earlier documents) are enabled**, because an MCP run goes through the
   same governed, bounded, default-deny queue as an alert-triggered one. An MCP
   caller gets no more privilege than an alert does.

Listing an agent needs an authorised user for that Org/BU. **Starting one needs
an administrator.**

### Making an integration flow available

An integration flow is published to MCP when its **active** version has an **MCP trigger**.
Draw the trigger in the Integration Editor and activate that version. Listing and starting
flows needs an administrator and the integration capability. Each start is written to the
audit log before it is queued, as **Run now** is.

Activating such a flow also adds a tool for it alone, `adjutantai_flow_` and twelve characters; the
Integration Editor names it when you activate. It starts only that flow, with the same checks as
`adjutantai_start_flow`, plus the MCP trigger's required role when it names one. Deactivating the flow
removes the tool. In Splunk's MCP Server, which every tenant shares, these tools carry a neutral
description and no Org, business unit or flow name.

### Where the tools appear

**Prefer Splunk's own MCP Server.** If `Splunk_MCP_Server` 1.2 or newer is
installed, Adjutant registers the six tools, and one per flow published to MCP, into it automatically, and they
appear at `/services/mcp` alongside Splunk's own. One endpoint, one token
audience, one place to govern access.

When Splunk's MCP Server does not take a tool, the **Published to MCP** card on an
agent's **Agent modes** tab says which one and why: a tool it would not enable
because another enabled tool's description is too similar (with that tool's
name), or a tool it could not enable or remove (with the HTTP status). The card
reads the registration's latest result from the last 15 minutes, and says so when
it cannot read it or finds none.

The app's standalone endpoint at `/services/itmip_llm/mcp_server` is a fully
supported fallback for estates where Splunk's MCP Server is absent or older than
1.2 — it is simply not the one to reach for first.

Both use ordinary Splunk authentication; there is no second credential to manage.
Note that Splunk's MCP Server accepts only a bearer token whose **audience is
`mcp`** — a session key will be rejected.

Detail, including the version check and what happens below 1.2, is in
[the MCP server guide](./mcp-server.md).

---

## 9. What a tool call leaves behind

Every call is recorded, whether it came from a built-in tool, a custom HTTP tool
or an MCP server. The record says which kind it was, and for MCP calls, which
server and which upstream tool name. Records survive a tool being renamed or
removed, because they point at the tool's identity rather than its label.

---

## 10. Limits

Worth knowing before you design around them.

- **No stdio MCP servers.** Network transports only.
- **No per-user identity to an MCP server.** A server connection is global or
  per-tenant. Where per-user identity genuinely matters, a custom HTTP tool is
  the better shape — or run one MCP server per user pool, which is per-tenant by
  another name.
- **Per-user credentials on custom tools do not complete a call** (§7).
- **Category does not route anything.** It groups the admin view. It does not
  influence which tools the model is offered.
- **At most 4 requests at a time to one server** from each search-head process,
  from 2.8.0; a server that keeps failing is paused briefly. See
  [the tool catalogue](./tool-catalogue.md#mcp-server-load-280).
- **Only agents with the Published to MCP mode on are reachable** over MCP, and only an administrator
  can start one.

---

## Related documents

- [the custom-tools guide](./custom-tools-authoring.md) — authoring a custom HTTP tool in full
- [the MCP server guide](./mcp-server.md): publishing agents, both surfaces
- [the MCP OAuth guide](./mcp-oauth.md) — OAuth-protected MCP servers
- [the tool catalogue](./tool-catalogue.md) — the built-in tools and per-Org enablement
- [the customer authorisation hook guide](../security/customer-authorisation-hook.md) — IAM-gated targets
