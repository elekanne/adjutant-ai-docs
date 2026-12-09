---
sidebar_position: 13
---

# Adjutant AI: inbound MCP server (agents over MCP)

**App version:** 2.8.5  ·  **Last updated:** 2026-12-08  ·  **Audience:** Splunk
admins publishing Adjutant AI's governed agents to other AI agents.

Adjutant AI exposes a small set of tools over the Model Context Protocol so an external AI
agent, or Splunk's own MCP Server, can discover and run your governed agents with a
**fire‑and‑poll** pattern: start returns a `run_id` immediately, then two fast read‑only tools
report progress and return the verdict.

> **Use Splunk's MCP Server.** On any estate that has **Splunk_MCP_Server ≥ 1.2**, that is the
> route to use, and the app registers the Adjutant tools into it automatically. It is Splunk's
> own supported surface, it is where an agent already looks for Splunk tools, and it gives you
> one endpoint, one token audience and one place to govern access instead of a second server to
> expose and maintain. The app's **standalone** endpoint is a **compatibility fallback**, for
> estates where Splunk_MCP_Server is absent or older than 1.2. It is fully supported and
> functionally equivalent; it is simply not the one to reach for first.

| Tool | Args | Does |
|---|---|---|
| `adjutantai_list_agents` | `org_bu` (e.g. `ACME/OPS`) | Lists the agents tagged **`MCPready`** (published to MCP) that are visible to that Org/BU. |
| `adjutantai_start_agent` | `org_bu`, `playbook_name` | Starts an agent run through unattended runs (called the Backend Ask Service in earlier documents); returns a `run_id` **immediately** (does not wait). If the same agent is already queued or running in that Organisation and business unit, it returns that run's `run_id` with `already_running: true` instead of starting a second run. |
| `adjutantai_list_flows` | `org_bu` | Lists the integration flows published to MCP for that Org/BU: those whose active version has an **MCP trigger**. Each with its `flow_id` and active version. |
| `adjutantai_start_flow` | `org_bu`, `flow_id`, `request_key?` | Starts a run of the flow's active version and returns a `run_id` **immediately**. While a run of that flow is going, it returns that run's `run_id` with `already_running: true`. The same `request_key` within 15 minutes returns the original run with `duplicate: true`. |
| `adjutantai_get_agent_status` | `org_bu`, `run_id` | Read‑only. Returns `queued` / `running` / `completed` / `failed` (+ `retrying`/`attempts`/`partial`). |
| `adjutantai_get_agent_results` | `org_bu`, `run_id`, `format?` | Read‑only. Returns the verdict once `completed`; `format=summary` (default) or `full`. |
| `adjutantai_flow_…` (one per flow) | `request_key?` | Starts that flow, exactly as `adjutantai_start_flow` does for it. Activating a flow with an **MCP trigger** adds its tool; see **Integration flows** below. |

Before 2.7.0 the four tools were called `adjutantai_list_playbooks`, `adjutantai_start_playbook`,
`adjutantai_get_playbook_status` and `adjutantai_get_playbook_results`. The old names are gone, with
no aliases: an upgraded instance removes them from Splunk's MCP Server on the registrar's next
pass, and the standalone endpoint answers them as an unknown tool. **Reconfigure any MCP client
that used them.** The `playbook_name` argument keeps its name; it takes the agent's name.

> The pre‑1.8.4 name `adjutantai_run_playbook` has been **removed** (it had no consumers) — use
> `adjutantai_start_agent`, which does exactly the same thing (starts asynchronously, returns
> a `run_id` immediately — it was never a "run and wait" tool). The reconciler
> **de‑registers** any lingering `run_playbook` from Splunk's MCP Server automatically on its
> next tick.

**Why start/status/results instead of one blocking run?** An agent run can take several minutes,
but MCP tool calls face multiple independent timeouts none of which you control on a customer
deployment — the Splunk MCP Server's 60‑second guardrail, the MCP client's per‑request timeout,
HTTP intermediaries (load balancers/proxies), and the orchestrating LLM's own patience. So every
Adjutant tool call completes in **seconds** and the agent polls. Raising the MCP Server guardrail
is **not required**.

Only agents whose **Published to MCP** agent mode is on (**Agents** tab → **Edit** → **Agent
modes**) are ever published to MCP. **Starting** a run requires unattended
runs to be enabled (`[agent_runner] enabled=1`) and an **admin** caller; the read‑only **status/results**
tools require only that you are authorized for the run's Org/BU (admin, a caller in the same Org/BU,
or the run's owner). A run started in one Org/BU is never readable from another. Run records expire
after `[agent_runner] queue_retention` (default 7 days); an expired `run_id` returns not‑found.

**Integration flows.** A flow is published to MCP when the version that is active has an **MCP
trigger**: draw the flow with an MCP trigger in the Integration Editor and activate it. Deactivating
the flow, or activating a version with another trigger, takes it off MCP. Listing and starting flows
needs an admin caller and the integration capability; starting also needs unattended runs. A flow
run started over MCP is written to the Org's audit log before it is queued, like **Run now**, and is
credited to the MCP caller. A `request_key` is kept per Org, business unit and caller, so another
caller's key never matches yours. Use the status and results tools with the flow's `run_id`.

**A tool per flow.** Activating a flow with an MCP trigger also adds a tool of its own,
`adjutantai_flow_` followed by twelve characters derived from the flow's Org, business unit and id. The
Integration Editor shows the name when you activate. The tool takes only an optional `request_key`: the
flow is fixed, so a client cannot point it at another flow. It is checked exactly like
`adjutantai_start_flow`, and when the MCP trigger names a **required role**, the caller needs that role
too, besides being an administrator. Deactivating the flow, or activating a version without an MCP
trigger, removes the tool.

- On this endpoint, a caller sees only the flow tools of their own Org and business unit, with the
  flow's name in the description.
- In Splunk's MCP Server, whose tool list every tenant shares, the tool's description is always
  "Adjutant AI flow (run as its owner's tenant)." and its name carries no Org, business unit or flow
  id. At most 100 flow tools are registered there; beyond that an administrator message says so, and
  the other flows can still be started with `adjutantai_start_flow`.
- Adjutant AI's own MCP client never offers or calls an `adjutantai_` tool, so an Ask connected to
  this search head's MCP server cannot start agents or flows.

> **Ships with one example.** A read‑only reference agent template, **`MCP Example: Read-only
> Health Check`**, is seeded on every install (scope `DFLT/DFLT`, `sharing=global`, all
> licence tiers, with Published to MCP on). So the moment you switch the server on,
> `adjutantai_list_agents` returns something for **any** valid Org/BU — you don't have to
> switch the mode on for one of your own first. It performs no writes; running it still needs `[agent_runner]=1`.
> The Org/BU you pass must be a **registered business unit** (`itmip_business_units`); an
> unknown value returns `Unknown Org/BU …`. `ACME/OPS` in these docs is only a placeholder:
> use one of your real Org/BUs.

---

## 1. OFF by default — the master switch

The whole surface is **disabled by default**. Turn it on in
`default/itmip_ai_workbench.conf` (or a `local/` override) and **restart splunkd**:

```ini
[mcp_server]
enabled = 1
# Register the four Adjutant tools into Splunk's own MCP Server (Splunk_MCP_Server) if it is
# installed, so they appear at the /services/mcp URL. Default 1 — LEAVE IT AT 1. This is
# the preferred surface; setting it to 0 leaves only the standalone fallback endpoint.
register_in_splunk_mcp = 1
```

That is the whole configuration. With the default `register_in_splunk_mcp = 1`, an estate
running `Splunk_MCP_Server` ≥ 1.2 gets the preferred surface with no further steps: the tools
appear at `/services/mcp` on the next reconcile tick.

When `enabled = 0` (default) both endpoints below return a clear "disabled" error and the
tools are **not** registered anywhere.

---

## 2. Two ways to reach the tools

**Prefer Splunk's MCP Server.** Use the standalone endpoint only when that is not available.

| | Splunk's MCP Server (**preferred**) | Standalone Adjutant endpoint (fallback) |
|---|---|---|
| URL | `/services/mcp` | `/services/itmip_llm/mcp_server` |
| Needs | `Splunk_MCP_Server` ≥ 1.2 installed | nothing beyond this app |
| Setup | automatic (`register_in_splunk_mcp = 1`) | none |
| Token | bearer/JWT with **`audience = mcp`** | any Splunk auth (bearer, session, basic) |
| Use it when | the estate has Splunk_MCP_Server ≥ 1.2 | it is absent, or older than 1.2 |

### A. Inside Splunk's own MCP Server (the `/services/mcp` URL) — **preferred**
When `register_in_splunk_mcp = 1` (the shipped default), the app **auto‑registers** the four Adjutant
tools as `api`‑type **custom tools** in `Splunk_MCP_Server` (via `POST /services/mcp_tools`), so
they show up at `https://<host>:8000/<locale>/splunkd/__raw/services/mcp` next to
`splunk_get_info`, `saia_*`, etc. The scripted input `bin/itmip_llm_mcp_register.py` reconciles
this on startup and every few minutes; disabling the switch (or the app) **de‑registers** them.

Nothing to configure beyond the master switch in section 1: if `Splunk_MCP_Server` is installed
and new enough, the tools appear there on the next reconcile tick.

> **⚠ Version requirement — Splunk_MCP_Server 1.2+.** Registering into Splunk's MCP Server
> only works on **Splunk_MCP_Server 1.2 or newer**, because custom‑tool **argument
> substitution** (`$org_bu$` → the caller's value) was added in 1.2. On **1.1.x** the
> placeholders pass through **literally** (verified on 1.1.3), so the tools would receive
> `"$org_bu$"` and error. To avoid registering broken tools, the app **checks the
> installed `Splunk_MCP_Server` version and only registers on ≥ 1.2**; below that it
> **de‑registers** rather than leaving broken tools in place, logs a note (in
> `index=_internal sourcetype=itmip_llm_mcp_register`) and registers nothing. Fall back to the
> **standalone endpoint** (option B) until you upgrade Splunk_MCP_Server.
>
> Note the placeholder syntax is **dollar‑delimited `$arg$`**, although the Splunk_MCP_Server
> docs show `{{arg}}`. The app's own registrations already use `$arg$`; if you register custom
> tools of your own in Splunk_MCP_Server, write their placeholders the same way. Verified
> end‑to‑end on **Splunk_MCP_Server 1.2.1** (a `tools/call` of the list tool
> with `org_bu` returns the agent list via both `:8089` and the `:8000` web port).

### B. The standalone Adjutant MCP server — fallback, works on any Splunk
Reach for this when `Splunk_MCP_Server` is **not installed** or is **older than 1.2**, or when an
MCP client cannot produce a bearer token with `audience = mcp`. A JSON‑RPC 2.0 MCP endpoint
served directly by this app:

```
POST  https://<host>:8089/services/itmip_llm/mcp_server        (splunkd management port)
      https://<host>:8000/<locale>/splunkd/__raw/services/itmip_llm/mcp_server   (via Splunk Web)
```
Speaks `initialize` / `tools/list` / `tools/call` / `ping`. Point any MCP client that can
target a plain HTTP JSON‑RPC endpoint at it. This is independent of Splunk's own MCP
Server and works regardless of its version, which is exactly why it exists.

There is also a **flat REST** companion (used by option A and handy for scripts):
`POST /services/itmip_llm/playbooks` (the path keeps its original name; it lists and runs agents) with body
`{"action":"list"|"run","org_bu":"…","playbook_name":"…"}`.

Both surfaces run the **same** governed code path and enforce the **same** gates (section 4), so
choosing one over the other changes reachability and nothing else.

---

## 3. How to authenticate

Both surfaces use **standard Splunk authentication** — there is no separate credential.
Authenticate as a Splunk **user** whose role carries the capabilities the tools need
(list needs a normal authenticated user scoped to the Org/BU; **run** needs **admin**).

### To Splunk's MCP Server (option A, preferred)
The MCP client authenticates to **Splunk's** MCP server (`/services/mcp`) with a Splunk bearer
token — but note **Splunk_MCP_Server only accepts a bearer (JWT) token whose `audience` is
`mcp`** (a session key or a token with any other audience is rejected with
`Failed to decode bearer token` / `Invalid token audience`). Create one via
Settings → Tokens (Audience = `mcp`) or `POST /services/authorization/tokens` with
`audience=mcp`.

When the tool executes, Splunk's MCP Server calls the app's `/services/itmip_llm/playbooks`
endpoint **on the caller's behalf** — the caller's identity/roles carry through, so the same
admin / Org‑BU / `MCPready` gates apply. Registering the tools needs the **`mcp_tool_admin`**
capability; the app's scripted input runs `passAuth = admin`, so no manual step is required.

### To the standalone Adjutant endpoint (option B, fallback)
- **Bearer token (recommended for MCP clients).** Create a Splunk authentication token
  (Settings → Tokens, or `POST /services/authorization/tokens`) for that user and send it:
  ```
  Authorization: Bearer <splunk_token>
  ```
- **Session/basic auth** also works (`Authorization: Splunk <sessionKey>`, or HTTP Basic for
  a quick test).

No `audience` constraint applies here, which is the one practical reason to choose this surface
on an estate that could otherwise use option A.

---

## 4. Governance (unchanged by where the tools are surfaced)

Wherever the tools appear, the app enforces, server‑side:
- **Edition:** inbound MCP needs an Enterprise or MSP license (the `mcp_inbound` capability). Below
  it, the listing, every tool call and the tool list are refused first, before any other gate, and
  the next registration pass removes the Adjutant tools from Splunk MCP Server. Nothing is changed or
  deleted: once the license includes it, the tools come back at the next pass. `initialize` and
  `ping` still answer, without the agent instructions.
- **Published-to-MCP allowlist:** only agents with the Published to MCP mode on are listable and
  runnable. The mode is stored as the tag `MCPready`, which is what the list filter checks.
- **Org/BU safeguard:** admin may target any valid Org/BU; a caller scoped to one Org/BU only its own.
- **Run gates:** `[agent_runner] enabled=1` **and** an admin caller; runs go through the
  agent runner's queue (default‑deny allowlist, write‑back contract).
- **Flows:** only flows whose active version has an MCP trigger are listable and runnable, for the
  business unit they belong to; the integration capability is required, and every start is audited
  when the Org has an audit index (see AUDITING §4).

## 5. Files
- `bin/itmip_llm_mcp_server.py` — JSON‑RPC MCP endpoint + the shared list/run/authorise logic.
- `bin/itmip_llm_playbooks.py` — flat REST companion (`/services/itmip_llm/playbooks`).
- `bin/itmip_llm_mcp_register.py` — scripted input that (de)registers the tools in
  Splunk_MCP_Server per the switch + the ≥1.2 version guard.
- `default/itmip_ai_workbench.conf` `[mcp_server]` — the master switch.
