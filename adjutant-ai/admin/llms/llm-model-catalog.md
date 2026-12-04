---
sidebar_position: 5
---

# LLM Models & Cost Catalogue

**App version:** 2.8.4
**Last updated:** 2026-12-03
**Status:** definitive. This is the reference for *which LLMs Adjutant AI can use*,
what they cost, how one gets chosen, and how to add one the app has never heard of.

> **Read §3.0 and §12 before you rely on a listed price.** Prices are list prices from the
> LiteLLM community list: the shipped pack carries a snapshot of 2026-11-03, and
> **Refresh prices** in the Models tab fetches the current list. They can differ from what
> your provider invoices.

---

## Contents

1. [What you can actually run](#1-what-you-can-actually-run)
2. [The nine providers](#2-the-nine-providers)
3. [The shipped model catalogue](#3-the-shipped-model-catalogue) (§3.0: where the prices come from)
4. [How a model gets chosen](#4-how-a-model-gets-chosen)
5. [Adding a model the app does not ship](#5-adding-a-model-the-app-does-not-ship)
6. [Authoritative cost](#6-authoritative-cost)
7. [Token limits, and the reasoning-model rule](#7-token-limits-and-the-reasoning-model-rule)
8. [`preference_classes`](#8-preference_classes)
9. [Live discovery](#9-live-discovery)
10. [Admin overrides, manual registration, the Models tab](#10-admin-overrides-manual-registration-the-models-tab)
11. [The collection, the schema, the seed](#11-the-collection-the-schema-the-seed)
12. [Known gaps and caveats](#12-known-gaps-and-caveats)
13. [Tests](#13-tests)
14. [Not in this release](#14-not-in-this-release)

---

## 1. What you can actually run

Adjutant AI is **not tied to one model vendor**. It speaks four wire protocols
through nine provider kinds, and every model it knows about lives in one runtime
table — the KVStore collection `itmip_llm_model_catalog` — that the dropdowns,
the proxy, the unattended runner, the audit trail and the cost reporting all read
from. Add a model there and it appears everywhere.

Three sentences that answer most questions:

- **Out of the box** you get **31 models across 8 providers**, priced, classified
  and ready to select. Nothing to import.
- **Any OpenAI-compatible endpoint** works even if the app has never met it —
  vLLM, LiteLLM, LM Studio, TGI, llama.cpp, SGLang, your own gateway, or a Splunk
  AI Tier BYOLLM endpoint (`openai_compatible`, §5.3).
- **Local and private models are first-class**, not an afterthought: Ollama ships
  seeded at $0, and an air-gapped gateway is a supported deployment, not a
  workaround.

This matters commercially. Splunk AI Assistant runs on Splunk's model on Splunk's
terms. Adjutant runs on **your** model, under **your** contract, in **your**
region — including one on a box in your own rack that no packet leaves.

---

## 2. The nine providers

`LlmProviderKind` is the closed set, and every one of them routes to a real
adapter.

**Table 1 — Providers**

| Kind | Label | Adapter dispatched | Catalogue `runtime_adapter` | Default endpoint | Seeded models |
|---|---|---|---|---|:---:|
| `anthropic` | Anthropic | `anthropicAdapter` | `anthropic_messages` | `https://api.anthropic.com/v1/messages` | 5 |
| `openai` | OpenAI | `openAiCompatAdapter` | `openai_chat` | `https://api.openai.com/v1/chat/completions` | 6 |
| `azure_openai` | Azure OpenAI | `openAiCompatAdapter` | `azure_openai` | `https://<resource>.openai.azure.com/` | 4 |
| `gemini` | Google Gemini | `geminiAdapter` | `gemini` | `https://generativelanguage.googleapis.com/v1beta/models` | 2 |
| `groq` | Groq | `openAiCompatAdapter` | `openai_chat` | `https://api.groq.com/openai/v1/chat/completions` | 3 |
| `bedrock` | AWS Bedrock | `bedrockAdapter` | `bedrock` | `https://bedrock-runtime.<region>.amazonaws.com` | 3 |
| `openrouter` | OpenRouter | `openAiCompatAdapter` | `openrouter` | `https://openrouter.ai/api/v1/chat/completions` | 4 |
| `ollama` | Ollama | `openAiCompatAdapter` | `ollama` | `http://localhost:11434/api/chat` | 4 |
| `openai_compatible` | *(the escape hatch)* | `openAiCompatAdapter` | `openai_chat` | **you supply it** | 0 — by design |

> **The two adapter columns are not the same thing**, and conflating them will
> mislead you. `runtime_adapter` is a **catalogue label** carried by discovery and
> seed rows for provenance. The adapter actually *dispatched* is chosen from
> `provider_kind` alone. Ollama
> and OpenRouter label themselves `ollama` / `openrouter` but are called through
> the OpenAI-compat adapter, because that is the shape they speak on the wire.

Only **four adapters** exist — Anthropic, OpenAI-compatible, Gemini and
Bedrock — because **six of the nine kinds** speak OpenAI's chat-completions
shape. That is why adding an
OpenAI-compatible vendor costs almost nothing.

### 2.1 Connecting one

Settings → **LLM configurations** → **Add connection** runs a four-step wizard: *Choose an
AI service* → *Enter connection details* → *Test connection* → *Review and
create*.

The test is a ten-rung ladder with plain-English stage labels —
"Finding the server", "Asking what sign-in it wants", "Finding models that work",
"Asking a first question", "Testing Splunk actions". Each rung says what it is
waiting on, so a stall names its own cause instead of producing a red box.

**"Finding models that work" is evidence, not a gate**. A
provider that publishes no model list is *not* a failure — the stage reports
`not_applicable` with "This provider publishes no model list to read." A
configured model that is *missing* from a list the provider does publish is
reported plainly rather than silently accepted.

> **Azure asks twice.** Microsoft documents two data-plane list routes and a
> gateway implements whichever its author chose. Answering 404 on one is not
> evidence about the other, so after a refusal the wizard asks the second route
> before concluding. One
> extra GET, only after a refusal, only on Azure. Without it, a gateway that returns
> 404 for the first route would be reported as publishing no models at all.

> **Gemini picks a model that answers.** Google lists models that a new API key
> cannot use ("no longer available to new users"), and a listed model can be busy.
> When you name no model, the wizard reads the whole list, then asks up to three
> chat models the first question: Flash before the others, stable before preview,
> newest first. It uses the first that answers, and says which it passed over and
> why, for example "gemini-3.8-flash was busy (503); using gemini-3-flash-preview".
> When none of the three answers, the check fails, lists each model with its
> reason, and asks you to name one. A model you name yourself is used as given.

### 2.2 Call modes

Every configuration picks one (`call_mode`, default `splunk_proxy`):

| Mode | Path | When |
|---|---|---|
| `splunk_proxy` | browser → splunkd → provider | **The default and the right answer.** The key never reaches the browser; private endpoints and CORS-refusing providers work. |
| `browser_direct` | browser → provider | Only where CORS is known to work — Anthropic, Ollama, OpenRouter. |

A row saved without a call mode reads as `splunk_proxy`, deliberately: defaulting an
unknown row to a browser call is the worse of the two guesses, because most
providers refuse a browser outright, a private endpoint is not reachable from a
desktop at all, and the key would have to travel to the browser to even try.

---

## 3. The shipped model catalogue

70 rows, all `scope = global`: the current models each provider offers, and the older, deprecated
and retired ones kept with their status so an upgrade learns of it. Rows the LiteLLM snapshot of
2026-11-03 prices carry `price_source = litellm_snapshot` and that date; the OpenRouter rows carry
OpenRouter's own list prices of that day; rows the list no longer prices keep their earlier price
and its date. 20 rows carry long-prompt prices (§3.0.1).

From 2.8.3 the models of Anthropic, OpenAI and Google Gemini that Adjutant's agents can use are
priced from the vendor's own pricing page, read on 13 November 2026, and say so (*"Anthropic pricing
page, read 13 Nov 2026"*); the pages carry no date of their own. A model a page does not list keeps
its LiteLLM price and is labelled as such, as are Azure OpenAI (Microsoft's prices depend on region and
contract), Bedrock and Groq. Gemini 2.0 Flash is not on Google's page and keeps its earlier price.
`mixtral-8x7b-32768` is retired (Groq no longer lists it) and hidden from the pickers.

### 3.0 Where the prices come from

Where a vendor publishes its prices, the price is the **vendor's own** (2.8.3): Anthropic's,
OpenAI's and Google's pricing pages, read by us and shipped in the pack
(`default/data/seeds/vendor_prices.json`, with the page and the date it was read, re-read every
release; never fetched while you work). Other list prices come from the **LiteLLM community list**
(BerriAI/litellm `model_prices_and_context_window.json`, MIT licence; the notice is in the app's
`THIRD_PARTY_NOTICES.md`). These are community-maintained list prices and can differ from what
your provider invoices.

- **Precedence.** A price an administrator sets (**Set price**) always wins and is never
  changed by a fetch. Then the vendor's own page, which **Refresh prices** never changes. Then the
  price fetched from the list, then the shipped pack, then unknown.
- **Price source** (Models tab) says which: *"Anthropic pricing page, read 13 Nov 2026"*, *"LiteLLM
  community list, fetched …"*, *"Shipped price pack (LiteLLM community list of …)"* or *"Set by an
  administrator"*.
- **Refresh prices** (Models tab, administrators, every licence tier) fetches the list and
  reports how many prices were updated, new and unchanged. Every live discovery sweep (§9)
  refreshes prices too. A failed fetch (no internet access, a proxy, an invalid or changed
  list) changes no price and says why.
- **How a new model gets a price.** On Professional and above, model discovery (§9) adds every
  model the provider lists, and the same run prices the new rows from the LiteLLM list, so a model
  the provider adds later is listed and priced once the list has it. **Refresh prices** on its own
  prices the rows the catalogue has; it never adds one ("new" counts models that had no price
  before). On the Free edition the shipped pack is the catalogue, so a model added later has no row
  until a newer release.
- **No unknown price is borrowed.** A model without a known price has no cost: calls to it are
  recorded with their tokens and shown as "cost unknown", never at another model's rate. For
  Gemini the Console's own cost figures read the catalogue only (from 2.8.3), the same rates the
  server records.
- **One price per model.** A price that changes on a later date is not held in advance. Google
  doubles the Gemini 3.8 Flash and Gemini 3.6 Flash prices on 1 January 2027 (input $1.50,
  output $7.50, cache $0.15 per 1,000,000 tokens); until a refresh or a newer pack carries the new
  prices, calls after that date are recorded at the 2026 prices.
- **Mapping.** Chat models only; input, output, cache-read and cache-write prices, converted to
  USD per 1,000,000 tokens. Each provider is matched under its own name in the list (OpenAI and
  Anthropic by model id, Azure as `azure/<id>`, Gemini as `gemini/<id>`, Bedrock by model id,
  Groq as `groq/<id>`). A missing price is never read as 0. OpenRouter keeps the prices its own
  discovery returns; Ollama models are free.
- **Dated ids.** A model id with a release date (`claude-haiku-4-5-20251001`,
  `gpt-4o-mini-2024-07-18`) that has no price of its own uses the price of its alias
  (`claude-haiku-4-5`), shown as inherited: "$1/$5 per MTok, from claude-haiku-4-5".
- **Long-prompt prices.** Some models charge more when a request's prompt is longer than a set
  size (§3.0.1). Each model call is priced on its own prompt (input plus cache read plus cache
  write tokens): a call whose prompt is longer than the threshold pays the long-prompt price for
  the whole call, and the other calls of the same request keep the normal price. A rate the list
  gives no long-prompt price for (for example `gpt-5.4`'s cache write) stays the normal one.
  Refresh prices updates the long-prompt prices with the others, and removes one the list no
  longer gives. Model pickers and the Models tab show such a model's price as "from $x". Only the
  standard prices are used; the list's batch, flex and priority prices are not.
- **A price you set is flat.** Set price applies one price at every prompt length; the list's
  long-prompt prices are not used for that model, and the dialog says so.
- **After an upgrade.** An install that refreshed its prices after 3 November 2026 keeps those
  prices, and gets the long-prompt prices at its next refresh.
- **Offline and air-gapped installs** keep the shipped pack. To fetch from an internal mirror,
  set `source_url` in `[model_prices]` of `itmip_ai_workbench.conf` (https; plain http only with
  `allow_http = true`), with `proxy_url`, `proxy_credential_ref` and `tls_ca_pem_ref` when the
  fetch goes through a proxy or a private CA. The fetch times out after 20 seconds and refuses a
  list over 20 MB.

**All prices are USD per 1,000,000 tokens.** A non-USD row is rejected at write
time — the seed loader skips it, and the override endpoint refuses it.

### 3.0.1 Long-prompt prices

The price that applies to a model call whose prompt is longer than **Above** tokens, USD per
1,000,000 tokens; "base" means the normal price of §3.1–§3.8 applies to that rate.

| Provider | Model | Above | In | Out | Cache read | Cache write |
|---|---|--:|--:|--:|--:|--:|
| anthropic | `claude-haiku-5-5` | 100K | 0.5 | 2.5 | 0.05 | 0.625 |
| bedrock | `anthropic.claude-haiku-5-5` | 100K | 0.5 | 2.5 | 0.05 | 0.625 |
| openai | `gpt-6-astra` | 272K | 20 | 75 | 2 | 25 |
| openai | `gpt-6.1-sol` | 272K | 4 | 15 | 0.2 | 5 |
| openai | `gpt-6.1-terra` | 272K | 2 | 7.5 | 0.1 | 2.5 |
| openai | `gpt-6-luna` | 272K | 0.2 | 0.75 | 0.02 | 0.25 |
| openai | `gpt-5.4` | 272K | 5 | 22.5 | 0.5 | base |
| azure_openai | `gpt-6-astra` | 272K | 20 | 75 | 2 | 25 |
| azure_openai | `gpt-6.1-sol` | 272K | 4 | 15 | 0.2 | 5 |
| azure_openai | `gpt-6.1-terra` | 272K | 2 | 7.5 | 0.1 | 2.5 |
| azure_openai | `gpt-6-luna` | 272K | 0.2 | 0.75 | 0.02 | 0.25 |
| azure_openai | `gpt-5.6-sol` | 272K | 8 | 30 | 0.8 | 10 |
| azure_openai | `gpt-5.6-terra` | 272K | 4 | 18 | 0.4 | 5 |
| azure_openai | `gpt-5.6-luna` | 272K | 0.4 | 1.8 | 0.04 | 0.5 |
| azure_openai | `gpt-5.4` | 272K | 5 | 22.5 | 0.5 | base |
| gemini | `gemini-2.5-pro` | 200K | 2.5 | 15 | 0.25 | base |
| gemini | `gemini-3.1-pro-preview` | 200K | 4 | 18 | 0.4 | base |

### 3.1 Anthropic

The only provider whose rows carry full capability flags (`tools`, `vision`, `prompt_cache`,
`reasoning`). Context and output limits come from the price list (1M context and 128K output on
the 5.5 line and Fable 5.1). Claude Haiku 5.5 costs five times as much for a prompt longer than
100K tokens (§3.0.1).

| Model | Display | In | Out | Cache read | Speed | Classes |
|---|---|--:|--:|--:|---|---|
| `claude-fable-5-2` | Claude Fable 5.2 | 8 | 40 | 0.2 | slow | premium, reasoning, large_context |
| `claude-fable-5-1` | Claude Fable 5.1 | 10 | 50 | 0.25 | slow | premium, reasoning, large_context |
| `claude-opus-5-5` | Claude Opus 5.5 | 4 | 20 | 0.2 | slow | premium, reasoning, large_context |
| **`claude-sonnet-5-5`** | Claude Sonnet 5.5 | 2 | 10 | 0.1 | balanced | balanced, **safe_default**, large_context |
| `claude-haiku-5-5` | Claude Haiku 5.5 | 0.1 | 0.5 | 0.01 | fast | cheap, large_context |

**Older, still served:** `claude-fable-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-sonnet-4-6`, `claude-haiku-4-5`. Kept and priced for the connections that use them; the shipped defaults are the models above.

`claude-sonnet-5-5` is the app's floor in every sense: the bootstrap config, the
Anthropic default, and the hard-coded last rung of the resolution ladder.

### 3.2 OpenAI

| Model | In | Out | Cache read | Speed | Classes |
|---|--:|--:|--:|---|---|
| `gpt-6-astra` | 10 | 50 | 1 | slow | premium, reasoning, large_context |
| `gpt-6.1-sol` | 2 | 10 | 0.1 | balanced | balanced, reasoning, large_context |
| `gpt-6.1-terra` | 1 | 5 | 0.05 | fast | balanced, large_context |
| `gpt-6-luna` | 0.1 | 0.5 | 0.01 | fast | cheap, large_context |

**Older, still served:** `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna` (from 2.8.3, at OpenAI's own prices), `gpt-5.4`, `gpt-5.4-mini`. Kept and priced for the connections that use them; the shipped defaults are the models above. OpenAI states `gpt-5.6-sol`'s price (4 / 20) as promotional until 30 November 2026; one price per model is held, so after that date calls are recorded at it until a refresh or a newer pack.

**Deprecated by the provider:** `gpt-4o-mini` (retires 2027-01-14; replacement `gpt-6-luna`), `gpt-4o` (retires 2027-01-14; replacement `gpt-6-luna`), `gpt-4.1` (retires 2027-01-14; replacement `gpt-6-luna`), `gpt-4.1-mini` (retires 2027-01-14; replacement `gpt-6-luna`).

Every GPT-5 and later model, these included, takes the reasoning-parameter rule in §7.

### 3.3 Azure OpenAI

| Model | In | Out | Cache read | Speed | Classes |
|---|--:|--:|--:|---|---|
| `gpt-6-astra` | 10 | 50 | 1 | slow | premium, reasoning, large_context |
| `gpt-6.1-sol` | 2 | 10 | 0.1 | balanced | balanced, reasoning, large_context |
| `gpt-6.1-terra` | 1 | 5 | 0.05 | fast | balanced, large_context |
| `gpt-6-luna` | 0.1 | 0.5 | 0.01 | fast | cheap, large_context |

**Older, still served:** `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-5.4`, `gpt-5.4-mini`. Kept and priced for the connections that use them; the shipped defaults are the models above.

**Deprecated by the provider:** `gpt-4o-mini` (retires 2027-04-14), `gpt-4o` (retires 2027-01-14; replacement `gpt-5.1`).

> **The `model` field must equal YOUR deployment name**, not the SKU. Azure puts
> the deployment in the URL and leaves the model field empty on the wire, which
> is why a price override may be keyed on `underlying_model` (the SKU) to fan out
> across every deployment of it (§10).

Since 2.4.x the app **discovers the endpoint** rather than making an admin
assemble prefix + deployment + api-version by hand.
That hand assembly is where Azure OpenAI behind API Management or behind a
private endpoint most often goes wrong: the credentials test green and every run
returns a 404 that looks like an auth fault.

### 3.4 Google Gemini

| Model | In | Out | Speed | Classes |
|---|--:|--:|---|---|
| `gemini-3.8-flash` | 0.75 | 3.75 | fast | balanced, large_context |
| `gemini-3.5-flash-lite` | 0.3 | 2.5 | fast | cheap, large_context |

**Older, still served:** `gemini-3.6-flash`, `gemini-3.1-flash-lite`. Kept and priced for the connections that use them; the shipped defaults are the models above.

**Also priced (from 2.8.3):** `gemini-3-flash-preview` (0.5 / 3), `gemini-2.5-flash-lite` (0.1 / 0.4) and
`gemini-3.1-pro-preview` (2 / 12, with a long-prompt price above 200K tokens, §3.0.1). A new Gemini API
key is refused some listed models; `gemini-3-flash-preview` is one the setup wizard can choose for it (§2).

**Deprecated by the provider:** `gemini-2.5-pro` (retires 2026-12-01; replacement `gemini-3.8-flash`),
`gemini-2.5-flash` (retires 2026-12-01; replacement `gemini-3.5-flash-lite`; already refused to new API
keys). From that date Google sends their requests to the replacement and bills them at its price.

**Retired:** `gemini-2.0-flash` (retired 2026-06-01; replacement `gemini-3.6-flash`). Hidden from every model list.

Google shut `gemini-2.0-flash` down on 1 June 2026. Google names `gemini-3.6-flash` as its
successor; a connection on it is switched to `gemini-3.8-flash`, the newest Flash, at the same price.

Carries a **free-tier caveat** shown under the provider picker: free-tier keys can
return zero quota, which presents as a broken connection rather than a billing
limit.

### 3.5 Groq

| Model | In | Out | Speed | Classes |
|---|--:|--:|---|---|
| `openai/gpt-oss-120b` | 0.15 | 0.6 | fast | balanced |
| `openai/gpt-oss-20b` | 0.075 | 0.3 | fast | cheap |

**Deprecated by the provider:** `llama-3.3-70b-versatile` (retired 2026-08-16; for some accounts or regions; replacement `openai/gpt-oss-120b`), `llama-3.1-8b-instant` (retired 2026-08-16; for some accounts or regions; replacement `openai/gpt-oss-20b`).

**Retired:** `mixtral-8x7b-32768`. Hidden from every model list.

The two GPT-OSS rows are priced from the LiteLLM list. Groq retired the two Llama rows for free and
developer accounts on 16 August 2026; enterprise contracts keep them. Also carries a free-tier caveat: **Groq's free tier is 12K tokens/minute, smaller
than a single typical Adjutant request.** A free Groq key will look broken under
normal use. This is a rate limit, not a fault.

### 3.6 AWS Bedrock

| Model | In | Out | Speed | Classes |
|---|--:|--:|---|---|
| `anthropic.claude-opus-5-5` | 4 | 20 | slow | premium, reasoning |
| `anthropic.claude-sonnet-5-5` | 2 | 10 | balanced | balanced |
| `anthropic.claude-haiku-5-5` | 0.1 | 0.5 | fast | cheap |

**Deprecated by the provider:** `anthropic.claude-3-5-sonnet-20241022-v2:0` (retires 2026-11-13; for some accounts or regions), `meta.llama3-70b-instruct-v1:0` (retires 2027-03-30; for some accounts or regions).

**Retired:** `anthropic.claude-3-5-haiku-20241022-v1:0` (retired 2026-06-19; for some accounts or regions). Hidden from every model list.

Same Claude models, AWS-billed, inside your AWS account and region, called through the region's
inference profile (the wizard finds the right one). Bedrock's own prices are not on AWS's page as
per-token figures; the rows carry the LiteLLM list's. Signed with
SigV4; credentials come
from the standard ladder (task role → env → IMDS → static keys). Bedrock is
**proxy-only** — there is no browser-direct path.

### 3.7 OpenRouter

| Model | In | Out | Speed | Classes |
|---|--:|--:|---|---|
| `anthropic/claude-sonnet-5.5` | 2 | 10 | balanced | balanced |
| `openai/gpt-6-luna` | 0.1 | 0.5 | fast | cheap |
| `google/gemini-3.8-flash` | 0.825 | 4.125 | fast | cheap |
| `openrouter/auto` | 1 | 3 | balanced | balanced |

**Deprecated by the provider:** `openai/gpt-4o-mini`.

**Retired:** `anthropic/claude-3.5-sonnet` (retired 2026-11-03), `google/gemini-2.0-flash` (retired 2026-11-03). Hidden from every model list.

`openrouter/auto` routes to whichever provider OpenRouter thinks fits the prompt,
so **its price is variable** and the seeded 1/3 is an average, not a rate. Because the model behind
it is not known, Adjutant AI does not offer it (§3.10); from 2.8.3 a new OpenRouter connection
defaults to `anthropic/claude-sonnet-5.5`.
OpenRouter is also the **only provider whose discovery returns real prices**
(§9).

### 3.8 Ollama — local and private

| Model | In | Out | Speed | Classes |
|---|--:|--:|---|---|
| `gemma4:e4b` | 0 | 0 | fast | local, private, cheap |
| `ministral-3:14b` | 0 | 0 | fast | local, private |
| `qwen3.8:27b` | 0 | 0 | balanced | local, private |
| `llama4:16x17b` | 0 | 0 | slow | local, private |

**Older, still served:** `llama3.1:8b`, `llama3.1:70b`, `mistral-nemo`, `qwen2.5:14b`.

Zero-cost because you already own the hardware. `gemma4:e4b` runs on a laptop
GPU; `llama4:16x17b` (67 GB) needs a real one. All four call tools. This is the path for an environment where
prompt content may not leave the building.

`qwen3.8:27b` (the default for a new Ollama connection) and `llama4:16x17b` are supported. The smaller
models named above are too small for its prompts and tools, and the Models tab lists them with that
reason (§3.10). A connection that already uses one keeps working. From 2.8.4, any other model you have
pulled can be chosen too: it is *Not rated*, and the setup wizard uses it once its live tool check
passes for that model. When you name no model, the wizard picks a supported one first.

### 3.9 Model families and retired models

**A connection can follow a family.** On Anthropic (Opus, Sonnet, Haiku, Fable), OpenAI (Astra, Sol,
Terra, Luna) and Gemini (Flash, Flash-Lite), a connection can name a family, for example "Claude
Sonnet (latest)", instead of a version. It then uses the newest version of that family the
catalogue holds and prices, and moves when a newer one arrives. A version you pick yourself stays
pinned. Azure deployments, Bedrock, Groq, OpenRouter, Ollama and OpenAI-compatible endpoints have no
families. On upgrade to 2.8.0, a connection on a model of a family moves to that family's newest
version. Older names join their line: a dated Anthropic version (`claude-haiku-4-5-20251001`) is its
family; for OpenAI, `gpt-4o-mini`, `gpt-4.1-mini`, `gpt-4.1-nano` and `gpt-5.x-mini` join Luna
(OpenAI's named replacement for them), and `gpt-4o`, `gpt-4.1` and `gpt-5.x` join Sol, the same price
class. The o-series (`o3`, `o4`) is its own line; the release ships no member, so such a connection
moves only once discovery finds and prices a newer one.

**A retired model is switched.** When a provider retires a connection's model, Adjutant AI moves the
connection to the model's family (newest version) or to the replacement the provider names, as soon
as that model is priced. A retirement the provider applies to some accounts or regions only is
switched when model discovery confirms this account lost the model. An Azure deployment is never
switched, because its name says nothing about the model behind it; you are told to update the
deployment in Azure.

**You are told.** Every move is written to the connection (`model_switched_from`,
`model_switched_at`, `model_switch_reason`, and `updated_at`, its last-changed time), recorded in
the change log and the governance events,
and listed in one Splunk system message: the connection, the old and new model, and the new price.
A connection that cannot be moved (no named replacement, or a family with no priced version) is
named in a second message.

---

### 3.10 Models that handle Adjutant's agents (2.8.3)

Adjutant AI offers only models that can handle its prompts and tool use: the setup wizard, the
Console's Model picker and the **Available in Console** switch follow one table,
`default/data/agent_ready_models.json`. Most small and cheap models cannot, and are not offered on any
edition.

| Verdict | When | Offered |
|---|---|---|
| **Supported** | The model is on the table's list for its provider (for example the Claude 5.x, GPT-6, Gemini Flash and Pro models, `openai/gpt-oss-120b`, `qwen3.8:27b`). A known context window under 64,000 tokens makes it *Not supported*. One under 128,000 tokens is still offered, and the Models tab says *"it works, but a long investigation may not fit."* | Yes |
| **Not supported** | The table names it, with the reason (*"Flash-Lite class: too small for agents."*, *"Too small for agents (8B)."*, *"Mini class: too small for agents."*), or it is retired. | No |
| **Not rated** | It is on neither list, for example a model the provider released after this version. | No, except where no list can rate a model: an Azure OpenAI deployment whose model cannot be read, a model on an OpenAI-compatible server, and (from 2.8.4) an Ollama model are used once the wizard's live tool check passes, and stay *Not rated* in the Models tab. A known context window under 64,000 tokens makes a model that is not rated *Not supported* too. |

- **The Models tab lists every model**, the ones discovery finds too, each with its verdict and
  reason, and its price or *price unknown* with why.
- **The setup wizard** tries only supported models when it picks one, so a busy or retired model falls
  through to the next supported one; a model you name that is not supported stops the check with the
  supported models your account lists. Where *Not rated* models may be used (above), it still picks a
  supported one first when your account lists one.
- **A connection that already uses a model that is not supported keeps working**: its own Console
  picker, its unattended runs and its alerts are unchanged. The Connections list flags it: *"Not
  supported for agents; choose a supported model."* The wizard saves no new one.
- **Defaults**: a new Ollama connection defaults to `qwen3.8:27b` and a new OpenRouter connection to
  `anthropic/claude-sonnet-5.5`; `gemma4:e4b` and `openrouter/auto` are not supported.

## 4. How a model gets chosen

### 4.1 The model lives on the LLM configuration — nowhere else

This is the single most important thing to understand, and it surprises people:

> **There is no model field per governed agent, per Skill or per agent job.** A
> model is pinned on an **LLM configuration**, and everything else selects a
> *configuration*.

Verified across the surfaces where you would expect to find one: the 90 rows of
`default/data/seeds/itmip_ai_use_cases.json` and the 52 of
`itmip_ai_skills.json` carry no `model`, `provider` or `llm_*` key, and neither
`[itmip_ai_use_cases]` nor `[itmip_ai_skills]` declares one in
`default/collections.conf`. The unattended queue pins `llm_config_id`
(`collections.conf:788`), an agent job pins `llm_config_id`, and the RCA ask
action pins `llm_config_id`. All of them
choose a configuration; the configuration chooses the model.

**Per-Org / per-BU model selection therefore works through config scoping.** A
configuration is scoped to tenants via `tenants` (or legacy
`org_short` + `bu_short`), resolved server-side by `config_tenants()` and mirrored in the browser.
Give a BU its own configuration and you have given it its own model.

### 4.2 The resolution ladder

When nothing explicit was selected — an unattended run, an empty or
misconfigured catalogue — `safe_default_model()` resolves one. It **never dead-ends**, and returns the rung it landed on so drift
is visible:

| Rung | `source` | Rule |
|---|---|---|
| 1 | `safe_default` | An active row for this provider tagged `safe_default`. |
| 2 | `balanced_cheapest` | Cheapest active row classed `balanced` **whose `price_status` is `known`**. |
| 3 | `active_cheapest` | Cheapest active row **whose `price_status` is `known`**. |
| 4 | `active_any` | Any active row at all — the first rung an **unpriced** row can reach. |
| 5 | `shipped_floor` | `claude-sonnet-5-5`, hard-coded. |

> The `price_status = known` filter on rungs 2 and 3 is real and is
> **not in the function's own docstring**. It matters: a model you registered by
> hand without a price cannot be picked by price-based rungs at all, and is only
> reachable at rung 4. If you register a private-gateway model and want the
> runner to choose it, either give it a price or tag it `safe_default`.

The full unattended chain is
**explicit model → the config's `model` → catalogue `safe_default` for that
provider → shipped floor**,
and the runner emits a drift warning on stderr when it falls past `safe_default`.

A Console run has no override layer at all — it passes
`opts.config.model` straight through, and prices with the same value.

### 4.3 The browser's mirror is shorter

`catalogDefaultModel()` implements
**three** rungs — `safe_default` → cheapest `balanced` → first row — with **no
price-status filter and no shipped floor**. It feeds the UI's default when you
change provider in the config editor, so the
model the editor pre-fills and the model an unattended run would pick can differ
on the same catalogue. Server-side is authoritative.

### 4.4 The offline fallback

If the catalogue REST call fails or has not loaded, the frontend falls back to
`PROVIDER_DEFAULTS` — a hard-coded copy kept only for that case. **It is stale; see §12.2.**

> **The practical advice:** tag exactly one row `safe_default` per provider you
> actually use. Point it at your in-house gateway model and every unattended run
> routes there with zero per-call configuration. Today only one row in the whole
> shipped pack carries the tag (§12.4).

### 4.5 What restricts which models a user may pick

**The Console's model list, set by an administrator (2.7.5).** Each model on the Models tab has an
**Available in Console** switch. It decides which models users can pick in the Console model
picker, and the server enforces it: the LLM proxy refuses a Console request for a model that is
not available, with *"An administrator has not made &lt;model&gt; available in the Console."*

| Rule | Effect |
|---|---|
| A model not ready for Adjutant's agents (2.8.3, §3.10) | Never available, and its switch is disabled with the reason: an administrator cannot switch it on, and the proxy refuses it with *"&lt;model&gt; is not supported for Adjutant's agents: it is not on the list of models that handle Adjutant's prompts and tools."* |
| A configuration's own model | Always available, and its switch is locked on: a user never faces an empty picker for their configuration. This holds for a model that is not ready for agents too; the Connections list flags such a connection. |
| An administrator's choice | Decides for every other model, including switching a provider's recommended model off. Every change is audited (`console_model_availability`) when the Org has an audit index; see AUDITING §4. |
| No choice made | On for the provider's recommended model, off for every other model. This is the starting state after an upgrade, and the state of every model a discovery run finds later. |
| Unattended runs | Not affected: the agent runner uses its configuration's model. |
| `browser_direct` configurations | They never reach the proxy, so the check runs **in the browser only and is not server-enforced**: the picker hides the model and the Ask is refused before it is sent. |

The setting is global (one list for every Organisation). A model switched off can still be called
for up to 15 seconds by a proxy worker that read the list just before the change.

Other mechanisms, which are status and advice rather than policy:

| Mechanism | Effect |
|---|---|
| `model_status = retired` | Dropped by the read handler, the bootstrap slice, and the browser cache. Pass `include_retired` to see them. |
| Bootstrap slice | Also drops any provider kind with no configuration — you only see models you could actually call. |
| `deprecated` / `preview` | A badge. Nothing more. |
| Health check | `selected_model_available` fails on retired, warns on deprecated or absent. **Advisory — it never blocks a call.** |
| Config-collection ACL | `itmip_llm_configs` is write `[admin, sc_admin]`. A non-admin cannot create a configuration and therefore cannot pin a model. |

Licence gates apply to *catalogue features* (`live_model_discovery`, `model_catalog_overrides`) —
**never to which model you may run**.

---

## 5. Adding a model the app does not ship

Three routes, in increasing order of "the app has never heard of this".

### 5.1 Let discovery find it

If the model is a new SKU from a provider you already have configured, run
Models → **Refresh from providers** (or wait for the 6-hourly sweep). It appears
with `discovery_source = live_provider`. Requires Professional+ (§9).

### 5.2 Register it by hand

Models → **+ Register model** (a dialog: Cancel or Register). Writes a catalogue row with
`discovery_source = admin`, which the seed job and every discovery sweep are
forbidden to overwrite. Use this for a restricted Azure deployment, a private
gateway model, or anything a list endpoint will not admit exists. Give both prices or
neither; with neither the row is listed with its price unknown. For
`openai_compatible`, choose the connection that serves the model; the context
window you give then applies to that connection only. Requires admin **and**
Enterprise (`model_catalog_overrides`).

### 5.3 `openai_compatible` — the endpoint the app has never met

The ninth provider kind, added in 2.5.x, covers **vLLM, LiteLLM, LM Studio, TGI,
llama.cpp, SGLang, a customer's own gateway, and a Splunk AI Tier BYOLLM
endpoint**. It is defined by what the app does *not* know about it, and it is
deliberately **last in the wizard's card list**: an admin who recognises their
provider by name should use that card, which has real signatures, real prices and
a real model list behind it.

**You fill in three things**:

| Field | The wizard's own words |
|---|---|
| `endpoint` | "The address of the endpoint, such as `http://vllm.internal:8000/v1`" — plain HTTP in the example on purpose; vLLM, LM Studio and llama.cpp serve it by default. |
| `api_key` | "A key or token, if the endpoint needs one. Many self-hosted servers do not, and the test finds out." |
| `model` | "The model name, if the endpoint publishes no list." |

Everything else is **probed rather than asked**:

- **Auth style** — none, then Bearer, then `api-key`.
  **No-auth is tried first**, because many self-hosted servers accept anything
  including nothing, so asking "what auth?" first gets a confident wrong answer.
  The style that worked is written onto the record as `compat_auth_style`.
- **URL shape** — normalised across four paste shapes, **keeping a gateway path
  prefix**, which the Azure path deliberately throws away. Getting that backwards
  was a real 2.4.1 bug.
- **Tool calling is actually verified**, uniquely for this kind:
  *"Only asked of an endpoint the app has never met — for the eight known
  providers a tool call that exists is one the dispatcher can run."*

> **The card carries its own warning, and it is honest**:
> *"This is the least tested path in the app… Tool calling is the thing most
> likely to be missing… If you run Ollama, use the Ollama card instead."* The
> failure modes are also separated for you: "the server does not implement tool
> calling" (fix: a different server build) is a different problem from "the model
> will not call tools" (fix: a different model on the same endpoint).

There is no seeded model list and no discovery connector (§12.6), so these models
carry `price_status = unknown` until you register a price (§10). Usage is still
recorded **with real token counts and a null cost rather than a fabricated
figure**,
and the run is never blocked.

---

## 6. Authoritative cost

`bin/itmip_llm_pricing.py` resolves unit rates from the catalogue and computes
cost **server-side**, so the stored figure does not trust the browser.

- `itmip_llm_usage_log.py` and `itmip_llm_audit.py` (the `llm_response` event)
  recompute `cost_usd` from the catalogue using the request's token counts
  (input, output, cache read and cache write), and
  **freeze the unit rates and their provenance onto the event**:
  `unit_input_price`, `unit_output_price`, `unit_cache_read_price`,
  `unit_cache_write_price`, `currency`, `price_source`, `price_status`,
  `price_as_of`, `catalog_version`. A Console call is priced by the model it
  ran: the configured one, else the one the provider reported.
- `itmip_llm_agent_runner.py` stamps the same authoritative cost onto unattended
  runs.
- A dated model id that has no priced row of its own is priced from its alias:
  `claude-haiku-4-5-20251001` from `claude-haiku-4-5`, and
  `gpt-4o-mini-2024-07-18` from `gpt-4o-mini`. A row marked known whose input or
  output price is blank counts as unknown, not as free; a stated price of 0 is free.
- The browser's figure is a **preview**, priced by the model that ran, and used
  only when the catalogue cannot price the model.
- Each usage event says where its cost came from in `cost_source`: `catalog`,
  `client_preview` or `unknown`.

Because rates are frozen per event, a price change re-prices only *future* turns —
**yesterday's recorded cost stays reproducible**. A model that neither the
catalogue nor the preview can price records token counts with
`price_status = unknown` and no `cost_usd` at all, never 0. It never blocks the
run. Tokens & Costs, History and AI Activity sum the known costs and show how many
calls, turns or runs had no price.

**Precedence when resolving a rate** (highest first):

1. Admin override (`price_source = admin_override`, `price_status = overridden`)
2. Live provider price from a discovery sweep
3. Existing pack / seed price
4. `unknown`

### 6.1 The disclaimer

Shown in the UI, and reproduced here because it is the honest position:

> Cost is an estimate based on the active Adjutant AI model catalogue. It may
> differ from provider invoices, regional pricing, enterprise contracts,
> discounts, or internal chargeback rules.

---

## 7. Token limits, and the reasoning-model rule

### 7.1 Output caps

An explicit `maxTokens` on the call always wins. Otherwise both adapters resolve
the cap the same way — **catalogue capability, clamped → name-pattern fallback**:

| Adapter | Catalogue step | Fallback when the catalogue gives nothing |
|---|---|---|
| **Anthropic** | `catalogMaxOutputTokens(model, "anthropic")`, clamped to 16384 | regex `(opus\|sonnet\|haiku\|fable)-[4-9]` or `claude-3-7` → 16384, else 8192 |
| **OpenAI-compatible** | `catalogMaxOutputTokens(model)` — searched **across providers**, since one adapter serves six kinds and same-id rows share a cap — clamped to 16384 | reasoning model → 16384, else 8192 |
| **Gemini** | `min(catalogMaxOutputTokens(…) \|\| 8192, 16384)` | 8192 |
| **Bedrock** | `min(catalogMaxOutputTokens(…) \|\| 8192, 16384)` | 8192 |

`catalogMaxOutputTokens()` guards on
`m && m.max_output_tokens`, so **a stored `0` is falsy and reads as "no row"** —
which is what makes §12.3 bite.

**`context_window` is never read by any adapter.** It is catalogue metadata for
display and planning; nothing enforces it at call time.

`SAFE_CEILING = 16384` is not arbitrary. The catalogue stores the model's
*capability* (Opus advertises 128K output), but 16384 stays safely below the
Splunk SDK's ~21K non-streaming 10-minute guard, so the browser's non-streaming
and fallback paths never throw "streaming required".

> **Why the floor is 8192 and not lower.** A smaller cap truncates large
> artifacts. A multi-panel dashboard's XML alone can exceed it, and when it does
> the model hits its limit **mid-`tool_use`**: the partial JSON loses the `xml`
> and `name` arguments, and the dashboard write fails with "name and xml are
> required". Observed on a 20-panel MITRE dashboard failing five times in a row.

> **26 of the 31 seeded rows carry `max_output_tokens = 0`** — every non-Anthropic
> row — so in practice those models resolve on step 2, not step 1 (§12.3).

### 7.2 The GPT-5 / o-series parameter rule

**The GPT-5 family and later (GPT-6 included) and the o-series answer HTTP 400 to
`max_tokens`** and require `max_completion_tokens` instead — on OpenAI, Azure OpenAI and OpenRouter
alike. The name rule is `gpt-5` to `gpt-9` or `o<digit>`; `gpt-35-turbo` keeps `max_tokens`.

Matched **by name**, with an Azure **deployment** name counting, because Azure
exposes no capability flag on this surface and deployments are conventionally
named after the model. An aggregator's provider prefix (`openai/gpt-5-mini`) is
stripped first, because the rule is about the model, not who is reselling it.

There is a second, less obvious half. A reasoning model **spends its completion
budget on hidden reasoning before it emits a single visible token**, so a cap
sized for the visible answer returns HTTP 200 with empty content — which reads as
"the model refused to answer" when the truth is "we did not let it think". Hence
`REASONING_CONTENT_FLOOR = 16384`: any caller
that reads content gets at least that. A cap of exactly `1` is left alone — that
is a status-only probe whose caller reads the HTTP code and never the text, and a
deliberately cheap probe stays cheap.

> **Why this is worth knowing.** The rule lives in two places, because the browser cannot
> call Python, and for a while only the browser knew it. An endpoint whose runs
> worked perfectly could then fail *Test connection* with a message that its URL
> was not a chat-completions URL, because every server-side probe was sending
> `max_tokens` and collecting a 400. The two halves are now pinned together by a test that
> reads the TypeScript source and fails the build if either side moves.

---

## 8. `preference_classes`

A CSV of selector hints on each catalogue row. The shipped pack sets sensible
defaults; an admin override survives later packs.
In the *Register model* dialog they are checkboxes. The server still accepts a class
not in this table, for older rows, and logs one warning per save naming it.

| Class | Meaning |
|---|---|
| `cheap` | Lowest cost; high-volume / simple tasks. |
| `balanced` | Everyday default — good price/quality. |
| `premium` | Highest quality; hardest reasoning. |
| `reasoning` | Strong multi-step reasoning. |
| `large_context` | Big context window. |
| `vision` | Image input. |
| `local` / `private` | Runs on your own hardware / network. |
| `safe_default` | **Where unattended runs route when nothing is selected.** Tag exactly one per provider. |

---

## 9. Live discovery

Discovery enriches the catalogue by reading each configured provider's
`list-models` endpoint. It is **additive** — never a runtime dependency of a
run, and the only part of the catalogue story the free tier lacks
(`live_model_discovery`, Professional+).

**Connectors** — `bin/llm_discovery/` mirrors the `bin/knowledge_connectors/`
contract: each module exposes `MODULE_NAME` / `PROVIDER_KIND` / `RUNTIME_ADAPTER`
plus `probe()` and `discover()`, and the loader isolates import failures so one
broken provider cannot break the sweep.

**Table 2 — Discovery connectors**

| Module | Provider kind | Endpoint | Returns price? |
|---|---|---|---|
| `anthropic.py` | `anthropic` | `GET /v1/models` | no |
| `openai.py` | `openai` | `GET /v1/models` (ids only) | no |
| `azure_openai.py` | `azure_openai` | `GET {endpoint}/openai/deployments` (deployment→SKU) | no |
| `gemini.py` | `gemini` | `GET /v1beta/models`, every page; the key in the `x-goog-api-key` header | no |
| `groq.py` | `groq` | `GET /openai/v1/models` | no |
| `openrouter.py` | `openrouter` | `GET /api/v1/models` | **yes** (per-token ×1e6 → USD/MTok) |
| `ollama.py` | `ollama` | `GET {endpoint}/api/tags` | n/a ($0 local) |
| `bedrock.py` | `bedrock` | — | **stub, always unavailable** (§12.5) |
| *(none)* | `openai_compatible` | — | **no connector** (§12.6) |

Eight modules are registered in the loader.

**Sweep** — the discovery sweep plans accounts from two sets: `GLOBAL_PROVIDERS` — anthropic, openai, gemini, groq, openrouter —
gets one account per provider that has ≥1 config, and `PER_ACCOUNT_PROVIDERS` —
azure_openai, ollama, bedrock — gets one per configuration.
`openai_compatible` is in **neither set**, so such a configuration is silently
skipped by `_plan_accounts()`. The sweep then
calls each module, applies the §6 pricing precedence, upserts
**merge-not-replace** (never clobbering `discovery_source = admin`), and marks
vanished models `missing_from_latest_discovery` — **it never deletes**. Each
sweep bumps `catalog_version` and writes one sanitised
`itmip_llm_model_catalog_runs` row plus one redacted telemetry event per account.
A provider whose list comes in pages (Gemini, from 2.8.3) is read to the last page,
at most 10. A page that fails, or a list longer than that, makes the sweep
*partial*, and a partial sweep marks nothing missing.

**Triggers** — scheduled input every 6h (`interval = 21600`), which checks the
capability *first* and no-ops below Professional; the refresh endpoint on demand;
and saving an LLM config fires a scoped, fire-and-forget refresh that never blocks
the save (a 403 on free/non-admin is swallowed).

**REST**

| Route | Method | Gate |
|---|---|---|
| `/itmip_llm/model_catalog` | GET | any authenticated user |
| `/itmip_llm/model_catalog/refresh` | POST | admin **and** `live_model_discovery` |
| `/itmip_llm/model_catalog/runs` | GET | admin (all tiers; empty below Professional) |

**Redaction** — `bin/llm_discovery/_common.py` never logs keys, tokens,
`Authorization` headers or credential-bearing URLs (a stored `?key=` is stripped
by `redact_url()`; since 2.8.3 no Gemini call puts its key in a URL); error bodies are reduced to class + HTTP status by
`sanitise_error()`, because provider bodies can echo auth; `account_ref` is the
opaque config `_key`, never an Org string.

> **Implementation note that will bite you.** `run_sweep()` is called both from
> the scripted input (where stdout is the event pipeline) and from the REST
> handler (where stdout carries the persistconn framing protocol). It therefore
> **collects** telemetry and returns it; only the scripted-input `main()` writes
> events to stdout. Writing telemetry to stdout from the REST path corrupts the
> reply with `bad character in reply size`.

---

## 10. Admin overrides, manual registration, the Models tab

**The catalogue read and the override overlay stay all-tiers; only AUTHORING is
gated** — admin role **and** `model_catalog_overrides` (Enterprise).

**Price overrides** live in a separate collection, `itmip_llm_price_overrides`,
kept apart from the catalogue so that **a discovery sweep can never destroy a
human correction**. They are applied as a top-precedence overlay at read time and
at cost-resolve time, stamping `price_source = admin_override` /
`price_status = overridden`. Deleting an override simply removes the overlay and
the discovered/seed price shows again — there is no destructive revert.

**Match mode:** an override keyed on `underlying_model` (the SKU) **fans out to
every deployment of it**; adding `model_id` makes it per-deployment and wins for
that one. All override prices are USD; non-USD is rejected at write.

**Manual registration** writes a catalogue row with `discovery_source = admin`,
never overwritten by the seed job or a sweep. Registering a model that is already
registered on the same connection changes only the fields the request names; `null`
clears one. `account_ref` is the key of a connection of the same provider, or
`global` (the default). `context_window` is a positive whole number, sent as a JSON
number; left out, `null` or 0 means that it is not known. For a connection's context, its own registration counts first, then a
`global` one; another connection's registration never does.

**REST** — `GET/POST/DELETE /itmip_llm/model_price_override`. GET lists
overrides and manual rows; POST with `kind=override` upserts an override and
`kind=manual_model` registers a catalogue row; DELETE takes `?kind=&_key=`.

### 10.1 The Models tab

**Admin-only.** It lived under Settings until 2.5.9 — older screenshots show it
there — and now has its own tab, because the catalogue,
discovery history, overrides and registration are a subject of their own and the
combined page read as a wall.

Header: *"Every model Adjutant knows about, where its price came from, and which
models a discovery run found. Prices here drive the estimates on Tokens & Costs;
an override you set outranks every other source."*

What is on it:

| Element | What it does |
|---|---|
| Provider tabs | One tab per provider that has models, plus **Discovery history**. (Before 2.7.5 a provider dropdown.) |
| The catalogue table | The provider's rows with price status, provenance, `price_as_of`, and a **⌛ staleness marker past 90 days**. |
| **For agents** column (2.8.3) | *Supported*, *Not supported* or *Not rated*, with the reason under it for a model Adjutant AI does not use (for example *"Flash-Lite class: too small for agents."*). Every model is listed, discovered ones too (§3.10). |
| **Context** column (2.8.4) | How many tokens the model accepts, and where that number came from: set by an administrator, read from the server, or from the model catalogue. A dash when it is not known. |
| **Available in Console** column | The switch described in [4.5](#45-what-restricts-which-models-a-user-may-pick). Locked on, with the configuration named in the tooltip, for a configuration's own model. Disabled for a model that is not ready for agents. |
| **Came from** column | Plain words — *Shipped* / *Discovered &lt;date&gt;* / *Admin* — instead of the raw `discovery_source` enum. |
| **Refresh from providers** | Runs a sweep now. 403s below Professional. |
| **Set price** *(per row)* | Opens the *Set price* dialog with that row's model filled in. Enterprise admins only. |
| **Discovery history** tab | Every sweep with its date and time (your local time, UTC in the tooltip), provider, trigger, status, models found, priced and the catalogue version. Every status other than ok carries a plain explanation from the run's own warnings, for example *"No API key is configured for this provider, so its models were not listed."* For Azure OpenAI, a partial run means *"No Azure account is configured for discovery, so its deployments were not listed."* Non-discovery tiers see an upgrade explainer instead. |
| *Price overrides* and *Registered models* | Two lists with **+ Set price** and **+ Register model**, and Edit and Delete per row. *Registered models* shows each model's connection. Each opens a dialog with labelled fields, the prices in US dollars per 1 million tokens, a worked cost example, and the server's own reason when a value is refused. Enterprise admins only; hidden otherwise, and the endpoint 403s regardless. |

Arriving from a specific LLM configuration opens that provider's tab and highlights
that configuration's default model (`initialProvider` / `focusModel`).

---

## 11. The collection, the schema, the seed

### 11.1 Collections

| Collection | Holds |
|---|---|
| `itmip_llm_model_catalog` | The catalogue. `_key` = `<provider_kind>::<account_ref\|global>::<model_id>` (non-key-safe characters sanitised in the `_key`; `model_id` keeps the real id). |
| `itmip_llm_catalog_meta` | Singleton `_key=seed` — the `seed_version` marker. |
| `itmip_llm_price_overrides` | Admin overrides, deliberately separate. |
| `itmip_llm_model_catalog_runs` | Sanitised discovery-run history; from 2.7.5 every warning of a run (`warnings`, a JSON list). |
| `itmip_llm_console_models` | The administrators' **Available in Console** choices, `_key` = `<provider_kind>::<model_id>`. Read `[ * ]` (the Console picker reads it), write `[ admin, sc_admin ]`; included in the KV backup. |

**ACL** (`metadata/default.meta`): catalogue **read `[ * ]`** — the bootstrap, the Console
and the dropdown read it as any authenticated user via the system token —
**write `[ admin, sc_admin ]`**. `export = none`.

### 11.2 Row schema

Grouped by what it is for:

- **Identity / routing** — `provider_kind`, `runtime_adapter`, `model_id`,
  `underlying_model`, `account_ref`, `scope`
- **Status** — `model_status`, `price_status`, `capability_status`
- **Limits** — `context_window`, `max_output_tokens`
- **Pricing** — `input_price`, `output_price`, `cache_read_price`,
  `cache_write_price`, `currency`, `pricing_extra`, `price_valid_until`
- **Provenance** — `price_source`, `price_as_of`, `pricing_pack_version`,
  `catalog_version`, `discovery_source`, `discovered_at`, `last_verified_at`,
  `created_at/by`, `updated_at/by`
- **Display** — `display_name`, `speed`, `preference_classes`, `modalities`,
  `capabilities`, `note`

Full list: the `[itmip_llm_model_catalog]` stanza in `default/collections.conf`.

### 11.3 Seeding

The catalogue seed job runs **once at startup** (`interval = -1`, `passAuth = admin`) and materialises the catalogue
**before any user interaction**, so a Console run is never the first reader. It is
idempotent and merge-not-replace:

- Reads `seed_version` from `itmip_llm_catalog_meta`. If the shipped
  `SEED_VERSION` is newer, or the catalogue is empty, it upserts; otherwise
  it no-ops.
- Merges onto existing rows, **never overwrites `discovery_source = admin`**, and
  **skips any non-USD row**.
- Emits one redacted `itmip:llm:seed` event — counts only, no keys or URLs.

**Bump `SEED_VERSION`** whenever you change the shipped seed, and keep it in step with the
`catalog_version` / `pricing_pack_version` baked into the rows.

> The first seed lands at the first start after install or restart —
> `collections.conf` and `inputs.conf` changes need a Splunk restart — **not**
> during the setup screen.

---

## 12. Known gaps and caveats

Verified against the code on 2026-09-22. These are real, and a few will surprise
you.

### 12.1 New models between releases

The catalogue ships the models that were current on the release date (2.8.0: Claude 5.5 and
Fable 5.1, GPT-6 and 6.1, Gemini 3.8 Flash, GPT-OSS on Groq). A model a provider releases later is
not in the shipped seed. On Professional and above, discovery finds it on the next sweep and the
price refresh prices it when the LiteLLM list carries it; a connection that follows a model family
(§3.9) then moves to it, announced. On every tier you can type the id into the model field; until it
is priced, its tokens are recorded with the cost shown as unknown, never as 0.

### 12.2 The offline fallback still carries the 3× Opus price

The offline `PROVIDER_DEFAULTS` fallback prices `claude-opus-4-7` at **$15/$75**, against the catalogue's **$5/$25** — the exact
error the catalogue was introduced to fix. It also does not list `claude-opus-4-8`
or `claude-fable-5` at all.

Impact is bounded: the recorded cost is computed server-side from the catalogue
(§6), so **billing figures are not affected**. What is affected is the browser's
pre-send *estimate* on a cold start or a failed catalogue fetch, which will read
3× high for Opus.

### 12.3 26 of 31 rows carry no context or output limits

Only the five Anthropic rows set `context_window` and `max_output_tokens`. Every
OpenAI, Azure, Gemini, Groq, Bedrock, OpenRouter and Ollama row has both at `0`,
so those models take the regex fallback in §7.1 rather than the catalogue value —
the cap-source ladder working as designed, but on its second rung for 84% of the
pack.

### 12.4 One `safe_default` in the entire pack

`claude-sonnet-5-5` is the only row tagged `safe_default`, though §8 advises one
per provider. For the other eight providers the ladder therefore always falls to
rung 2 (`balanced_cheapest`) or lower. That is a *working* outcome — the ladder
never dead-ends — but it means an unattended run on, say, Bedrock routes by price
rather than by your choice. **Tag one per provider you use.**

### 12.5 The Bedrock discovery stub's stated reason is out of date

The Bedrock discovery connector reports `discovery_not_implemented_sigv4` and its docstring says ListFoundationModels
"requires SigV4 request signing (IAM creds), which this app does not implement
in-process".

**It does now.** The app ships a general SigV4 signer and is already used for **Bedrock itself** in the
wizard, plus S3,
STS and Secrets Manager. The blocker named in the comment is gone; only the
connector has not been written. Bedrock models still come from the shipped pack
alone.

### 12.6 `openai_compatible` gets no discovery

There is no `bin/llm_discovery/openai_compatible.py`, **and the kind is absent
from both sweep sets**, so such a configuration is silently skipped rather than
attempted and reported. Models on a custom gateway must be registered manually
(§5.2) or typed in, and they stay `price_status = unknown` until someone sets a
price. Reasonable — the app cannot guess a gateway's rate card — but worth knowing
if you rely on cost reporting for an in-house endpoint.

### 12.7 Seven of nine providers are labelled "(preview)", and should not be

`implementation_status: "scaffold"` marks everything except `anthropic` and
`openai_compatible`, which renders a **"(preview)"** suffix in the provider
dropdown.

That one label is the flag's **only** consumer anywhere in the app. Nothing in
the dispatcher, proxy, wizard, licence tier or any handler reads it; it has no
functional effect. Meanwhile all nine kinds route to a real adapter (the
`default:` throw in `adapterFor` is unreachable), and each of the seven
"scaffold" kinds has a discovery connector, a probe-provider profile, and
provider-specific production handling.

The flag predates 1.7.0 and has been extended once since, only to add the ninth
entry. **The seven `scaffold` values have never been revisited.**

The result is upside-down: every Azure, OpenAI, Gemini, Groq, Ollama, OpenRouter
and Bedrock user reads "(preview)" next to a provider that has had years of
fixes from production use, while `openai_compatible`, described in its own wizard
card as *"the least tested path in the app"*, is one of the two marked `wired`.

### 12.8 A failover to a different provider still sends the first one's model id

A configuration can name an `on_failure_fallback` chain of other configurations
(`on_failure_fallback` on the configuration row). Failing
over swaps the endpoint, headers and credentials — but **the request body is
forwarded verbatim**; the fallback config's own `model` is
read only for telemetry.

So a chain whose members use **different models or providers** will send the
primary's model id to the secondary. Falling back between two configs on the same
model — a second region, a spare key — behaves correctly, and that is the common
shape. **Falling back across models or providers is the case to avoid**; it is a
defect, not a documented design.

---

## 13. Tests

| Area | Covers |
|---|---|
| **The reasoning-parameter rule** *(17 tests)* | The GPT-5/o-series `max_completion_tokens` rule, **and that the Python and TypeScript halves agree** — it reads the adapter source and fails the build when either side moves. |
| **Model detection on a gateway** *(16 tests)* | What the wizard can tell you about a model when the endpoint publishes no list. |
| **The credential check names a model** *(33 tests)* | The credential check must name a model — for half the providers nothing ever gave it one. |

These are part of the development test suite and are not shipped with the app.

---

## 14. Not in this release

Per-Org price overlays (the schema has `scope`, but only global and account
overrides are wired), pinning or rolling back a pricing-pack version, and an
in-app "newer pack available" notice. There is no Bedrock discovery connector
(§12.5).
