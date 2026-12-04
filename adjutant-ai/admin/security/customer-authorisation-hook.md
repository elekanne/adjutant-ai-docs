---
sidebar_position: 17
---

# Customer authorisation hook

**App version:** 2.8.4
**Last updated:** 2026-12-03
**Audience:** whoever owns your IAM integration — the person who will write and
maintain the hook file.

The hook covers three outbound paths: LLM calls, custom HTTP tools, and MCP
servers.

> **The LLM path requires an Enterprise licence.** Without the `iam_gateway_hook`
> entitlement, an LLM call that would use the hook is refused with
> *"The customer IAM gateway hook requires an Enterprise license."* Configure the
> licence before writing the hook, or the first call will fail with that message
> and nothing in the hook itself will be at fault.

> **About this app — read first.** Adjutant AI is a *host shell*: a
> single-page React app that has **no use-cases of its own**. Every
> piece of functionality it offers (which governed agents appear, which
> LLMs are reachable, which tools the LLM may call, where saved
> searches / dashboards / alerts land) is fully derived from
> **(a) the Splunk app the user opened it from** and **(b) the Splunk
> roles that user holds**. End users should reach the assistant from
> within Search / ITSI / Enterprise Security / your custom or MSP
> customer apps via a nav-menu entry — they should **not** be pointed
> at the `itmip_ai_splunk_assistent_app` tile directly. The whole
> point of the Workbench is to deliver governed agents *inside other
> apps, for other users*, with all generated knowledge objects landing
> in those apps' namespaces. See
> [the installation guide, Deployment model](../installation.md)
> for the full rationale.

When an outbound target (an LLM endpoint, a custom HTTP tool, or an
MCP server) sits behind a corporate IAM / SSO gateway (WebEAM,
Ping, Okta, AzureAD, internal SAML, ADFS, etc.), the Splunk-side
dispatcher needs to attach **fresh, dynamic** HTTP headers to every
outbound request — short-lived bearer tokens, signed cookies,
gateway-issued correlation IDs, and so on.

Static `extra_headers` on an LlmConfig or static `auth.headers` on a
custom tool only stores constants. The **customer authorisation
hook** is a customer-supplied Python file that runs server-side per
request and returns whatever headers the gateway needs *right now*.
The same file serves all three dispatchers; a `target_kind` field in
the input context lets the hook branch on which flow is calling.

## Architecture

```mermaid
flowchart TD
    B["Browser"] -->|"POST /services/itmip_llm/proxy"| P["splunkd — the LLM proxy"]
    P --> L["Load the AI connection"]
    KV[("Stored connections")] -.-> L
    L --> Q{"Hook enabled<br/>for this connection?"}
    Q -->|no| M
    Q -->|yes| H["Run your hook file<br/>and take the headers it returns"]
    H --> M["Merge headers<br/>connection → caller → hook wins"]
    M --> G["Your IAM gateway"]
    G --> E["The AI service"]
```

The hook runs only when:

1. The LLM configuration has **Customer authorisation hook** ticked in
   the Settings tab (`customer_auth_enabled = true` in KVStore).
2. The configuration is in **`splunk_proxy`** call mode. Browsers
   cannot invoke server-side Python; the checkbox is disabled in
   `browser_direct` mode.

For an MCP server, the hook runs on every connection to it when **Use customer
auth hook** is ticked on the server's **Network** tab; for a custom HTTP tool,
when the tool's own hook checkbox is ticked.

## File location

| Path | Purpose |
|------|---------|
| `bin/customer_authorisation.py` | Ships with the app. Default = no-op stub. |
| `local/bin/customer_authorisation.py` | **Customer edits.** Wins over the `bin/` copy. Never overwritten by app upgrades. |

The recommended workflow:

```bash
SPLUNK_HOME=/opt/splunk
cd $SPLUNK_HOME/etc/apps/itmip_ai_splunk_assistent_app
mkdir -p local/bin
cp bin/customer_authorisation.py local/bin/customer_authorisation.py
$EDITOR local/bin/customer_authorisation.py
```

No restart is needed: the hook is re-read on every call.

## Function contract

```python
def get_request_headers(context: dict) -> dict[str, str]: ...
```

**Input — `context`:**

The hook is called from three different dispatchers — the LLM proxy
(0.1.0+), custom HTTP tools (0.6.0+), and MCP server invocations
(0.7.0+). The `target_kind` discriminator tells you which flow you're
servicing so you can branch token policy if needed.

| Key | Type | Always present | Notes |
|-----|------|---|---|
| `target_kind` | `str` | yes (0.6.0+) | `"llm"` / `"tool"` / `"mcp"`. Older hooks that don't branch on this still work — both `tool` and `mcp` flows pass through. A fourth value, `"source"`, is reserved for Change Forensics source reads, which are not in this release; a hook that branches should treat a value it does not know like `"mcp"`, or return `{}`. |
| `splunk_session_key` | `str` | yes | Which key you get depends on the flow: the **calling user's** key for LLM calls; an **empty string** for custom tools and MCP servers; the app's **system** token for ServiceNow. See [Storing credentials](#storing-credentials). |
| `splunk_user` | `str` | yes | Calling Splunk user name. Useful for per-user audit logging or per-user token routing. |
| `body_preview` | `str` | yes (LLM path) | First ~256 chars of the outbound LLM request body. Use to route auth on prompt content when you must. Empty string on the tool / MCP paths. |
| `llm_config` | `dict` | LLM flow only | The LLM configuration record. Useful keys: `name`, `endpoint`, `provider_kind`, `model`, `org_short`, `bu_short`. |
| `tool_name`, `tool_target_url`, `tool_target_host`, `tool_method` | `str` | Tool flow | Identifies the custom HTTP tool the LLM is about to invoke. |
| `mcp_server_name`, `mcp_endpoint_url` | `str` | MCP flow | The MCP server's name and endpoint. The hook runs once per connection, before any tool is chosen, so no tool name is passed. |
| `org_short`, `bu_short` | `str` | MCP flow (2.8.0) | The caller's Organisation and Business Unit. |
| `run_id` | `str` | MCP flow (2.8.0) | The agent run, or `""` for an interactive call. |
| `credential` | `str` or `dict` | MCP flow (2.8.0) | The secret the server's **Hook credential ref** names, read for you (a `dict` when the stored secret is a JSON object); `""` when the server names none. See [Storing credentials](#storing-credentials). |
| `source_connection`, `identity_mode` | `str` | MCP flow (2.8.0) | `""` for an MCP call; reserved for Change Forensics. |

A typical hook that needs to mint different tokens per kind:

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

**Return value:**

A `dict[str, str]`. Header name → header value. Empty dict means "no
extra headers, but proceed". Non-string values get rejected by the
caller with a `502`.

For an MCP server (2.8.0) the hook may instead return the headers with
their lifetime, and the platform caches them (see
[Caching tokens](#caching-tokens)):

```python
return {"headers": {"Authorization": "Bearer " + token}, "expires_in": 3600}
# or: {"headers": {...}, "expires_at": <epoch seconds>}
```

A plain header dict is never cached.

**Errors:**

Raise any exception to abort the request. The dispatcher returns
`502` to the browser with `{"error": "customer_auth hook failed:
<message>"}` and writes the full traceback to `splunkd.log`. This is
true for all three flows — there is no silent fallback to an
unauthenticated upstream call. On an MCP server whose **Hook credential
ref** cannot be read, the hook is not run and the call fails with *"The
hook credential '<ref>' could not be resolved, so the customer auth hook
was not run."*

## Storing credentials

Never hardcode credentials in the hook file. Put them in
`storage/passwords` and read them at runtime:

```bash
# As admin, write the secret once:
curl -k -u admin:<pw> \
  -X POST \
  -d "name=webeam_login" \
  -d "realm=itmip_llm_assistent_app" \
  -d "password=alice:hunter2" \
  "https://localhost:8089/servicesNS/nobody/itmip_ai_splunk_assistent_app/storage/passwords"
```

```python
# Inside the hook:
import splunk.rest as rest

def _load_credentials(session_key):
    path = (
        "/servicesNS/nobody/itmip_ai_splunk_assistent_app/"
        "storage/passwords/itmip_llm_assistent_app%3Awebeam_login%3A"
        "?output_mode=json"
    )
    resp, content = rest.simpleRequest(
        path, sessionKey=session_key, method="GET"
    )
    if resp.status != 200:
        raise RuntimeError("WebEAM credentials missing")
    data = json.loads(content)["entry"][0]["content"]
    u, _, p = data["clear_password"].partition(":")
    return u, p
```

The read succeeds only with a key that may read stored credentials:

- **LLM calls** pass the calling user's key. The read works only if that user's role may
  read stored credentials (Splunk's `list_storage_passwords` capability, which ordinary users
  do not have by default) and the entry's own permissions let that role read it. Adjutant AI
  restricts the credentials it stores itself to administrators (2.8.0), but it never changes an
  entry you created for your hook, such as `webeam_login`: set that entry's read permission
  yourself, to the roles whose LLM calls use the hook.
- **Custom tools** pass no key, so the read fails and the call is refused.
- **MCP servers** pass no key either. From 2.8.0, name the secret in the server's **Hook
  credential ref** (Network tab) instead: the platform reads it with its own token, by the
  server's credential model (with **Per tenant**, `{org}` and `{bu}` in the name become the
  caller's), and passes it as `context["credential"]`. Your hook never reads the store. Do not
  log the credential or put it in an exception; the platform keeps it out of its own errors and
  logs, but yours are yours.
- **ServiceNow** passes the app's system token.

## Caching tokens

For LLM calls and custom tools the hook is called **once per request**, and its result is not
cached for you. If minting a token costs an HTTP round-trip to your IAM gateway, that is added
to every call.

**MCP servers (2.8.0): return an expiry, and the platform caches.** A hook that returns
`{"headers": {...}, "expires_in": <seconds>}` (or `"expires_at"`) has those headers kept,
encrypted in Splunk's credential store, until 60 seconds before they expire; until then the
hook is not called for that server. An entry is kept per server, Org, BU and hook credential
name, so two Orgs, or two technical users on one server, never share a token. If the server
rejects cached headers (401 or 403), the platform drops them, calls the hook once more and
retries once; a second rejection fails the call. A call that finds another one minting the
same entry waits a second for its result, and otherwise calls the hook as well, so make
minting safe to run twice at once.

**LLM calls and custom tools: mint per call.** This release has no supported way to keep a
token from one call to the next there:

- **A module-level cache does not work.** The hook file is re-read and re-executed from disk
  on every call, so you can edit it and see the change without restarting splunkd. A
  `_TOKEN_CACHE = {}` at the top of your module is therefore empty on every call.
- **Do not store gateway tokens in a KV Store collection or any other store that users can
  read.** The hook runs with whatever key the flow passes: the calling user's key for LLM
  calls, none for custom tools and MCP servers. A collection the hook can write with a
  user's key is one every Console user can read, and the token in it would open your gateway to
  all of them.

Many gateways answer in a few milliseconds on the same network, so minting per call is
usually affordable. The shipped example (`bin/customer_authorisation.py`) and the first worked
example below both do this.

## Worked example: fictional WebEAM

> The flow below is **illustrative**. Real WebEAM deployments
> differ in field names, login URL, and refresh semantics — adapt to
> your environment.

```python
"""WebEAM adapter."""

import json
import urllib.request

import splunk.rest as rest

# No cache: this file is re-executed on every call, so a token is minted
# per request (see "Caching tokens").


def _load_credentials(session_key):
    path = (
        "/servicesNS/nobody/itmip_ai_splunk_assistent_app/"
        "storage/passwords/itmip_llm_assistent_app%3Awebeam_login%3A"
        "?output_mode=json"
    )
    resp, content = rest.simpleRequest(
        path, sessionKey=session_key, method="GET"
    )
    if resp.status != 200:
        raise RuntimeError("WebEAM credentials missing in storage/passwords")
    data = json.loads(content)["entry"][0]["content"]
    u, _, p = data["clear_password"].partition(":")
    return u, p


def _fetch_token(session_key):
    username, password = _load_credentials(session_key)
    body = json.dumps({
        "username": username,
        "password": password,
        "clientId": "splunk-ai-assistent",
    }).encode("utf-8")
    req = urllib.request.Request(
        "https://webeam.example.com/api/v2/login",
        data=body,
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=15) as resp:
        payload = json.loads(resp.read())
    return payload["access_token"]


def get_request_headers(context):
    cfg = context["llm_config"]
    # Only the LLMs whose endpoint goes through WebEAM need this.
    if "webeam" not in (cfg.get("endpoint") or "").lower():
        return {}

    token = _fetch_token(context["splunk_session_key"])

    return {
        "Authorization": "Bearer " + token,
        "X-WebEAM-User": context["splunk_user"],
    }
```

## Worked example: an MCP server behind the gateway (2.8.0)

The MCP server is registered with **Use customer auth hook** ticked and **Hook credential
ref** set to `gateway_mcp_user`, a secret holding a JSON object such as
`{"client_id": "...", "client_secret": "..."}`. The platform reads it and passes it in;
the hook returns an expiry, so the token is minted about once an hour per server and tenant
rather than on every call. The gateway URL and fields are fictional.

```python
import json
import urllib.parse
import urllib.request


def _mcp_headers(context):
    cred = context["credential"]          # the stored JSON object, read for you
    body = urllib.parse.urlencode({
        "grant_type": "client_credentials",
        "client_id": cred["client_id"],
        "client_secret": cred["client_secret"],
    }).encode("utf-8")
    req = urllib.request.Request("https://gateway.example.com/oauth/token",
                                 data=body, method="POST")
    with urllib.request.urlopen(req, timeout=15) as resp:
        payload = json.loads(resp.read())
    return {"headers": {"Authorization": "Bearer " + payload["access_token"]},
            "expires_in": int(payload.get("expires_in", 3600))}


def get_request_headers(context):
    if context.get("target_kind") == "mcp":
        return _mcp_headers(context)
    return {}
```

The headers reach the server in this order, the later winning: the server's **static
headers**, then its stored credential in the **Auth header name** header, then the hook's.

## Security model

- The hook runs in the splunkd Python process as the splunkd user.
  Full `urllib`, `ssl`, `http.client` and Splunk REST access.
- **Customer-trusted code.** Nothing in the hook is sandboxed. Treat
  it like any other splunkd extension.
- The proxy's hook invoker rejects non-dict and non-string returns
  with a clean `502`. A hook that raises produces a `502` with the
  exception message and a full traceback in `splunkd.log`.
- The hook can **override** static `cfg.extra_headers` (merge order:
  `cfg.extra_headers` → caller_extras → hook). Use this for tokens
  that change while other config-level headers stay constant.
- Don't log secret values. Use `splunk.mining.dcutils.getLogger()` for
  audit lines if needed.

## Testing locally

Run the file directly with Splunk's bundled Python — the stub has a
`__main__` block that calls the hook with a sample context and prints
what comes out:

```bash
$SPLUNK_HOME/bin/splunk cmd python \
    $SPLUNK_HOME/etc/apps/itmip_ai_splunk_assistent_app/local/bin/customer_authorisation.py
```

A no-op stub prints `{}`. Once you've pasted your real flow in,
re-running prints whatever headers the gateway gives you.

## Operational notes

- Hook latency lands on every LLM request. Keep the hook fast. For an MCP
  server, return an expiry and the platform caches the headers (see
  [Caching tokens](#caching-tokens)); for LLM calls and custom tools, mint per
  call. A module-level cache does not survive between calls.
- A broken hook fails the LLM call (`502` to the browser). The user
  sees a clear error in the Console. Other LLM configs without
  `customer_auth_enabled` are unaffected.
- An edit takes effect on the next call, without restarting splunkd:
  the hook is re-read on every call. If an edit seems ignored, save the
  file again (bytecode is checked by modification time and size).

## Related

- The supported-LLM matrix — provider reference (CORS, streaming,
  endpoint shapes).
- `bin/customer_authorisation.py` — the placeholder file with its own
  inline docstring.
- `bin/itmip_llm_proxy.py` — the proxy that invokes the hook
  (`_invoke_customer_auth_hook`).
