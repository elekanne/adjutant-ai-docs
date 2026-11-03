---
sidebar_position: 19
---

# Adjutant AI (formerly AI Workbench) — Release notes, full history

Every release in full: what is new, what changed and what was fixed, with the reasons. The short
summary for each release is on the Splunkbase listing.

**App version:** 2.7.6
**Last updated:** 2026-11-02

> **About version numbers.** Releases once numbered 0.10–0.13 were renumbered to
> 1.0–1.3 to reflect production maturity — no behaviour changed. The current release is
> **2.7.6**, a maintenance release on **2.7.0** after **2.7.1**, **2.7.2**, **2.7.3** and **2.7.5**: Adjutant AI runs **governed agents**, a **Tool calls** panel shows each step of a
> request and lets you stop it, and **multi-source reconciliation** arrives as a Preview.
> 2.7.0 sits on top of **2.5.9**'s setup wizard that says which model actually answered and why a
> gateway lists none, a ninth option for self-hosted and in-house models, and connection checks that
> pass only on real proof; 2.5.9 on top of **2.5.8**'s playbooks that carry all of their instructions, and every path to
> an AI service agreeing about where a request goes, and 2.5.8 on top of **2.5.4**'s readable RCA report and **2.5.3**'s private LLM endpoints and **2.5.2**'s one connection for several tenants and **2.5.1**'s fixes to **2.5.0**'s setup wizard and **2.4.2** — a data-correctness fix on top of **2.4.1**, a connectivity release on top of the **2.4.0** integration workstream and **2.2.2**, itself a maintenance release on **2.2.1**, itself a maintenance release on
> **2.2.0**'s **Explain a SPL search**, and **2.1.0**'s **Fraud capability** and the **2.0 line** (the deterministic **ITSI Root
> Cause Analysis** engine, **resource-consumption monitoring**, and **2.0.7**'s durable memory,
> Scheduled Ask and governed integrations), which in turn built on
> **1.8.5** (the **CIM Coverage Audit**), **1.8.4** (async playbook execution over MCP
> plus the **Outcome Ledger** executive/audit dashboard), **1.8.3**
> (a security‑hardening release: OWASP + dependency + anti‑ransomware audit), **1.8.2** (Splunk
> Edge Processor data‑quality awareness and keyless Azure OpenAI authentication), **1.8.1**
> (support‑diagnosis fixes) and **1.8.0** (agent telemetry & OCSF export, content packs,
> all‑tiers data‑quality checks, Splunk 10.x readiness, Dashboard Studio version‑awareness). The
> **1.7.0** ServiceNow integration and the **1.5.0 "Data Foundation & MCP OAuth"** themes are
> included below.

---

## 2.7.6

**In short.** A maintenance release. The Audit tab shows one row per request, knowledge settings of
0 are honoured and a slow knowledge source no longer holds up an answer, scheduled agent runs use
their agent's skills, and the Dashboard Studio JSON builder is retired.
**Build a Simple XML dashboard** now builds its dashboard in one compile call, and **Build a
Dashboard Studio dashboard** is available to administrators as a preview. Every new dashboard is now
built by the compiler, which can also show AI Toolkit custom visualizations, keeps a rebuilt
dashboard's sharing, and never overwrites changes made in Splunk when you revise.

- **Build a Simple XML dashboard compiles its dashboard.** The agent looks at your data once and
  then builds the whole dashboard in one call, instead of assembling it panel by panel. Before the
  dashboard gets its real name, every search is checked with Splunk's parser, the dashboard is
  written under a staging name and opened over its own default time range, and only then is it
  published. The answer says, per panel, whether its search was used as written or replaced, and
  which panels were empty. Both dashboard agents build from your request and ask first only when
  something the dashboard needs is missing: the data it reads, or what it must show.
- **A panel that is empty in its time range is reported, not blocked.** The dashboard is published,
  and the answer names the empty panels.
- **Build a Dashboard Studio dashboard (preview).** A new agent builds a Dashboard Studio dashboard
  with the same compiler: one look at the data, then one compile. It ships as a Draft, so only
  administrators see it. Only this agent, or a copy of it, builds Dashboard Studio dashboards with
  the compiler; when another agent asks for one, the answer says so and nothing is built.
- **The ATT&CK Tactic Hunt agent is in preview** (visible to administrators) in this release. When
  its hunt searches fail or find nothing it can use, it now stops and says which search failed, and
  builds no dashboard. If an administrator edited this agent, it is left as it is.
- **On Splunk 10.2 and 10.4, a Dashboard Studio dashboard from the compiler can:**
  - use the brand canvas, which is now the default: a dashboard is built on it unless you ask for a
    plain grid. The wallboard is the brand canvas 1920 pixels wide, for a wall screen. When a brand
    canvas you asked for cannot be used, the dashboard is built on the plain grid and the answer
    says so;
  - zoom the time range: drag across a chart over time, and the panels that follow the time picker
    show the selected range. The time picker sets the range back;
  - show a verification strip when you add `?form.adjutantai_verify=1` to the dashboard's address:
    one line per search, with its job id, status, result count and whether it failed. Without that
    parameter the strip stays hidden.

  On other Splunk versions the dashboard is built on the plain grid without these; the answer says
  so for a brand canvas you asked for and for the zoom.
- **In a Simple XML dashboard from the compiler, a click on a chart over time zooms the time
  range:** the clicked interval becomes the time picker's range.
- **The Data quality header on a compiled dashboard includes Splunk's ingestion check.** Every
  dashboard the compiler builds, in Simple XML or Dashboard Studio, opens with a Data quality
  header. It now carries the ingestion check of the indexes its panels read: its verdict, a note that
  no event arrived in the last 24 hours, or why the check did not run.
- **Stop ends a dashboard build.** After you press Stop, nothing more is written: the dashboard is
  not published and an existing one is not replaced. A staging copy made before the Stop is removed
  later by the app's own cleanup, once its 15-minute hold has expired.
- **A cancelled search in a dashboard's data check is reported as cancelled,** never as data
  without fields. In the compiler's checks it counts as a check that did not pass, and the answer
  names it.
- **A banner says when Org DFLT has no audit index.** It is shown on the Orgs & BUs page and the
  Audit tab, whichever Org is selected, until an admin sets one, and it cannot be dismissed.
- **Tabs in Dashboard Studio.** A Studio dashboard can have tabs, and a click on a panel can open
  another tab, or set a filter and open the tab together. On Splunk 10.2 and 10.4; Simple XML
  dashboards are built without tabs.
- **Brand colours and an Org logo.** The brand canvas and the wallboard use the new brand colours.
  Admins can upload a logo for each Org on the **Orgs & BUs** tab: a PNG or SVG of up to 32 KB,
  which the app checks before it is stored.
- **The Dashboard Studio JSON builder is retired.** Its tools and its draft agent template are
  removed: a dashboard it published could fail to show while it reported success. Dashboard Studio
  dashboards are built by the **Build a Dashboard Studio dashboard** agent (in preview). A saved agent
  that still lists a retired tool runs without it, and its editor says so.
- **Every new dashboard is built by the compiler.** The Simple XML dashboard builder tools, and the
  tool that created a dashboard from hand-written XML, are retired for every agent, custom agents
  included. A saved agent that still lists one runs without it, and its editor says where each kind
  of dashboard is built now. Editing an existing dashboard still works.
- **AI Toolkit custom visualizations in compiled dashboards.** A Simple XML dashboard from the
  compiler can show an installed custom visualization, such as the AI Toolkit's Forecast and Anomaly
  Detection charts. The visualization must be installed and enabled on that Splunk; when it is not,
  nothing is built and the answer lists the ones that are. The browser check cannot read a custom
  visualization, and its search is not run at compile, so the answer, the dashboard and its result
  card say so.
- **New dashboards are private until you share them.** The compiler creates every dashboard
  private; share it with Splunk's Sharing button. Rebuilding a dashboard that is already shared
  keeps its sharing and its owner.
- **A revise never overwrites changes made in Splunk.** When a dashboard was edited in Splunk after
  it was published, revising it stops and asks first. Whitespace alone (line endings, spaces at the
  end of a line, the final newline that a Splunk restart drops) does not count as an edit. Only the
  latest version of a dashboard is revised, each user revises only their own dashboards, and a
  revise of a dashboard that no longer exists says so. Revising works for Simple XML dashboards; a Dashboard Studio dashboard is changed by
  compiling it again, which asks before it replaces the dashboard.
- **The result card shows what was degraded or not confirmed.** Under a new dashboard's link, the
  **Created in Splunk** card lists what the compiler had to leave out or change, and any panel whose
  render was not confirmed. In the step list, a write you declined now reads **Cancelled at the
  write gate**.
- **A panel still loading when the check ends is never reported as drawn.** The dashboard is
  published, and the answer names the panels that were not confirmed. The Dashboard Studio check now
  waits up to 75 seconds for a slow page.
- **Line, area, column and bar charts draw one series per split.** A chart whose search counts by
  time and by a field was drawn as one jagged line; it is now drawn with a line or bar per value of
  that field. A search the compiler cannot reshape is refused with the form that works.
- **Search-filled dropdowns in Dashboard Studio start at All** on Splunk 10.2 and 10.4: All is
  listed beside the search's choices, and selected. On other versions the filter's title asks you to
  pick a value.
- **The app's cleanup no longer deletes a search a dashboard uses.** The cleanup could delete the
  saved search behind a dashboard that had reused it after a refused attempt. It now keeps every such
  search that is shared or that a dashboard refers to, and deletes nothing when it cannot check.
- **Backups and Tokens & Costs no longer show empty results after an error.** When the backup list
  cannot be read, the Backups tab shows the error, not "No backups yet". When the Tokens & Costs
  search fails, for example because the licence has expired, the tab shows the error, not zero
  totals.
- **The dashboard templates build through the compiler.** Every template that creates a dashboard
  now builds it in one compile call, within the compiler's limits per dashboard: 6 single values;
  2 line, area or custom-visualization charts and 2 tables, plus 4 more charts or tables of any kind;
  and one text panel. Where a template showed more, it shows the most important ones and names the
  rest in its text panel. In particular:
  - **Explain a SPL search** groups its sections with headings instead of coloured dividers;
  - **Smart forecasting** draws its forecast with the AI Toolkit Forecast chart where it is
    installed, and a line chart where it is not;
  - charts the compiler cannot draw yet are replaced: a scatter becomes a table or a line chart, and
    a dual axis becomes a second series;
  - **Fraud Command Center** creates its dashboard in the app you are working in, and the answer says
    which.
- **After upgrading, an administrator opens Adjutant AI once.** That first visit brings the shipped
  agent templates and skills up to date, so they build dashboards through the compiler; until then,
  a dashboard template still asks for the retired builder tools and its request is refused. A
  template an admin has edited is never overwritten: if one of yours still names a retired builder
  tool, edit it to use the dashboard compiler.
- **The Audit tab shows one row per request.** Every model call a request made through the Splunk
  proxy is now recorded with that request and counted in a new **Model calls** column. Calls
  recorded before 2.7.6 are shown as they were written, below the requests.
- **Agent runs have one row in the Audit tab.** Every model call an unattended agent run makes is
  now grouped into one row, labelled **Agent run**.
- **The Audit tab shows up to 200 rows, newest first, and says when there are more.**
- **The audit check confirms written entries reliably,** also right after a Splunk restart. It
  searches from the time an entry was written, and when it cannot search the audit index yet, it
  checks again later.
- **When Splunk's KV Store does not answer, for example right after a restart, background jobs no
  longer treat missing data as empty:**
  - a backup that could not see every Organisation's collections is reported as not verified, and
    still saves what it could read;
  - the health check, expiry alerts, the pipeline diagnosis and feedback collection say they could
    not read, and no "schedule absent" notice is posted for a schedule that is there;
  - an agent run stops and says why;
  - model discovery records a failed run;
  - nothing is overwritten.
- **A deleted default Organisation or Business Unit is restored again at startup.**
- **The LLM configurations list now shows who may use each connection:** its Orgs and Business
  Units, or All Orgs. Before, it could show DFLT / DFLT for a connection that was assigned elsewhere.
- **Scheduled and triggered agent runs use the agent's skills,** as a request in the Console does.
  A skill that needs a tool these runs do not offer is left out and named in the run's note.
- **An agent job whose agent declares an unusable tool list is refused when you save it,** with the
  reason. The check existed but did not run for jobs saved in the app. No shipped agent is affected.
- **An alert that fires again after a failed agent run starts a new run.** While a run is still in
  progress or retrying, a repeat alert is absorbed by it.
- **Only Operational knowledge is used.** Knowledge rules and entries still marked Draft wait,
  unused, until you switch them to Operational.
- **Deleting a shipped knowledge rule or entry lasts;** an update no longer brings it back.
- **A 0 in a knowledge source's weight, priority or routing threshold is used as 0,** so a weight
  of 0 mutes a source. The shipped threshold of the curated-knowledge source is corrected to 0.3,
  which is how it already behaved; on an install where nobody changed it, it is moved once, and the
  change is audited.
- **A slow knowledge source no longer holds up the answer.** The search answers at its deadline
  with the sources that responded.
- **Knowledge routing uses the MITRE techniques and data sources you filter on.**
- **Fetching a knowledge entry by its reference works.**
- **ITSI Root Cause Analysis is listed as a tool that stores its result,** not as read-only.
- **Fraud Data Coverage Audit names a TrackMe tool that exists.**
- **A dashboard with a base search no longer loops on a change the app refuses,** and the examples
  Adjutant AI follows group time into intervals before counting by it.
- **A saved search that says it counts errors or warnings has to select them.** Before saving,
  Adjutant AI checks the filter against a recent sample of the search's own data. A filter on a
  field that carries few of those events, a filter that leaves out a value present in the data (for
  example WARNING next to WARN), or a search on the word "error" described as counting errors, is
  refused with the filter to use. When the check cannot run, the search is saved and the answer says
  it was not checked.
- **Asking to overwrite with the text "true" works.** A publish with overwrite set to "true" now
  asks for your confirmation and then replaces the dashboard, instead of reporting that it already
  exists.
- **Your request no longer blocks a save.** Only what a saved search's description says it does is
  checked against the search. When your request mentions errors and the search you save counts all
  events, it is saved, and the answer says it does not filter on errors. In 2.7.5 such a save was
  refused, which could leave no way to save the search you asked for.
- **A saved search is no longer reported as returning no rows just because its last hour is
  empty:** that verdict now needs a check over the search's own time range, and the step names the
  window that was checked.
- **A dashboard, saved search or alert whose search names no index is refused, with the index to
  add:** without one, Splunk searches each viewer's default indexes, so the search could work for
  you and be empty for others.
- **The Tool calls panel:**
  - it shows "Waiting for you to approve" while an approval is open;
  - a check that a dashboard name is free shows as "Name checked: free", not as needing attention;
  - every view of a request (the panel, the trace and the help) agrees on what needs attention.
- **Splunk's "Could not find object" is reported as not found.**
- **Dashboards:**
  - Outcomes reads its agreement figure over the same 30 days as Coverage;
  - Resource Consumption counts only known Console costs and counts the unpriced runs;
  - the Knowledge Layer Health and RCA Investigation views show their values correctly, with
    "No verdict" for a run without one;
  - Knowledge Layer Health counts each event once (two panels counted it twice, already in 2.7.5).
- **Observability pack tools:**
  - the pack is installed once per change, not on every listing;
  - a tool is never added twice;
  - the pack's one write tool ships visible to administrators only.
- **Known issue: Splunk Enterprise 10.6 is not yet supported.** Its PostgreSQL-based KV store writes
  the contents of stored records, which can include Adjutant AI conversation history, settings and
  the licence key, to the `_internal` index. Stay on Splunk 10.4.x until an Adjutant AI release
  supports 10.6, or limit search access to `_internal` to administrators.

---

## 2.7.5

**In short.** A maintenance release: Settings and the setup wizard now show who may use a
connection as it is stored, and saving a connection never changes who may use it unless you choose
to. Searches are checked faster and more accurately, Adjutant AI decides how to run a search
instead of asking you, and the Tool calls panel shows only what needs your attention. Dashboards
publish faster, the check of their panels looks further back for each panel, and a dashboard
built with the dashboard builder carries a Data quality row. A cost Adjutant AI cannot know is
shown as unknown instead of $0.0000, model prices can be refreshed, and AI Activity is a new
analysis view of agent runs.

- **The connection list matches what Adjutant AI allows.** The list of AI connections offers exactly
  the connections you may use, including a connection open to everyone that was created while a
  different Organisation was selected.
- **Settings and the setup wizard show who may use a connection as stored.** "Who may use this
  connection?" opens on what is stored, and step 4 of the wizard compares your choice with it.
- **Editing a connection in Settings keeps who may use it.** A connection keeps its own
  Organisation, Business Unit and access list, whatever the Settings page has selected, and every
  setting you did not change, including those the edit screen does not show. If you saved a
  connection from Edit in Settings before 2.7.5, check who may use it.
- **Adjutant AI decides how to run a search, and says what it did.** When a search filters on a
  field that exists only at search time, Adjutant AI now checks the fast form against the exact one
  itself, uses the fast one only when both find the same events in a recent sample, and says which
  it used and why. It no longer asks you to choose a technique.
- **Checking a search for rare events is quicker.** It first finds when they happened, then checks
  only the few minutes around it, so the check stays quick on large clusters.
- **A quick look at raw events over a long period stops after the events it shows**, instead of
  reading the whole period.
- **The Tool calls panel shows only what needs your attention.** A search you cancelled, and time
  spent waiting for your approval, are no longer marked as slow. A problem Adjutant AI caught and
  corrected in the same answer is shown as corrected, not as something to look at.
- **The answer check says when a rewrite did not fix what it found**, instead of reporting a
  rewrite. A link it could not confirm is still shown under the answer.
- **Publishing a dashboard is quicker.** The checks that run before a dashboard is published now
  run a few at a time instead of one after another, and a finished check is noticed sooner.
- **Replacing an existing dashboard always asks you first.** When Adjutant AI publishes or compiles
  a dashboard with overwrite on, or revises a dashboard, it asks first in "Allow a write action",
  which shows the tool and its arguments, and nothing is written unless you allow it. If Adjutant AI cannot ask you, it does not replace the
  dashboard. Publishing a dashboard under a new name does not ask.
- **Fewer warnings in splunkd.log.** Adjutant AI waits a moment before it first reads a new search's
  status, and when it runs several searches at once it starts them one after another; they still run
  side by side, so Splunk no longer logs "could not read metadata file" for searches started at the
  same instant.
- **Checking a dashboard's panels looks further back for each panel on its own.** A panel with no
  data in the last hour is checked over the last 24 hours and then its full time range, even when
  other panels did have data in that hour, and the result says which period found its data. Small
  indexes named with a wildcard, such as `demo*`, are now checked without sampling.
- **A published dashboard carries a Data quality row.** When Adjutant AI builds a Simple XML
  dashboard with its dashboard builder, publishing pins a Data quality row at the top: the
  ingestion check for the sourcetypes its panels read (counts only) and the newest event per index.
  If no event arrived in the last 24 hours, the row says so. If the check cannot run, it says "not
  checked" and why. A dashboard that reads only lookups gets no row.
- **A search's own time range is the one it runs over, and it says so.** When the search itself names
  a period, such as earliest=-7d, it now runs over that period, and the Tool calls panel and the answer
  give that period instead of "last 15 minutes".
- **A saved search has to do what you asked for.** If you ask for errors and the saved search would
  count every event, Adjutant AI does not save it and says which filter to add, even when the
  description it wrote leaves "errors" out.
- **Custom tools work when an agent calls them.** On Splunk 10.x an agent's call to a custom HTTP
  tool runs, and a tool name that does not exist is reported as not found.
- **A cost that is not known is shown as unknown, never as $0.0000.** History, AI Activity and
  Tokens & Costs say "cost unknown" when a model's price is not known; totals add up only known
  costs and say how many calls had no price. A model the price list does not know is "cost unknown"
  too, not priced at a default rate. A cost stored as 0 before
  2.7.5 reads "cost unknown (recorded before the fix)"; nothing stored is changed.
- **A dated model name is priced like its model.** A model id with a date, such as
  claude-haiku-4-5-20251001, takes the price of claude-haiku-4-5 when it has none of its own, in
  the browser and on the server alike.
- **Writing to the prompt cache is priced.** A Console request that writes to a model's prompt cache
  carries the cost of that write, in the browser and on the server alike: at the model's own cache-write price, else the price that
  ships with the app, else, for Anthropic models, 1.25 times the input price. When no rate is known,
  the request's cost is "cost unknown", not $0. A price override or a registered model saved with no
  cache-write price no longer counts the write as free.
- **Console requests are priced on the server by the model they ran.** The audit record of a Console
  request carries the model and the prices worked out on the server: the configured model's, or, when that one has no price, the price of the model the
  provider reported.
- **Old $0 calls are not counted as free.** Tokens & Costs treats a call stored with a cost of 0
  before 2.7.5 as History does: the call has no known cost, each row
  and the total say how many calls had no price and how many of those were recorded before the fix,
  and the chart adds up known costs only. A run's cost line in History now says "recorded before
  the fix" as its turns do. A call to a local Ollama model still costs $0.
- **AI Activity counts the tool calls of a run that used one tool,** in the Tools column of the Runs
  tab.
- **"Refresh prices" says what it checked.** When nothing changed, it now says "no changes
  (N models checked)" instead of only "no changes".
- **The Discovery history counts priced models.** Prices are refreshed before a discovery run is
  recorded, so Priced counts the models the run found that have a known price.
- **Known issue.** A model registered on the Models tab before 2.7.5 with no cache-write price was
  stored with a cache-write price of $0, and that $0 is still used. To correct it, register the
  model again with the same provider and model id, and re-enter its display name and classes: the
  new entry replaces the old one and has no cache-write price, so the price that ships with the app
  or the provider's rule applies.
- **Model prices can be refreshed.** "Refresh prices" on the Models tab reads list prices from the
  LiteLLM community price list (MIT licence; see THIRD_PARTY_NOTICES.md), and every model discovery
  refreshes them too. It downloads the list from GitHub; a site without internet access can point it
  at an internal copy (see the LLM model catalogue documentation). A price an admin set is never
  overwritten, and a missing price is never written as 0. The prices that ship with the app are
  updated to 28 October 2026; a few models that list no longer prices keep their earlier price. The
  shipped prices for gpt-5.4 and gpt-5.4-mini are corrected.
- **A cleaner model picker.** The Console's model picker shows one label per model: its name, its
  price and, when known, its speed class. It offers chat models only; the Models tab still lists
  every model.
- **Administrators choose which models the Console offers.** The Models tab now has one tab per
  provider and a Discovery history tab. Each model has an "Available in Console" switch: the
  Console's model picker offers only the models switched on, and Adjutant AI refuses a Console
  request for any other model. After the upgrade, the models your configurations use and each
  provider's recommended model are on, and every other model is off; a configuration's own model
  can never be switched off. Unattended runs are not affected. The Discovery history shows when
  each run happened and explains every run that did not finish cleanly.
- **AI Activity is the analysis view of agent runs from the Console.** One dashboard with two tabs.
  Runs shows how many runs, their status (completed, incomplete, stopped by the user, failed or
  refused), tokens, known cost, the agents and the knowledge objects they created or changed. Tools
  shows the tool calls, errors and call durations. It filters by time, Organisation, Business unit,
  user, agent and status, and every run now names its agent, including requests run without
  picking an agent, and their replies.
- **Administrators open AI Activity from the Tokens & Costs tab.** Under the tab's title, the
  Console says "For history and reporting, see the AI Activity dashboard." The link opens AI
  Activity filtered to the Organisation and Business Unit selected in the Console.
- **The Outcome Ledger's headline figures tell the truth.** "Time to verdict" is the median per run
  over runs that reached a verdict, with how many runs it counts; with no analyst reviews yet,
  "Analyst agreement" says "No reviews yet" instead of a red 0 %; and runs without a verdict are
  labelled "No verdict".
- **One style for the app's dashboards.** All the app's dashboards now share the Outcome Ledger's
  look: a header, headline figures where the data has them, a clear message when a period has no
  data, and the agent names used in the app. A copy of the Outcome Ledger saved before 2.7.5 keeps
  its look.

---

## 2.7.3

**In short.** A maintenance release for the setup wizard: re-checking a connection no longer
changes who may use it, and the result of a re-check is kept.

- **Re-checking a connection keeps who may use it.** Saving an existing connection from the setup
  wizard keeps its own Organisation, Business Unit and access list, whatever the Settings page has
  selected, also for a connection created before 2.5.2. You
  change who may use it on step 1, and step 4 shows the change before you save. If you saved an
  existing connection from the wizard before 2.7.3, check who may use it.
- **Saving an unchanged connection saves it,** including a newly entered key.
- **A finished re-check updates the connection's status**, even when you close the wizard without
  saving, as long as the checks ran against the connection as stored. Only one re-check of a
  connection runs at a time.

---

## 2.7.2

**In short.** A maintenance release for connections to an AI service behind a corporate proxy, and
for configurations created before the setup wizard existed.

- **Saving a connection from the setup wizard keeps your proxy settings,** including the proxy
  bypass list and proxy sign-in. If you saved an existing
  connection from the wizard with 2.7.0 or 2.7.1, check its proxy settings.
- **Re-checking an existing connection uses the key you stored.** You no longer have to type the
  key again to run the checks, and the key never leaves the server.
- **The connection status shows what is true now.** A failed check no longer stays on the status
  for ever: it counts for as long as a passed check does, eight hours for the quick check and seven
  days for the full one. The status shows this search head's own result.
- **The checks behind a corporate proxy go the way your requests do.** The background check and
  the wizard's checks use the connection's proxy, bypass list and certificate authority. A gateway
  whose name only the proxy can look up is no longer reported as a refused destination.
- **When a saved connection does not match what was tested, the message names the fields.**

---

## 2.7.1

**In short.** A maintenance release on 2.7.0 that fixes dashboard publishing on Splunk 10.2.

- **Dashboards can be published again on Splunk 10.2.** Before publishing, Adjutant opens the new
  dashboard in a browser to check that it works. On Splunk 10.2 that check now looks only at the
  dashboard itself, not at Splunk's own navigation bar, and still catches a real error.
- **A clearer message when a dashboard is not published.** When every panel works but the
  dashboard itself shows an error, the message now leads with that error, instead of saying that
  "0 of 4 panels did not render".
- **The support bundle reads runs on OpenAI-compatible models correctly.** A long request that
  finished normally on Azure OpenAI or another OpenAI-compatible model is treated as finished.

---

## 2.7.0

**In short.** Adjutant AI now calls what it runs by its name: governed agents. You can watch each
step of a request while it runs, and stop it. Searches and dashboards are checked harder before you
see them, large searches finish sooner and say when they sampled, every user is held to their own
Organisation, and several sources can be reconciled into one reviewed view.

### Playbooks are now agents

Adjutant AI calls its unit of work by its name: governed agents for Splunk, with every action gated
and logged. The **Playbooks** tab is now **Agents**, and a new agent starts from **New agent from
template**. Shipped playbooks are agent templates: ready ones, plus agent templates in preview for
administrators. The settings for agents that run on their own, which earlier releases called the
Backend Ask Service, are now **Unattended runs**. Nothing you configured changes. Configuration keys,
REST paths and KV Store collections keep their names. A Splunk SOAR playbook is still a Splunk SOAR
playbook.

The tabs are now named after how an agent runs. **Ask** is now **Console**: a person runs an agent
there, watches its tool calls and approves its actions. Its send button is **Run**, and the text box
is **Your request**. **Scheduled Ask** is now **Unattended**, with the page heading **Unattended
runs**, and its **Jobs** section is now **Agent jobs**, so it is not mistaken for Splunk's search
jobs. For two releases, both tabs say what they used to be called.

An agent template becomes an agent when you switch on one or more of its **agent modes**,
on the new **Agent modes** tab of its Edit dialog: **Triggered** (by an alert, an Enterprise Security
notable or an ITSI episode), **Scheduled**, **Integration** and **Published to MCP**. People can always
pick an agent template in the Console; that needs no mode. Agent templates that were already set up
for these uses keep working, with their modes shown as on. The **Agents** list can be filtered by agent mode,
and administrators see **Agent templates in preview** and **Your drafts** as separate groups.

The four MCP tools are renamed: `adjutantai_list_agents`, `adjutantai_start_agent`,
`adjutantai_get_agent_status` and `adjutantai_get_agent_results` replace the `…_playbook…` names. If
you connected an MCP client to them, update its configuration after the upgrade.

### See each step of a request, and stop it

A new **Tool calls** panel shows each step of a request while it runs: what the agent called and
what came back. **Stop** ends the whole request. **Cancel search** stops one long search and lets
the rest go on. When a search has run for two minutes, **Keep waiting** lets you decide whether it may
continue. A stopped request is recorded as cancelled, not as answered.

- **A headline and a time strip.** One sentence says where things stand ("Now: …", "Took 43 s, 9
  steps."), and one bar shows where the time went: Splunk, the model, network and proxy, waiting for
  you, and time not accounted for.
- **Attention marks.** A step is marked only when something is worth a look: failed, timed out,
  refused, blocked by policy, a partial result, slow, a change that could not be confirmed, or a
  retried model call.
- **Step details.** Each step opens into tabs: **Summary**, **Input** (the search and its arguments),
  **Output** (the result, and what the model actually read when it was cut to fit) and **Timing**.
  Administrators, and roles granted the trace-view capability, also see **Splunk job**, with
  **Open in Search** and **Job Inspector**, and **IDs**.
- **Skills given and knowledge used.** Two more tabs list the instructions placed in the agent's
  prompt, in order and why each was there, and every knowledge entry it looked up, with a link to the
  step that read it.
- **One panel per request.** When you answer a question the agent asked, your answer and what follows
  stay in the same panel, as a new turn, and the headline covers the whole request.
- **The panel explains itself.** **?** opens an explanation beside the panel: what happened, in plain
  sentences written by fixed rules, and what each part of the panel means. **Explain these steps** asks
  the AI to explain the steps from their records only, labelled as the AI's reading.
- A search you cancelled and the agent tries again reads **Not run: you cancelled this exact search
  earlier in this request** instead of looking like a normal step.
- While the audit entry for a request is being written, the headline says **Now: Recording the audit
  entry…**, so a slow audit check before the first step no longer looks like a stalled request.
- **Report issue** includes every step's facts (timings, counts, the search and its arguments) and
  never a tool's output or search results.

### Edit dialogs that keep your work

- **Agents.** Each list in the edit dialog shows what is selected first, and you add more from a
  searchable list. The tools section says how many tools the agent may use. The **Visibility** tab
  opens with one sentence saying who can see the agent, and you choose it there: everyone, one
  Organisation, one Business Unit, or only its owner.
- **LLM configurations.** The edit dialog no longer loses your edits: a click beside it does
  nothing, and you leave through **Cancel** or **Save**. Fields are grouped under headings, tabs say
  "changed" or "has errors" in words, and **Save** tells you what still needs fixing. Clicking the
  "Who may use this connection?" text no longer risks removing the first Organisation from the list.
- **Dialogs and lists now look and behave the same everywhere.** Edit dialogs close only through
  **Cancel** or **Save**, and **Save** says what still needs fixing; read-only views close through
  **×** or **Close**; lists share one search, one set of buttons and one way to say they are empty;
  and a delete asks in the page, not in a browser pop-up. This covers **Tools** (**Manage tool**, on
  every tab), **Skills**, **Knowledge** (connectors, static rules and curated entries), **Models**,
  **Backups**, **Organisations and Business Units**, **Unattended**, the agent template view and
  the integration screens. Section titles read clearly in every theme.
- **Values you choose from a set are picked, not typed with commas.** Tags, categories, the apps and
  tools a skill depends on, MITRE techniques, a ServiceNow connection's CMDB write allowlist, the
  fields of an integration mapping and the names that approve a reconciliation decision are lists
  you add to. In a mapping, where order matters, you move a value with ↑ and ↓. A list does not take
  the same value twice; a value that a list already held twice before the upgrade is kept, and
  removing one copy leaves the other.
- **Models.** Prices are in US dollars per 1 million input or output tokens, with a worked example
  as you type. A price override needs both prices, and no price can be negative. An override saved
  earlier without prices shows as **0 / 0 (free)**, with how to fix it.
- **Backups.** The secrets a backup refers to are counted once per secret, not once per tool that
  uses it, and shown as a note for restoring elsewhere rather than as an error. The backup details
  are readable again and show every collection's rows, grouped by area; they close only through
  **×** or **Close**.

### Every user stays inside their own Organisation

- A user who belongs to no Organisation is refused on every endpoint, with the message your
  administrator configured. Users assigned to an Organisation through another app are recognised
  everywhere.
- The lists of agents and skills come from the server, filtered to what you may see: your
  Organisation, your Business Unit and your own private agents. Administrators see all of them.
  Only administrators can read the agent and skill collections directly.
- Agents and skills are always saved into your own Organisation. Only an administrator can save
  into another one, and that is audited.
- Roles are always read from Splunk, never taken from the request.
- The **Adjutant AI: Run investigation agent** alert action, owned by a user with no Organisation, is
  refused instead of running under the default Organisation.
- The operator dashboards (Outcomes, Knobs, Resource monitor, Activity, LLM health, RCA
  investigation) are visible to administrators only, and other users see agent ids instead of names
  in the resource monitor.
- With audit enforcement on, a Domain Workspace action that cannot be audited is refused, or
  reported as not confirmed.

### Security fixes

- Editing an agent no longer resets who can see it. A private agent stays private, and the
  choice on the Visibility tab is kept.
- Editing a skill no longer resets its sharing and ownership.
- A custom tool's connection details (its address and the values of its headers) are no
  longer sent to users who are not administrators. Users still see the tool's name, description and
  inputs. Stored secrets were never sent.
- Edits an administrator makes to a Domain Workspace model (panels, knowledge, tabs and
  perspectives) stay within the Organisation they were made for.

### Smaller fixes

- Editing a knowledge entry or a static rule keeps what the editor does not show, such as the
  content pack version and the scan flags written after you opened it, instead of overwriting them.
- Opening the custom tools list no longer rewrites the shipped Observability tool definitions every
  time. They are written only when one is missing or has changed.
- **Quieter logs.** By default the app writes only warnings, errors and essential events, and more
  detail per component when you raise its level. The audit log no longer warns about entries that
  were written: an entry that needed a second attempt, or that Splunk was still indexing, is logged
  once, at its outcome.
- **Stop** before the first step now shows how long the request really ran, instead of "0 ms".
- The base guardrails now apply to every run, in the Console, unattended, over MCP and on a
  schedule, as their agent template always said.
- Splunk's MCP Server now lists exactly the four agent tools: the retired `…_playbook…` tools are
  removed, and the app no longer reloads the MCP Server's tool list every five minutes.
- A custom tool whose per-user credential is missing tells the user to ask an administrator,
  instead of pointing to a settings page that does not exist.
- A ServiceNow connection over MCP reports a failed start-up when it happens, instead of failing
  later with an unclear error.
- Every KV Store lookup the app ships carries an explicit permission.
- Support bundles no longer report a false "model fallback used" warning on every call through the
  proxy.
- The two ITSI root-cause agent templates, **ITSI — Automatic Root Cause Analysis** and
  **ITSI — Root-cause an episode**, are now ready for use instead of in preview (Enterprise edition,
  with ITSI installed).
- The **User & admin documentation** link on the Help page now opens the documentation site.
- The app package no longer contains test data.
- A Scheduled Integration that is stopped because the licence no longer includes
  integrations now appears in the run history and the audit trail, with the reason.

### Dashboards and AI Toolkit results that say only what is true

- Dashboards render for non-admin users on Splunk 10.4: each panel runs from a saved base search.
  A failed publish removes the base searches it created, and a dashboard that is not published also
  removes its temporary copy.
- A dashboard whose searches did not validate is not rendered or published, and the answer says
  why.
- Help text is checked against the panels: colour claims must match the colour bands, values the
  chart does not contain stop the publish, and "all data passed ingestion checks" cannot be claimed
  when the check found failures or covered only part of the index.
- A panel title that names a fixed time range on a dashboard with a time picker is refused, with a
  neutral title suggested. A title that states a bucket size ("1h buckets") is not mistaken for one.
- AI Toolkit proof dashboards read a snapshot of the scored results, so opening one never runs the
  model again. Anyone who can open the dashboard can see the scores.
- Outlier help text cannot call an outlier region normal or quote ranges the model did not learn,
  and an outlier alert fires only when there is an outlier. The alert advice in the outlier agents
  scores only the last complete hour, once an hour.
- Searches that train or score a model on hourly or daily buckets read whole buckets only, so a
  partial first or last hour is never flagged as an outlier. The answer says when the window was
  adjusted.
- When the AI Toolkit cannot save a model, Adjutant AI says so with Splunk's reason and stops. It no
  longer builds scoring searches or dashboards on a model that does not exist.
- Training or scoring a model directly on millions of raw events is refused, with the
  aggregate-first search to use instead.

### Searches that are checked before they are trusted

- A generating command typed without its leading pipe (`tstats ...`), or placed after a pipe
  (`index=x | tstats ...`), is refused with the correct `| tstats ...` form.
- When Adjutant AI stores a different search than the one the model wrote, for example a faster
  `tstats` form, the answer shows the stored search.
- Saving a search applies the same checks as running it. A saved search whose result lacks a column
  its final `table` names is reported, not stored silently.
- A check reports its true row count ("the first page shows 20 of 45 rows"), a check that runs out
  of time no longer reports its partial count as a result, and replies are checked against the time
  range the search was saved with and the window the check actually covered.
- Opening a saved search that uses `apply` no longer stalls on Splunk's "Run Query Anyway" prompt.
- A `tstats` search that filters on a search-time field (such as `log_level=ERROR`) always returns
  nothing, so it is refused when it runs and when it is saved, with the two searches that work:
  `TERM(ERROR)` in `tstats`, or an event search.
- A saved search whose description claims a filter its search does not have ("counts errors"
  without an error filter) is refused, with what to add. Nothing is saved.
- A link in an answer that no tool returned is named under the answer: "Adjutant could not confirm
  this link". The answer itself is never edited.
- Large searches answer from a sample when that gives the same answer and say so, checks run over a
  short window first, and the proof dashboard is built only when you ask for one (see the *Changed*
  sections below).

### Upgrade notes

- **Lookups over run data no longer ship.** The app no longer ships lookups over run history,
  feedback, queues, receipts or other Organisation data. The operator dashboards and alerts read
  that data through an administrator-only endpoint. If you searched these lookups by hand, use
  `| rest splunk_server=local /services/itmip_llm/admin_lookup collection=<name>` instead.
- **Customised operator dashboards need updating.** If you changed Outcomes, Knobs, Resource
  monitor, Activity, LLM health, RCA investigation or the Outcome ledger, your local copy must read
  its data through the same endpoint.
- **Integrations need an Enterprise licence** (see below).
- **No hidden default LLM connection.** A run that names no LLM connection ends before any model
  call, with
  "No LLM connection for this run: set the alert action's llm_config_id, or [agent_runner]
  default_llm_config_id in itmip_ai_workbench.conf." An install that still has only the single API
  key of the earliest versions gets a real connection once, on the first start after the upgrade:
  the key is copied, encrypted, under the new connection's name, the old entry is left as it was,
  and the step is audited.
- **Agent modes are checked.** An alert, a schedule, an integration or an MCP client runs
  an agent only when the matching agent mode is on. Otherwise the run is refused before the model is
  called, and recorded with the reason. Agents that were already in use get their mode switched on
  once, automatically, the first time unattended runs are enabled after the upgrade. Afterwards, check
  the audit log for `agent_mode_upgrade_conflict` lines: they name agents that need your decision, as
  the Administrator manual describes. While unattended runs are off, an alert or schedule that fires
  is now recorded as a refused run instead of being dropped.
- **Domain Workspace model edits made before 2.7.0 are assigned or held.** On the first
  read of a model after the upgrade, Adjutant AI counts the Organisations, the default
  Organisation included. With exactly one, every earlier edit moves to it. With two or more, the
  earlier edits are held: users see the model as shipped until an administrator gives each edit to
  an Organisation or discards it. Nothing is deleted by the upgrade. Afterwards, check the audit log
  for `workspace_overlay_held` lines and resolve them as the Administrator manual describes. Model edits are now included in the KV Store backup.

### Several sources, one reconciled view (Preview)

*Preview.* Staging, acceptance, the reconciliation run and its refusals, approval, promotion and the
freshness checks have been run on a live Splunk. Matching records across several sources, and
choosing which source wins each field, are tested but have not yet been run live.

Most estates describe the same servers, services and teams in more than one place — a CMDB, a
monitoring tool, a list a team keeps — and each is partly right. Adjutant AI can now **reconcile**
them: read the sources side by side, decide which records are the same thing, and keep one reviewed
view in which every value says which source it came from.

It is an administrator feature of the **Enterprise** edition and above, driven through the app's
REST interface (`/services/itmip_recon`). A run goes through five steps:

1. **Stage** each source's rows into a holding area.
2. **Accept** a source's data as a whole, or reject it as a whole: enough rows, a usable key on
   every row, no duplicate keys. A read the source reports as **truncated**, or one that lost more
   rows than the contract allows, is still accepted for what it saw — but it is never used to
   decide that something is gone.
3. **Reconcile** the accepted data. Every run leaves a record with a verdict — complete, incomplete
   or refused — and the reason.
4. **Request and approve.** A complete run becomes the approved view only when **a second
   administrator** approves it. Approving your own request is refused, and who approved is taken
   from the Splunk session, never from what the request says.
5. **Promote.** The approved run becomes the current view, and the baseline the next run compares
   against.

**It refuses rather than guesses**, and says why:

- When a contract names a holding area for its sources, a reconciliation reads only data that
  was accepted in step 2, and rows sent with the request are refused.
- An organisation's first run is reported as a first run. But if the history of an earlier approved
  run is missing or cannot be read, the run is refused — starting over would give every record a
  new identity.
- If a source's observation time cannot be read, the run is refused rather than using the time the
  data arrived.
- Two contracts never share a run identity, and one organisation's reconciliation never touches
  another's.
- If one record key turns up as two separate records -- typically two sources of the same kind with
  no matching rule between them -- the run is not complete and cannot be approved, and the run names
  the contract gap that caused it.

**Lookup tables.** A contract can enrich one source's records from up to two lookup tables (for
example a region per team). A lookup table never adds a record of its own, each enriched value names
the table it came from, and the run reports how much of the table matched nothing.

**Renames.** When a record's key changes and nothing else identifies it, reconciliation treats it
as a new record. An administrator can record that the two are the same thing (a *rekey*); a second
administrator must approve it, and the old record then keeps its history under the new one instead of
being reported as gone.

**Freshness and trust per source.** Every run records, for each source, whether it was read
recently enough and whether it may report that something is gone — each with a named reason when
the answer is no.

### Changed: who may approve a blocked integration write

- **Only the person who requested a blocked write, or an administrator, may now see, approve or
  cancel it.** **Power users can no longer approve other users' runs**; ask the requester or an
  administrator. Anyone else is told the request does not exist.
- **The approver recorded is always the signed-in Splunk user.** A name sent with the request is
  ignored, and so is a list of roles.
- **Pending writes, including the records waiting to be sent, are no longer readable by every
  account.** They are reachable only through the approval screen.

### Changed: integrations need an Enterprise licence

- Reconciliation, integration flows, scheduled integrations, and integration writes to ServiceNow or
  the integration stage now need an **Enterprise** or **MSP** licence.
- **If you run integration flows or scheduled integrations on Professional, they stop working when
  you upgrade to 2.7.0.** A scheduled integration does not run at its next scheduled time; you can
  still see, disable and delete it. A write waiting for approval can be cancelled, but not approved.
- Nothing is deleted. Flows, mappings, schedules and reconciliation history stay as they are and work
  again once an Enterprise licence is applied.
- The `ai-integration` add-on no longer unlocks scheduled integrations on Professional.
- Data Foundation and the Cisco firewall policy tools stay on Professional. The ServiceNow incident
  and CMDB tools keep their existing `servicenow` licence.

### Sending the reconciled view to ServiceNow (Preview)

*Preview.* Writing the reconciled view to ServiceNow is tested against a simulated ServiceNow instance
and has not yet been run against a live one.

The approved view can now be **written to ServiceNow**, through the same REST interface, in two
steps:

1. **Preview** (`dry_run`): what each view would create, update or leave unchanged, record by
   record. The preview is stored and gets an id.
2. **Go live** (`publish_live`): an administrator names the preview they reviewed. The publication
   runs only if it would still send exactly what that preview showed; if anything changed since,
   it is refused and you preview again.

Before anything is written, Adjutant asks ServiceNow, without writing, whether each table can be
identified (IRE). A table with no identification rule, or one whose records need a host record
alongside them, is refused by name. Records are written through IRE, read back, and recorded as
owned by the integration. By default only records that changed since the last confirmed write are
sent; a full resend (`push_all`) can be requested and is shown in the preview. A table the contract
declares read-only is never written.

**Removing records.** For a table the integration is authoritative for, a record that is
confirmed gone from the sources is **retired** in ServiceNow; a view can opt in to deleting it
instead. Only records the integration created and still owns are ever retired or deleted. Retiring
uses ServiceNow's CI Lifecycle Management API where it is available to the integration; where it is
not, the preview says so ("direct install_status update, lifecycle enforcement bypassed"), approving
that preview accepts it, and the run records a warning. Every retirement and deletion is read back.

**ServiceNow as a source.** A contract can also *read* a ServiceNow table as one of its sources
(`stage_servicenow`): the table is read in full through the organisation's ServiceNow connection,
filtered as the contract declares, and staged like any other source; when it is accepted, it takes
part in reconciliation. A read that could not finish is still used for what it saw, but never to
decide that a record has gone.

**A role per table.** The contract declares, for each ServiceNow table it touches, whether the
integration is **authoritative** for it (the table must match the reconciled view), only **writes**
to it (creates and updates, never removes anything), or only **reads** it. A view takes its table's
role from that declaration; a view on a read-only table, a removal on a written table, or two views
claiming the same authoritative table is refused before anything is sent, and reported on the
reconciliation run.

**Held runs.** For a table the integration is authoritative for, a live run is **held** — nothing
is written — when the view would publish nothing, when it is the view's first live run, when its
output is below the usual size of its recent verified runs, or when it would remove more than 10% of
the records the integration owns there (adjustable per view). An administrator approves or rejects
the held run (`approve_held` / `reject_held`, naming its preview); who decided, and when, is
recorded, and every check is written to the safeguard log.

**Checked after every live run.** For an authoritative table, Adjutant reads the table back: the
records the integration owns must be exactly the records the view published, field by field. A
difference is reported by record and field, and the run is recorded as not verified. Records in the
table that the integration does not own are never touched; they are counted and reported.

**A recent write test is required.** Before the first live run, and again every 7 days, an
administrator runs the write-capability test (`capability_test`): Adjutant writes one test record to
a table you name, checks that ServiceNow kept its source attribution, and removes it again. A live
run is refused without a passed test younger than 7 days, or when the last verified run is more
than 7 days old.

### Changed: a ServiceNow integration reads what its mapping says

- **The mapping's filter is applied.** A scheduled ServiceNow integration reads only the records
  its mapping selects, so records the mapping excludes (for example retired applications) stay out
  of the destination. Records an earlier version wrote outside the filter stay where they are;
  remove them if you do not want them.
- **Only what changed is read.** After its first run, an integration reads only the records that
  changed since the last run it verifiably wrote, and its run says so ("no row changed since …").
- **Record values stay out of the AI model.** Adjutant makes the read itself and hands the model a
  reference to the records, never the records. The model cannot change what is read or what is
  written.
- **The mapping's fields are read.** The fields the mapping lists are requested from ServiceNow, as
  stored values (for example a status code, not its label).

### Changed: relationships have their own capability test

- **Creating relationships is proved before it is relied on.** The capability test can now prove
  `cmdb_rel_ci`: two probe CIs, a relationship between them, read back exactly and removed again.
  Until such a test has passed for your instance, a live publication that writes relationships
  shows a warning. Run the test once to clear it.

### Changed: integration state and backups

- **A backup covers Adjutant's own data only.** A backup, daily or from **Run backup now**, contains
  Adjutant's own collections. The records your integrations write to destinations you chose for
  them (a KV Store collection named in a mapping, an index, an external system) are not included;
  they are rebuilt from the integration's sources. The Admin Manual (*Backup &
  restore*) says how.
- **The platform keeps each integration's position.** The AI model no longer reads or writes an
  integration's resume position: the platform records it from what a run verifiably wrote.
- **An integration run saves nothing to memory.** During a scheduled integration run the model may
  read memory but not write to it. What the run does is decided by the integration and its
  mapping, not remembered from an earlier run.
- **Agents cloned from an earlier version need no change.** A cloned integration agent may
  still tell the model to read or save the resume position. The run tells the model that the
  platform owns it, and such a request is refused, so nothing is written.

### Connect a self-hosted or in-house model

A ninth option on the setup wizard: **OpenAI-compatible endpoint**. It covers vLLM, LiteLLM, LM
Studio, Text Generation Inference, llama.cpp and SGLang, a gateway your own team published, and a
Splunk AI Tier Bring Your Own LLM endpoint.

It is the escape hatch rather than the recommended path, and it is last in the list on purpose: if
one of the other eight names your service, use that one, because those carry real refusal
signatures, real prices and a real model list behind them.

**Paste whatever you were given.** A bare host, a base ending in `/v1`, or a complete address all
resolve to the same place, and a gateway path prefix is kept rather than thrown away.

**It works out how to sign in.** Many self-hosted servers want no credential at all, some want a
bearer token and some want an api-key header, and an administrator often does not know which. The
wizard tries them in order and records what was accepted, so later requests send the same thing. If
the endpoint answers with no credential it tells you, because an endpoint anyone on your network
can reach is worth seeing written down once.

**Tool calling is the thing to watch**, and the card says so. This app is almost entirely tool
calls, and a small model can chat well and be unable to call a tool at all. The three ways it fails
are now reported separately, because the fix differs: a server that does not implement tool calling
needs a different build, while a model that returns prose, or calls with arguments that cannot be
executed, needs a different model on the same endpoint.

**Cost is recorded honestly.** A model on your own endpoint is not in the price catalogue, so usage
carries real token counts and no cost figure rather than a guessed one.

### A pass means the provider was recognised

"Asking what sign-in it wants" proves an endpoint is the product it claims to be by recognising
that provider's own distinctive refusal. The six providers with a recorded refusal pass on that
proof. Where there is no signature to match, as for Ollama and OpenRouter, the check reports
**evidence only**: it records what came back and says plainly that it proved nothing. That is not a
failure, the run continues, and a working connection works as before.

### An endpoint that answers 200 with something else

The "Asking a first question" check now reads the shape of the reply, not only its status. An
endpoint can answer successfully with a gateway's own JSON, a sign-in portal's HTML page, or a
streaming frame when none was asked for. Each is now named, with what came back shown alongside, so
you can tell a gateway's answer from the model's. This applies to every OpenAI-style provider, so it covers a gateway in front of Azure
too.

---

### Records deleted outside Adjutant are reported

When someone deletes a record in ServiceNow that a reconciliation integration owns, the next live run
says so. After every live run, Adjutant checks that each record it owns still exists, including
records in tables it only writes to and never reads back, and lists the ones that are gone with the
table, the record and, where the integration may read ServiceNow's deletion log, who deleted it and
when (in UTC). A record that moved to another class is reported as a class change, not a deletion.

- **It reports and changes nothing.** The record is not held or created again, and the run's
  verdict is unchanged.
- **It never claims "nothing was deleted" on a guess.** A part of the check that could not be read
  is said to be incomplete, and if every record reads as missing the run warns that the
  integration's access is the likelier cause.
- **Large integrations are checked in turns:** up to 2,000 records per run, and the next run
  continues where the last stopped.

### Contract versions on the integration page

A reconciliation integration's page now shows every stored version of its contract, and which
integration runs which version. An integration that names a version keeps running it; one that names
none follows the latest version, and the page says so before you save. From any version you can:

- **compare** it with another: views, table roles, publication plans and identity rules side by side,
  with the raw document beneath, and every change that alters what is written to ServiceNow marked;
- **start a new version** in an editor, **check** it with the same rules the server applies when it
  is saved, and **save** it;
- **check it against ServiceNow** before saving: ServiceNow is asked, without writing anything,
  whether it can identify each class the contract writes, and the page says per view what was
  checked, what was not, and anything ServiceNow reported besides.

Any new version needs its own standing approval before it runs unattended.

### Changed: a run with a refused record is not verified

A live run in which ServiceNow refused a record (for example because the record belongs to someone
else) is reported as not verified everywhere: on the run, in its summary and in its run proof.

### Changed: unattended runs keep a log

Everything an unattended run writes to its log now lands in
`$SPLUNK_HOME/var/log/splunk/itmip_llm_agent_runner.log`, one line per message with the run id, so it
can be searched in `index=_internal`. A run that fails before it starts logging writes to
`itmip_llm_agent_runner_boot.log`. The run's Splunk session key is never written to either file.

When the operating system refuses a configured memory or CPU limit for a run (macOS refuses the
memory limit; Windows supports neither), the run now records that on its queue row as well as in the
log, rather than running unbounded without a trace.

### Changed: a proof dashboard is built only when you ask for one

A run that saves something (a search, an alert, a model) or concludes an investigation builds a
"proof" dashboard only when you ask for one, which saves turns and searches. The Console has a switch, **Also build a proof dashboard** ("A dashboard that shows the result works. Adds time to
the request."). It appears only where it can change something: with no agent selected, and for
agents with an optional proof-dashboard step. It is hidden, and the run goes without a proof
dashboard, for agents that build no dashboard (such as Build a SPL search) and for those whose
dashboard is the deliverable (the dashboard-building agents, ATT&CK Tactic Hunt, Fraud Data Coverage
Audit, Fraud Command Center). It is off unless the agent starts it on. It starts on in 17 agent templates:
all AI Toolkit model builds (including CDTSM), the two alert agents, Investigation, the Cribl and
Edge Processor data-quality checks, and Fraud Ring Mapper. With
it off, the agent does not build a proof dashboard and does not ask about one. You can change it
before sending and between turns, and if you ask for a dashboard in your own words you get one. The
switch's state is recorded in the support bundle.

### Changed: a count over indexed fields runs as tstats

A search that only counts events by indexed fields (`index`, `sourcetype`, `source`, `host`), such as
`index=_internal | stats count by sourcetype`, now runs as the equivalent `| tstats count where
index=_internal by sourcetype`. It reads the answer from the index instead of reading every event: on a
test system the same 75 rows came back in 7–11 seconds instead of 321. The same applies to
`timechart span=… count`, to counts per time bucket (`bin _time span=1h | stats count by _time`), to an
AI Toolkit `fit` or `apply` on such a count, and to saved searches, which are stored in the tstats form. The answer says
when this happened and shows both searches. A search that needs anything beyond indexed fields, such
as `log_level=ERROR`, stays as it is. Sorting, renaming, limiting to the top rows or filtering on the
counted columns afterwards is kept. A plain word in the search, such as `ERROR`, is rewritten only after
both forms counted the same number of events over the last 15 minutes, and at least one; otherwise the
original runs. Ask for the original
search and it runs unchanged. A time range written into the search (`earliest=-7d`) that differs from
the one asked for is now pointed out.

### Changed: searches during a run read far fewer events

Saving a report, alert or dashboard no longer reads its whole time range to check it. The check runs
over the last hour first, on a sample of the events, and widens to 24 hours and then the full range only
while it finds nothing. A time range written into the search (`earliest=-7d`) no longer stretches the
check to seven days. For a report or alert the answer says what was checked, for example "checked over
the last hour, sampled 1:10: runs, returns columns host, count (3 rows)", and never claims more. The
saved object keeps exactly the time range you asked for and is never sampled. Ask for it, and the
agent validates the report, alert or dashboard over its full range exactly as saved, after you confirm.

When the matching events can be counted up front from the index, a request over more than a million of
them is answered from a sample first. The answer says so: counts and sums are estimates scaled up from
the sample, while averages, distinct counts, minimums, maximums and percentiles are shown as the sample
gave them; ask for the exact count and the search runs again without sampling. A search with a field condition such as `log_level=ERROR` cannot be counted up front and runs
in full, as before. When every matching event must contain a word, the search reads only the hours in
which that word occurs and says which ones ("searched only … (where ERROR occurs)"); this is exact, not
an estimate. If the word occurs at most 100,000 times, the search is not sampled at all. Checks also
predict their own run time and sample harder before they start rather than run long.

The same search over the same long time range runs once per request. Asking again returns the earlier
result with when it ran and how long it took. A different breakdown of events that were already read in
full is not read again: the answer points to the earlier search, and shows how to reuse its events where
Splunk kept them.

A new tool tells the agent in seconds whether a word occurs and where: the exact count, and the
first and last time it was seen, per sourcetype. It is only for single words. It never answers a field
condition such as `log_level=ERROR`, and finding nothing is not taken as proof that the word is absent.

### Changed: an AI Toolkit model is not saved from too few training rows

Before an AI Toolkit `fit … into <model>` is run or saved, the training rows are counted. Below the
algorithm's minimum the fit is refused with a plain reason, for example "the training set has 1 row;
DensityFunction needs at least 50 to learn a distribution". DensityFunction uses the AI Toolkit's own
`min_data_size_to_fit` setting (50 unless an admin changed it); StateSpaceForecast needs its `period`
and more than its `holdback`; KMeans, SpectralClustering and Birch need at least as many rows as
clusters; every other algorithm needs at least 2. A field the model learns from must also vary: if every
training row has the same value ("every training row has the same count value (0)") or the field does
not exist in the training rows, the fit is refused. For a search over raw events this check looks at the
first 10,000 training rows, so it never reads all the events a second time.

### Changed: the support bundle shows where a run spent its time

A support bundle now contains `timeline.json`: for every run, each preparation step, each model call,
each tool call and each wait for your approval, with its start and end. For a model call through
Splunk, the time spent on the audit and at the AI provider are measured separately, with every retry.
It also records which searches ran as tstats, the training check of an AI Toolkit model, and when the
same base search was read more than once. `summary.md` gives the totals per run. Nothing new is stored
on the server.

### Changed: an internal audit index is checked once an hour, not on every call

With an audit index whose name starts with `_`, the check that proves the route to that index runs once
per hour for each audit index and token in each worker process, instead of on every model call. That
saves about 3 seconds per call on a test system. Every write must still report that it was written, and any failure makes the
next write check again. Nothing about what is audited changes.

### Fixed

- **Backups of collections larger than 5,000 rows contain each row exactly once,** and the backup
  verifies real rows. Restores of earlier backups are not affected: rows are written back by key.
- **Overwriting a dashboard, saved search or alert that is shared with the app works.** Updates go
  to the object's own location, never to a private copy with the same name. A name that is already taken at any sharing level is refused rather than
  copied. If two copies with one name already exist (a private one and a shared one), the agent
  names both and changes neither. A user whose role cannot change a shared object is told so, with
  the roles that can, before anything is written.

### Not in this release

- **Unmanaging ServiceNow records from reconciliation.** A record that leaves a view's selection is
  not yet handed back; declare `retain` for it.
- **A screen for running reconciliation.** Capturing sources, reconciling and promoting are driven
  through the REST interface. The integration page shows the evidence and the contract versions.
- **The `all_ire` and `tables_only` write routes.** Only `hybrid` is available in this release.

### Known limits

- **Freshness-gated contracts.** No collector shipped with this release records *when* it observed
  its source, so a contract that requires fresh sources (`required_sources_fresh`) cannot complete.
  Do not declare it yet. This is deliberate: a source is never reported fresh on a guess.
- **Matching across several sources has not yet been run live.** It is tested, but the live
  checks so far reconciled one source at a time.
- **A lost history cannot yet be reset from the product.** If a contract's reconciliation history
  is lost after a promotion, its runs are refused, because starting over would give every record a
  new identity.
- **The promotion audit line reads as an error.** Each promotion writes one audit line to
  `splunkd.log`, and Splunk logs it at `ERROR` severity under `PersistentScript`. It is not an
  error.
- **A single-source ServiceNow integration writes through the IRE only.** An integration that
  maps one source straight to ServiceNow (no reconciliation contract) cannot choose another write
  route: one that names another is refused when it is saved. It also lacks three safeguards that a
  reconciliation contract has:
  - it does not require a recent write-capability test;
  - it does not record which ServiceNow records it owns;
  - it does not refuse to update a record it does not own.

  Use a reconciliation contract where these matter.

## 2.5.9

The setup wizard now tells you which model actually answered your question, and says plainly when
a gateway publishes no model list.

Adjutant AI now describes its playbooks as what they are: governed agents. The app's labels followed
in 2.7.0.

### Which model you are actually talking to

- **The wizard names the model that answered.** The check that asks a real question now shows the
  model the reply names, for example *answered as gpt-4.1-mini-2025-04-14*. On a gateway-fronted
  Azure resource, this is the only way to see which model runs behind a deployment.
- **An endpoint without a model list is described as one.** When a gateway does not forward the
  model-list route, the check says the endpoint publishes no model list, with the reason.
- **Both Azure model-list routes are asked.** The dated `/openai/models?api-version=` and
  `/openai/v1/models` are both tried, and the check names the routes it tried. If your gateway
  publishes either one, discovery works.
- **A model field that differs from what replied is pointed out before you save.** On an Azure
  address that names a deployment, the model field is the name your usage and spend are recorded
  under. The wizard now says when it differs from the model that answered, and names the value to
  use. A deployment name in that field is not treated as a difference.
- **The support package records which routes were asked**, and every URL in its evidence is redacted
  by shape, so an address pasted with a credential (`https://user:pass@host/...`) never carries it
  into the file.

Worth knowing: a readable model list returns your account's model catalogue, which can run to
hundreds of entries, not the deployments on this resource. Mapping a deployment to its model needs
the Azure control plane, so on a gateway-fronted resource the reply to a real question is the source
for which model you are getting.

## 2.5.8 "Everything it was told to do"

Playbooks carry all of their instructions, every path to an AI service agrees on where a request
goes, and a dashboard is reported as created only once it exists.

### Playbooks carry all of their instructions

**This is the reason to take this release.** A playbook is a short procedure plus the reusable
**skills** it declares: correctness traps, performance priorities, evidence, naming and more. A
playbook picked on the Ask tab now sends every skill it declares together with its procedure. On
"Improve an existing SPL" that is 40,469 characters of instructions, including the `tstats` guidance
for making a search faster. If a playbook gave you a shallower answer than you expected, run it
again.

### A dashboard is reported as created only once it exists

Publishing writes to a staging name first, and moves the dashboard to its real name only after the
rendered dashboard has been checked. "Created dashboard" and its link now appear only when that move
completed. A publish that does not complete says so, names the staged copy and links to it, so you
can see what the check saw.

### Every path to an AI service agrees on where a request goes

The setup checks, requests through the Splunk server, browser-direct requests and the scheduled
health check now all take the address from one place, and a test compares them across every service
and every Azure address shape, so the wizard checks the address your requests use.

What this gives you:

* **Gemini works through the Splunk server**, the only way it can be called.
* **Azure reaches the deployment** whether you stored the resource address or a complete address.
* **A connection with no stored address works.** Most services publish one fixed address, so an
  empty field is correct. Connections you already saved work without being saved again.
* **A new connection goes through the Splunk server by default.** That keeps the key on the server
  and reaches private endpoints. **A connection you already have keeps its own setting**, so a
  working browser-direct connection stays browser-direct.
* **The scheduled check accepts the private addresses the setup checks accept**: an Azure Private
  Endpoint, an AWS PrivateLink interface or a gateway inside your VNet. Working OpenAI and Anthropic
  connections pass it too.

Loopback and link-local addresses are still refused by every check, and so is a name that resolves to
both a public and a loopback address.

The network panel now lists the host for services with a fixed address.

### Azure OpenAI behind a gateway

For Azure OpenAI fronted by a gateway, such as an Azure Function on a private endpoint:

* **The wizard reads the deployment name from the endpoint** and uses it as the model, because that
  surface publishes no model list and Azure has no default. A model you enter yourself still wins,
  and an endpoint that names no deployment says so.
* **The final step completes on a healthy run.** The check that assembles the configuration no
  longer ends in an internal error.
* **The request body carries no empty model field**, which some gateways reject. It now has the same
  shape as a request that works from a command line.
* **Pasting the address the Azure portal shows** now gets a message that the address names the
  resource but not a deployment, and points at the button that works the rest out for you.
* **A mistyped deployment name is reported as the problem**, at the first check that can see it.

### You can choose how requests travel, where there is a choice

The call mode is now on step 2 of the wizard, so you can change an existing browser-direct
connection. It defaults to going through the Splunk server, which keeps the key on the server and is
what makes scheduled questions work. It appears only for services that can be called from a browser.
Where a stored connection says browser-direct for a service that cannot do it, the wizard corrects
it and shows you the correction.

### Rechecking a connection shows what it is about to change

Opening an existing connection and running the checks carries its stored values forward. Step 4 now
states, field by field, what the record holds and what the checks proved, and writes neither until
you press Save.

### Dashboards checked as they are built

The dashboard compiler refuses a Dashboard Studio build with a message naming the route that works.
Click-through actions are checked: one that points at a panel that does not exist, or sets a filter
the dashboard does not have, is refused when the dashboard is built. Every shipped playbook declares
which of the two dashboard routes it uses.

### Smaller things

* **"Finding models that work" says which model it will use.** Where a list is readable, it says how
  many were found alongside the one it picked.
* **The connection editor keeps one width** as you move between its tabs, so the buttons stay under
  the pointer.
* **The network panel checks a plain-HTTP address as plain HTTP**, without reporting a certificate
  problem.
* **The support package describes a connection's configuration consistently**, and a check that
  fails inside the app records where, so the file can be read without the server.

---

## 2.5.4 "The RCA report, read at 3am"

The ITSI Root Cause Analysis e-mail is easier to act on: values with their thresholds, when the
fault started, and a subject line you can triage from.

### The numbers now mean something

The driver KPI reads **"51368, critical at or above 8"**, with the unit where your KPI defines one,
from the unit and threshold ladder ITSI publishes for every KPI.

Which end is bad is worked out rather than assumed: a queue or an error count is bad when it rises,
a health score or a hit rate is bad when it falls. Where ITSI publishes no threshold, the bare value
is shown rather than an invented one.

### When it started, and how long ago

The summary says **when the service degraded and how long ago**, the first thing an on-call engineer
asks. The window carries absolute timestamps too, so the mail still reads correctly after a night in
an inbox.

### A subject line you can triage from

The subject now names the finding:

* `[RCA] appService — infraService2 looks responsible — High`
* `[RCA] webShop — analysis blocked: the data behind database is not trustworthy on <host>`
* `[RCA] webShop — nothing wrong found`

Someone scanning thirty alerts can act on that without opening it.

### Each recommendation once

A suggested KPI appears once, deduplicated on its dimension, and the draft **references** the sketch
rather than reprinting it.

The sketches are labelled as a starting point rather than a runnable search: they carry no time
bounds and may use field names your environment spells differently.

### Smaller things that add up

* **A zero next to a broken feed says so**: a reading of zero is what a stopped feed looks like, not
  evidence that the measured thing is at zero.
* **"Strong" is labelled as a strength band**, so it is not read as a probability.
* **Confidence has its own colour**, apart from the red that means something is wrong, and a shape as
  well, so the report survives greyscale printing and colour-vision differences.
* **Each collapsible section names what it explains.**
* **Suggested dependencies say plainly** that they are different service pairs from the ranked
  candidates: one is a dependency your topology declares, the other is one it does not.
* **The mail carries a real plain-text alternative**, so a policy that strips HTML still delivers
  the message.

---

## 2.5.3 "A private endpoint is a real endpoint"

**If you connect an LLM over a private address, upgrade.**

### An endpoint on your own private network is accepted

An Azure Private Endpoint, an AWS PrivateLink interface and an API gateway inside your VNet are on
private addresses by construction; that is what they are for. The setup checks now accept them, as
the app's own request path always did.

Loopback and link-local addresses are still refused, for every provider and every check: the cloud
metadata service, and whatever is listening on 127.0.0.1 on your search head. A name that resolves
to one public address and one loopback address is still refused too.

### A refusal says who made it

When the app refuses an address for its own reasons, it now says **Refused by this app**, with the
reason, and says plainly that the name resolved, the network was never asked, and the fix is not
with a network or DNS team. A genuine DNS failure still reports as one.

---

## 2.5.2 "One connection, several tenants"

### An LLM connection can now serve more than one Organisation

Only an administrator can create or change an LLM connection, so the question a connection answers
is who may **use** it. A connection now lists **as many Org/BU pairs as you like**, so tenants that
share one provider account need one connection, one key and one thing to rotate:

* Naming an **Organisation on its own** covers every Business Unit in it.
* Naming **several pairs** makes the connection usable by anyone in any one of them.
* Naming **nothing** leaves it open to every Organisation and every Business Unit, which is the
  default and what most installs want.

It is on both screens: the setup wizard's first step, and the plain connection form for
administrators who do not use the wizard. Both write the same field with the same control.

**"Only the DFLT Organisation"** can now be said: `DFLT` is a real tenant, distinct from "everyone".

**Nothing changes on upgrade.** A connection saved before 2.5.2 keeps exactly the reach it had: one
scoped to an Org still serves that Org, and the shared bootstrap connection stays open to everyone.
You get the new behaviour on connections you edit.

Membership is resolved on the server from the caller's own Splunk roles, never from anything the
browser sends, and the explicit per-user and per-role grants continue to work as overrides.

### A provider's refusal in its own words

* **The credential check names a model where it must.** For OpenAI, Anthropic, Groq, Gemini and
  OpenRouter it uses a cheap model for that one check, and a model you chose is never overridden.
  Ollama asks for a model, because it serves only the models you have pulled. Azure and Bedrock
  still ask for the deployment.
* **A provider rejection is recognised and shown in the provider's own words** next to the app's
  reading of it, on screen and in the support package. Credentials a provider echoes back in its
  error text are removed before the file is written.
* **A refused request says what was proved**: the credential was accepted and the request refused,
  with the provider's own reason underneath.

### Rechecking a connection keeps everything it holds

* **Opening an existing connection in the wizard carries the whole record**: the model, the
  api-version, the call mode and its Organisations and Business Units. A connection scoped to one
  Business Unit stays scoped to it.
* **An existing connection is updated, not created again**, so **Open in wizard** works on
  connections created before 2.5.0. The update merges: fields no wizard step shows (an Entra
  authority host, extra headers, a per-user assignment) are kept, and the creation date stays.
* **A failed update keeps the credential** of an existing connection, and the message says what
  happened.

### The model comes from your account's own list

Where a provider does not ask you for a model, the models check picks one from the list your
credential can see, preferring the small, cheap end of the range. It never picks an embedding or
speech model. The other checks use that model, and the connection is saved with it.

* **The sign-in check reports a credential the provider accepted as accepted**, even when the model
  the wizard tried was not found; the models check then supplies a real one. A model **you** typed
  and got wrong is still reported.
* **The record adopts the model the checks used**, and step 4 shows it before you press Create.
  Azure and Bedrock still ask for the deployment name.

### The API key you type is the key that gets used

**If you are on 2.5.0 or 2.5.1, upgrade.** The wizard keeps the key you type and sends it with every
check.

### The support package records what the checks found

The package carries each check's own result: what passed, what it found, how long it took, and the
status each host answered with, so it can be used to check the conclusion, not only to repeat it.

---

## 2.5.1 "The address nobody was asked for"

A fix release for 2.5.0.

### Choosing a service with a fixed address works with just a key

**If you are on 2.5.0, upgrade.** Every provider with a fixed address now uses it: OpenAI,
Anthropic, Groq, Gemini, OpenRouter and Ollama. Choose one, paste the key, and the checks run. An
address pasted as a bare hostname is completed rather than refused.

**Bedrock** derives its address from the region in one place, and a test asserts that the route the
checks prove is the host the later stages call.

### Three clear messages for three situations

**No address supplied**, **that is not a URL**, and **this app will not send a server-side request
there** are now separate messages, because each needs a different response. The last keeps its
wording for a genuine loopback or private address. The first two say plainly that nothing has been
sent anywhere.

### A run that stopped says so

Checks below a failure say **Not run**, the run is reported as finished, and the support package is
available at once. "Not run" is distinct from "Skipped": a skipped check did not apply to your
setup, a not-run check never got its turn.

---

## 2.5.0 "Set it up, and know that it works"

A setup wizard checks a new LLM connection the whole way through, and says who can fix whatever it
finds.

### The setup wizard

**Settings, then Add LLM**, now opens a four step wizard: choose a service, enter the details,
test the connection, review and create. The old form is still there behind "set it up manually
instead", for administrators who already have all twenty three values and do not want to be
walked through them.

Ten checks run in order, each one budgeted so it finishes inside Splunk Web's own timeout, with a
live checklist rather than a spinner. They prove, in order: the name resolves, the route is open,
the browser can reach it where that matters, the endpoint is the provider it claims to be, the
credential is accepted, the model list is readable, a real question comes back answered, and a
real tool call is made and returned.

That last pair is the point. A green tick that only means "the key is valid" is what most test
buttons give you, and it is why a connection can pass a test and then fail on the first question.
The wizard asks the model what two plus two is, checks the answer, then asks it to call a Splunk
tool and checks that it did.

### It tells you who can fix it

Every failure resolves to one of over a hundred and fifty recorded remedies. Each names what
happened in your terms, **who can fix it**, roughly how long that usually takes, and where the
checks resume once it is fixed. The wizard reruns from the earliest check the fix could have
affected, not from the beginning.

Where the fix belongs to somebody else, you get a block to paste into a ticket: source host with
its address, destination with its address and port, the direction stated as outbound, the reason,
and a reproducing `curl` with the credential replaced by a shell variable. A refused connection
gets a **different** block with a different heading, because a refused connection means the route
works and nothing is listening, and raising a firewall request for it wastes days.

### Corporate networks

The wizard tries every host your connection needs against every route it could take: direct, the
proxy you entered, and splunkd's own. It works out which hosts need the proxy and which must
bypass it, writes both settings, and then proves them together, because a grid of green cells is
not the same as a working configuration.

It names the appliance in the way, where the appliance signs its own error pages. Squid, Blue
Coat, Zscaler, Netskope, Cisco, Forcepoint, Palo Alto and others are recognised, so you learn
that your own proxy refused you rather than that "something" did.

### Connection status on the list

Every LLM configuration now carries a status: Working, Reachable, Working with a warning, Failed,
Not checked, or Saved unverified. Each one carries its age and what it actually proved. Rendering
never touches the network, so opening Settings is never slow because a provider is slow. A light
check runs on a six hour schedule and costs nothing: no completion, no tokens, no invoice line.

Credentials that expire are warned about at thirty, fourteen, seven, three and one days, and on
the day. The mail channel is checked before it is relied on, because a warning nobody receives is
worse than none.

### The support package

On the test step there is a small button that builds a file you can inspect and send us. It
carries the checks, the URLs with credentials masked, the versions, the provider, and what each
appliance answered. It is built from a list of named fields rather than by redacting a blob, and
it never contains a credential: request header values never travel, because a header value is a
credential by construction.

### Known limits, stated plainly

**Azure** is verified against real resources: four host forms including AI Foundry project
endpoints, both API key and Entra service principal, and the audience proved rather than guessed.
**AWS Bedrock** is complete and has been exercised against every refusal AWS returns, but no call
has yet succeeded against a live account with model access. **Ollama** carries fewer recorded
failure signatures than the other providers.

## 2.4.2 "One event per record"

Network-policy data lands as one event per record with fields you can trust, tenant data lands under
its own tenant, and every Ask completes. **If you are on 2.4.0 or 2.4.1, upgrade.**

### Ask completes reliably

Every Ask goes through the Splunk proxy, with its provider fallback chain in place, and returns an
answer instead of `Internal error`.

### One event per network-policy record

A stored device snapshot now lands as **one event per rule**, and the same for the object, warning
and snapshot families, so `| stats count by device_id` counts rules. Each family has its own
props.conf stanza, and a source stanza covers any source type added to that path in future.

OCSF agent-telemetry events are timestamped from the `time` field in the OCSF envelope, one stanza
per OCSF class.

**Upgrading.** These are index-time settings: they apply to events indexed **after** a splunkd
restart. To bring earlier events into the new shape, remove them and store the snapshots again.

### Fields that do not collide with Splunk's own

A policy field whose name Splunk already owns, such as `source`, is written to the index as
`original_<field>` (`original_source`), so `| table source` shows one value. The KV Store rows, the
policy graph and the API keep the model's own names, so every `tuple_id` stays as issued.

### `source` and `host` describe where the data came from

`host` is the machine the configuration was **read from**: the device or manager when it was reached
over the network, and the Splunk instance itself when the input was a file or a paste. `source`
names the input: a file path when the collector recorded one, else the file name, else
`cisco:asa:config` for a device configuration or `cisco:fmc:api` for a manager collection. An FMC
collection is labelled by the **manager**, not by the device platform it describes.

### Each Org sees its own mappings

The shipped example mappings are seeded into every Org's own mapping collection, and the Mappings
tab resolves the same Org the runtime does, so what you verify and clear is what your schedules run.

**Worth knowing:** a mapping authored on 2.4.0 or 2.4.1 may sit in the fallback Org's collection. It
is not lost; re-create or re-scope it under your Org if you need it there.

### Shipped mappings take their corrections

Corrections to a shipped mapping now reach an untouched system-owned row on the next seed. Clearance
for unattended use is carried across an unchanged re-seed and **revoked when the content changed**,
recording who had cleared it and why it was revoked, so a changed mapping stops and asks. The
shipped Cisco ASA mapping carries `device_id` and `source.schema_version`, so the writer's schema pin
can refuse a batch that would lose its NAT view.

### The ASA playbook uses the current mapping

"Cisco ASA Policy Ingestion (mapping-driven)" names `cisco-asa-config-to-network-policy-v2`, which
matches the 2.0 source schema the pipeline emits. The trailing `-v1` / `-v2` in a mapping name is
its **schema generation**, not its lifecycle version. The playbook's mapping picker shows each
mapping's title alongside its ref, flags a superseded choice with its successor's name before you
save, and says that clearing for unattended use is a separate step from promoting.

### Policy records carry your Org and BU

Network-policy, memory and mapping tool calls send the host app the user is working in, so records
land under the Org and BU shown in the header. This is a context hint, not a grant: an Org matches
only when the caller's real roles also match its `role_patterns`. Records written on 2.4.0 or 2.4.1
through these tools keep the Org/BU they were written with.

**This one is in the frontend bundle**, so hard-refresh the browser after upgrading.

### Collected firewall configurations are administrator-only

The collections that hold collected configurations, their parses and snapshots are now readable and
writable by **admin / sc_admin** only, on every path. Every netpol read already went through the
admin-gated endpoint, so nothing changes in use. The published policy collections
(`itmip_network_policy_rules_current` and its siblings) stay readable: they hold modelled policy, not
credentials. **If you ran a collection on 2.4.0 or 2.4.1**, rotating the credentials in those
configurations is recommended.

### Warnings you can trace back to what they are about

Warning events carry `refs{}` (the ACL name, the object id, the uuid an FMC rule referenced),
`evidence_ref` in the same `<artifact_id>#L<line>` form that rules use for `raw_evidence_refs`, and
`artifact_id`, so one idiom locates a warning and a rule alike. The configuration line itself stays
in the protected, secret-scanned artifact. Byte-identical warnings from one collection collapse to
one; anything that differs, even by a line number, is still two.

---

## 2.4.1 "Getting connected"

Connecting to Azure OpenAI behind a corporate API gateway or a private endpoint: the app finds the
address for you, the connection test checks the address as well as the sign-in, and proxy exceptions
are set per configuration.

### Find my endpoint (Azure OpenAI)

Azure needs the complete address of a deployment: everything up to and including
`/chat/completions`, with the deployment name and an api-version in it, and behind a gateway a path
prefix chosen by whoever publishes the API.

A **Find my endpoint** button beneath the endpoint field works this out. Give it whatever you were
given, often just the hostname, and it works out the rest from the Splunk server itself, then offers
to fill in the endpoint, the deployment and the api-version in one click. Where the service lists
its deployments, it shows each one together with the model behind it, so you can see whether the
deployment named `gpt-4o` really runs gpt-4o.

It reads *how* each attempt is refused: a gateway refusing an address it does not publish answers
differently from Azure refusing a deployment name it does not have, and the second proves the rest
of the address is right. When it cannot finish, it says exactly what is still missing, for example
"the address and version are confirmed, the deployment name is not". It recognises a service that
speaks the OpenAI dialect and tells you to change provider. It runs only when you press it, and it
is capped so it cannot flood a gateway.

### Test connection checks the address, not just the sign-in

The connection test reports the credential and the address separately. When the address does not
work it says so, and says why: an address left as the service base, or a deployment name that does
not exist. When everything is right, it names the model that answered.

### Proxy exceptions, per configuration

Signing in to Microsoft and reaching the AI service are two destinations, and a locked-down network
often needs the proxy for one and a direct connection for the other. A configuration that uses a
proxy can now list the hosts that bypass it: sign-in goes through the proxy, the AI service is
reached directly, nothing else on the server is affected, and the change applies when you save.

### Fixed

- **Model discovery works behind an API gateway**: it keeps the gateway's path prefix.
- **Deployments with your own names are priced.** For a deployment named for your environment, such
  as `acme-gpt4o-prod`, the model that answered is recorded alongside the configured name and used
  for pricing; where the two differ, both are kept.
- **A licence key issued without a device limit is named as such.** The licence page says the key
  needs reissuing, instead of offering re-activation that cannot help.

---

## 2.2.2 "Finish the dashboard"

A maintenance release about one thing: a run that does the work ends with the dashboard on screen.
Where the assistant's safety check finds a problem, the builder now fixes it or keeps the work open
for the fix, instead of only refusing.

### Fixed

- **Dashboards are repaired instead of refused.** When two panels run the same underlying search,
  the builder creates the shared search once, points both panels at it, and keeps the fields those
  panels need. Your dashboards get the efficient shape without the run being interrupted, and the
  same search runs once.
- **A shared search widened for several panels keeps every widening**, so each panel gets the events
  it needs.
- **Values a panel calculates for itself**, such as a formatted date or a derived score, are no
  longer demanded of the shared search. The guidance says that panels sharing a search are siblings,
  not a sequence, so a value every panel needs is calculated where all of them can see it.
- **A dashboard stays open for editing when publishing fails**, as the message says, so the repair
  works on the dashboard you built.
- **Special characters in a panel's text are handled safely**, whichever one is used (for example
  `&ge;`).
- **An empty shared-search reference is treated as no reference.**

### Improved

- **Detections are held to what you asked for.** New guidance covers the ways a detection can look
  perfect and point at the wrong event: matching a wider set of events than you described, being
  loosened until it returns a row, discarding the field that distinguishes one event type from
  another, or dropping the amounts and account numbers an analyst needs. The assistant reads its own
  result back against the raw events before handing it to you.
- **"No results" is not accepted as proof a detection works.** For a rule whose job is to match
  something, an empty result proves only that the syntax is valid. The assistant establishes whether
  the event does not happen in your data or the rule cannot detect it, and runs over a period that
  covers the evidence it has already located.
- **Sequence detections ("A, then B, then C") are ordered by timestamp**, so a textbook match is
  found.

### Changed

- **"Create / Update user template" are now "Create / Update user playbook"**, matching
  the Playbooks tab they belong to. Existing private playbooks you authored are
  unaffected; the old entries are retired so you are not offered both.

---

## 2.2.1 "Proven"

A maintenance release, proved by running it against live data, with one new capability.

### Fraud rings your risk threshold cannot see (Enterprise, fraud-analytics)

Risk-based alerting adds up one entity's score across many events. A fraud ring is the
opposite shape: many entities sharing one thing. Because those are different questions,
no amount of threshold tuning finds a ring. Seventeen mule accounts each earning fifteen
points against a threshold of forty look like seventeen well-behaved accounts, since the risk
was split seventeen ways and no single account ever crossed. Lower the threshold and you
get seventeen false positives, not one ring.

This release adds the query that asks the other question: group by the shared attribute
instead of by the account. Nothing new has to be collected, because fraud risk rules
record the linking attribute alongside the score; this query reads it back.

It is rarity-weighted, which matters more than it sounds. Ask only "what is shared" and
the answer is always the corporate proxy that everybody sits behind. Shared attributes
are ranked the same way the Fraud Ring Mapper ranks them, so a shared password hash and
a shared IP are never treated as equal evidence, and values that are simply
infrastructure are shown separately rather than quietly removed — a short list should
not be mistaken for a clean estate.

It is also honest about one thing it cannot know. It counts accounts that some rule
already scored, which is not the same as how many accounts exist that share the value.
So it hands you the search that settles it against your real data, and until you run
that, it labels its own confidence as provisional instead of guessing.

If you cannot name a starting account, the Fraud Ring Mapper will now find candidates
for you before it starts walking.

### Fixed

- **Readiness grades data history as well as fields.** Structuring is a run of individually
  unremarkable deposits and layering is a graph, so neither is visible in a short window however
  complete the feed is. A use case whose data does not go back far enough is capped at partial with
  the shortfall named, the gap you close with a retention policy rather than an onboarding
  project.
- **ServiceNow tool calls resolve the caller's tenant correctly.**
- **The fraud readiness dashboard:**
  - its summary panel resolves the readiness data in whichever app the dashboard is generated into;
  - it shows the audit's own verdicts exactly as computed;
  - the coverage audit builds it through the dashboard builder, so every panel must return data
    before it is published;
  - a data-quality panel (ingestion check, TrackMe, Cribl or Edge Processor) is always present,
    also when everything is clean, because a readiness grade over a late or half-delivered feed
    answers about the wrong data, and "we checked and it is healthy" is a finding.
- **Asking for a readiness audit in plain English reaches the readiness audit.**
- **Fraud verdict columns are coloured.** Ready, partial and blocked, and the feed inventory's
  present and absent, are in the status colour map.
- **A dashboard opened from a finished session loads straight away** in its own browser
  process.
- **A base search can be amended** with a new tool, so a publish refusal that asks for that is
  resolved in one step.
- **The write-confirmation prompt appears only for writes that can succeed**: validation runs
  first.
- **Token and cost accounting includes cached tokens.** With prompt caching the provider reports
  only the uncached part of the input; cached tokens are now recorded, priced and shown. This is
  about what the app reports, not what you are charged.
- **Test Connection for Azure finishes inside Splunk Web's time window** on a broken network, and
  tells you which stage failed.

### Improved

- **History groups by conversation.** A playbook run and its follow-up replies are one entry, with
  the turns nested inside and a combined cost.
- **Large tool results no longer inflate every later call.** A stateless chat API re-sends the whole
  conversation on each tool round-trip, so results are bounded before they enter it.

---

## 2.2.0 "Explain"

### Explain a SPL search — free on every tier

Point it at a search and get back an explanation you keep. Paste the SPL, name a saved
search, or give it a dashboard and let it explain every panel. You get a private
dashboard and a private saved search holding the same search fully commented, using
native SPL comments so the commented copy is still a real, runnable search rather than
a printout.

This is on **every tier, including the free one**. Reading somebody else's search is the
first thing a new Splunk user needs and the last thing they should have to pay for.

**It explains what the search does here, not what the commands mean in general.** Your
macros are expanded to their real definitions. `tag=web` is resolved to the eventtypes
it actually selects on your system. Lookups are shown with their real columns. Command
behaviour comes from your own installation's grammar, so an app-contributed command is
described correctly.

**And it runs the thing.** The pipeline is split at up to four points and each piece is
executed over your sample window, so the walkthrough says "the base search returns 4,812
events with 14 extracted fields; after `stats count by host, status` that becomes 37 rows
with 3 fields" using your real names and numbers. A field the SPL references that never
appears in the results is flagged — the most common silent SPL bug, and one no
text-only explainer can see. A search that returns nothing is bracketed to the stage
where it broke.

Nothing it could not verify is presented as if it were. Verified and unverified
statements are never mixed together quietly.

### "Explain this" is usually "why did this stop working"

Those two questions arrive in the same sentence, and reading SPL cannot tell them apart:
a search whose data stopped arriving looks exactly like a search that was always wrong.

So every run takes a feed verdict for the indexes involved, whether or not the search
looked healthy. A source that stopped reporting half its hosts, or is arriving four
hours late, still returns rows and still looks right — that is precisely when a check is
worth having. When something does look off it goes further: ingestion parsing errors,
Cribl Stream and Edge Processor if they front your indexers, and the CIM layer, where a
perfectly written search returns nothing because acceleration has not backfilled or the
index is not in the data model's allowlist.

All of that is available on every tier. The per-field CIM audit still needs
Professional, and when it is not available the dashboard says so in place, naming what
that audit would have told you.

### Fixed

- **CIM Coverage Audit acceleration check** reports the real counts per source. If an earlier
  audit said acceleration could not see your data, run it again.
- **Generated dashboards.** Where Splunk answers malformed markup with "Invalid XML.", the app
  says what is actually wrong and repairs the common cases itself. Panels bound to a shared base search are checked for the field-pruning
  trap that makes a panel render empty, or show a wrong number, while the same search
  works fine when opened in Search.

---

## 2.1.0 "Fraud"

Splunk's own App for Fraud Analytics reaches end of life on 1 May 2027, and it is
not alone: the App for Anomaly Detection retired in 2025, standalone UBA ends in
January 2027, and the App for Behavioral Profiling froze at Splunk 9.4. Four
packaged analytics apps retiring on one path, and their customers have no answer
today. This release is that answer.

- **Find out what your data can actually support, in about a minute.** The Fraud
  Data Coverage Audit reads your real events and tells you which fraud use cases
  you can run today, which are partial and why, and which are blocked with the
  feed that is missing named. It works out which of your sources is which by
  looking at what they CONTAIN, not what they are called, because real
  sourcetypes never match the documentation. Today this answer takes a workshop
  and three weeks of a consultant.
- **The check nobody else makes.** It measures whether your entity keys actually
  survive from one feed to the next. Ring detection is the payoff use case and it
  is the one most often declared ready on the strength of the fields being
  present, then failing because an account or device cannot be followed across
  the boundary. It also tells you when a feed carries every field perfectly but
  only knows about a fraction of your customers, which is a different problem
  with a different fix.
- **Count actors, not accounts.** One person can open many accounts using the
  fact that Gmail ignores dots, and to your signup system they look like many
  different people. Adjutant knows to collapse those, and knows NOT to do it for
  other providers, where merging two customers would invent a fraud ring that
  does not exist. When it links entities it always shows you how rare the shared
  attribute is, because a shared IP address means nothing behind a mobile network
  and a great deal on a home line.
- **Scoring that fits where you already are.** If you run Enterprise Security,
  everything goes into your existing risk framework and nothing parallel is
  built. If you do not, it uses the same field names anyway, so the day you buy
  ES you change a destination rather than rewrite your detections.
- **Behavioural profiling that outlives the app it replaces.** Describe the
  behaviour in a sentence and get a working indicator, anomaly rule and ranked
  entity list. It compares an entity against its own history, or against its peer
  group, which the retiring app could not do. It also watches for a feed dying
  behind a profile: when that happens the scores simply fade, and fading looks
  exactly like everyone behaving better.
- **Nothing here needs those retiring apps.** Every playbook, tool and piece of
  knowledge works on a plain Splunk estate. What we took from the retiring apps
  is their METHOD, not a dependency on them: the risk-contribution model, the
  behavioural profiling pattern, the entity pivots and the fraud use case
  catalogue are all reimplemented here and improved. If you do still run either
  app, importers can lift what you built into the native form, but that is a
  convenience rather than the point.
- **The fraud patterns it now knows.** Signup fraud (many accounts sharing an
  email, IP, phone, password or bank account), account takeover (brute force
  against credential stuffing, one address against many accounts, impossible
  travel, and the profile-change-then-money-movement chain), money laundering
  (funds converging then dispersing, amounts kept just under a reporting
  threshold, sanctioned-country exposure), and two narrow verticals in
  unemployment-insurance claims and controlled-substance diversion. All of it
  reworded into our own framing, with nothing copied from Splunk's
  documentation.
- **Eight playbooks**, including triage for both public sector claims and
  financial fraud. Both start by checking the data is actually flowing before
  offering any verdict, because a quiet fraud queue is either good news or a dead
  feed, and you should know which.

Fraud features need Splunk Enterprise and the fraud licence feature. Where either
is missing they stay visible and explain what is needed rather than disappearing.
The demonstration dataset has no licence requirement at all, so a trial
environment always works.

One thing said plainly: Adjutant AI is not a fraud detection engine and does not
try to be. It will not decline a card payment in a hundred milliseconds; that is
what the dedicated engines are for. It is the layer above them that finds what
they miss across channels, connects the entities they cannot, and turns three
weeks of investigation into an afternoon with a trail you can hand to an auditor.

## 2.0.7 "Memory, Scheduled Ask & Integrations"

Adjutant AI gains a durable memory, a scheduled/unattended surface, and a governed data-integration
subsystem — so it stops re-asking, can run on a clock, and can sync a system of record into Splunk
under a contract two humans have reviewed.

- **Memory — it stops re-asking.** A small, durable, per-tenant memory: **learned facts** (the index
  a report uses, what "the Cribl search" means for a team) captured the moment they're learned, and
  **integration watermarks**. Two new Knowledge tabs — **Learned Knowledge** (a confirm queue;
  promote a fact to the whole Org) and **Integration State** (force a watermark to replay or skip).
  Unattended runs use **confirmed facts only**; a captured-but-unconfirmed fact can't silently steer
  a run that writes to a target. Backed up per Org with the daily KV Store backup; a content-pack
  upload never overwrites it.
- **"Templates" are now "Playbooks."** A presentation rename that finishes an inconsistency the engine
  already had (the alert action was always "Run Investigation Playbook"). No data migration. Explicit
  **run-mode tags** (`triggered` / `scheduled` / `integration`) replace the old bare `playbook` tag.
- **Scheduled Ask.** A new admin tab to run a Playbook on a cron schedule — a **Scheduled Job**
  (run and deliver a result; Professional+) or a **Scheduled Integration** (read a source, write a
  target, keep watermarks; `ai-integration` feature). Each is a private, service-account-owned saved
  search that just *triggers* a governed, single-flighted, bounded run — no per-member scheduler
  racing over shared state.
- **Governed integrations.** A **mapping spec** is the contract: a versioned, declarative, lint-checked
  `source → transforms → destination` record the runner executes deterministically — the model never
  transforms rows. Author it in the new **Mappings** tab (a visual three-pane pipeline editor with a
  live sample rail, or JSON), promote it **4-eyes**, and **earn** unattended clearance after a verified
  run. Schema **drift** is detected deterministically, diagnosed by the assistant, and decided by a
  human — never a silent rewrite. Records land via **`splunk_writer`** (KV Store / CSV / HEC / spool,
  per-record routing, a fail-closed destination allowlist from the contract). Two ServiceNow example
  mappings and a standard mapping-driven integration Playbook ship to clone and parameterize.


## 2.0.6 "ITSI RCA — Industrialise"

The Root Cause Analysis engine reaches its industrialise milestone, and the smaller items deferred
from earlier trains are completed. All analysis-only and off by default.

- **Recovery verification** — after RCA names a cause, re-check whether the service actually recovered
  (which corroborates the cause) or is still degraded / newly regressed elsewhere.
- **Calibrated confidence** — where enough analyst feedback exists, the engine shows a genuinely
  calibrated likelihood for a candidate instead of a raw internal score; until then it keeps the
  existing strength wording (never a made-up number).
- **Draft, recommend-only remediations** — RCA can produce reviewable draft fixes routed by cause
  (restore the feed on the culprit host, fix onboarding/timestamp config, restart a stalled input,
  correct the monitoring, look upstream, add a KPI). Always a suggestion — never executed.
- **Data-driven playbook** — the RCA phase sequence is now a validated, dependency-checked contract
  rather than a hardcoded list (same order, now extensible).
- **Sharper feed diagnosis** — names which forwarder/HEC/pipeline host is the culprit, and adds
  dedicated Cribl and Edge Processor pipeline-health checks.
- **Better lineage & safety** — resolves raw host/IP to canonical ITSI entities via declared aliases;
  follows saved-search/eventtype references inside subsearches; and hardens the unattended template so
  it can only follow the unattended procedure.

---

## 2.0.5 "Resource-consumption monitoring"

A clear, per-tenant answer to *"how much does Adjutant AI cost to run?"*

- **New "Resource Consumption" dashboard** shows the CPU, memory, threads and Splunk search-slots
  Adjutant AI uses — broken down **by Org and by Org/Business-Unit** and by workload (interactive
  Ask, unattended RCA and unattended runs).
- **Real per-run measurements.** Unattended work runs in its own process, so the app now records
  actual CPU-seconds, peak memory and thread counts for each RCA cycle and each automation run,
  tagged with the Org/BU it ran for. The numbers are content-free (counters only) and always on.
- **Honest by design.** Interactive Ask runs inside Splunk's shared handler, where memory can't be
  pinned to one tenant — so for Ask the dashboard reports search CPU/slots (from Splunk's own audit
  log, mapped to Org/BU) and token/cost usage, and says so plainly, instead of inventing a figure.

Additive and safe; no change to how analyses behave.

---

## 2.0.4 "ITSI RCA — discovery & external fold-in"

The ITSI Root Cause Analysis engine completes its discovery train:

- **Latent-dependency discovery** surfaces a likely service dependency that isn't declared in your
  ITSI topology but shows up in the data (shared inputs/entities, at-the-same-moment degradation) —
  proposed as a ready-to-review suggestion, never created automatically.
- **External-AI fold-in** can consult an external AI provider's read of the incident and weigh it in
  as corroborating evidence — it can strengthen or temper a finding, but never overrides the
  engine's own deterministic verdict.

Analysis-only and off by default.

---

## 2.0.3 "ITSI RCA — data-supply legs"

The ITSI Root Cause Analysis engine learns to read a KPI's **data supply chain as distinct legs**:

- It classifies where a KPI's data actually comes from — a DB Connect input, a universal forwarder,
  HEC, an Edge Processor / Cribl pipeline, syslog, or a scripted input — and shows which leg carries
  the most data ("the largest bar").
- When a feed problem occurs, it can point at the **specific leg** that failed (for example "the DB
  Connect leg stalled") instead of just flagging the whole index.
- Behaviour-drift baselines can now be **seasonal** (same time last week) as well as the 7-days-prior
  default, so normal weekly patterns aren't mistaken for problems.

Analysis-only; changes nothing about how the engine behaves until you opt in.

---

## 2.0.2 "ITSI RCA — KPI Behaviour Analysis"

The ITSI Root Cause Analysis engine learns to read **how your KPIs are behaving**, not just
whether they are red:

- **Every KPI, including healthy ones, is profiled for behaviour drift** — a meaningful shift in
  a KPI's value that its own red/green threshold may miss (for example, response time slowly
  creeping up after debug logging was accidentally left on).
- **Entity-level behaviour** pinpoints *which* entities are driving a service's degradation, not
  just that the service is unhealthy.
- **Suggested-KPI recommendations**: where the analysis finds a blind spot the current KPIs don't
  measure, it proposes a monitoring improvement — always a suggestion, never a root-cause claim.

All of this is analysis-only and off by default; it changes nothing about how the engine behaves
until you opt in.

---

## 2.0.1 "Unattended engine hardening"

The unattended investigation engine (the part of Adjutant AI that can investigate an alert with
no human watching) is designed to hand the alert back to Splunk immediately and do the work in
the background. That is what keeps your alerts fast — but it also means nobody is watching if a
background run misbehaves. This release makes sure a misbehaving run always stops, and that you
can see it when one does.

The engine still ships **switched off**. If you have never enabled it, nothing changes for you.

**Fixed**

- **A run that keeps failing gives up instead of restarting.** A background run that dies is
  retried a set number of times and then parked as "given up", where it stops consuming anything
  and waits for a person.
- **The per-run time limit is enforced.** A run stops when it reaches the "maximum time for one
  run" setting.
- **A stuck run is stopped before its work is handed on**, so one run works on an alert at a
  time.
- **Long, healthy runs run to the end.** Runs report that they are alive continuously, not only
  between steps, so a slow run is not taken for a dead one.

**New**

- **Limits that protect Splunk itself.** A background run now caps its own memory, CPU and
  priority, so a runaway run degrades into one failed investigation instead of putting the
  Splunk platform under pressure. Sensible defaults are set for you; all are adjustable, and
  each can be switched off.
- **You can now see stuck and given-up runs.** A run only reports on itself when it finishes,
  so runs that got stuck were invisible on every dashboard. The *Pipeline Knobs* dashboard has a
  new run-health section (stuck runs, given-up runs, runs being retried, and what each worker is
  doing), and two new optional alerts — **Runner stuck** and **Runs dead-lettered** — tell you
  without anyone having to look. Both are off by default.

**Changed**

- The retry setting is now called **`runner_max_attempts`** (it covers every kind of failure,
  not only runaway runs). The unused `retain_completed_hours` setting has been removed — run
  history retention is controlled by `queue_retention`. If you set either in a local override,
  update it.

---

## 1.8.5 "CIM Coverage Audit"

When a data source is onboarded but a correlation search in Enterprise Security still comes back
empty, or an ITSI KPI never fills, the cause is almost always that the source is not properly
mapped to the CIM data model the search depends on. Finding out why is normally a slow, manual
walk through the layers. The CIM Coverage Audit does it for you, from your real events and your
real search head configuration.

**New**

- **Audit a sourcetype against a CIM dataset.** Ask, for example, audit cisco:asa against the
  Network Traffic All_Traffic dataset. You get back how much of the dataset the source covers,
  and if it does not, which layer is broken: the source is not tagged so the model cannot see
  it, its index is not on the model's allowlist, a field is missing or under the wrong name, a
  value needs normalizing, or the accelerated summaries the correlation searches read have not
  caught up. That last one is the confusing case where CIM works when you test it by hand but
  your correlation searches fire nothing, and the audit calls it out plainly.
- **A fix you can read and deploy.** For each gap the audit produces the exact configuration,
  checked for validity, shown as your current stanza next to the proposed one, with a note on
  where it belongs. It never deploys anything itself. You review and apply it, which is what lets
  you run this where an automatic write to production would never pass change control.
- **Honest about what a search head can see.** Adjutant AI runs on the search head, so it reads
  your search time configuration and the real events, and it is upfront that it cannot read the
  index time configuration on your indexers. It runs its searches as you, so it can never read
  data from an index you could not otherwise search.
- Three read only helpers to read a sourcetype's search head props and transforms and check
  where a sourcetype has data.

The diagnosis is available on Professional so any platform team can see which layer is broken.
Generating the validated fix is an Enterprise feature. It grades against the CIM add on actually
installed on your search head. Restart Splunk after upgrading.

**Fixed**

- **The app opens on the Ask tab again.** If your LLM runs entirely on the search head, with the
  key held server side (the Splunk proxy mode, an Azure managed identity, or a Bedrock role), the
  browser never receives an API key. The app opens on Ask, and sends you to Settings only when a
  key really is needed and missing.
- **Clearer license status.** When a license is installed but the app cannot confirm it is active
  on this environment, it now tells you that directly instead of quietly dropping to the free
  Personal tier. Admins get a pointer to the License page to re-activate.

---

## 1.8.4 "Async playbooks over MCP"

Run Adjutant AI playbooks from an AI agent over the Model Context Protocol with a reliable
**start → poll → fetch** pattern. A playbook can take several minutes, but AI tool calls are
subject to short timeouts you don't control (the MCP server, the client, proxies), so trying to
wait for the answer in one call is fragile. Now every call returns in seconds.

**New / Improved**

- **Start returns immediately.** `adjutantai_start_playbook` (the old `adjutantai_run_playbook`
  name is removed) hands back a run id at once with a hint on how to poll.
- **Check progress** with `adjutantai_get_playbook_status` — queued, running, completed, or
  failed (a run that hit a recoverable error and is auto‑retrying is reported as still running,
  not failed), with guidance to stop polling after ~15 minutes.
- **Fetch the verdict** with `adjutantai_get_playbook_results` once completed — condensed by
  default, or the full result on request; a partial result is clearly labelled.
- **Tenant‑safe.** One team can't read another team's run; unknown or expired run ids simply
  return "not found." Run records are kept for 7 days by default.
- **Try it out of the box:** start `MCP Example: Read-only Health Check` under Org/BU
  `DFLT/DFLT` (the read‑only reference playbook shipped on every install), then poll and fetch.

Requires the inbound MCP server and the Backend Ask Service to be enabled. No configuration
changes. Restart Splunk after upgrading.

### Also in 1.8.4 — the Outcome Ledger (Enterprise)

A single screen that answers what a CEO, CISO or auditor actually asks: *what did agentic AI do
for us this period, was it any good, what did it save, what did it cost — and can I see the
evidence for one run?* It assembles data the app already records (unattended‑run history,
analyst agreement, run telemetry, LLM spend) into one executive/audit view. It adds **no new
data collection and sends nothing to any external service.**

**New**

- **The dashboard** (`Adjutant AI ▸ Outcome Ledger`): headline tiles (investigations run
  without a human, how often analysts agreed with the AI — with the sample size and coverage
  shown, benign/false‑positive runs auto‑closed, analyst hours saved, LLM spend, typical time to
  a verdict), the mix of AI conclusions over time, agreement by case type, a weekly ledger, and
  an **evidence** table you can click through to the full detail of any single run. A footer
  spells out every assumption so a number is never quoted out of context.
- **Safe to hand to an auditor.** What each viewer may see is decided on the server from their
  own identity — never from the page — and fails closed. In this release the dashboard is for
  Splunk administrators.
- **Is the AI real, or just performing?** An Efficacy Trend panel puts run volume against how
  often analysts agreed, over time. If the agent runs more while analysts increasingly override
  it, the panel says so ("scaling faster than trust") instead of hiding it behind a healthy‑looking
  headline — and on too little feedback it honestly says the sample is too thin to judge.
- **Honest numbers.** Effort saved is shown as time (with the per‑case assumption stated), spend
  is the real logged cost, and the per‑investigation efficiency signal is token usage — never an
  invented cost estimate.

Enterprise feature. No effect on any existing behaviour. Restart Splunk after upgrading.

---

## 1.8.3 "Security hardening"

A security‑focused release. Adjutant AI was put through an independent OWASP Top 10 (web **and**
LLM), dependency‑vulnerability, and "AI‑driven ransomware" review. The headline: **no critical
issues, no default passwords or keys, no vulnerable components that ship to you, and the
assistant cannot be turned into an attack tool.** Confirmed issues are fixed.

**Improved / Fixed**

- **Credentials stay server‑side.** Provider API keys and keyless Azure sign‑in secrets are
  never sent to the browser or to other users in your tenant. (The free‑tier browser API‑key
  path is unchanged.)
- **Prompts stay in your audit index**, not Splunk's internal logs.
- **Stronger multi‑tenant isolation** for investigation results and knowledge sources.
- **You confirm every change.** Closing a notable, setting a disposition, an
  ITSI/TrackMe/ServiceNow write, or overwriting a saved dashboard now asks for explicit
  confirmation first. Read‑only questions and new private dashboards are unaffected.
- **General hardening:** cleaner errors, tighter sign‑in redirects, safer content‑pack imports,
  email TLS verification on by default.

No new features or config changes. Restart Splunk after upgrading.

---

## 1.8.2 "Edge Processor data-quality + keyless Azure OpenAI auth"

**Keyless Azure OpenAI (Microsoft Entra ID / managed identity).** Connect Azure OpenAI **without a
static API key** — using a Microsoft Entra ID service principal or a managed identity, governed by
your Entra tenant. Runs entirely server-side (no token reaches the browser), supports Public and
US Gov clouds, and adds a one-click **Test connection** that names exactly what to fix if something
is off. Connecting Azure with a plain **API key** still works on every tier; the keyless Entra path
is an **Enterprise** capability.

---

### Edge Processor data-quality

If your data passes through **Splunk Edge Processor** before it reaches Splunk, some parsing,
timestamping, dropping and routing happens *upstream* — where Splunk's own internal logs and
feed-health tools can't see it. This release teaches the assistant to look at that hop.

- **New "Edge Processor → Splunk data-quality check".** Ask the assistant to check an Edge
  Processor feed and it reads Edge Processor's own operational metrics (throughput, dropped
  events, failed destination sends, and queue backpressure) and tells you, in plain language,
  whether data is being silently lost or delayed before it lands — with a proof dashboard.
- **Honest by design.** If Edge Processor telemetry isn't reaching your Splunk yet, the
  assistant says so and gives you the exact setup steps (on-premises vs Splunk Cloud) instead of
  inventing a clean bill of health. It reports at the pipeline level and is clear that per-event
  checks need a small addition to your Edge Processor pipeline.
- **Folds into the readiness verdict.** Edge Processor joins Splunk parsing, feed-health, and
  Cribl as another "is this data actually good?" signal, and can cap the Data Quality Score when
  it finds upstream loss.
- Read-only and available on every tier, exactly like the existing Cribl check.

---

## 1.8.1 "Cleaner support diagnosis"

A small maintenance update over 1.8.0 (front-end only).

- **More accurate "Report an issue" diagnosis.** The automated issue classifier no longer
  mislabels a session that finished normally — one that completed and produced its dashboard — as
  having "run out of tool steps." The suspected-issue summary in your support bundle is now cleaner
  for healthy, tool-heavy sessions.

---

## 1.8.0 "Agent telemetry & OCSF export, content packs & all-tiers data quality"

**New — your SOC can watch the agent (OCSF telemetry).**

- **Adjutant AI emits its own activity as OCSF.** Every LLM call, tool / MCP / ServiceNow call,
  configuration change, unattended run verdict, and **policy refusal** (the proof the controls
  actually fire) can be written as open-standard **OCSF** events to a Splunk index your Enterprise
  Security / SOC already watches — mapped to CIM via the community **OCSF-CIM Add-On**. Your SOC
  monitors our agent the same way it monitors everything else: on-prem, with no cloud egress.
- **You stay in control.** It is **off by default** and Enterprise-gated. **You provision and name
  the index** (the app ships no `indexes.conf`). Routing and content are resolved **per Organisation
  / Business Unit**; content export is denied by default and never exceeds your audit (DPIA) ceiling,
  with a server-side redaction check before anything is written.
- **See it immediately.** A shipped admin dashboard — *Adjutant AI — Behaviour (OCSF)* — shows the
  token trend, model mix, tool/MCP egress with identity, the refusal and finding feeds, and a per-run
  drilldown, all on raw OCSF (no CIM Add-On required).

**New — update Adjutant's content without waiting for a whole new app release.**

- **Content packs.** Almost everything Adjutant does well lives in its **content** — the
  skills, knowledge, and playbooks. A **content pack** is a single, versioned
  file that lets us ship a corrected or improved content set straight to your install, and
  lets your admin apply it safely — no Splunkbase re-vetting cycle for a content fix.
- **Your changes are protected.** Applying a pack **upgrades only the items you haven't
  changed**. Anything your team has customised is left exactly as-is and clearly listed,
  never silently overwritten — and your Org/BU scoping is always preserved. After an
  import you get a per-item report, and the list of items that need manual reconciliation
  is downloadable as a CSV.
- **Safe by design.** Every pack carries an integrity check, so a tampered or truncated
  file is refused. Imports live on the **Backups** page, which also shows which content
  version you're currently on — run a backup first and you can roll back in one click.
- **Retire without deleting.** A pack can mark an item **retired** — it stays installed but
  is hidden and switched off everywhere (it can't be picked, run, or used by the
  assistant). An admin can re-enable it at any time by removing the tag.

**Improved — data-quality checks for everyone, and Splunk 10.x readiness.**

- **Data-quality ingestion checks are now available on every edition, including the free
  tier.** Checking whether a feed is actually landing and parsing correctly — on
  `index=_internal`, through **TrackMe**, and through **Cribl Stream** — is a baseline
  capability now, not a Professional add-on.
- **Ready for Splunk Enterprise 10.2 and 10.4.** The app declares Python 3.9 **and** 3.13
  compatibility and has been audited against the 10.x platform changes (dashboards, the web
  framework, KV Store). Your admin still completes the standard KV Store engine migration as
  part of any 10.x upgrade.
- **Smarter Dashboard Studio building.** The assistant now works from a single,
  version-aware map of what Dashboard Studio supports on **your** Splunk version — it won't
  reach for a chart type your version can't render, and when your Splunk is newer than what
  we've documented it builds conservatively and verifies the result.

**Fixed.**

- **A slow dashboard is recognised as working.** For a heavy Dashboard Studio dashboard, the
  assistant confirms whether the panels returned data before deciding it is blank, so no retry is
  spent on a dashboard that is correct. A genuinely blank dashboard is still caught.
- **TrackMe panels only when they belong.** The assistant adds a TrackMe feed-health panel only
  when it is relevant, using a method that works in your app.

---

## 1.7.0 "ServiceNow integration" (included in the 1.8.0 release)

> **Renamed to Adjutant AI.** The app is now **Adjutant AI** (formerly "AI Workbench").
> This is a **display-name change only** — the in-app title (the easter egg now lives on
> the dot of the "i" in **Adjutant Ai**), the app label, the documentation, and the
> assistant's own self-description all say **Adjutant AI**. Nothing functional changed:
> the Splunk app id, your saved searches/dashboards/models, KVStore data, and generated
> artifact names are unchanged, so the upgrade is seamless.

**New — run playbooks automatically, and from other Splunk apps.**

- **On a schedule or on an event.** A playbook can run **unattended** on a schedule
  (a "morning health check") or in response to a Splunk event — an alert, an ES
  correlation search, or an ITSI episode. When an event triggers it, the affected
  thing (the host, user, or entity in the alert) is handed to the playbook
  automatically, so it investigates exactly what fired. Two ready-made (disabled)
  examples are included to copy.
- **Adjutant AI as a building block for other apps.** Other Splunk AI agents can now
  ask Adjutant AI to **list** and **run** your playbooks through a small, safe
  interface (an MCP server). Only playbooks you mark **MCPready** are exposed, every
  call must name the Org/BU it is for (which must be a business unit you have set up)
  as a safeguard, and runs go through the same governed, bounded service — never an
  open door. This interface is **off by default** — turn it on with one setting. When
  on, the tools can also appear inside **Splunk's own MCP Server**, reachable on the
  normal Splunk web address (no special port needed); you authenticate with a standard
  Splunk token. A ready-made, read-only **example playbook** ships enabled so there is
  always something to see the moment you switch the interface on.

**New — "Report an issue" support packaging (all editions).**

- One click on any conversation (per-turn 🐞, the Ask panel, or the new **Help tab**)
  packages exactly what happened — versions, the resolved prompt, the tools and model used,
  the generated dashboards/searches, and every error and warning — into a single file.
- **Safe by construction:** secrets are stripped before anything leaves the browser, and the
  file is **encrypted** to the support key, so it's safe to send over any channel.
- It even **tells you what kind of problem it looks like** and matches known issues, so
  simple cases are solved without a back-and-forth.
- **Send it your way:** download it and attach it to your own ticket, use the built-in
  support form, or email it. The **Help tab** (Report + Documentation + About) is always
  reachable — even if the app is locked by licensing.

**New — ServiceNow, done properly** (Professional + the `servicenow` feature). Read incidents,
changes, problems and the **CMDB/CSDM** in plain English — with bounded blast-radius / dependency
traversals ("what's the blast radius if this CI fails?"). Turn a Splunk alert, ITSI episode or ES
notable into a rich, deterministically rendered ServiceNow incident and **write the number back** to
the originating object (a re-fire updates, never duplicates; the closed-incident policy is
configurable). **Security incidents (SIR)** with MITRE ATT&CK, off until an admin enables them. Two
transports (REST **or** a ServiceNow MCP server), plus TISC threat-intel enrichment — all server-side
and allowlisted, so ServiceNow can never block the assistant. *(Verified against the documented APIs
and unit-tested; final certification is on a live ServiceNow.)*

**New — run playbooks automatically, and from other apps.** Playbooks can run **unattended** on a
schedule, or from a Splunk alert / ES correlation search / ITSI episode (the triggering entity is
handed to the run). Adjutant AI can also expose **list / run** over an inbound **MCP server** (off by
default, MCPready-only, Org/BU-scoped) — reachable inside Splunk's own MCP Server on the normal web
address, with a standard Splunk token.

**New — "Report an issue" support packaging (all editions).** One click packages a failing
conversation — secret-stripped and **encrypted client-side** — with an automatic problem
classification, plus an always-reachable **Help tab** even when the app is licence-locked.

**New — Cribl Stream data-quality awareness** (Professional+). Reads Cribl's own forwarded logs and
metrics to surface the timestamp / parse / dropped-event problems that happen *inside Cribl, before
Splunk can see them* — the "green in Splunk but timestamped wrong" blind spot — folded into one
readiness verdict. No Cribl Lake or Search required.

**New — LLM reliability: retry, fallback & circuit breaker** (Enterprise). A brief provider hiccup
(503 / 529 / rate-limit) auto-retries within a time budget; a per-config **circuit breaker** stops
hammering a provider that's down, then probes for recovery; and an ordered **fallback** transparently
switches to your next provider (and tells you which it used). Two new admin dashboards — **LLM
Health** and **AI Activity** — plus per-user / BU / org concurrency caps, all conservative and off
the critical path.

**New — live model & cost catalogue (all editions).** Models and prices come from a runtime catalogue
that updates without an app rebuild; **automatic model discovery** (Professional+) keeps it current
without ever logging your keys; an Enterprise admin screen adds price overrides and manual model
registration for private gateways.

**Fixed.** Generated Simple XML dashboards now share a single base search across panels (faster) and
get a top data-ingestion health panel; corrected a 3× Opus price over-charge (now server-side
authoritative, with Opus 4.8 and Fable 5 included).

---

## 1.5.0 "Data Foundation & MCP OAuth"

**New:** connect to **OAuth 2.1‑protected MCP servers** (authorization‑code + PKCE for
interactive, client‑credentials for unattended; tokens held server‑side, never in the browser
— see [MCP_OAUTH.md](./tools/mcp-oauth.md)); **onboard new data sources** — describe a source or attach a
sample file and get a deployment‑ready add‑on package; a **"is my data parsed correctly?"**
ingestion/timestamp check that reads Splunk's own internal logs; generated config **validated
against your instance** and given a **0–100 Data Quality Score** (A–F); and attach a local
sample file in Ask (only the file name is audited, never contents).

**Improved:** works with the newest OpenAI "reasoning" models incl. Azure GPT‑5.4 /
GPT‑5.4‑mini (auto‑detects the request format); more reliable generated dashboards; generated
objects use the **`aiworkbench`** name tag; and Audit‑tab improvements (Business Unit
column/filter, local‑timezone timestamps, reliable token/outcome capture).

---

## Earlier releases (1.0.0 – 1.4.3)

- **1.4.3** — Clearer guidance and plain-language fixes when a free-tier LLM key hits its
  provider limits (e.g. Groq token-per-minute caps, Gemini zero-quota keys); the LLM config
  screen flags these up front.
- **1.4.1** — Per-feature capability licensing with edition badges (Professional / Enterprise /
  MSP); gated features show a padlock, and nothing you created is ever deleted when a tier changes.
  Turn-level audit logging made reliable; more robust dashboard generation.
- **1.4.0** — The assistant reads your own Splunk **live** (real search commands + installed
  visualizations) instead of guessing; Splunk Security Essentials detection content integrated.
- **1.3.3** — TrackMe integration end-to-end (feed-health awareness + actions) with richer
  built-in platform knowledge.
- **1.3.2** — First Splunkbase 1.x release: packaging and permissions hardening.
- **1.3.1** — Fixed Org/BU edits dropping fields; safeguard to keep bundled playbooks correct
  after upgrades.
- **1.3.0** — Real, per-Organisation audit logging of every AI interaction (Professional+).
- **1.2.0** — Splunk Security Essentials content tools for playbooks.
- **1.1.1** — Cisco Deep Time Series Model (CDTSM) playbooks: pre-trained anomaly detection and
  forecasting via the AI Toolkit, each with a proof dashboard.
- **1.1.0** — Multi-tenancy and the Organisation / Business-Unit editor overhauled for clearer,
  safer tenant scoping.
- **1.0.0** — The knowledge layer: ground answers in your organisation's own conventions.

*(Releases before 1.0 are early pre-release history and are omitted here.)*

---

## Known issues

- **Open the assistant from inside another app.** Adjutant AI is a "host shell":
  reach it from a navigation-menu entry inside Search, Enterprise Security, ITSI,
  or your own apps — not by clicking the app tile directly. Everything it creates
  lands in the namespace of the app you opened it from.
- **Some Data Foundation features need self-hosted Splunk.** The
  configuration-reference grounding and config-package generation (1.5.0) read
  files on the Splunk server, so they are unavailable on Splunk Cloud; the
  assistant says so and continues with what it can.

---

*When a published fix resolves a tracked GitHub issue, it is summarised here with
its issue number — for example: "Fixed: a dashboard panel could display raw HTML
markup as text instead of formatting it (#123)."*
