---
sidebar_position: 3
---

# Troubleshooting — Adjutant AI

**App version:** 2.8.5
**Last updated:** 2026-12-08
**Audience:** Splunk administrators when something doesn't behave the
way [USER_MANUAL.md](../user/user-manual.md) /
[ADMIN_MANUAL.md](./admin-manual.md) /
[installation_instructions.md](./installation.md)
describes.

> **About this app: read first.** Adjutant AI is a *host shell*: a
> single-page React app with **no use cases of its own**. Everything it
> offers (which agent templates appear, which LLMs are reachable, which
> tools the LLM may call, where saved searches, dashboards and alerts
> land) is derived from **(a) the Splunk app the user opened it from**
> and **(b) the Splunk roles that user holds**. End users should reach
> the assistant from within Search, ITSI, Enterprise Security or your
> own apps through a nav-menu entry, not from the
> `itmip_ai_splunk_assistent_app` tile directly. See
> [installation_instructions.md](./installation.md) for the
> deployment model.

This guide is organised symptom → cause → fix. Read the section that
matches what you see; you generally don't need the rest. For anything
about an LLM connection, start with the setup wizard (section 3): it
tells you what failed and who can fix it.

## Contents

- [1. Install and first boot](#1-install-and-first-boot)
- [2. Browser and Splunk Web](#2-browser-and-splunk-web)
- [3. LLM configuration and calls](#3-llm-configuration-and-calls)
- [4. Tools: built-in, custom HTTP and MCP](#4-tools-built-in-custom-http-and-mcp)
- [5. ServiceNow](#5-servicenow)
- [6. Customer authorisation hook](#6-customer-authorisation-hook)
- [7. Agents and skills](#7-agents-and-skills)
- [8. End-user authoring](#8-end-user-authoring)
- [9. CDTSM agent templates (AI Toolkit)](#9-cdtsm-agent-templates-ai-toolkit)
- [10. Fraud capability](#10-fraud-capability)
- [11. KV Store](#11-kv-store)
- [12. KV Store backup and restore](#12-kv-store-backup-and-restore)
- [13. Licensing and expiry alerts](#13-licensing-and-expiry-alerts)
- [14. Audit logging](#14-audit-logging)
- [15. Capability gates](#15-capability-gates)
- [16. Search Head Cluster](#16-search-head-cluster)
- [17. Dashboards](#17-dashboards)
- [18. General Splunk gotchas](#18-general-splunk-gotchas)
- [19. Where the logs live](#19-where-the-logs-live)

---

## 1. Install and first boot

### Symptom: `404 Not Found` on every `/services/itmip_llm/*` endpoint

**Cause:** The app's REST handlers are registered by splunkd from
`restmap.conf` and exposed to Splunk Web by `web.conf`. They are picked
up when splunkd starts.

**Fix:** Do a full restart, not `splunk restart splunkweb`:

```bash
$SPLUNK_HOME/bin/splunk restart
```

Then check both layers:

```bash
$SPLUNK_HOME/bin/splunk btool restmap list script:itmip_llm_setup
$SPLUNK_HOME/bin/splunk btool web list expose:itmip_llm_setup
```

Both should list the endpoint.

### Symptom: after `splunk restart`, `splunk status` says splunkd is not running

**Fix:** Start it, then confirm:

```bash
$SPLUNK_HOME/bin/splunk start
$SPLUNK_HOME/bin/splunk status
```

In scripts, check `splunk status` after a restart rather than relying on
the restart command's exit code.

### Symptom: the Console says "No active agents. Open the Agents tab to add one."

**Cause:** For an admin, the agent template collection
(`itmip_ai_use_cases`) is still empty: seeding has not run yet, or
failed. For a non-admin, no template is visible to their Org/BU (see
[section 7](#7-agents-and-skills)).

Seeding runs from the app's startup-seed scripted input, every 5 minutes
from splunkd start, and logs what it did to
`index=_internal sourcetype=itmip:llm:seed`. An admin opening the app
also adds any shipped template that is missing, and brings up to date every shipped
template and skill that nobody edited.

**Fix:**

1. Look at the seed events:
   `index=_internal sourcetype=itmip:llm:seed | head 5`.
2. To seed immediately instead of waiting for the next tick:

   ```bash
   curl -k -u admin:<pw> -X POST \
     https://localhost:8089/services/itmip_llm/setup
   ```

   This seeds only an **empty** collection; it never overwrites rows.
3. Verify (admin only):

   ```spl
   | rest splunk_server=local /services/itmip_llm/admin_lookup collection=itmip_ai_use_cases
   | stats count
   ```

### Symptom: a user sees a greyed-out app: "Adjutant AI is not available for you"

**Cause:** Intended behaviour. The non-admin user opened the app from a
Splunk app the assistant is wired into, but the combination of
*calling app + their roles* matches no Organisation configured on the
**Orgs & BUs** tab. Every tab is greyed and the message from
`[ui] unassigned_message` in `itmip_ai_workbench.conf` is shown; the
server refuses their calls with HTTP 403 (`tenant_unassigned`). Users
without a tenant scope must not see or run agents or tools.

**Fix (admin):**

1. Note the **Detected app**, **User** and **Roles** shown on the
   user's screen.
2. On **Orgs & BUs**, edit the relevant Organisation: add that Splunk
   app's folder name to **App patterns** (`*` catches every app,
   `itmip_*` every app starting with `itmip_`; an exact name is the
   tightest) and/or add a role the user holds to **Role patterns**.
   Role patterns match every role the user holds, including a role they get through another role (a custom role that imports `power` matches a pattern that names `power`).
3. A user needs **both** a matching app pattern **and** a matching
   role pattern to resolve into the Org.
4. Have the user reload the browser.

**Customising the message:** in `local/itmip_ai_workbench.conf`:

```ini
[ui]
unassigned_message = Adjutant AI is restricted in this Splunk environment. Email splunk-ops@example.com with your Splunk username and the app you were trying to use.
```

Restart Splunk for the new text to load everywhere.

### Symptom: "Adjutant AI could not read your Organisation settings"

**Cause:** The app asks the server which Organisation and Business Unit
the user is in (`/services/itmip_llm/tenant`), and it did not answer.
This is not the unassigned state above: nothing is known about the
user's access, so every tab is locked until it answers. The **Reason**
line names what failed. *HTTP 404* right after Adjutant AI was
installed or upgraded means Splunk has not been restarted since; a
*503* means the server could not read the Organisation or Business
Unit collections, or the user's own roles.

**Fix (admin):**

1. After an install or upgrade, restart Splunk.
2. Otherwise check that the KV Store is running
   (`| rest /services/kvstore/status`) and look for errors from
   `itmip_llm_tenant` in `index=_internal sourcetype=splunkd`.
3. Have the user reload the browser.

### Symptom: a connection editor offers only the Default Organisation

**Cause:** Known limitation. A user who is not an administrator but
holds `adjutant_edit_connections` can edit AI connections in
**Settings**. The Organisation and Business Unit list in that editor is
read with the user's own session. Roles that may not read the
Organisation and Business Unit collections (the `user` role, for one) get
no rows there, and the editor then offers only *DFLT / Default*.

**Fix (admin):** set a connection's Organisations and Business Units as
an administrator.

---

## 2. Browser and Splunk Web

### Symptom: UI shows old behaviour after an upgrade: old icons, old text, missing tabs

**Cause:** The browser, or a caching proxy between the browser and
Splunk Web, still serves the previous UI files.

**Fix:** Hard reload, **Cmd+Shift+R** (macOS) / **Ctrl+Shift+R**
(Windows/Linux), after any upgrade. If your network has an intermediate
proxy that caches static assets, flush it too.

### Symptom: the Console shows "Error: Failed to fetch"

**Cause:** Splunk Web is up but splunkd is down, or the Splunk Web to
splunkd proxy path (`/splunkd/__raw/services/itmip_llm/*`) is rejected.

**Fix:**

1. `splunk status`: splunkd should be running.
2. Call the endpoint with curl directly on splunkd's management port
   (8089). If that works, the Splunk Web to splunkd proxy is the issue;
   a full `splunk restart` usually resolves it.
3. If splunkd is up and the call still fails, check
   `splunkd_access.log` for the actual REST status: 401 means the
   session was lost, 5xx means the handler failed (see
   [section 19](#19-where-the-logs-live) for its log).

---

## 3. LLM configuration and calls

> **Start here: run the setup wizard.** On **Settings → LLM
> configurations**, **+ Add LLM** (or **Open in wizard** on an existing
> row) runs the connection checks over the whole path and names the
> cause, the owner and the fix. Where it cannot, its **Support
> package** button builds a file you can inspect and send to
> `support@thedutchdatadifference.nl`. It contains no API keys, passwords
> or tokens.

### Symptom: "No LLM configuration is set up. Open Settings to add one." / the LLM dropdown is empty

**Cause:** No LLM configuration exists that this user may use. There is
no built-in default configuration.

**Fix:** Open **Settings → LLM configurations**, click **+ Add LLM**
and let the wizard take you through it. Choose **Through the Splunk
server** as call mode where offered: the key stays on the search head
and scheduled questions work.

If the dropdown is still empty after a reload, check the configuration's
scope against the user: a **personal** configuration is visible to its
owner only, and a tenant-scoped one only to users who resolve into one
of its Orgs/BUs.

### Symptom: Settings says "The AI connections could not be read."

**Cause:** The browser's read of the AI connections failed, and the
message gives the reason. Since 2.8.0 Settings says so instead of
showing "No AI connection yet.", because the connections may well exist.

- **HTTP 403:** for an administrator, the role has lost its read on the
  connections collection (check `metadata/local.meta`). Other users see
  **AI models available to you** instead, which needs no such read.
- **HTTP 500 or 503, or a network error:** the KV Store did not answer.

**Fix:** Reload the page. If it happens again, check the KV Store with
`splunk show kvstore-status`, and look in `splunkd.log`.

### Symptom: Anthropic works, but OpenAI / Azure OpenAI / Groq / Gemini / Bedrock fails with a CORS error

**Cause:** Those providers cannot be called from a browser. Bedrock
also needs SigV4 request signing, which a browser cannot do. For them
the editor offers only **Through the Splunk server**; a CORS error means
an older configuration is still set to call straight from the browser.

**Fix:** Edit the configuration and choose **Through the Splunk
server**. The browser then posts to `/services/itmip_llm/proxy` and the
search head makes the provider call. Every provider supports this.

For **Azure OpenAI with Entra ID auth** (service principal or managed
identity), **Test connection** reports *"Entra auth requires
call_mode=splunk_proxy"* for any other call mode: the token must never
reach the browser.

### Symptom: a simple question fails with Groq `413 Request too large` or Gemini `429 … limit: 0`

**Cause:** A free-tier provider limit, not an app fault. Every request
carries the system prompt and the tool definitions, so even a one-word
question is a sizeable request.

- **Groq `413`**: the free tier's tokens-per-minute ceiling is below one
  request; the error names the requested size and the limit.
- **Gemini `429 … limit: 0`**: Google granted the API key **zero**
  free-tier quota. That is an account, region or billing state on
  Google's side; the app cannot grant quota.

The Console shows plain-language guidance for both, the LLM editor
flags these free-tier limits under the provider picker, and the wizard
reads the per-minute ceiling Groq publishes and fails with both numbers
named.

**Fix:** Move to a paid tier (Groq) or enable billing (Gemini), or use
another provider, for example a local model through Ollama.

### Symptom: a GPT-5.x or o-series model fails with 400 "Unsupported parameter: max_tokens"

**Cause:** OpenAI reasoning models (the GPT-5 family and the o-series)
reject `max_tokens` and require `max_completion_tokens`; on Azure their
deployments also need a recent `api-version`.

**Fix:** The app sends `max_completion_tokens` to these models
automatically. On Azure, run the wizard: it settles the `api-version`
and the deployment name for you.

### Symptom: calls through the Splunk server fail with HTTP 502 and a certificate error

**Cause:** Usually TLS between the search head and the provider: a
corporate proxy that inspects TLS re-signs every certificate with your
organisation's own CA, which the search head does not trust.

**Fix:**

1. Run the wizard. When the failure has that shape it says so, and gives
   you an `openssl s_client … | openssl x509 -noout -issuer -subject`
   command to run **on the search head** that shows who issued the
   certificate.
2. Paste that CA's PEM into the configuration's **TLS CA certificate
   (PEM)** field. It is the trust anchor for that one configuration's
   outbound calls; do not disable verification.
3. If egress goes through an explicit HTTP proxy, set **Server-side
   proxy URL** on the configuration.

### Symptom: streaming text doesn't appear; the answer arrives all at once

**Cause:** Calls through the Splunk server are request/response only.
Streaming needs **Straight from the browser**.

**Fix:** Expected for calls through the Splunk server. If you need
streaming, switch the configuration to **Straight from the browser**;
only providers that allow browser calls offer it (Anthropic, OpenRouter,
Ollama, OpenAI-compatible endpoints). The key then reaches the browser.

### Symptom: `504 Gateway Time-out` on `/services/itmip_llm/azure_test_connection` (or on any long call)

The browser does not talk to splunkd directly. Everything this app calls
goes through Splunk Web's `/<locale>/splunkd/__raw/...` proxy, and Splunk
Web abandons that request after **`splunkdConnectionTimeout`**, 30
seconds by Splunk's default. The 504 comes from Splunk Web, not from the
app or your LLM provider; the handler may still be running.

The Azure test-connection handler budgets its own stages (two token
attempts of 6 seconds and an 8-second deployment probe, about 22 seconds
in all) so that it returns a staged diagnostic, such as "token endpoint
unreachable" or "Azure rejected the token (HTTP 401)", instead of being
cut off.

**What to check, in this order:**

1. **The server-side proxy URL.** If it is unreachable, including a
   placeholder that was never replaced with the real host, every
   outbound call hangs until it times out. From the search head:
   `curl -v -x http://<your-proxy>:<port> https://login.microsoftonline.com/`.
   Both the token endpoint and the LLM endpoint go through this proxy.
2. **Egress to the token endpoint specifically.** Entra
   service-principal auth makes two outbound calls: one to
   `login.microsoftonline.com` (or your sovereign authority) for the
   token, then one to your Azure OpenAI endpoint. A firewall that allows
   the second and blocks the first looks like an endpoint problem but
   is not.
3. **Your own `Request timeout (ms)`.** For calls through the Splunk
   server, a value above the Splunk Web limit cannot be honoured: Splunk
   Web hangs up first.

**If you genuinely need longer calls,** raise Splunk Web's limit in
`$SPLUNK_HOME/etc/system/local/web.conf` and restart Splunk:

```ini
[settings]
splunkdConnectionTimeout = 300
```

This affects the whole instance, so it is an admin's deliberate
decision; the app never changes it.

### Symptom: browsing to the Azure endpoint returns `{"statusCode": 404, "message": "Resource not found"}`

That is expected and is not a useful test. An Azure OpenAI endpoint has
no document at its root; the API lives at
`/openai/deployments/<deployment>/chat/completions?api-version=<version>`,
it is a `POST`, and it needs an `Authorization` header a browser does
not send. A 404 from the root tells you DNS and TLS worked, nothing more.

What *is* worth checking is the endpoint's shape. For **Entra ID** auth
Azure requires the custom-subdomain form
`https://<resource-name>.openai.azure.com/`. If you front Azure OpenAI
with a corporate API gateway on your own domain, that gateway must
preserve the `/openai/deployments/...` path and pass the `Authorization`
header through untouched; the token audience is still
`https://cognitiveservices.azure.com/`.

### Symptom: Test connection says the endpoint "is not a working chat-completions URL"

**Cause:** The token was accepted, but the endpoint returned **404**, so
an Ask will fail on this URL too. When the reply is an API-gateway
"Resource not found", the URL is probably still a base URL.

**Fix:** The endpoint must be the complete
`…/openai/deployments/<deployment>/chat/completions?api-version=…` URL,
including any gateway path prefix. Otherwise check the deployment name
and the `api-version` in the URL.

If instead the test says the deployment **rejected this test's
request** (any other 4xx), the URL does reach a deployment; the
endpoint's own message is printed below it. If Ask works, nothing needs
fixing.

---

## 4. Tools: built-in, custom HTTP and MCP

### Symptom: the LLM keeps saying *"I don't have access to that"* even though the tool exists

**Cause:** One of:

- the active agent template scopes the tool out through
  `allowed_tools`, `denied_tools`, `tool_tag_filters` or
  `tool_category_filters`;
- the tool is disabled for the caller's Org/BU on the **Tools** tab;
- by design, the model starts each conversation with a small
  **essentials** set of tools and calls `splunk_route_tools` to find and
  unlock the rest. Unlocked tools stay available for the rest of the
  conversation. This saves a large amount of input cost and is not a
  fault; `splunk_route_tools` itself is always available.

**Fix:**

1. Usually nothing: let the model call `splunk_route_tools` (it may say
   it is checking which tools are available).
2. If an agent template needs a tool from the start, widen its
   `allowed_tools` or remove the filters.
3. On the **Tools** tab, click **Manage** for the tool and enable it, or
   **Remove** the disabled row, for that Org/BU. A tool disabled for the
   tenant can never be unlocked.

### Symptom: generated SPL or a visualization uses a command or viz this instance doesn't have

**Cause:** The LLM reasoned from training data and assumed a command or
visualization is installed.

**Fix:** The `conf_searchbnf` and `conf_visualizations` knowledge
connectors ground generation in this instance's actual `searchbnf.conf`
commands and installed visualizations, with the notes in
`itmip_command_notes` and `itmip_viz_knowledge` on top. If they seem
absent after an upgrade, do a full `splunk restart`.

### Symptom: a per-tenant custom tool is not visible to the caller

**Cause:** The tool's `credential_ref_template` (for example
`confluence_{org}_{bu}`; `{org}`, `{bu}` and `{user}` are expanded in
lower case) resolved, for the caller's Org/BU, to a name that does not
exist in `storage/passwords` realm `itmip_llm_assistent_app`. Per-tenant
tools without a stored credential are dropped from the tool list, never
shown broken; each drop also posts a Splunk system message, *"Custom
tool '…' is not advertised for Org … / BU …: its per-tenant credential
is missing…"*.

**Fix:** Store the credential under the resolved name and verify:

```bash
curl -k -u admin:<pw> \
  "https://localhost:8089/servicesNS/nobody/itmip_ai_splunk_assistent_app/storage/passwords/itmip_llm_assistent_app%3Aconfluence_acme_ops%3A?output_mode=json"
```

A 200 means the tool is offered from the next question on.

### Symptom: a custom tool fails with `Host '<host>' is not in allowed_hosts.`

**Cause:** The resolved host is not in the tool's
`implementation.allowed_hosts`. Hosts are matched **after**
`{{ argName }}` substitution, so the LLM cannot redirect a call by
manipulating arguments. Matching is exact: wildcards are not supported.

**Fix:** Edit the tool and add the exact hostname. If the target is on a
private network or loopback, the call fails with `Host '<host>' resolves
to a private network.` until you also set `implementation.allow_internal:
true`, which is off by default as SSRF protection.

### Symptom: a custom tool returns `Rate limit exceeded for tool '<name>'.`

**Cause:** The per-user, per-tool `rate_limit_per_minute` guardrail (30
by default) was hit; the call returns HTTP 429.

**Fix:** Wait a minute and retry, or raise the limit in the tool's
**Guardrails** section.

### Symptom: MCP **Test connection + list tools** fails with "Network error talking to MCP server: … Connection refused"

**Cause:** The search head cannot reach the MCP endpoint.

**Fix:**

1. From the search head: `curl -v <endpoint_url>`; you should at least
   get a TLS handshake.
2. If egress needs a corporate proxy, set the server's `proxy_url` and
   `proxy_credential_ref`.
3. If the upstream uses a custom CA, store its PEM in
   `storage/passwords` and reference it through `tls_ca_pem_ref`.

### Symptom: MCP test connection succeeds but lists 0 tools

**Cause:** The upstream exposes no tools to this auth context, or it
answered in a shape the client could not read.

**Fix:** Check what the upstream allows for the credential you
configured. If the test reports an error, read it: a non-JSON reply
includes the start of the body, and an SSE reply without a matching
frame says *"SSE response carried no JSON-RPC frame matching id N"*.
A result split over several `data:` lines is not supported.

### Symptom: an MCP tool shows a **drift** badge

**Cause:** The upstream's description or input schema for that tool
changed since it was imported. The server row reads "N tool(s) with
upstream drift".

**Fix:** Click **Refresh** on the server row, then re-import the tool to
accept the change.

### Symptom: an MCP tool shows a **removed upstream** badge

**Cause:** The upstream's `tools/list` no longer includes the tool;
**Refresh** marked it removed and disabled it.

**Fix:** Un-import it if it is gone for good. If the upstream lists it
again (after an outage, say), import it again: re-enabling the old row
is not enough, a tool marked removed upstream is never offered.

### Symptom: a tool's tags, category or short description don't match the override I set

**Cause:** Overrides live in `itmip_tool_overrides`, keyed by the exact
`tool_name`, and are re-read on every question. An override saved
under a different name does not apply; a stale browser bundle can also
show old values.

**Fix:** Hard-reload the browser, then check that the override exists
for the exact tool name.

---

## 5. ServiceNow

The full setup, including the roles and REST API Access Policies to
request, is in [SERVICENOW.md](./integrations/servicenow.md).

### Symptom: ServiceNow tools never appear for an Org

**Cause:** No ServiceNow connection row for that Org, or the licence
lacks the `servicenow` feature.

**Fix:** Add the connection in the **ServiceNow connections** section of
the **Tools** tab, and confirm the licence carries the feature
(`GET /services/itmip_llm/license` lists the resolved features).

### Symptom: Test connection or live calls fail with 401 / 403

**Cause:** ServiceNow answers 401 both for a revoked credential and for
an endpoint that no REST API Access Policy covers.

**Fix:** Read **Test connection**'s **Credential access** table, not the
raw status: `denied: <tables>` is a **policy** gap, `yes, but no rows
from <tables> (check roles)` is a **role** gap, and `not installed here`
is an inactive plugin. Roles and policies to request are in
[SERVICENOW.md](./integrations/servicenow.md).

### Symptom: an API key works on some tables but 401s on others, and editing your policy changes nothing

**Cause:** ServiceNow's **built-in** `Table GET` / `Table POST` access
policies are more specific than yours, so ServiceNow applies them first.

**Fix:** Add your key's inbound auth profile to both built-in policies
(and a Basic auth profile if other integrations rely on it). See
[SERVICENOW.md](./integrations/servicenow.md).

### Symptom: `work_notes` and `comments` come back empty on an incident

**Cause:** Journal fields come back empty unless display values are
requested; it is not a permission problem.

**Fix:** Use `servicenow_get_incident`, which requests them. Do **not**
grant `sys_journal_field`: it holds every table's journal, HR cases
included.

### Symptom: Security Incident Response (SIR) tools don't show even with a connection

**Cause:** SIR is opt-in on the connection.

**Fix:** Set `sir_enabled` on the connection. To run the security
agents, also set `security_playbooks_enabled` and assign each to the
Org/BU. MCP transport additionally needs the `servicenow-mcp` licence
feature.

### Symptom: `servicenow_create_event` returns 401 while everything else works

**Cause:** It posts to the Event Management API,
`/api/global/em/jsonv2`, not to a table.

**Fix:** Permit the Event Management API for the integration user.

### Symptom: an Org on MCP transport reports a logical ServiceNow action "unavailable"

**Cause:** The logical action id is not mapped to an imported MCP tool.

**Fix:** Map the logical id to the imported MCP tool name in the
`logical_tool_map` of that Org's ServiceNow connection.

---

## 6. Customer authorisation hook

Background and the function contract:
[CUSTOMER_AUTHORISATION_HOOK.md](./security/customer-authorisation-hook.md).

### Symptom: every LLM call fails with 502 and a `customer_authorisation` error

**Cause:** The hook is enabled on this LLM configuration and fails. The
proxy returns the hook's error as a 502, for example:

- `customer_authorisation hook failed: <error>`: the hook raised. Its
  full traceback is written to `splunkd.log` as *"customer_authorisation
  hook raised:"*.
- `Failed to load customer_authorisation hook: invalid syntax
  (customer_authorisation.py, line N)`: the file does not parse.
- `… does not define a callable get_request_headers(context).`

On custom HTTP and MCP tools the same errors arrive prefixed with
`customer_auth hook failed:` (MCP also `customer_auth hook crashed:`).
Without an Enterprise licence the proxy refuses with 403, *"The customer
IAM gateway hook requires an Enterprise license."*

**Fix:**

```bash
grep "customer_authorisation" $SPLUNK_HOME/var/log/splunk/splunkd.log | tail
```

Common causes: a parse error; an `import` of a missing dependency;
credentials the hook reads from `storage/passwords` that are not there;
an IAM endpoint that returned non-200 (the hook should raise then,
which is correct). The hook is read from
`local/bin/customer_authorisation.py` first, then `bin/`. It is loaded
afresh on every call, so no restart is needed after a fix. There is no
fallback to an unauthenticated call.

### Symptom: the hook returns headers but the upstream still answers 401

**Cause:** The hook minted a token for the wrong scope or audience, or
one that is not yet valid.

**Fix:** Look at the recent tool-call audit rows (admin only):

```spl
| rest splunk_server=local /services/itmip_llm/admin_lookup collection=itmip_llm_custom_tool_calls
| search customer_auth_used=1
| table tool_name, user, status, error, duration_ms
```

`status` is `ok` or `error`. If the hook ran and the upstream still
refuses, log the minted token's claims inside your hook to confirm they
are what the upstream expects.

### Symptom: the hook works for `target_kind=llm` but fails for `tool` or `mcp`

**Cause:** The hook doesn't branch on `target_kind` and assumes
`llm_config` is always present; it is only present for `llm`.

**Fix:** Branch on the kind:

```python
def get_request_headers(context):
    kind = context.get("target_kind", "llm")
    if kind == "llm":
        return _llm_headers(context)
    if kind == "tool":
        return _tool_headers(context)
    if kind == "mcp":
        return _mcp_headers(context)
    return {}
```

### Symptom: a cached tool response was served and the hook didn't run

**Cause:** By design. When a tool has caching on, the cache is checked
*before* the hook runs, so no token is minted for a result already held;
the audit row has `customer_auth_used` false. The cache key includes the
Org/BU for per-tenant tools and the user for per-user tools.

**Fix:** Caching is off unless `guardrails.cache_ttl_seconds` is above
0. If the hook attaches user-specific identity to a shared-credential
tool, leave or set it to `0`.

---

## 7. Agents and skills

### Symptom: new agent templates are not visible after an upgrade

**Cause:** Shipped templates and skills that are missing from their
collection are added by the startup seed, which runs when Splunk starts
and then every 5 minutes (2.8.0; before, they were added when an
**admin** opened the app). Templates in preview (the Enterprise
Security, ITSI and TrackMe ones among them) are listed under **Agent
templates in preview** and shown to administrators only.

**Fix:** Wait up to 5 minutes after the restart, then reload. The same
step brings shipped templates nobody edited up to date; a template an
admin edited is never overwritten. If they still do not appear, search
`index=_internal sourcetype=itmip:llm:seed` for the `seed_refresh` step:
it says what it added, refreshed and left alone, or that the KV Store
could not be read.

### Symptom: the "General" template is not in the base-guardrails section of the Agents tab

**Cause:** The section **"Base guardrails: added to every prompt, not
pickable in Ask"** lists templates with `is_general` set. If the flag
was dropped from your General template, it appears in the normal list.

**Fix:** Edit the template, tick **"The base guardrails (added to every
prompt; not pickable)"** and save.

### Symptom: one user sees an empty list of agents

**Cause:** The user resolves into an Org/BU, but no operational agent
template is visible to it. (A non-admin who resolves into no Org at all
sees the greyed-out app instead, [section 1](#1-install-and-first-boot).)

**Fix:** On the template's **Visibility** tab, under **Who can see it**,
choose **Everyone**, or **One Organisation** / **One Business Unit**
matching the user's, or create a template in their Org/BU.

### Symptom: the prompt warns that guidance is MISSING: "`X` — not seeded in this installation"

**Cause:** An agent template's `includes_skills` names a skill that does
not exist in `itmip_ai_skills`: a typo, a skill an admin deleted, or a
skill not seeded yet.

**Fix:** Check the name on the **Skills** tab and correct the
template's `includes_skills` on the **Agents** tab. If the skill is
shipped but missing, wait for the startup seed (every 5 minutes) or
have an admin open the **Skills** tab. The warning is the audit trail:
the LLM is told which guidance is missing, so it does not pretend the
rule ran.

### Symptom: the prompt notes a skill was dropped: "app(s) not installed: trackme"

**Cause:** Working as designed. The skill declares `dependent_apps`
(for example `feed-health-verdict` and `data-vs-service-distinction`
need TrackMe), and that app is not installed or not visible to the
calling user.

**Fix:** Install or enable the app for this user, or accept the reduced
skill set; the LLM won't apply the dropped rule on that turn.

### Symptom: the prompt notes a skill was dropped: "tenant scope"

**Cause:** The skill is scoped to a different Org/BU than the calling
user resolves to. This applies to admins too.

**Fix:** Move the skill's scope to `DFLT / DFLT` (visible to all) in the
Skills tab's edit dialog, or move the referencing template into the same
tenant.

### Symptom: saving a skill fails with "Skill body exceeds 4000-char limit."

**Cause:** A skill body is capped at 4000 characters. Skills are
reusable cross-cutting rules, not full agent templates.

**Fix:** Trim the text, or split it into two narrower skills and list
both in the template's `includes_skills`.

### Symptom: the Skills tab stays empty

**Cause:** The Skills tab reads through `/services/itmip_llm/skills`.
When that handler is not registered (404) or refuses (403), the tab
shows an empty list; there is no fallback.

**Fix:** As for the 404 in [section 1](#1-install-and-first-boot): do a
full `splunk restart` and check
`splunk btool restmap list script:itmip_llm_skills`.

---

## 8. End-user authoring

Background: [ADMIN_MANUAL.md](./admin-manual.md), "Authoring & promotion
model".

### Symptom: "Create your own agent" fails with "Splunk REST POST … failed: 400"

**Cause:** The `itmip_llm_user_templates` handler normally answers
problems with a readable error list; a bare HTTP status means the
request did not reach it as expected, usually because the handler is
not registered or failed.

**Fix:** Hard-reload the browser, check
`splunk btool restmap list script:itmip_llm_user_templates`, do a full
`splunk restart` if it is missing, and look for
`itmip_llm_user_templates` tracebacks in `splunkd.log`.

### Symptom: an agent was created but the audit shows `attempted_override_fields = ["sharing"]` (or another field)

**Cause:** By design. The LLM supplied a value for a field the server
controls (for example `sharing=global`); the server replaced it with
the safe default (`sharing=private`) and recorded the attempt for
review.

**Fix:** Read the authoring audit in `itmip_authoring_changes`:

```bash
curl -k -u admin:<pw> \
  "https://localhost:8089/servicesNS/nobody/itmip_ai_splunk_assistent_app/storage/collections/data/itmip_authoring_changes?output_mode=json&query=%7B%22by_user%22%3A%22<user>%22%7D&sort=timestamp%3A-1&limit=20"
```

Each row has `timestamp`, `action`, `object_name`, `owner_user`,
`by_user`, `attempted_override_fields` and `errors`. A user who needs a
wider scope asks an admin to widen the agent's sharing. If the
attempt came from text the user pasted (prompt injection), that is
worth a conversation.

### Symptom: "unknown skill(s): X" or "skill(s) not visible to this user: X"

**Cause:** An end user may only reference skills they can see
themselves: the skill must be `operational` and shared with their
tenant.

**Fix:** On the **Skills** tab, check the skill's status and its
sharing / owner Org/BU. Promote a draft to operational, or widen the
skill's sharing.

### Symptom: "quota of 25 private templates reached; delete some before creating more"

**Cause:** The per-user limit on private agent templates.

**Fix:** The user deletes some of their own private templates on the
**Agents** tab.

### Symptom: "You can only update private templates you own."

**Cause:** The template name is mistyped, the caller is not its
`owner_user`, or its `sharing` is no longer `private`. Once an admin has
widened it, end users can't update it through this flow.

**Fix:** Check the name and ownership in `itmip_authoring_changes` (the
query above, filtered on `object_name`); ask an admin to change a
widened template.

### Symptom: the content scan rejects legitimate text

**Cause:** The handler refuses content such as `sharing = global` even
inside quoted prose; the patterns are deliberately conservative.

**Fix:** Rephrase (for example "the literal string sharing-equals-global").
The authoring agent is instructed to rephrase and retry by itself, which
usually resolves it.

---

## 9. CDTSM agent templates (AI Toolkit)

The three CDTSM agent templates drive AI Toolkit's `apply CDTSM`; most
issues are on the AI Toolkit or model side. Run the read-only
`splunk_check_cdtsm_availability` tool first: it pinpoints the missing
prerequisite. Background: [CDTSM.md](./integrations/cdtsm-forecasting.md).

### Symptom: the deep time-series model (CDTSM) agent templates don't appear, or refuse to run

**Cause:** They need the AI Toolkit app (`Splunk_ML_Toolkit`) at
**5.7.3 or later**. The picker hides them when the app is absent or not
visible in the calling user's app context; with an older version they
appear but refuse at run time.

**Fix:** Install or upgrade AI Toolkit
(`| rest /services/apps/local | search title=Splunk_ML_Toolkit | table title version`).
No app restart is needed.

### Symptom: `apply CDTSM` fails on-prem with a Splunk Cloud / SCS error

**Cause:** `mlspl.conf [CTSM] self_hosted_cdtsm_endpoint` is unset, so
AI Toolkit uses the cloud provider, which an on-prem instance cannot
reach.

**Fix:** Set the endpoint: [CDTSM.md](./integrations/cdtsm-forecasting.md) section 3, or the CDTSM
setup in [ADMIN_MANUAL.md](./admin-manual.md).

### Symptom: "Self-hosted endpoint rejected credentials (HTTP 401)"

**Cause:** AI Toolkit is not sending the bearer token to the on-prem
CTS server. If it works inside the AI Toolkit app and fails only in the
app Adjutant AI runs from, the token is scoped to the AI Toolkit app:
Adjutant AI runs CDTSM searches in the **calling app's** namespace.

**Fix:** Store the token in `storage/passwords`, realm `aitk_fm_tokens`,
name `CDTSM_AUTH_TOKEN`, and **share it globally**
([CDTSM.md](./integrations/cdtsm-forecasting.md) section 3). When you send it with curl, use
`--data-urlencode` (plain `-d` turns `+` into a space). Recreated the
CTS server with a new token? Update the entry to match.

### Symptom: `connection refused` / `service unavailable` from CDTSM

**Cause:** The on-prem CTS server is not running or not reachable from
the search head.

**Fix:** Start it and check it from the search head; see
[CDTSM.md](./integrations/cdtsm-forecasting.md) section 3. Do not retry the search blindly.

### Symptom: `data does not have fixed resolution`

**Cause:** The input series has irregular bucket spacing; CDTSM needs a
fixed resolution.

**Fix:** Use a fixed `timechart span=` and a tighter window. See
[CDTSM.md](./integrations/cdtsm-forecasting.md) section 4.

### Symptom: `RATE_LIMIT_EXCEEDED` / HTTP 429

**Cause:** The service's per-minute request cap, usually hit by a
minute-cadence scheduled CDTSM search or parallel runs.

**Fix:** Retry once with backoff, run sequentially, and keep CDTSM
scheduled searches off minute cadence. The proof dashboard's
accuracy-backtest panel is a second `apply CDTSM` call.

### Symptom: the Forecast / Anomaly chart shows "no data"

**Cause:** Forecast mode without `show_input=true` (the chart then has
only future points), or anomaly mode without `mode=anomaly`. A grouped
search plots every group at once.

**Fix:** Add `show_input=true` (forecast) or `mode=anomaly` (anomaly) to
the saved search. For a `by`-group search, set the viz option
`groupByFilter="<col>=<value>"` to render one series
([CDTSM.md](./integrations/cdtsm-forecasting.md) section 7.5).

### Symptom: a dashboard panel or alert fails on a missing `predicted` column

**Cause:** CDTSM does not emit a bare `predicted` column. Forecast
columns are `predicted(<field>)` / `lower<C>(predicted(<field>))`;
anomaly columns are `<field>.forecast` / `_lower<C>.<field>` /
`<field>.anomaly_state`.

**Fix:** Use the exact names, single-quoted in eval
(`'predicted(<field>)'`). See [CDTSM.md](./integrations/cdtsm-forecasting.md) section 7.1.

### Symptom: scheduled agent jobs stop, and a message says the signing key's access could not be restricted

**Cause:** Since 2.8.0, the key that signs the Unattended tab's scheduled jobs (in
`storage/passwords`, realm `itmip_llm_assistent_app`) must be readable by administrators only.
Adjutant AI sets that when it first uses the key. When Splunk refuses the change, the key is not
used: no scheduled job runs or is signed until it can be set.

**Fix:** Give the entry `itmip_llm_assistent_app:scheduled_ask_signing_key:` in the app's
`storage/passwords` the permissions Adjutant AI asks for: owner `nobody`, shared in the app, read
and write `admin` and `sc_admin` (a POST to its `/acl` endpoint as an administrator). Adjutant AI
tries again each time it needs the key, so the next scheduled firing runs once it succeeds.

### Symptom: Predictive Alerting is missing or refuses: "Creating a scheduled alert needs the power or admin role…"

**Cause:** Working as designed: the template requires the `power` or
`admin` role, and users without either don't see it.

**Fix:** Have an entitled user run it, or grant the role. The forecast
saved search and dashboard can be built without the alert.

---

## 10. Fraud capability

### Symptom: fraud agents and tools are visible but greyed out

**Cause:** Two gates, both required: the **Enterprise**
`fraud_analytics` capability **and** the `fraud-analytics` licence
feature. Enterprise alone is not enough, which is the usual case.

**Fix:** Add the feature to the licence; the reason is stated on the
disabled item. The `profiling_*` tools and the Behavioral Profile
Builder are not gated and stay available, which confirms the app itself
is fine.

### Symptom: the Fraud Data Coverage Audit reports "blocked" for data you know you have

**Cause:** `blocked` means an event family has **no candidate source at
all**; the limiting factor reads `missing feed: …`. Families are matched
on what the events *contain*, not on sourcetype names. (Coverage below
the 90% bar, or feeds that don't join on a common identity, give
`partial`; sources that are silent give `no_data`.)

**Fix:** Read the limiting factor, not the verdict. Check the fields
the family needs rather than renaming sourcetypes.

### Symptom: the *Adjutant AI — Fraud Data Readiness* dashboard is empty

**Cause:** It reads persisted verdicts from `itmip_fraud_readiness`,
which only the audit writes.

**Fix:** Run the **Fraud Data Coverage Audit** agent once.

---

## 11. KV Store

### Symptom: every Adjutant AI page fails and KV Store is not ready

**Cause:** The Splunk KV Store service is down: usually disk pressure,
an unclean shutdown, or a version mismatch after a Splunk upgrade.

**Fix:** Get KV Store back first; everything else depends on it.

```bash
$SPLUNK_HOME/bin/splunk show kvstore-status
$SPLUNK_HOME/bin/splunk restart
$SPLUNK_HOME/bin/splunk show kvstore-status
```

On a search head cluster member whose status shows replication
incomplete, follow Splunk's documented `splunk clean kvstore` procedure
on that member.

### Symptom: a KV Store POST returns 400 even though the JSON is valid

**Cause:** `enforceTypes = true` on a collection with nested fields.
Splunk validates field types one level deep, so arrays of objects are
rejected even when the JSON is correct.

**Fix:** The app ships `enforceTypes = false` on every collection with
nested fields. Check for a `local/collections.conf` override that sets
it back to `true`.

### Symptom: an edit doesn't appear in the change log

**Cause:** Change-log events are written only by the app's server. Before
2.8.0 the Admin screens saved LLM connections (`itmip_llm_configs`, the
connection editor), agents (`itmip_ai_use_cases`), skills
(`itmip_ai_skills`), tool assignments (`itmip_tool_assignments`), tool
overrides (`itmip_tool_overrides`) and the knowledge library's rules and
entries (`itmip_knowledge_static_rules`, `itmip_ai_knowledge_entries`)
directly to the KV Store, so those edits wrote no event. What is logged: Orgs, BUs, Org
logos, MCP servers and tools, custom tools and conversation history, and an
LLM connection's model when Adjutant AI switches it automatically.
Since 2.8.0 it also logs every write the server makes to the collections
above and to the authoring audit log, ML models and the licence: the
connection wizard, agents the AI writes, the shipped seeds and content
packs, and the upgrade steps. Since 2.8.0 the Admin screens save through the
server too, so their edits are logged with who made them (`source=ui`).

An edit can still go around the server: from a browser tab opened before
the upgrade (it keeps the old page until it is reloaded), or with a write
straight to the KV Store. Since 2.8.0, within 5 minutes such an edit is logged after
all, as `op=unlogged_update` with `user=unknown`: the startup seed
compares each row with the stamp the server's own writes leave on it.

**Fix:** None needed for recovery: the daily snapshot still captures
the resulting state, so a restore works at day granularity. To see who
made such a change, match its time against `index=_internal` web
access for `storage/collections/data`.

### Symptom: a save on an Admin screen says a restore is running

**Cause:** A restore deletes and re-inserts whole collections, so since
2.8.0, while one holds its lock, the Admin screens' saves are
refused and nothing is written. A lock older than the restore's own stale
limit no longer counts.

**Fix:** Wait for the restore to finish, then save again. The restore
dialog on the Backups page says "Restore lock held", with who started it,
while one runs.

### Symptom: a message says changes were saved without going through Adjutant AI's server

**Cause:** Since 2.8.0, rows of the settings collections carry
a stamp that every write by Adjutant AI's server sets. Every 5 minutes the
startup seed finds rows whose content no longer matches their stamp: a
save from a browser tab opened before the upgrade, or a write straight to
the KV Store (`curl`, `| outputlookup`). Each is now in the change log as
`op=unlogged_update`, without who made it, and is stamped again. After an
upgrade, reload every Adjutant AI tab that was open before it.

**Fix:** Nothing is lost or undone. If the count is unexpected, search
`index=itmip_changes op=unlogged_update` for the rows, and the web access
log at the same time for who wrote them.

### Symptom: a KV Store row disappeared and I want it back

**Cause:** An accidental delete in the UI, KV Store corruption, or an
`| outputlookup` of an empty result over the collection.

**Fix:** To restore whole collections to a snapshot, use the
restore wizard on the **Backups** tab. For a single row, pull it from
the newest snapshot (the index is `[indexes] snapshot_index` in
`itmip_ai_workbench.conf`, default `itmip_snapshots`):

```spl
index=itmip_snapshots sourcetype=itmip:kvstore:snapshot
  collection="itmip_ai_use_cases" key="<the-row-key>"
| sort - _time | head 1 | table backup_id, _raw
```

and POST the event's `row` back:

```bash
ROW='<the row JSON from the event'"'"'s row field>'
curl -k -u admin:<pw> -X POST \
  -H "Content-Type: application/json" \
  -d "$ROW" \
  "https://localhost:8089/servicesNS/nobody/itmip_ai_splunk_assistent_app/storage/collections/data/itmip_ai_use_cases/<key>"
```

To see what changed after that snapshot, search the change log
(`[indexes] changes_index`, default `itmip_changes`); a later change has
to be made again by hand:

```spl
index=itmip_changes sourcetype=itmip:kvstore:change
  collection="itmip_organisations" key="<the-row-key>"
| sort _time
```

The change log holds only writes made through the app's server (see the
previous entry): for an agent edited on the Agents page, as here, it holds
nothing, and the snapshot is all there is.

---

## 12. KV Store backup and restore

### Symptom: no events ever appear in the snapshot index

**Cause:** The backup is a scripted input (`bin/itmip_llm_kvstore_backup.py`)
that wakes every 10 minutes and runs once a day, on the first tick after
`daily_time` (`[kvstore_backup]` in `itmip_ai_workbench.conf`, default
`02:00`). Each wake-up writes a tick event (`sourcetype=itmip:kvstore:tick`)
to the snapshot index.

The app ships **no `indexes.conf`**: if the snapshot index
(`[indexes] snapshot_index`, default `itmip_snapshots`) does not exist,
nothing can be written there.

**Diagnose:**

```spl
index=itmip_snapshots sourcetype=itmip:kvstore:tick
| sort - _time | head 5
| table _time, event, reason
```

- `skip` with `reason` `already_ran_today` or `before_daily_time`:
  expected.
- `license_no_backups` or `license_unreadable`: backups need a
  Professional or higher licence ([section 15](#15-capability-gates)).
- `disabled`, `backup_already_running`, `no_active_sinks`: as named.
- No tick events at all: the index is missing, or the input runs
  without a session token. In the latter case it writes
  `{"event":"no_auth"}` to the deployment's default index instead.

**Fix:**

1. Create the snapshot index (and the change-log index,
   `[indexes] changes_index`, default `itmip_changes`).
2. Confirm `passAuth = admin` on the input (shipped; check for a
   `local/inputs.conf` override):

   ```bash
   $SPLUNK_HOME/bin/splunk btool inputs list | grep -A 6 kvstore_backup
   ```

3. Start a run now with **+ Run backup now** on the **Backups** tab.

### Symptom: verification reports `ok = false`

**Cause:** The verification event (`sourcetype=itmip:kvstore:verification`)
compares what was written with what the index returns. Mismatched row
counts mean dropped events; equal counts with differing SHA-256 mean
altered events, most often truncation. A collection that failed
discovery, or a failing backup destination, also makes `ok` false.

**Diagnose:**

```spl
index=itmip_snapshots sourcetype=itmip:kvstore:verification
| sort - _time | head 1
| spath path=per_collection
```

Compare `expected_row_count` with `observed_row_count`, and
`expected_sha256` with `observed_sha256`, per collection.

**Fix:** If one collection fails every day, inspect a raw snapshot
event:

```spl
index=itmip_snapshots sourcetype=itmip:kvstore:snapshot collection="<the-broken-collection>"
| head 1 | table _raw
```

If the JSON is cut off, `TRUNCATE` is too small: the app ships
`TRUNCATE = 0` on `[itmip:kvstore:snapshot]` in `props.conf`; check for a
`local/` override. Then run **+ Run backup now**.

### Symptom: the secrets inventory says `present: 0, missing: N`

**Cause:** The credentials referenced by your tools, MCP servers and LLM
configurations are not (yet) in `storage/passwords` realm
`itmip_llm_assistent_app`, or the user the input runs as cannot read the
password store. The inventory is the
`sourcetype=itmip:kvstore:secrets_inventory` event.

**Fix:**

1. Confirm the credentials exist:

   ```bash
   curl -k -u admin:<pw> \
     "https://localhost:8089/servicesNS/nobody/itmip_ai_splunk_assistent_app/storage/passwords?output_mode=json&count=0" \
   | python3 -m json.tool | grep -i 'realm\|username'
   ```

2. `passAuth = admin` runs the input with the admin token. If you
   changed it to a less-privileged user, that user may not be able to
   read `storage/passwords`.

### Symptom: `secrets_backup.mode = cleartext_restricted` is set but no cleartext appears

**Cause:** That mode is not available in this version. The input
accepts the setting, writes a warning and backs up no secrets.

**Fix:** Use `inventory_only`.

### Symptom: `state_written: false` on the `backup_done` tick

**Cause:** `$SPLUNK_DB/itmip_kvstore_backup_state.json` is not writable
by the user splunkd runs as.

**Fix:**

```bash
ls -la $SPLUNK_DB/itmip_kvstore_backup_state.json
chown splunk:splunk $SPLUNK_DB/itmip_kvstore_backup_state.json  # adjust for your splunk user
```

Without state, the input cannot record that today's backup ran.

### Symptom: several manifests per day in a search head cluster

**Cause:** The backup (and the licence monitor) run on every cluster
member; there is no captain-only mode.

**Fix:** None needed: each run's manifest carries its own `backup_id`,
so the restore wizard can tell them apart.

### Symptom: the restore wizard refuses: "Another restore is in progress"

**Cause:** The restore lock (`itmip_kvstore_restore_lock`) is held by a
previous session and is less than 15 minutes old.

**Fix:** Wait for that restore to finish. A lock older than 15 minutes
is stale, and the wizard then offers **Break stale lock**. To see
whether a commit is actually still running:

```spl
index=itmip_snapshots sourcetype=itmip:kvstore:pre_restore
| stats max(_time) as last_event by user, backup_id
```

If `last_event` is several minutes old, the previous commit has stopped.

### Symptom: the dry run warns "snapshot has no rows — committing will WIPE this collection"

**Cause:** The selected backup does not contain that collection at all.
Committing with it selected deletes every live row and inserts nothing.

**Fix:** If you really want it emptied, commit. Otherwise untick that
collection in step 1 of the wizard and run the dry run again. (The
commit itself refuses, without touching anything, when the backup's
manifest lists rows that the snapshot no longer returns, or the content
does not match its checksum.)

### Symptom: the commit returns `committed: false` with some collections showing FAIL

**Cause:** Verification after the restore failed for those collections:
fewer rows were written than expected, or the re-read rows don't match
the expected SHA-256. Those live collections are partially restored.

**Fix:**

1. Open the errors for the collection in the result table: they show
   the KV Store's per-row status.
2. The rows as they were before the restore are kept in the snapshot
   index:

   ```spl
   index=itmip_snapshots sourcetype=itmip:kvstore:pre_restore
     collection="<the-failing-collection>" backup_id="<id>"
   | table _time, row._key, _raw
   ```

   Each event's `row` is one pre-restore row; POST it back to
   `storage/collections/data/<collection>` with its `_key` in the body.
3. After investigating, run the wizard again. The partial state is the
   new starting point.

### Symptom: the backup for the restore window I want is gone

**Cause:** Snapshots live as long as the snapshot index retains them;
the index's own retention rolled them off.

**Fix:** Pick a more recent backup, and set the snapshot index's
retention to what you need for future restores.

### Symptom: nobody is told when verification fails

**Cause:** The app ships no alert for failed verification.

**Fix:** Create one:

```spl
index=itmip_snapshots sourcetype=itmip:kvstore:verification ok=false
```

Schedule it (for example every 15 minutes) and set **both**
`actions = email` and the `action.email.*` settings (see
[section 18](#18-general-splunk-gotchas)).

---

## 13. Licensing and expiry alerts

### Symptom: "License not activated on this environment"

**Cause:** The licence is bound to activated machines, and this
environment's GUID is not among them: the key is activated elsewhere,
its machine limit is used up, or the GUID changed (single search head to
cluster, reinstall). The app has fallen back to the free Personal tier.

**Fix:** On the **License** tab, click **Remove**, then activate the same
key again; the licensing service accepts the new GUID up to the key's
machine limit.

If the message is instead **"This license key cannot be activated as
issued"**, the key was issued without a device limit and re-activating
cannot fix it: ask your vendor to reissue the key.

### Symptom: the licence tier is correct but the **Tokens & Costs** tab is greyed out

**Cause:** The *effective* tier is Personal: the licence expired, or the
environment's GUID no longer matches (previous entry). The tab needs a
Professional or higher licence.

**Fix:** The **Current license** card on the **License** tab shows the
effective tier and the reason. Re-activate, or renew the key.

### Symptom: every user except one sees a greyed-out app; their LLM calls get a 403

**Cause:** The single-user free tier, working as designed. The Personal
tier binds to the **first user who opened the app** (the `free_owner`
row in the `itmip_llm_license` collection). Everyone else is greyed out
and the proxy refuses their calls with 403. Multi-user use needs a
Professional or higher licence.

**Fix:**

1. Activate a Professional (or higher) key on the **License** tab. The
   gate lifts for all users.
2. If the wrong person became the owner (an admin who opened it first
   during install, say), delete the `free_owner` row and have the
   intended owner open the app first:

   ```bash
   curl -k -u admin:<pw> -X DELETE \
     "https://localhost:8089/servicesNS/nobody/itmip_ai_splunk_assistent_app/storage/collections/data/itmip_llm_license/free_owner"
   ```

   Nothing else is deleted; a downgrade only hides over-cap content.

### Symptom: the expiry alert never fires, even when `expires_in_days <= 30`

**Cause:** The licence monitor runs every 6 hours, writes to `index=main`
by default, and stays silent until expiry is near. The alert
(`itmip_llm_license_expiry_warning`) searches the
`ai_assistant_license_index` macro. Usually:

1. the input's index and the macro no longer point at the same index,
   or the alert's owner cannot search it; or
2. the saved search has `action.email.to` set but `actions` empty, so no
   mail is sent.

**Fix:**

1. If you route licence events elsewhere, override **both** the input
   (`index =` in `local/inputs.conf`) and the macro:

   ```ini
   # local/macros.conf
   [ai_assistant_license_index]
   definition = index=<your_index> sourcetype=itmip_llm_license
   ```

2. Make sure the saved search has both `actions = email` and the
   `action.email.*` settings. The **License** tab writes both when you
   save the recipients; re-save them if someone edited the search by
   hand.

---

## 14. Audit logging

Operator reference: [AUDITING.md](./security/auditing.md). Audit logging is an
**Enterprise** capability; below Enterprise the Org's audit settings and
the **Audit** tab don't appear (see [section 15](#15-capability-gates)).

### Symptom: LLM calls are refused, and the Org's `audit_enforcement` is `enforce`

**Cause:** Under `enforce` a turn is **fail-closed**: if the audit event
can't be written, the LLM call is refused, so an enforced Org never
sends to an LLM without a record. Usual reasons: the `audit_index`
doesn't exist or isn't writable, or the Org has no LLM configuration
that calls through the Splunk server (`enforce` rules out browser
calls).

**Fix:**

1. Check the index: `| rest /services/data/indexes | search title="<your_audit_index>"`.
2. Provision it if missing (on-prem `indexes.conf`, Splunk Cloud through
   ACS); the app never creates indexes. See [AUDITING.md](./security/auditing.md)
   section 4.
3. Make sure the Org has an LLM configuration that calls **Through the
   Splunk server**.
4. While you provision, you can switch the Org to `best_effort`: calls
   proceed, but those turns carry lower assurance.

### Symptom: saving the Org's audit settings is refused: "Audit index '…' not found" or "is not writable"

**Cause:** Under `enforce` the index must already exist and be
writable. Under `best_effort` the index is not checked, so you can name
it before it exists.

**Fix:** Provision the index first, or save with `best_effort` and switch
to `enforce` once `| rest /services/data/indexes` shows it.

### Symptom: the `full_prompt` content mode can't be saved

**Cause:** `full_prompt` requires the DPIA acknowledgement
(`audit_dpia_ack`): it is the strongest evidence and the heaviest
data-protection exposure.

**Fix:** Tick the DPIA acknowledgement in the Org's audit settings,
then save. Consider whether `truncated_prompt` or `prompt_hash` meets
the need with less exposure.

### Symptom: the Audit tab shows no rows although users are asking

**Cause:** Usually one of: the selected Org has no `audit_index`; the
events exist but your role can't read that index (the tab searches
**as you**, so index permissions apply); or the Org uses
`metadata_only`, so there is no prompt text for a free-text filter to
match.

**Fix:**

1. Pick the right Org in the tab's Org picker.
2. Grant your role (or the Org's auditor role from
   `audit_role_patterns`) `srchIndexesAllowed` on that index.
3. Check the events directly:
   `index=<audit_index> sourcetype=itmip:ai:audit | stats count by event_type`.

---

## 15. Capability gates

Entitlement is resolved **per capability**: Professional unlocks
operations capabilities, Enterprise unlocks security, integrations and
governance. Every gate is enforced on the server and fails closed; the
UI greys the tab, section or agent template with the reason. **A
capability you don't have is hidden or refused; nothing is deleted.**
If one of the symptoms below appears right after a licence change, it is
expected, and the fix is to activate the right tier. The per-tier list
is in [ADMIN_MANUAL.md](./admin-manual.md), "Per-feature licensing".

To see what this environment resolved:

```bash
curl -k -u admin:<pw> "https://localhost:8089/services/itmip_llm/license?output_mode=json"
```

The response lists the resolved `capabilities` and `features`. A
capability missing from that list is the one being refused.

### Symptom: the Audit tab is gone, or saving audit settings says "Audit logging requires an Enterprise license"

**Cause:** `audit_logging` is an Enterprise capability. Below Enterprise
the Audit tab and the Org's audit settings are hidden, saving them is
refused, and LLM calls run without audit configuration.

**Fix:** Activate an Enterprise key. The tab and settings return, and
previously saved audit settings are still there.

### Symptom: an MCP or custom HTTP tool is refused: "MCP server integrations require an Enterprise license." / "Custom HTTP tools require an Enterprise license."

**Cause:** `mcp_servers` and `custom_http_tools` are Enterprise
capabilities; below that tier the server refuses to call them and the
Tools tab greys those sections.

**Fix:** Activate an Enterprise key. Registered MCP servers and custom
tools reappear and become callable.

### Symptom: sharing an ML model fails: "Machine-learning workflows require a Professional or higher license."

**Cause:** `ml_generation` (AI Toolkit `fit`, CDTSM training, and the
global model share) is a Professional capability.

**Fix:** Activate a Professional (or higher) key. Existing trained
models are untouched; only creating and sharing was gated.

### Symptom: the **Backups** tab is greyed, or KV Store backups aren't running

**Cause:** `backups` is a Professional capability. On the free tier the
Backups tab is greyed and the backup input skips each run
(`reason=license_no_backups`).

**Fix:** Activate a Professional (or higher) key. The next tick takes a
snapshot; earlier snapshots were never deleted.

### Symptom: a security / ES / ITSI agent template is greyed with a lock

**Cause:** `security_workflows` is an Enterprise capability. Below that
tier the security templates are greyed **and the server withholds their
prompt**, so even a direct call to the template endpoint returns a
locked template, not the security workflow.

**Fix:** Activate an Enterprise key. The templates unlock and their full
prompts return on the next load.

### Symptom: the LLM no longer offers an ES, ITSI or TrackMe tool it used to

**Cause:** ES, ITSI and Security Essentials tools need `security_workflows`
(Enterprise); below that tier they are left out of the LLM's tool list.
The TrackMe feed-health and the `_internal` / Cribl ingestion-health
checks are available on **every** tier: if one of those is missing, the
cause is a Splunk role or index permission, not the licence.

**Fix:** For the security tools, activate Enterprise; they return on the
next question. For TrackMe and ingestion-health checks, confirm the
user's Splunk role can search the relevant index.

---

## 16. Search Head Cluster

### Symptom: an admin saves an Org, BU or tool on one member; other members don't see it

**Cause:** KV Store writes reach other members only after Splunk's own
KV Store replication. A degraded or replication-incomplete cluster
delays that, or never completes it for a member with a stale replica.

**Fix:**

```bash
$SPLUNK_HOME/bin/splunk show kvstore-status
$SPLUNK_HOME/bin/splunk show shcluster-status
```

For a member that is down or incomplete, follow Splunk's documented
`splunk clean kvstore --local` procedure on that member.

### Symptom: an admin edited `local/itmip_ai_workbench.conf` by hand on one member; other members still use the old value

**Cause:** The app declares `conf_replication_include.itmip_ai_workbench
= true` in `server.conf`, so changes made through Splunk's REST API
replicate across members. Editing a file by hand on one member does not.

**Fix:** Make hand edits on the **deployer**, in
`shcluster/apps/itmip_ai_splunk_assistent_app/local/`, then push:

```bash
$SPLUNK_HOME/bin/splunk apply shcluster-bundle -target https://<captain>:8089
```

### Symptom: the licence is activated, but one cluster member says "Running on free License"

**Cause:** The licence is bound to the environment's GUID. On a cluster
the app uses the cluster's GUID, which is the same on every member. A
member that reports a different GUID has not fully joined the cluster.

**Fix:** On the affected member and on the captain, call
`GET /services/itmip_llm/license` (see
[section 15](#15-capability-gates)) and compare the `guid` block (`guid`
and `source`). If they differ, fix the cluster membership first; the
licence then validates again without re-activation.

---

## 17. Dashboards

### Symptom: an LLM-generated **Simple XML** dashboard renders empty panels

**Cause:** The SPL in the panel returned no rows, or the panel uses token
defaults that never made it into the XML.

**Fix:** Run each panel's SPL by hand. The dashboard linter checks the
XML for unsafe content (scripts, injected HTML), not SPL semantics.

### Symptom: a Simple XML dashboard renders but **every panel shows 0**

**Cause:** A redundant leading `search` inside a `<query>`. A panel
written as `<query>search index=…` is dispatched as
`search search index=…`; the second `search` becomes a keyword filter
that matches almost nothing.

**Fix:** The app removes a redundant leading `search` from generated
panels; if a new dashboard still shows it, hard-reload the browser. In
hand-written XML, remove the leading `search`. A doubled
`search search …` in the dispatched job's search string confirms the
cause.

### Symptom: a dashboard time-input default is rejected

**Cause:** The default was a slashed date (`MM/DD/YYYY`) or a bare epoch
value.

**Fix:** Use ISO 8601 (for example `2018-08-20T00:00:00`) or a relative
time (for example `-24h@h`). The validator rejects slashed dates, and a
bare epoch in hand-written XML.

### Symptom: a large dashboard write fails: "xml is required but arrived empty…"

**Cause:** The model hit its output limit while writing a large `xml`
argument, so the tool received an empty or cut-off document.

**Fix:** A new dashboard is created with `splunk_compile_dashboard`: the
model describes it as an intent and the compiler writes the XML, so the
document never has to fit in one model response. An existing dashboard is
changed with `splunk_revise_dashboard`, and the model writes only the change.

### Symptom: a step says "The model reached its output limit while writing this call"

**Cause:** The model ran out of output while it was still writing a tool
call, so the call's input was incomplete. Adjutant did not run it: an
incomplete call can only fail, or do the wrong thing. The model was told to
send it again smaller, and the answer goes on from there.

**Fix:** Usually none: the model sends a smaller call. If it keeps
happening, ask for less at a time (for example fewer panels per dashboard),
or use a model with a larger output limit.

### Symptom: the top of a dashboard shows raw HTML as text, e.g. `<div style="…"><h3>How to read this dashboard</h3>…`

**Cause:** HTML was put in a Simple XML `<description>`, `<title>` or
`<label>`. Splunk renders those as plain text, so markup appears
literally.

**Fix:** The validator rejects HTML in those elements, so the LLM moves
it into a `<row><panel><html>…</html></panel></row>` block; regenerate
the dashboard (hard-reload the browser first). For a dashboard already
saved that way, edit it in Splunk's dashboard editor: delete the HTML
from the description or title, or move it into an `<html>` panel.

### Symptom: an LLM-generated **Studio** dashboard is blank: `Search engine null is not supported`

**Cause:** The Studio JSON has a top-level `defaults.dataSources` block.
Splunk's Studio parser fails on keys under it and blanks the panels.

**Fix:** A Studio dashboard the app compiles never has that block. In
hand-written JSON, remove
`defaults.dataSources` and put the time range on each `ds.search` data
source instead:

```json
"options": {
  "queryParameters": {
    "earliest": "$global_time.earliest$",
    "latest": "$global_time.latest$"
  }
}
```

### Symptom: a Studio dashboard crashes with `Cannot read properties of undefined (reading 'split')`, or a panel stays blank

**Cause:** `input.timerange` has `defaultValue` as an object
`{earliest, latest}` instead of the comma-separated string
`"earliest,latest"`.

**Fix:** The compiler always writes the string form, and the validator
rejects the object form. In hand-written JSON:

```json
"defaultValue": "-24h@h,now"
```

### Symptom: the *Adjutant AI — Behaviour (OCSF)* dashboard is empty

**Cause:** OCSF export is off by default and needs an index you
provision; it is an Enterprise capability.

**Fix:** In `local/itmip_ai_workbench.conf` set
`[agent_telemetry]` `enabled = 1`, `ocsf_export_enabled = 1` and
`ocsf_index = <your index>`, and restart Splunk. Point the
`adjutant_ocsf` macro at the same index, **without** a leading `search`
(the panels already start with it; a second one zeroes every panel):

```ini
# local/macros.conf
[adjutant_ocsf]
definition = index=<your index> sourcetype=ocsf:itmip:*
```

Empty refusal and finding panels are normal when nothing was refused or
found.

---

## 18. General Splunk gotchas

Patterns the app already accounts for, worth knowing if you hand-edit
`local/` overrides.

### Email saved-search actions need both `actions` and `action.email.*`

Setting `action.email = 1` alone does not enable the email action. Also
set `actions = email` (the comma-separated list of enabled actions). The
**License** tab writes both for the expiry alert.

### Restarting Splunk Web is not enough after editing `web.conf` / `restmap.conf`

Do a full `splunk restart` after editing `web.conf` or `restmap.conf`;
`splunk restart splunkweb` does not load the app's REST endpoints.

### Saved-search SPL must be anchored to an index

A scheduled search with no `index=` runs against the owner's default
search indexes. If those don't include the events, the alert returns
zero results forever. Use the shipped macros
(`ai_assistant_metrics_index`, `ai_assistant_license_index`) in your
overrides.

### The `storage/passwords` realm name never changes

The app stores its credentials in realm `itmip_llm_assistent_app`. Don't
rename the realm: existing stored keys become invisible the moment you
do.

---

## 19. Where the logs live

| What you're looking for | Where |
|---|---|
| App log: warnings, errors and operational events from the app's components | `$SPLUNK_HOME/var/log/splunk/itmip_llm_app.log` (also in `index=_internal`). Default level WARN; raise per component under `[logging]` in `itmip_ai_workbench.conf` |
| Unhandled errors and tracebacks from handlers and scripted inputs | `splunkd.log`: grep `itmip_llm_` |
| Customer authorisation hook tracebacks | `splunkd.log`: grep `customer_authorisation` |
| Change-log emit errors | `splunkd.log`: grep `itmip_llm_kvstore_changelog` |
| KV Store service health | `splunkd.log`: grep `KVStore` |
| Scripted input registration | `splunkd.log`: `ExecProcessor` lines for `bin/itmip_llm_*.py` |
| Seeding results | `index=_internal sourcetype=itmip:llm:seed` |
| Unattended agent runs | `itmip_llm_agent_runner.log`, `itmip_llm_agent_runner_boot.log` |
| MCP OAuth | `itmip_llm_mcp_oauth.log` |
| Platform audit trail | `itmip_llm_audit.log` |
| Tool, MCP and custom-tool calls | KV collection `itmip_llm_custom_tool_calls` (admin: `\| rest splunk_server=local /services/itmip_llm/admin_lookup collection=itmip_llm_custom_tool_calls`) |
| KV Store mutations | change-log index, default `itmip_changes` |
| Daily snapshots, manifests, verification, backup ticks | snapshot index, default `itmip_snapshots` |
| Browser errors | Browser dev tools → Console |

If you have a reproducible issue not covered here, capture:

1. The Splunk version (`$SPLUNK_HOME/bin/splunk version`).
2. The app version (`version` in
   `$SPLUNK_HOME/etc/apps/itmip_ai_splunk_assistent_app/default/app.conf`).
3. The first traceback after a fresh reproduction, from `splunkd.log`
   or `itmip_llm_app.log`.
4. The relevant audit row (tool call, change log or snapshot manifest,
   depending on which path fails).

For an LLM connection, the wizard's **Support package** already carries
all of that.
