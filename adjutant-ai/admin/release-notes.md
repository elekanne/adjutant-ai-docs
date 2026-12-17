---
sidebar_position: 19
---

# Adjutant AI (formerly AI Workbench) — Release notes, full history

Every release in full: what is new, what changed and what was fixed, with the reasons. The short
summary for each release is on the Splunkbase listing.

**App version:** 2.8.6
**Last updated:** 2026-12-17

> **About version numbers.** Releases once numbered 0.10–0.13 were renumbered to
> 1.0–1.3 to reflect production maturity — no behaviour changed. The current release is
> **2.8.6**, a maintenance release on **2.8.5**, **2.8.4**, **2.8.3**, **2.8.1** and **2.8.0**, after **2.7.6**, a maintenance release on **2.7.0** after **2.7.1**, **2.7.2**, **2.7.3** and **2.7.5**: Adjutant AI runs **governed agents**, a **Tool calls** panel shows each step of a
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

## 2.8.6

- **New:** when an Organisation leaves, an administrator can remove its Domain Workspace data: its saved sessions,
  question history, Interactive Report work and the records the workspace derives from its data. Only what a
  verified backup holds is removed, and nothing at all while any part differs from its backup. The action first
  answers what it would remove, and removes it only when asked again to do so.
- **New:** an administrator can erase one person's Domain Workspace data in an Organisation. Their question
  history, saved sessions, question receipts and snapshots are deleted. Where shared work names them, the name is
  replaced by a code that cannot be turned back into it, so the work stays and who did it does not. The audit log
  is not changed.
- **New:** a Domain Workspace snapshot can be put on legal hold under a matter id, by people whose role has the
  new `adjutant_evidence_hold` capability. A hold first checks the snapshot's rows against what was frozen, then
  copies them to a hold index you choose. A held snapshot cannot be deleted, does not expire, and stops a removal or
  an erasure that would touch it until the hold is released.
- **New:** the person who took a snapshot, or an administrator, can delete it, unless it is held. The workspace no
  longer reads it; a record of what was frozen and when is kept for a year, without the owner's name. The snapshot's
  events age out of the evidence index as usual.
- **New:** a Console turn that did not finish (stopped, failed or refused) now appears in Agent History with what it
  did before it ended: its steps, the objects it created and the tokens and cost so far. A filter, **Outcome: Not
  finished**, lists the conversations with such a turn. A turn refused because the audit could not be written is not
  listed. Turns from before 2.8.6 show as finished.
- **Changed:** snapshot records are kept for at least 365 days. A shorter setting is read as 365, and the health
  sweep logs a warning. Evidence written since 2.8.6 names its Organisation, and a snapshot reads only its own
  Organisation's events.
- **Changed:** when a dashboard Adjutant creates has an empty panel, Adjutant tells you why, in its reply and in the
  dashboard's own check line, from counts it measured: for example, its base search returned 1,200 events in the last 7 days and none
  matched the panel's filter, or the data it searches held no events in its time range. When the reason cannot
  be measured, it says so, and why.
- **Changed:** the Domain Workspace's own records, such as its data estate, data-quality findings and runs, no
  longer store the name of who ran them. They record the kind of user and the run, and the run's audit event names
  the person. Older records change the next time they are written.
- **Changed:** each Domain Workspace question records what its search cost Splunk: its run time and the events it
  scanned.
- **Changed:** each Domain Workspace data-quality finding records which extraction limits it was measured against.
  No finding changes.
- **Upgrade note:** deleting an Organisation is refused while its Domain Workspace still holds data, and the answer
  gives the row counts. Before 2.8.6 the Organisation was deleted and its workspace data stayed behind. Remove the
  data first, after a verified backup.
- **Upgrade note:** after upgrading, run a backup on the Backups tab before you remove an Organisation's workspace
  data. A backup made before 2.8.6 cannot show what it holds, so the removal is refused until a 2.8.6 backup has
  verified.
- **Upgrade note:** after the upgrade no role can place a legal hold, administrators included. Grant
  `adjutant_evidence_hold` to the role of the people who place legal holds, and set `evidence_hold_index` in
  `[workspace]` of `itmip_ai_workbench.conf` to an index you create. Until then a hold is refused and says why.
- **Fixed:** three of the app's scheduled inputs (model discovery, the MCP daily refresh and the credential expiry
  check) write several lines per run, which Splunk could merge into one event. Each line is now its own event.
- **Fixed:** after a Splunk restart, the History clean-up could find the KV Store not yet answering and skip its run
  for six hours. It now tries three times, ten seconds apart. A read that fails is logged as a skipped run, no longer
  as a run with nothing to clean.
- **Fixed:** a matter id, field name, index name or ITSI service id that ended in a line break was accepted when it
  reached the server directly, and could be stored or put into a search. Such a value is now refused, or left out of
  the search.
- **Fixed:** a request for one knowledge entry could be answered through another Organisation's or business unit's
  knowledge connector, or through a connector whose status was not operational. It now uses the same connectors as a
  knowledge search: your own Organisation and business unit's and the shared ones, and only those that are
  operational. Any other connector answers as one that does not exist.
- **Fixed:** an audit event or OCSF telemetry event that contained a character such as an em dash (—), a euro sign
  (€) or an emoji was not written, and one with an accented letter such as é was written garbled. Under `enforce`,
  with a content mode that keeps the question's text, a question containing such a character was refused. Both kinds
  of event are now written as they were sent.
- **Fixed:** error texts in audit events and run records are now masked. A key or token in a provider's error for a
  failed Console turn is no longer stored.
- **Fixed:** reopening a History conversation whose saved steps had an unexpected shape could stop the whole Console
  from working; it now opens, and says when part of a turn could not be shown.
- **Known issue:** a dashboard chart can put a percentage and a count on the same axis. The two are in different
  units, so read each value on its own, for example by hovering over its bar.
- **Known issue:** the text of a reply can still misstate a figure, or give a range that leaves out unusual values.
  The check of the figures in a reply only logs what it finds; a dashboard's tiles and tables hold the measured
  figures.

## 2.8.5

- **Changed:** publishing agents over MCP (other AI agents listing and starting Adjutant agents and flows) now
  requires an Enterprise or MSP license.
- **Changed:** the `llm_health_dashboard` licence key is retired. It was listed as Enterprise but never gated
  anything; the LLM Health dashboard remains available in every edition.
- **Changed:** Find natural groups tries several field sets at once and aims to finish within five minutes.
- **Changed:** *Find natural groups* keeps to its time limit in the model search too: close to the limit it starts no
  new model, finishes the one that is running, and lists the models it did not try as not tried within the time limit.
  The first two models always run.
- **Changed:** a backup now includes the Domain Workspace's question history (turns), with each turn's user name and
  question text; presence markers and report run markers are left out, as they are temporary.
- **Changed:** the Domain Workspace now deletes old records by age: questions after 90 days, saved sessions 180 days
  after their last change, closed work items and report runs after 365 days, and occurrences after 90 days (the newest
  of each work item is kept). Open work items are never deleted. Set the days in `[workspace]` of
  `itmip_ai_workbench.conf`; 0 keeps a kind forever. Nothing is deleted from a Workspace collection until a backup
  made by 2.8.5 or later holds it, verified and without errors; the first health sweep after that backup deletes the
  records already past these limits. From then on a backup leaves expired records out and a restore does not bring
  them back; an older backup keeps them until it is itself deleted.
- **Changed:** when a classic dashboard is published, a bar or column chart with more than 30 categories is pointed
  out in the result, with a suggestion to show the top ones or use a table. Nothing on the dashboard changes.
- **Changed:** *Report an issue* opens the support form on our website in a new tab, filled in with the product,
  the app and Splunk versions, the deployment type, and your name and email as Splunk knows them. The form takes no
  file: email the diagnostics file to support@thedutchdatadifference.nl, or send a file of 20 MB or more through the
  secure upload page the form links to. Every support address in the app is now support@thedutchdatadifference.nl.
- **Upgrade note:** on a Personal or Professional license, inbound MCP stops answering after this upgrade: other AI
  agents can no longer list or start Adjutant agents or flows, and the Adjutant tools leave Splunk MCP Server at the
  next registration pass. Your settings, published agents and runs are kept; an Enterprise or MSP license brings it
  back at the next pass.
- **Upgrade note:** in `[support_bundle]`, `support_form_url` replaces `zapier_form_url`. A local `zapier_form_url`
  still works unless it is the old default; `zapier_max_file_mb` and `zapier_max_files` are ignored.
- **Fixed:** on a *Predict an outcome or value* dashboard, the confusion matrix, the precision and recall per class,
  the misclassified rows and the residual chart now use only the rows the model never saw, like the quality figures.
  This closes the 2.8.4 known issue. When there are no such rows, the dashboard says so, and it never shows every row
  in their place.
- **Fixed:** a forecast's dashboard and reply now always state on how many held-back periods it was checked and its
  average error, and the reply gives the error in the measure's own units. Natural-group profiles show only the
  figures the grouping computed: N/A where it has none, where they said "1.0× the average", and no figure on the card
  of rows in no group; the reply names the fields put on a log scale; and a KMeans grouping dashboard keeps its
  Unusual members panel.
- **Fixed:** when Adjutant could not read a lookup file's row count, a size the reply gives that file is marked as a
  figure Adjutant could not confirm.
- **Fixed:** a dashboard is refused when its text contradicts its own group sizes, shares, rates or multipliers, or
  calls rows by a thing's name, such as "1,637 disks" for 1,637 rows that hold 1,611 disks.
- **Fixed:** when a check sent an answer back and the model replied with a list of corrections, the list replaced the
  answer. The answer now stays and the correction is shown below it, and the step says a correction was added after a
  check. A reply that calls a forecast's average error its accuracy is sent back too.
- **Fixed:** a turn whose answer held a field name the KV Store cannot store (an empty name, a dot, or a leading $)
  was not saved to History, and nothing said so. Such names are now rewritten and the turn is saved; a turn that still
  cannot be saved says so under the answer and in its steps.
- **Fixed:** a forecast dashboard is published only when its text panel carries, word for word, the check sentences
  the forecast snapshot measured. On a classic dashboard with ForecastViz installed, the forecast is drawn with
  ForecastViz, not a plain line chart.
- **Fixed:** a *Predict an outcome or value* dashboard states how many rows the model learned from, on how many rows
  it never saw it was checked, and how many of those it got right (or its average error, for a number), in a sentence
  the tool writes from the data. When the rows it learned from cannot be counted, the sentence says why.
- **Fixed:** when a grouping model could not place some rows, the dashboard's source line said all rows were used
  while its groups table added up to fewer, and the rows in no group appeared nowhere. The source line now says how
  many rows have no group, for example "9 of the 8,202 rows have no group: the model could not place them."
- **Known issue:** a dashboard chart can put a percentage and a count on the same axis. The two are in different
  units, so read each value on its own, for example by hovering over its bar.
- **Known issue:** the text of a reply can still misstate a figure, or give a range that leaves out unusual values. In
  2.8.5 the check of the figures in a reply only logs what it finds; a dashboard's tiles and tables hold the measured
  figures.

## 2.8.4

- **Changed:** unattended agent runs ask the model for longer answers: the same output limit the Console uses (up to
  16,384 tokens, or the model's own limit for Claude through Splunk) instead of a fixed 4,096, and wait as long as
  such an answer needs. Set `[agent_runner] max_output_tokens` to a number to pin it. When a model's context window
  is known, a request gets what is left of it for the answer; when too little is left, it is not sent, and Adjutant
  AI says how many tokens the model accepts and how many the request needs.
- **Changed:** a Change Forensics run may now use up to 300,000 tokens, set by the new `[agent_runner]
  cf_token_budget`; other agent runs keep `token_budget` (200,000). At 200,000 some Change Forensics runs ended before
  they could reply, because each step resends the run's context.
- **Changed:** a connection that calls the AI service from the browser no longer falls back to the Anthropic
  key stored by the first versions of the app when it has no key of its own; give the connection its own key.
  Settings still says when that old key is stored, so an administrator can delete it.
- **Changed:** a question asked without picking an agent starts on the right agent one step sooner. The router now
  gets the list of agents you may use with your question, so it picks one in its first step instead of asking for the
  list first. The list is the same one it asked for (your Org, business unit, roles and installed apps). With more
  than 120 agents, or a very long list, it asks for the list as before.
- **Fixed:** when a model reached its output limit in the middle of a tool call, the incomplete call was run anyway
  and failed with a misleading error, sometimes several times in a row. The call is now not run; the model is asked to
  send it again smaller, and the step says the output limit cut it off.
- **Fixed (security):** when the app opened, it could send a user the endpoint and model of AI connections that belong
  to another Organisation. It now sends only the connections the user may use, the same ones the connection picker
  shows, including a connection another Organisation shares with one of the user's roles.
- **Fixed (security):** credentials in text were not always redacted on the server: an Authorization or x-api-key
  header, a "password: …" written with a colon, a Google API key, and short values (6 characters or more) could reach
  the conversation history, the audit log, tool results, the support bundle and the OCSF telemetry. One rule set now
  redacts them everywhere, the same way the browser does. With the audit content mode full_prompt, the stored prompt
  and response keep everything except credential values.
- **Fixed:** when the list of agents could not be loaded, the first question was sent anyway, without the router, the
  general guardrails and the agent's tool limits, while a warning claimed the app was using built-in defaults. The app
  now tries again once; if the list still cannot be loaded, the first question is not sent, and a Retry button appears
  next to Run.
- **Fixed:** a published dashboard's Methodology panel said no claim was made about what its searches return, even
  when the check before publishing had seen its panels return rows. It now says how many of its panels returned rows
  in that check.
- **Fixed:** when a page could not be shown because of an error, the whole app went blank, with its tabs and Help. Only that
  page is affected now: it shows the error and a Try again button, the other tabs keep working, and a support package made
  from Help includes the error.
- **Fixed:** the License tab could stay on Loading, or fail to show, when the license could not be read. It now says what
  happened and offers a Retry button, and shows — for a value it cannot read.
- **Fixed:** sharing an AI Toolkit model was always shown as "Change not confirmed", even when the model was shared,
  while the agent was told it was shared. The app now reads the sharing back after writing it. The step is done only
  when Splunk shows the model shared with all apps; when Splunk shows otherwise, the step fails and says what it shows.
- **Fixed:** a compiled dashboard whose searches all read a lookup or CSV file opened with "Data quality: NOT FULLY
  VERIFIED … missing evidence", although a file has no ingestion to check. It now says where its numbers come from: the
  file, and for an AI Toolkit proof snapshot its rows, when it was scored, and how many rows of the source file were
  used and why the rest were left out. A dashboard that also reads indexed events keeps the check for those.
- **Fixed:** a compiled dashboard's chart colours were set on field names, which match no series, so most had no
  effect: in a chart of failed and healthy disks, neither was coloured. Colours now go to the series the chart draws,
  so failed is red and healthy is green. A dashboard whose explanation names a colour no chart uses (such as "failed is
  red" when nothing is) is not published until the sentence or the chart is corrected.
- **Fixed:** an AI Toolkit agent could replace a field with its logarithm before training, so its results table
  showed log values under the original field's name. A search that writes a transform of a field back into that
  field before `fit` or `apply` is now refused, and the agents write it to a new field (for example
  `SMART_1_Raw_log`) and keep the original.
- **Fixed:** running an AI Toolkit agent again with the same answers trained its models into the same names and
  replaced the earlier models without asking, and it replaced the earlier dashboard's snapshot before you were asked
  about the dashboard's name. Training into a model that already exists, and writing over a snapshot that a published
  dashboard reads, now asks first: save under a new version (the default), replace, or cancel.
- **New:** a compiled dashboard can open with its explanation. The top section, below the filters, has three parts:
  - how to read the dashboard and what it shows;
  - a table of the groups, and a card for each group with what sets it apart (a bar per feature on Simple XML, a
    number on Dashboard Studio);
  - what to do with it.

  How it was built and what to check if a group looks wrong are at the bottom, with a short glossary. Each group's
  share and its rate against the overall rate are worked out by the compiler. A dashboard whose group sizes do not
  add up to the rows of the snapshot it reads is not published.
- **Changed:** the AI Toolkit agents are named by what they do: for example *Find natural groups* instead of *AI
  Toolkit – Smart clustering*, and *Forecast a measure* instead of *AI Toolkit – Smart forecasting*. Each one carries
  the label "Uses Splunk AI Toolkit", and a search for the old words ("AI Toolkit", "clustering", "forecast") still
  finds them. Only the names change: an agent you have not edited takes its new name on upgrade and keeps its id, so
  the alerts, schedules and dashboards that use it keep working. An agent you have edited, and your own copies, keep
  the names they have.
- **New:** a compiled dashboard can show a scatter chart: one point per row, two numbers against each other, each
  point coloured by its group. Find natural groups uses it to show the groups side by side. It shows at most 5,000
  points; with more rows it shows every n-th row, so the points still cover all of them.
- **Changed:** *Find natural groups* makes the choices an analyst would, on the AI Toolkit installed on your search
  head. It picks the fields to group on, leaving out dates, identifiers, mostly empty fields and fields that look like
  an outcome; an outcome is kept to check the groups against afterwards. It puts the fields on one scale, tries the
  grouping methods your AI Toolkit has with different numbers of groups, within a fixed number of searches, and keeps
  the model whose groups are best separated. The answer says why each field was used or left out, how clearly the
  groups are separated, and what sets each group apart. You can still name the fields and the number of groups
  yourself. Groups are formed from numbers and categories only; free text is left out.
- **Changed:** the forecasting, prediction and unusual-values agents start from your question, never overwrite a
  model without asking, give the same result when re-run on the same data, and say in one line how good the result
  is: how many points were marked unusual, how far off the forecast was on the last points it did not see, or how
  often the prediction was right on 1 in 5 rows it never saw. A prediction model now learns from 4 of every 5 rows
  and is checked on every 5th, instead of on a random share.
- **Fixed:** *Find natural groups* could stop with an AI Toolkit scoring error when you named no fields and one of the
  numbers of groups it tried put every row in a single group. That option is now set aside and the choice goes on with
  the others. It stops only when no option gives real groups, and then says so in plain words.
- **Fixed:** the answer of *Find natural groups* could state a row total it had estimated. It now uses the number of
  rows the grouping measured. The AI Toolkit agents that check the data before training now count a total directly,
  and never add up a table that was cut short.
- **Fixed:** *Find natural groups* saved its scoring search before the dashboard was named, so the search's
  description could link to an earlier version's dashboard. The searches are now saved after the dashboard and link to
  the dashboard that was actually published. Without a dashboard there is no link.
- **Changed:** on a *Find natural groups* dashboard, the separation tile and the table of the methods tried now show
  the figures from the grouping itself, not values typed into the panel. So they count as checked panels. The "closest
  group" table is no longer shown; the groups that lie closest together are named in the dashboard's "if a group looks
  wrong" text.
- **Fixed:** the training search of *Find natural groups* was refused when it was saved ("the field as does not exist
  in the training rows"), so the model could not be retrained from a saved search. The search is now saved.
- **Fixed:** a forecast from a lookup whose time column stores epoch seconds stopped, saying the time column would not
  convert. Splunk shows such a column as a date, and the agent converted that date text, which matched nothing. The
  lookup sample now says what each time column stores and how to turn it into a time. The AI Toolkit agents use that.
- **Fixed:** a saved search that reads a lookup was reported as checked "over the last hour", and you could be offered
  a second check "over the full 24 hours", although a lookup has no time range. Such a search is now checked once,
  over the whole lookup, and the answer says so: "the whole lookup (no time range applies)".
- **Fixed:** *Find natural groups* could put a group's share of an outcome in loose words, such as "almost all the
  failures" for half of them. It now reports each group's share of the outcome, and the answer gives that number.
- **Fixed:** a scatter chart's legend could shorten two group names to the same text, so two groups looked like one.
  Group names now show in full, in Simple XML and in Dashboard Studio.
- **Fixed:** when a lookup belongs to another app and this app cannot read it, you could be offered to make it visible
  here: a change Adjutant AI cannot and will not make. You are now told which app holds the lookup, and what you can
  do: copy it into this app (if you may create lookups here), ask an admin of that app to share it, or use another
  lookup or index. Adjutant AI never changes another app's objects.
- **Fixed:** The adjutantai_start_flow MCP tool was not registered with Splunk MCP Server since 2.8.0 (its input
  schema used a field the server refuses). It is now registered, so integration flows can be started over MCP.
- **Fixed:** when you gave the data for an AI Toolkit agent as a search with a filter, for example a lookup followed
  by a condition on its rows, the agent could keep the lookup and drop the filter. The model then trained and scored
  on rows you had excluded. A training or scoring search that leaves out part of your search is now refused before it
  runs or is saved. The agents start from your search exactly as you gave it and add their own steps after it.
- **Fixed:** on a *Predict an outcome or value* dashboard, the accuracy tile, and for a number the error tiles, were
  computed over every row. Most of those rows were ones the model had learned from, so the tiles showed a better
  result than the model achieves on new data. They now use only the rows held back from training, and the dashboard's
  first version already states that accuracy. On a *Forecast a measure* dashboard, the error tile now uses exactly
  the last periods the forecast was checked on.
- **Fixed:** the agent could give the size of a lookup's sample as the size of the lookup, so a large file could be
  described as holding only a sample's worth of rows. The lookup sample now also counts the file's own rows, and the
  agent and the step line give that count. When the count cannot be made, no size is given.
- **Fixed:** the agent could give the time span of a lookup's sample as the time span of the lookup, so a file covering
  weeks could be described as covering only the first days. The lookup sample now also gives the first and last time
  in the whole file, and how long that is. When that cannot be read, no span is given.
- **Fixed:** the scoring search that the *Predict an outcome or value* agent saves could link, in its description, to
  the dashboard of an earlier run instead of the one this run built. The search is now saved after the dashboard and
  links to the dashboard that was actually published; without one there is no link. A saved search or alert is no
  longer saved with a link to a dashboard that the conversation did not build, unless you named that dashboard
  yourself.
- **Fixed:** on a *Predict an outcome or value* or *Forecast with Splunk's deep time-series model* dashboard, the
  second set of saved numbers (the rows held back from training, or the forecast backtest) was not protected like the
  first. A new run could replace the numbers an earlier dashboard of the same name showed, or save them under a name
  no dashboard used. They are now saved only under the dashboard's settled name, an earlier dashboard's numbers are
  replaced only after you agreed, and a dashboard is refused when it would read numbers saved for another dashboard.
- **Fixed:** *Find natural groups* could train its grouping model on a sample of the rows without saying so. It
  now says so, with the sample's size, and the saved model uses the same sample that was judged.
- **Fixed:** the *Forecast a measure* agent trained its model with an option that the AI Toolkit refuses when it
  scores, so its scoring search failed ("Unexpected parameter: output_fit"). It also forecast too few steps to cover
  the rows held back from training, and its accuracy could be measured on rows the model had learned from. The model
  is now trained without that option and forecasts every held-back row plus the horizon you asked for. The error
  tile uses exactly the held-back rows, and shows no value unless every one of them has a forecast. The agent quotes
  the counts of rows and forecasts that the tool measured.
- **Fixed:** an AI Toolkit agent could give a number of rows as a number of things (for example disks), when one
  thing can have many rows. It now says rows, and counts distinct things only when it has counted them.
- **Fixed:** a *Forecast a measure* dashboard could show an empty next-period tile, a table with empty forecast
  columns, "Error rendering Forecast Chart visualization", and a residual chart whose time axis ran to today for data
  years old. Its quality tile could read below zero, for example -36, as 100 minus the average percentage error. The
  dashboard's searches now come from the tool with field names quoted the way Splunk reads them, and a dashboard
  with a field name quoted in a way Splunk does not read is refused before it is published. The quality tile now
  shows the average error on the held-back periods, the sum of the errors over the sum of the actual values, as
  "off by N %", and shows no value when it cannot be measured. The *Forecast with Splunk's deep time-series model*
  backtest shows the same figure. When the model learned from fewer than 1,000 periods, the dashboard says so. A
  chart over time on any AI Toolkit proof dashboard now ends at the last saved row, not at today.
- **Fixed:** the assistant no longer says a dashboard, search, lookup, model or index is missing unless something
  it ran showed that.
- **Changed:** while *Find natural groups* chooses its groups, which can take several minutes, its step now says where
  it is: what it is doing, which search it is on out of the most it can run, and how long the whole step has been
  running. Before, the step showed only the current search, and its time started again with every search. It also
  checks on each search more often, so a run finishes slightly sooner.
- **Known issue:** on a *Predict an outcome or value* dashboard, the confusion matrix, the precision and recall per
  class, the table of misclassified rows and the residual chart still use every row, including the rows the model
  learned from. They can look better than the model performs on new data. The quality tiles at the top of the
  dashboard use only held-back rows.
- **Known issue:** a dashboard chart built by an agent can put a percentage and a count on the same axis, for example
  the share of correct predictions next to the number of rows checked in each group. The two are in different units,
  so their bars cannot be compared with each other, and the smaller values can look flat. Read each value on its own,
  for example by hovering over its bar.
- **Known issue:** the explanation an agent writes in its answer or on a dashboard can misstate a figure, or give a
  range that leaves out unusual values: for example a weekday range that skips two low days, or a group's failure rate
  as 2.5 times the overall rate when the table on the same page says 1.9 times. The tiles and tables hold the measured
  figures. When the agent notices such an error, it offers to republish the dashboard.

## 2.8.3

- **New:** a Dashboard Studio dashboard can hold a **treemap** when you ask for one in your own words. It is built
  only where the installed Dashboard Studio app has it (1.28 or newer, as in Splunk 10.6), from a search that ends in a
  count or a sum by one or two fields. Splunk marks the treemap as a preview visualization, and the answer says so. A
  click on an inner box can set a filter. Where Dashboard Studio has no treemap, or the search does not fit, the panel
  is a bar chart of the outer field, and the answer says why.
- **New:** a chart or a single value can be drawn as **one small chart per value** of a field (Splunk's trellis), on
  Dashboard Studio and Simple XML, when you ask for one chart per value, for example "one chart per host". The field
  must be one the search groups by; a field it does not group by is refused before anything is published. For a
  timechart or chart, the small charts are the values the search keeps (the top 10 and OTHER unless the search sets its
  own limit), and the answer says so. Where the small charts cannot be put in the order asked, and always on Simple
  XML, they follow the search's results, and the answer says so. The check after publishing says how many of the small
  charts on the first page drew.
- **New:** on a Dashboard Studio table, a click can set a filter from chosen columns only, and different columns can
  set different filters: for example a click on a host sets the Host filter, a click on a sourcetype the Sourcetype
  filter. It needs Dashboard Studio 1.23.9 or newer (for example Splunk 10.2.4 or 10.6), which Adjutant AI reads from
  the installed Dashboard Studio app. On an older Dashboard Studio, or on Simple XML, a click anywhere in a row sets
  the first filter, and the answer names the filters no click sets.
- **New:** the Domain Workspace writes one operational event per request into the pipeline-telemetry index
  (`[agent_runner] telemetry_index`, sourcetype `itmip:ws:signal`): which operation ran, its outcome and how long it
  took, with counts such as the searches a materialize found drifted. It carries no user, question, search, model,
  Org or Business Unit, and it never delays or changes a request. Who can read these events is decided by the roles
  that can already search that index; Adjutant AI grants none.
- **Changed:** which newer Dashboard Studio features a dashboard uses is decided by the version of the Dashboard Studio
  app installed in Splunk, not by the Splunk version alone.
- **Changed:** on Dashboard Studio 1.28 or newer (Splunk 10.6), on a grid-layout dashboard, a table that shows at most
  10 rows takes the height of its rows instead of a fixed 400 pixels. Larger tables, and tables on the brand canvas
  (where each panel sits on a fixed card), keep the fixed height.
- **Changed:** a `splunk_admin` role can open the Outcome Ledger. Adjutant AI already treats a role named
  `splunk_admin` as an administrator everywhere else; the Outcome Ledger now does too. This matters only where your
  organisation created a role with that name.
- **Fixed:** when Splunk did not say what kind of instance it is, the CIM data models and conf .spec knowledge
  sources said they are "not readable on Splunk Cloud", also on Splunk Enterprise. They now say the instance type
  could not be read, and try again on the next check.
- **Fixed:** an unattended run that ends without a result now says why, in History and on the run: the reason
  its work stopped, and the last step that failed with that step's error. Such a run showed no result and no
  reason before.
- **Fixed:** in the Console's tool calls, reading a mapping or a stored fact (list, get or a drift check) no longer
  shows "Change not confirmed": only a call that saves something is a change that needs confirming.
- **Fixed:** an agent whose tools exist only in unattended runs, such as Change Forensics, is no longer offered as
  usable in the Console's agent picker. It is shown greyed out, marked "unattended only", with where to start it;
  before, an Ask with it had none of its tools and answered without them. Alert actions, schedules, Backend Ask and
  MCP run it as before.
- **Fixed:** in an Ask, the tool finder offers only tools the Ask can use. With no ServiceNow connection it offered
  the ServiceNow tools, and every call to one failed with "There is no tool named …". The same holds for tools your
  licence or the agent leaves out.
- **Fixed:** an unattended run started by an alert that `admin` owns, or by `admin` over REST or a schedule, is now
  recorded under `admin` when the business unit has no service account. It was recorded under `nobody`. With a
  service account set, it is recorded under that account, as before. The account the run executes as is unchanged.
- **Fixed:** when the first question of an Ask fails (for example, the model did not answer in time), the error now
  offers **Report issue**, and the support bundle holds the question and the error. Before, a failed first question
  left no way to report it.
- **Fixed:** in the Flows editor, **Inspect** on a node now shows that node's step of the flow's last run. It did
  nothing before, except on a reconciliation node.
- **Fixed:** in the Flows editor, a reconciliation node's panel shows the identity key and the field priorities of
  the contract the node uses, read-only, with a pointer to the Contract page to change them. It showed an empty key
  and editing controls that saved nothing.
- **New:** activating a flow with an MCP trigger now gives that flow an MCP tool of its own, named in the
  Integration Editor when you activate, as the editor already said it would. The tool starts only that flow,
  with the same checks as `adjutantai_start_flow`, plus the trigger's required role when it names one;
  deactivating the flow removes it. In Splunk's MCP Server, which every tenant on the search head shares, these
  tools carry a neutral description and no Org, business unit or flow name, and at most 100 are listed.
  Adjutant AI's own MCP client never calls Adjutant AI's tools.
- **New:** **Run draft** works for a flow with a reconciliation. It reads every source and reconciles, and the
  run appears on the Reconciliation screen marked **draft**, so you can see the reconciled set before you
  activate. It promotes nothing, publishes nothing and calls no destination; it does not change which data the
  contract's next run uses, and a draft run cannot be promoted. Before, Run draft refused such a flow.
- **Fixed:** when Activate or Run draft could not read the ServiceNow connection, a mapping or a reconciliation
  contract that the flow names (for example, the KV Store did not answer), the flow was checked as if that thing
  did not exist. It is now refused with "could not read …; try again", and nothing is activated or run.
- **Fixed:** a Gemini connection can run unattended agents: alert-triggered runs, scheduled agents and agents started
  over MCP. Before, such a run failed at once. The run sends Gemini a request in its own format, failover between
  Gemini and the other providers works as it does between those, and the model a run calls is the one recorded and
  priced.
- **Fixed:** in an Ask on a Gemini connection, each tool's result goes back to Gemini under the name of the tool that
  produced it, as Gemini expects; it was sent under an internal id. Tool definitions are sent in the form Gemini
  accepts, and the model the connection resolves is the one called.
- **Fixed:** the cost of a Gemini call now includes the model's thinking. Gemini bills those tokens as output, and
  they were left out, so every cost view showed less than Gemini charged.
- **Fixed:** when the Console's **Model** dropdown names another model than the connection's own, the call is now
  recorded and priced as the model that ran. It was recorded as the connection's model, so Tokens & Costs and the
  call records could show another model and another cost than the call had.
- **Fixed:** the link to an agent the assistant created or changed opens the **Agents** tab of the Adjutant AI
  Console. It led nowhere, also when the Console ran inside another app.
- **Fixed:** asked whether a sourcetype has events without naming an index, Adjutant AI looked only in your
  default indexes, so a sourcetype with events elsewhere was reported as having none. It now looks in every index
  you can read, and the answer says where it looked.
- **Fixed:** a saved search whose description names what it computes was refused: an error rate per host, a
  status-class enrichment, or a 5xx alert written as `where tonumber(status) >= 500`. They now save, and the answer
  says what the search computes. A description that claims something the search does not touch is still refused.
- **Fixed:** the ServiceNow agents could answer that ServiceNow is outside the scope of Adjutant AI: the guardrail
  that applies to every agent named only Splunk and the AI Toolkit. It now names the systems Adjutant AI works with,
  among them ServiceNow, Enterprise Security, ITSI and TrackMe.
- **Fixed:** when Splunk did not say who owns an object the assistant just made, its *Created in Splunk* card said
  the object was from an earlier version. It now says Splunk did not say who owns it; the card still offers no **⋮**,
  and points to History › Splunk Knowledge Objects.
- **Fixed:** the panel check of a dashboard no longer reports a working panel as failed when its search uses a token
  the dashboard sets itself. A dashboard Adjutant AI built sets its chart interval that way, so its time charts read as
  broken and the agent could "fix" a dashboard that was fine. The check now uses the interval the dashboard sets when
  it opens; a panel that uses another such token is reported as not run, with the reason. On Dashboard Studio, the
  check also sent the time picker's range to Splunk unresolved; it now uses the range it was asked to check, or the
  picker's default.
- **Fixed:** an answer that contains a Splunk input stanza, such as `[monitor:///var/log/app.log]` in an inputs.conf,
  is no longer sent back to the AI as a link no tool returned, and no longer shows "Adjutant could not confirm this
  link". Web addresses are still checked as before.
- **Fixed:** the setup wizard can set up a Google Gemini connection with a new API key. It asked Google for a model
  under a wrong address, because it took the model's name from Google's list with a `models/` prefix that does
  not belong in the address, and it read only the first page of that list. When you name no model, it now tries
  up to three models from the whole list and uses the first that answers, and says which it passed over and why
  (for example a model Google no longer offers to new keys, or one that was busy). A "not found" from Google now
  says whether the address or the model name is wrong, instead of showing a code with no reason.
- **Fixed:** the price list now includes Gemini 3 Flash Preview, Gemini 2.5 Flash, Gemini 2.5 Flash-Lite and Gemini
  3.1 Pro Preview, at Google's published prices, so calls to them have a cost. Before, their cost was unknown, and
  Gemini 3 Flash Preview is the model a new Gemini API key could use. Gemini 2.5 Flash and Gemini 2.5 Pro are marked
  deprecated: from 1 December 2026 Google sends their requests to Gemini 3.5 Flash-Lite and Gemini 3.8 Flash.
- **Changed:** a Google Gemini API key is now always sent in a request header, never in the address. Calls through
  the Splunk proxy, model discovery and calls straight from the browser put it in the address, where proxy and web
  server logs can record it. A connection whose saved address still contains the key has it removed from the
  address when it calls Google. If your proxy or gateway logs request addresses, consider replacing a Gemini key
  that was used before this release.
- **Changed:** Adjutant AI offers only models that can handle its prompts and tool use. Small and cheap models that
  cannot (for example Gemini Flash-Lite, the mini models and the small local models) are no longer offered in the
  setup wizard or the Console's Model picker, and cannot be made available in the Console. The Models tab still lists
  every model, each marked Supported, Not supported or Not rated, with the reason. A connection that already uses a
  model that is not supported keeps working and is flagged in the Connections list. New Ollama connections default to
  qwen3.8:27b and new OpenRouter connections to Claude Sonnet 5.5.
- **Changed:** the models of Anthropic, OpenAI and Google Gemini that Adjutant's agents can use are priced from the
  vendor's own pricing page, and the Models tab says so (for example "Anthropic pricing page, read 13 Nov 2026"). Refresh
  prices does not change these prices; a price you set still comes first. Other models keep the LiteLLM community list's
  price, labelled as such. Claude Fable 5.2, and GPT-5.6 Sol, Terra and Luna for OpenAI connections, are now in the
  price list.
- **Fixed:** a dashboard panel could read a field that an earlier `stats`, `chart`, `timechart` or `tstats` had
  already dropped, in its shared base search or in its own search, and showed no data; Adjutant AI reported it as
  checked. Such a dashboard is now refused, with the field and the columns that are left named, whether the compiler
  builds it or you edit its Simple XML. When those columns cannot be read from the search, the result says that the
  fields were not checked.
- **Fixed:** when an agent looked at your data's fields before building a dashboard or reviewing a search, the fields
  Splunk adds to every event (`date_hour`, `punct`, `host` and the like) could take most of the 20 places, so fields on
  every event were left out without a word, and the agent then said such a field did not exist. Those fields no
  longer take a place, and when a sourcetype has more fields than are listed, the agent is told how many more there are.
- **Fixed:** a Simple XML dashboard could hold a search that writes, for example `collect`, `outputlookup` or
  `delete`, and that search ran again every time someone opened the dashboard. Adjutant AI now refuses such a search
  when it creates, updates or publishes a Simple XML dashboard, and says how to move the write into a saved search.
  Dashboard Studio dashboards already refused it.
- **Fixed:** a saved search or alert whose search could not run at all, for example one calling a function this Splunk
  does not have, was saved and only reported as failing afterwards. It is now refused before anything is saved, with
  the reason, and so is a search that writes data, a real-time search, or an alert with an invalid schedule. A search
  that runs but whose check finds a problem is still saved and reported, as before.
- **Fixed:** a dashboard chart of a count by two fields, sorted afterwards (for example by type and action, highest
  first), drew every bar under the first field's value and lost the second field. It now draws one series per value
  of the second field. When something other than that sort follows the count, the chart is refused with the form
  that works.
- **Security:** values the AI passed to the fraud risk ring scan were not checked before they reached the search.
  They are now, and a value that is not a valid index, time window or threat type is refused before any search runs.
  This affected users of fraud analytics on 2.8.0 and 2.8.1.
- **Security:** some checks that run with the app's own account (the Cribl and Edge Processor health checks, and
  ITSI root-cause analysis) could return data the user may not see themselves; they now check the user's own
  access first. Affected 2.8.0 and 2.8.1.
- **Security:** some searches Adjutant AI runs with its own account used text from configuration or stored data
  without checking it: a configured feedback search, index names from configuration, mappings and Org settings, and a
  data-model name. They are now checked before they run, and a search that would write data is refused. This affected
  2.8.0 and 2.8.1.
- **Fixed:** a tool call from the AI could carry parameters that only Adjutant AI sets between its own tools. With
  one of them, a change to a Simple XML dashboard by hand-written XML was saved without first being rendered and
  checked. Such a call is now refused, and the refusal shows in the tool calls; nothing is run. The same check guards
  unattended runs. This was possible since 2.7.0.
- **Fixed:** when an integration writes to a KV Store collection, Adjutant AI registers a lookup so that
  `| inputlookup <collection>` finds the rows. When that registration failed, nothing said so, and the lookup found
  nothing. The landing now warns, with the reason; the rows themselves are written as before.
- **Fixed:** the saved search behind an activated flow, and an agent job created on the Unattended tab, are
  restricted to administrators. When Splunk did not accept that restriction, nothing said so and the search kept the
  app's default permissions, open to every user of the app. Activating, creating or re-signing now fails with the
  reason, and a search just created is removed. On a search head cluster, a Domain Workspace search's permissions
  are now set through the captain, so they reach every member.
- **Fixed:** after saving a saved search into another app, the answer could state the schedule of a same-named
  saved search in the Adjutant AI app. The schedule is now read from the saved search that was written.
- **Fixed:** when the Domain Workspace materialized a search and Splunk did not accept its permissions, nothing said
  so. A report or health trigger then kept the app's default permissions, visible to every user of the app; it is now
  removed and its row fails with the reason. A search whose app-level read could not be set is reported as written
  with the reason, and the next materialize sets it; before, it could be counted as failed although it was written.
- **Upgrade:** power users can no longer write itmip_ai_workbench.conf, Adjutant AI's settings file; only
  administrators can. If you relied on power users changing it, grant write back in the app's local.meta.
- **Fixed:** retired agents are now refused on every start path. Before, a retired agent could still be started over
  REST, from a schedule or from an alert action. A schedule or alert that starts a retired agent now records the
  refusal in History, and a new schedule on a retired agent is refused. To run it again, import it again from a
  content pack.
- **Fixed:** the dashboard the Fraud Rule Builder builds for a sequence, with the detection run once and each panel
  reading its rows, was never published: the answer said that no panel was left to show. It is now published, and
  the detection still runs once.
- **New:** the **Explain SPL command** agent: name one search command and it is explained from this instance's own
  command grammar, for your account: what it does, its type, its syntax and arguments, examples and related commands.
  One example runs on made-up rows (`makeresults`, never your data), and the rows, the search and a link to Splunk's
  Search Reference for your version are shown. A command that writes or reads real data is explained but not run.
  Every edition.
- **New:** "Explain a SPL search" offers `Explain <command>` for the core Splunk commands in your search, up to 8,
  when Explain SPL command is in your agent picker. App and custom commands are not offered.
- **New:** asking to change a hand-made Simple XML dashboard rebuilds it, shows the differences, and replaces it only
  after you confirm, and only if the view has not changed in the meantime. A dashboard that cannot be represented is
  left untouched, with the reasons, and a new one beside it is offered. An imported dashboard keeps its rows and the
  order of its panels.
- **New:** revising a dashboard can add, remove or re-query panels and replace its inputs and base searches; the
  panels you did not ask to change are left as they were.
- **New:** Settings › Unattended runs has a **Default LLM connection** (shared connections only; None clears it), and
  the New and Edit dialogs of a scheduled job or an integration have an **LLM connection** select. Editing a job no
  longer clears a connection that was set outside the form. Administrators only.
- **New:** Report an issue works without a conversation, from the Help tab, also for a user who is locked out,
  unassigned, or whose Org and business unit cannot be read. Every package now adds your access (your roles, direct
  and inherited; whether you are an administrator as the interface and the server see it; whether you can set the
  license, and why; the free-tier lock, without naming the user it is bound to; the license state with the key masked;
  the last license error), the console's last 200 errors and warnings, Adjutant AI's own server calls (per endpoint,
  how often and with which status, never their contents; more than 100 calls to one endpoint are flagged) and the
  browser (name, version, operating system and language). The package is redacted and encrypted as before.
- **New:** in Change Forensics, a "Not sure" answer can be graded again for the symptoms you choose, without new
  searches. Each re-grade is its own record, with who made it and when; only the person who asked or an administrator
  can make one. "Not sure" is now the default symptom: it checks all 21 symptoms, with the grade capped at Moderate.
  You can pick several symptoms, the help is grouped, and `*` wildcards match (graded lower and never Proven; a bare
  `*` is refused). Change Forensics needs the Splunk Platform edition (Enterprise or higher), Splunk 9.4 or later, and
  an administrator or the adjutant_change_reader role.
- **Changed:** Agent Observability and Change Forensics moved from tabs of the Console to sub-tabs of Tools, in the
  Tools look.
- **Changed:** the interface uses the US spelling "license".
- **Changed:** the AI no longer writes Simple XML directly: `splunk_update_dashboard_xml` and the two dashboard-XML
  skills are retired for the model, and every change to a dashboard goes through a checked revise. A custom agent that
  lists the retired tool shows a notice on the Agents tab, and a call to the tool is refused.
- **Changed:** a saved search or alert that reads a field an earlier `stats`, `chart`, `timechart` or `tstats` dropped
  is still saved, and when the search shows the gap, the result names the field and the columns that are left.
- **Changed:** in an Ask, a user who is not an administrator can no longer fetch a draft agent's instructions by name,
  and the router uses only the agents it may offer.
- **Changed:** every schedule records and signs the administrator who created, updated or re-signed it, and the change
  is audited. Schedules signed before keep verifying.
- **Changed:** the License page shows the key masked: its first 2 characters, "…" and its last 4 (a key of 8
  characters or fewer shows only "…"). Re-validate asks for the key again, and your browser calls the license service;
  Splunk never does. A different key is refused: to switch keys, remove the license and activate the new one.
- **Changed:** a user whose Splunk role imports admin, sc_admin or splunk_admin, at any depth, is an administrator in
  Adjutant AI, in the interface and on the server.
- **Changed:** Settings › Unattended runs sets the default LLM connection; a run without one says where to set it.
- **Upgrade:** users whose Splunk role imports admin, directly or through other roles, now get Adjutant AI's
  administrator screens and rights. Review the roles that import admin.
- **Fixed:** the License tab no longer reloads the license over and over while it is open, a long-standing defect.
- **Fixed:** on the free tier, an administrator other than the user it is bound to no longer lands on a greyed
  Settings page with the setup wizard inside it, when no AI connection is set up. They open on License, and the wizard
  opens once a license lifts the lock.
- **Fixed:** Report an issue now redacts a credential written as an Authorization header or a key=value (token=,
  password=, api_key=) in a console message, stack or error; before, only Bearer values and URL parameters were.
- **Fixed:** a first question sent before the agent list had loaded went out without the router and the base
  guardrails. Run now waits until the agents have loaded.
- **Fixed:** Gemini tool use no longer fails on the second call with "missing a thought_signature": call ids are
  returned with their results, and four agents whose tool definitions Gemini rejected now run.
- **Fixed:** the "Session" badge of a failed Ask counts the tokens and cost of the calls made before the failure.
- **Fixed:** in the setup wizard, a connection whose identity can only be checked from evidence (Gemini, OpenRouter,
  Ollama) can be created, and a refusal names the check that refused it.
- **Fixed:** deleting an LLM connection removes its connection-health rows. Rows left by earlier deletes stay.
- **Fixed:** in the Console's tool calls, creating or updating an agent through the assistant shows as confirmed, not
  "Change not confirmed".
- **Fixed:** a `| metadata` count over a time window says that it counts whole buckets, and points to `tstats` for a
  count in the window.
- **Fixed:** a dashboard answer describes what was published: the small charts, the search the view runs, and the
  panels run outside the plan.
- **Fixed:** a single value's decimals are kept between 0 and 4, and a value that had to be changed is reported.
- **Fixed:** a dashboard refused before planning also says that a chart was reshaped to one series per split.
- **Fixed:** after a Delete in the Console's "Created in Splunk" card, the focus moves to the line that says the
  object was deleted, or else to the chat input.
- **Fixed:** in an unattended run, each connect and read of an email is held to the run's remaining time (at most 30
  seconds each); with under 20 seconds left, nothing is sent and the step's result says so.
- **Fixed:** the shipped "Explain a SPL search" agent never runs an app command.
- **Fixed:** a read-only unattended run no longer shows the "waiting on a person" banner; History records a run
  started with Run now as manual; Run now's answer on a bypassed dependency matches History; and Run now's hand-off
  shows the run it started.
- **Fixed:** an audit event that is chained again keeps its predecessor in the audit hash chain.
- **Fixed:** the title reads "Adjutant Ai" with no gap, and prompts such as "Select an index…" use the right article.
- **Fixed:** the colour pairs measured on the light and dark themes now meet WCAG AA contrast, including Change
  Forensics' legends and greyed-out agent chips. Search and text boxes, code chips, placeholders and disabled controls
  follow the theme, and buttons get their intended style. The History table fits its card at 1024 pixels, and a theme
  switch no longer leaves colours of the previous theme behind.
- **Fixed:** the Change Forensics collector reads each file under a size cap and checks the run's time limit before
  each read. An oversized record keeps its keys with their values left out, and is refused only if it still does not
  fit. Too many coverage findings are trimmed instead of failing every collection; a coverage record over the cap on
  its facts alone is reported as `coverage_over_cap`, with a system message. An ISO `_time` is read. Splunk Platform
  edition.
- **Fixed:** in the Domain Workspace (Enterprise), snapshots are written manifest first; a materialize on a search
  head cluster is refused when it has no captain; and a locale that writes without spaces between words is refused by
  name.
- **Security:** the full license key never leaves the server, administrators included, nor in a message that would
  repeat it.
- **Security:** a key named "token" is treated as a credential and removed, except SPL's own `token=` and a Dashboard
  Studio input's token option.
- **Security:** credentials in stored strings, cut-off JSON and error results are removed from history, exports,
  diffs, the proxy log and what the model sees.
- **Security:** the command-grammar cache no longer shares one user's view with another.
- **Security:** a backtick in an audited question can no longer reach the audit search that runs with the system
  token.
- **Known issue:** Splunk acts on a cancel only when it can, so a heavy search cancelled midway can go on using
  Splunk's processing for up to about a minute; the run itself has already ended on time.

## 2.8.1

- **Fixed:** a value in a link for one of a dashboard's filter fields (its dropdowns and other inputs) can
  no longer run a search of its own: the Outcome Ledger's Organisation, business unit and agent
  conclusion; the Integration Ledger's Organisation; AI Activity's Organisation, business unit, user,
  agent and status; Resource Consumption's ORG and agent; CMDB Quality's "Not seen for"; and the Behaviour
  (OCSF) view's Org. Each filter now passes a plain value, which is compared with the field, never added
  to the search.
- **Changed:** a link saved before 2.8.1 that sets the Outcome Ledger's Organisation, business unit or
  agent conclusion, or the Integration Ledger's Organisation, in its old form (for example
  `form.sel_org=org_short="ACME"`) now shows no data: the old value is compared as a plain value and
  matches nothing. Open the view and pick the filter again, then save the new link. Links that set the
  other filters work as before.
- **Fixed:** a Splunk search made by an unattended run, and a flow's read of a Splunk lookup or index, now
  end when the run's time runs out, also when Splunk is still busy with heavy final processing, such as
  counting a great many distinct values. The search is stopped at that point, and the agent gets the rows
  found so far, marked "partial (the run's time ran out)". A search that still has not answered 5 seconds
  later is cancelled, and the agent is told the run's time ran out before it finished; a flow's read that
  is cut short or cancelled stops the flow before it writes anything. A flow's read also stops after 300
  seconds whatever time the run has left, and then says that it reached its 300-second limit. This fixes
  the 2.8.0 known issue, where such a search went on past the run's time until the watchdog stopped the
  run.
- **Fixed:** Agent Observability: **Send test trace** now shows the ID of the trace it sent, so you can
  find the test trace at the destination. The tool-step events of a Console turn, in the telemetry index,
  now carry the same trace ID as the turn's exported trace. An unattended run sends no tool-step events:
  it is exported as a trace of its own (source `run`), with its model and tool calls as spans when their
  timings were recorded.
- **Fixed:** when Adjutant's compiler replaces a panel's search with a faster one, the answer says
  that the compiler made the change. Before, an answer could say that Splunk rewrote the search,
  although Splunk only runs the search the compiler gives it. The publish result now names
  *Adjutant's compiler*, and an answer that credits Splunk with the rewrite is sent back to the
  model to be rewritten before you see it.
- **Changed:** in History › Splunk Knowledge Objects, the Type column shows Splunk's own icon for each type: the
  dashboard, report and alert icons of Splunk's left bar, and a report with a clock for a scheduled report.
- **Fixed:** an alert whose schedule is switched off is listed as an Alert, not as a Report, with the tag *Not
  scheduled: it does not run*. Splunk's own Alerts page does not list it.
- **New:** **⋮ › Edit schedule…** on a report or an alert, in History › Splunk Knowledge Objects and on the Console's
  created-objects card, laid out like Splunk's *Edit Schedule*: the schedule on or off, a preset or a cron expression,
  the time range, the priority and the window. It is offered only when Splunk lets you change the object, and it is
  written with your own Splunk session. Without the capability to schedule searches the item says why; the priority
  and the window each need their own capability too. If the object's schedule was changed in Splunk after you opened
  the dialog, it shows Splunk's values and saves only when you choose **Save anyway**.
- **New:** **⋮ › Edit alert…** on an alert, laid out like Splunk's *Edit Alert*: when it triggers (a number of
  results, hosts or sources compared with a threshold, a custom condition, or Per-Result for a real-time alert), once
  or for each result, throttling, severity and how long a triggered alert is listed. The same rules as Edit schedule:
  offered only when Splunk lets you change the alert, only the settings you change are saved, and a change made in
  Splunk meanwhile is shown before anything is overwritten.
- **New:** **Trigger actions** in Edit alert and Edit schedule: add, remove and edit an alert's or a report's
  actions, every installed one, email and webhook included, with each action's own fields and labels. The changes are
  saved with the rest of the dialog in one go. A password field is always shown empty: its value is never shown and
  never returned by Adjutant, and it is changed only when you type a new one. Only the email message and an action's
  multi-line fields can hold line breaks; other settings stay on one line. An action this page can't edit is kept as
  it is.
- **Fixed:** in History › Splunk Knowledge Objects and on the Console's created-objects card, **Visibility** and
  **Delete** work on an object you own that is already shared with the app or with all apps. 2.8.0 refused them with
  "is not this object's own path", because Splunk keeps a shared object under a different path than a private one.
- **Fixed:** Visibility and Delete also work for a user whose Splunk user name is an email address (common with
  single sign-on), whether Splunk writes the `@` in the object's address as is or encoded.
- **Changed:** when Adjutant AI itself stops a Visibility or Delete request because the object's address does not
  match the object, the message says so, and that nothing was changed. It no longer reads "Splunk did not save this",
  since Splunk never received the request. The address is under Details.
- **Fixed:** on the light themes (Splunk Classic (Light) and Light Minimal), links in Adjutant AI, such as the names in
  History › Splunk Knowledge Objects, were Splunk's light blue on white and hard to read. They now use a darker blue.
  The dark themes keep Splunk's link colour.
- **New:** History › Splunk Knowledge Objects has an **Owner** column and an **Owner** filter: **Mine** (the default,
  the list as before) or **All in this app**, which also lists the objects others share in the app you opened Adjutant
  AI from. Only that app's objects are listed. An object shared without an owner shows *Shared (no owner)*. The ⋮
  offers only what Splunk allows on each object, and says why for the rest. At most 2,000 objects of one type are
  listed, and the page says when there are more.
- **Changed:** the ⋮ menu of a knowledge object and its dialogs work by keyboard alone: the open menu takes the focus,
  the arrow keys move through it, and the focus goes back to the ⋮ when a dialog or the delete question closes. After a
  delete, the focus moves to the next object's ⋮. An option you can't use stays reachable, and a screen reader reads
  why, as well as each field's help.
- **Fixed:** when Adjutant AI builds a dashboard differently from what was asked, the answer can now say why. For
  example: it is built as Simple XML because Simple XML was asked for, a filter's default was read from its label, an
  input lists the values found in the events, a filter does not apply to a panel, or a panel's HTML is shown as text.
  Since 2.7.6 these reasons were worked out but never passed on to the agent writing the answer.
- **Changed:** an agent that writes metric data does so only with `mcollect` into a metrics index, with Splunk's
  default `mcollect_stash` sourcetype, which Splunk's documentation lists as not counted against the licence.
- **Fixed:** making a shared knowledge object private with **Visibility** said *Splunk did not save this: Could not
  find object*, although Splunk had saved it: the object was read again at the address it had before. It is now read
  where it lives after the change. If that read fails after a save that worked, the message says it was saved and asks
  you to refresh the list; Edit schedule and Edit alert do the same.
- **Fixed:** four headline numbers dropped their decimal: Unattended CPU on the Resource Monitor (0.4 s read "0 s"),
  the agreement rate and coverage on the Outcomes dashboard, and Analyst agreement on the Outcome Ledger now show one
  decimal, as their searches compute.
- **Changed:** the **⋮** on the Console's *Created in Splunk* card reads the object in its owner's space or the app's,
  never by name across all users, so it can no longer open another user's object of the same name. An object from an
  earlier version shows no **⋮** there, and a line says to use History › Splunk Knowledge Objects.
- **Fixed:** adding an action in **Edit alert** or **Edit schedule** said the object *was changed in Splunk after you
  opened this*, although nobody had changed it: the dialog compared Splunk's full object with the shorter one in the
  list. Both dialogs now read the object itself when they open, and a real change made in Splunk meanwhile is still
  shown before anything is saved.
- **Known issue:** Splunk acts on a cancel only when it can, so a search cancelled in the middle of
  such a calculation can go on using Splunk's processing for up to about a minute; the run itself has
  already ended on time.

## 2.8.0

### Questions you answer with a click

- When the assistant needs a decision, it shows a question card in the reply area instead of
  ending its answer with a question: up to four questions, choices as buttons with the
  recommended one first, an **Other…** field on every question, and one click when there is a
  single choice to make. Text typed in the reply box while a card is open is sent as your answer
  (**Send as answer**).
- **Stop** while a card is open ends the request; the card shows **Not answered**. The TOOL CALLS
  panel shows the question as a **Your answer** step, and the time strip counts the wait as
  *Waiting for user*.
- A step that asks a question runs nothing else: a search or change the assistant asked for next
  to the question is shown as *Not run* and is run after your answer if it is still needed, so it
  never runs before you have answered.
- The shipped agent templates, skills and knowledge now ask through the card. An agent running
  unattended never waits for an answer: it takes the recommended option and says which, and it
  never makes a change on that basis.

### Your Splunk roles and knowledge objects

- **⋮ after your name** in the header lists your Splunk roles, for every user: the roles assigned
  to you and the ones you inherit through them. What you can share or delete in Splunk depends on
  these roles. They are read with your own Splunk session.
- **⋮ on an object in "Created in Splunk"**: **Visibility…** (laid out like Splunk's *Edit
  Permissions*: what it is now, *Owner (private)*, *This app* or *All apps* in one row, what saving
  will do, and the roles that can read or change it) and **Delete…** (after a confirmation that names it). You are
  offered only what Splunk lets you do, with your own session; an option you can't use says why, and
  roles already set that you can't change are kept.
- **History has two tabs, and opens in every edition.** **Splunk Knowledge Objects** (first) lists
  every knowledge object you own in the app you opened Adjutant AI from, however it was made: type, visibility, the date in
  your Splunk time zone, whether Adjutant AI created it, and the same **⋮**. Every column filters
  and sorts. **Agent History** (the previous History) still needs Professional; on the free tier it
  says so instead of the tab being greyed out.
- **Dashboards, reports and alerts are created as you**, with your own Splunk rights, in every
  app. Before, a private report in an app other than Adjutant AI's was refused.
- **The reply says how an object is shared as Splunk reports it.** A share your role may not make
  no longer fails the request: the object is kept as it is (usually private: only you can see it)
  and the reply says it was not shared, in plain words. A dashboard or report that is already yours
  and private is no longer re-permissioned when you ask for private.
- **"Created in Splunk" says who can see each object**: *Private: only you can see it*, with the
  way to share it (**⋮ › Visibility…**), or *Shared with this app* / *all apps*. A share Splunk
  refused says why, for example *Sharing with this app needs write permission on the app; ask your
  administrator.*
- **An alert needs the `schedule_search` capability.** Without it the assistant says so before
  anything is created or changed, and offers a report instead.
- A write with no known Splunk user is refused, and nothing is created or changed.
- **Fixed:** a dashboard's base searches are saved for a role that may not schedule searches (the
  `user` role). Before, each one asked to be "not scheduled", which Splunk refuses to such a role, so
  its searches stayed inline in the dashboard, with a warning.
- **Fixed:** a user with only the `user` role, whom an Organisation's patterns match, can use the
  app. Before, the browser read the Organisations with the user's own session, which the `user`
  role may not do, so such a user was shown *Adjutant AI is not available for you*. The server now
  says which Organisation and Business Unit you are in. When it cannot read them, the app says
  *Adjutant AI could not read your Organisation settings* and asks you to reload; it never says you
  have no access.
- **Fixed:** a tool disabled for an Organisation or Business Unit stays disabled for a user with
  only the `user` role. Before, that role could not read the tool settings, and the app took the
  refused read for "nothing disabled". The server now says which tools are disabled for you. When it
  cannot, no tool is offered or run, and the Console says the tool settings could not be read.

### An agent your licence does not cover never runs

- The licence check of an agent template now holds when it RUNS, not only in the list: a scheduled,
  triggered, MCP, REST or Console start of a template your licence does not cover is refused before
  any model call, with the same sentence the list shows, and recorded in History. The starts that
  answer at once (MCP, REST and the Console) refuse it straight away and queue nothing.
- Two starts of the same agent in the same Org/BU share one run: the second shows the run that is
  already in flight, also when both arrive within the same second, also over MCP (it used to answer
  with an error).
- **Changed:** starts are refused while the agent engine is off, instead of queuing a run that never
  starts: the Change Forensics start, Run now on an agent job, sending an approved write and a flow's Run
  now say so. The follow-on jobs of a run that ends after the engine was switched off are not started,
  and that run's record names each one and why; an integration or flow target also shows it as skipped.

### Unattended runs that are not audited are named

- On the **Unattended** tab an administrator sees *"Runs are not audited: set an audit index for
  &lt;Org&gt;."* for their own Org and every Org with a listed job that has no audit index, with a
  link to that Org in **Orgs & BUs**. Shown where audit logging is licensed; never shown when the
  Orgs could not be read.

### Changed: scheduled agent jobs record who signed them

- When an administrator creates, edits or re-signs a scheduled agent job on the **Unattended** tab,
  the job records that administrator as its signer, and its signature covers the signer: a signer
  changed outside the tab stops the job, as any other changed setting does.
- Each signing is written to the audit log as a `schedule_signed` event that names the signer, in
  Orgs with an audit index.
- Every job signed on the tab records its signer, including a job you re-sign once after the upgrade
  (see *Upgrade note: review and re-sign your scheduled jobs once*).

### Upgrade note: Fraud Rule Builder and Fraud Command Center run in the Console only

- Both need values only a person can give: the detection threshold, the customer's thresholds and
  AML jurisdiction lists. They ask for them in the Console every time, and their Agent modes
  switches are disabled.
- **Fraud Rule Builder no longer runs from alerts.** Its Triggered mode is gone. Any mode an install
  had switched on for either agent is switched off on upgrade, with an
  `agent_mode_upgrade_conflict` line in the platform audit log. An unattended start is refused
  before the language model is called.

### Upgrade note: review and re-sign your scheduled jobs once

- **Review and re-sign your scheduled jobs once.** Scheduled jobs created before 2.8.0 have no
  signature, so after the upgrade they do not run until an administrator re-signs them. Open the
  **Unattended** tab: a notice lists the jobs that do not run, with the Organisation, agent and
  actions of each. Tick the ones you recognise and choose **Re-sign**; this also restores their
  permissions.
- **A job set up outside the Unattended tab must be recreated there.** This means a saved search to
  which the scheduled-job action was added by hand, which was never a supported way to schedule a
  job. It cannot be re-signed. Create the job on the Unattended tab, then delete the old saved search.

### Agents know which indexes you can search, and what is in them

- When an agent lists indexes, the list is the one **you** can search: it comes from a search run
  as you, so it never names an index your roles cannot read. Metric and empty indexes are included.
- On a large estate an agent finds any index by a name pattern (for example `fw_*`). A list longer
  than 200 indexes says it was cut short, gives the total, and the agent narrows it with a pattern.
- A daily **index catalogue** tells the agent, for each index you can search, its main sourcetypes,
  its events per day and its last event. The agent reads it with the first list in a request, so
  it runs fewer searches just to find where your data is. It is built once a day (the time is an
  admin setting) and is available on every edition.
- If one of your roles filters which events you see, the catalogue shows you only index names, types
  and last-event dates, not sourcetypes or volumes.

### Fewer repeated searches across requests

- Your own identical search from an earlier request is reused while Splunk still holds its results
  (10 minutes after it was last used), after checking it is still there. Nobody else's search is
  ever reused for you.
- Word counts and the hours in which a word occurs are kept for 15 minutes and shared within your
  organisation, but only for indexes you can search, and never with or from a user whose roles
  filter events.
- Time estimates and search budgets use the speed measured on each index, so the first estimate of
  a request is realistic instead of a fixed default.

### Searches rewritten to tstats, and shown

- A dashboard's base searches (the shared searches its panels build on) and an alert's search are
  now also stored in the faster tstats form when that form gives the same result, as a saved
  search's already was. A base search that uses a filter token is reported, never rewritten. An
  alert whose trigger condition or e-mailed results depend on other columns keeps its search as
  written.
- In the TOOL CALLS panel, a step whose search Adjutant rewrote says **changed by Adjutant**. Its
  details show the **Original** and the **Ran as** (or **Saved as**) search in full, each copyable,
  with the reason, and **Run original** asks the agent, as a reply, to run or save it as you wrote
  it. **Run original** is offered while the conversation is idle, not for a request opened from
  History.

### When no AI model is set up

- **The `user` role can use the Console.** Before, a user with only the `user` role could not read
  the AI connections, so the Console offered none ("Configure LLM first") and Settings had nothing to
  show. The Console now gets the connections available to them from Adjutant AI's server, and their
  calls go through the Splunk server. **Settings** shows them **AI models available to you** (name,
  provider, model) instead of the connection list, which only people who may edit AI connections see.
- **On opening the app**, a user with no AI connection available to their Org/BU sees a notice that
  names the Org/BU and asks them to contact their Splunk administrator (`admin` or `sc_admin`). This
  works for the `user` role too, which cannot list the connections.
- **An administrator** who opens the app with no connection at all lands on **Settings** with the
  connection wizard open. If connections exist but none is available to their own Org/BU, a notice
  offers to set one up for it, and the wizard starts with that Org/BU chosen.
- The notices show once per page load. When the connections cannot be read, no notice claims there
  are none.
- **Settings** now says when the list of AI connections could not be read, with the reason. Before,
  a failed read showed "No AI connection yet." and offered to set one up, as if there were none.

### The LLM circuit breaker counts failures across requests

- The LLM circuit breaker now opens after repeated failures across requests. Requests then go to
  the configured fallback configuration, or fail fast with a clear message, until a probe
  succeeds.
- A paused configuration is tried again within two minutes at most: the longest pause
  (`default_circuit_max_open_duration_sec`) is now 120 seconds instead of 600.

### MCP servers: kept current, safer, and ready for gateways

- **Daily refresh.** Every MCP server's tool list is read again once a day. A tool missing from
  one list is marked **missing upstream**; missing from the next day's too, it is disabled, and
  enabled again if it comes back. A failed or unreachable server changes nothing. **Refresh**
  still disables a missing tool at once. Agent templates that use a missing, removed or disabled
  tool are listed on the Tools tab and in a system message. `[mcp] daily_refresh = 0` turns it
  off.
- **Headers.** The credential can go in a header of the server's choosing (**Auth header
  name**). **Static headers** are sent on every request; their values are kept in Splunk's
  credential store, never in the KV Store, and a credential typed into one is refused.
- **Gateways.** A server can name a **Hook credential ref**, which the customer authorisation hook
  receives as `context["credential"]`. A hook that returns its headers with an expiry has them
  cached, encrypted, until 60 seconds before they expire; headers the server rejects are dropped
  and minted once more. OAuth servers can use client credentials, with an explicit token
  endpoint and an audience.
- **Addresses.** Every request is checked before it is sent. Link-local and cloud metadata
  addresses are refused; a loopback address needs **Allow loopback**, which a server registered
  on loopback before 2.8.0 gets once at the upgrade; a redirect is followed only to the same
  host, and never from https to http.
- **Load.** At most 4 requests at a time to one server from each search-head process; a 429
  asking for 5 seconds or less is waited out once; a server with repeated outages is paused
  briefly.
- **Names.** A server's short name is unique within its Org, and a tool's name wherever its scope
  overlaps another's. Existing duplicates keep working and are flagged.
- **Import.** Tools the server marks destructive, or does not mark read-only, carry a warning in
  the import list. Imported tools still run without a per-call confirmation.
- **Results.** What an MCP tool returns reaches the model fenced and labelled as untrusted data,
  and a large result is trimmed by whole records, with the number dropped. ServiceNow calls over
  MCP are logged with `run_id`, `adapter` and `read_as`.
- **Failures are reported.** A refused update or delete of an MCP server or tool row now fails
  instead of reading as saved, and the change log records nothing for it. You get "Could not save
  MCP server" or "Could not delete server" ("Could not save imported tool" or "Could not delete
  tool" for an imported tool), a bulk import lists the tools it could not save, a refresh says how
  many tool rows it could not update, and deleting a server names any imported tool that could
  not be removed.

### Integration evidence, and three new dashboards

- Every integration run, delivery receipt, verification verdict, refusal, watermark change and
  skipped run can be recorded as an event in an evidence index you create yourself: set
  `[integration_evidence] index`. It is blank by default, and then no evidence is written; an
  internal (`_*`) index is refused. An evidence event never holds the records themselves.
- `[integration_evidence] require_for_live_writes = 1` refuses a live write to ServiceNow while no
  usable evidence index is set. The default, 0, lets the write go ahead, recorded as evidence not
  configured.
- Three new dashboards for administrators read these events:
  - **Integration Ledger**: runs by state and the open runs, receipts with their delivery
    manifest, verification verdicts, watermark moves, refusals by reason and skipped runs, and
    **Runs with warnings**, each warning in words (for example a run that held its read position, or
    landed records more than once).
  - **Integration Status**: every integration job with its schedule, last run and a 30-day history.
    Click a job for its runs, with each run's warnings, and a run for every event of it in order.
    Without an evidence index the configured jobs are still listed.
  - **CMDB Quality**: the ServiceNow items Adjutant AI owns per class, classes two integrations both
    claim, items not landed for 7, 30 or 90 days, and the landings per integration with their
    verification verdict ("not checked" is never counted as verified).
- A panel with no events, no evidence index set, or an index that does not exist says so; it never
  shows zero instead.

### Integration runs show their steps

- The step view of an integration run now shows what the run did at each step: what was read, what
  each filter dropped, what the mapping produced, what routing refused and what was written, with
  the reason for each record that did not go on (for example an empty routing value, a destination
  not in the allowlist, or a missing key). A run that lands several resources or sources shows each
  of them separately. The run's history keeps the counts per step.
- **Every integration run ends with its own record counts.** After the summary, the run says how
  many records it read, and how many were dropped by a filter, refused (with the reason), held for
  approval, written, or read and not landed. These are the run's own numbers, not the model's. When
  the model states counts that differ, the run says so as well, and its evidence records a
  `reply_counts_mismatch` warning.
- **A count that does not add up is reported.** At each step of a landing, the records that went
  in must equal the records that came out plus those dropped, refused or held. When they do not, the
  run's evidence records a `counts_not_conserved` warning: that is a fault in Adjutant AI, not in
  your data. The write itself is never undone or held because of it.

### Fixed: a scheduled integration is recognised as one before it runs

- **On a stateless installation, a scheduled integration whose read position was not restored after
  a boot is now held**, as the Stateless deployment guide describes (`skipped (no state)`, naming
  the missing position), unless the environment is new, a cold start was authorised, or the
  integration reads its whole source anyway. Since 2.5.9 such an integration started from the
  beginning instead, because the check did not recognise a scheduled integration.
- **A skipped run of a scheduled integration is recorded in the Integration Ledger**: a run skipped
  because the previous one was still running, because the boot was not ready, or because a
  dependency had not completed. Before, these skips were not recorded, and the Ledger said that no
  scheduled run was skipped.

### Changed: a Splunk-source integration reads what its mapping says

- **Adjutant makes the read itself.** An integration whose mapping reads a Splunk index is read
  from the mapping: the index it names, its filter and its fields. The first run, and every run of
  a mapping without a watermark, reads all time; once a watermark is declared, each run reads only
  the events indexed since the last verified run (see below). Before, the AI
  model wrote its own searches, and a search that did not name the index found nothing.
- **A search the model writes itself is not run** in such an integration. The model names the
  resource and gets a reference to the records, never the records. If your integration's
  instructions tell the model to "search for…" the data, update them: the model is now told to ask
  for the read instead, and its own search is refused.
- **Only new events are read.** A mapping that declares a watermark is read by index time: each run
  reads the events indexed since the last run it verifiably wrote, so a re-run no longer writes the
  same events again. `[agent_runner] splunk_read_lag_seconds` (300 seconds by default) keeps a
  read behind the indexers' clock, so events still being indexed are read by the next run.
  A run that reads its whole window and finds no new event moves its read position on, and says
  nothing about it: a quiet run is not a warning.
  When a run cannot move its read position forward (a write that failed or could not be verified,
  for example), its reply says so and why, and its evidence records it; the next run then reads the
  same events again.
- **An empty read says why.** A read that finds nothing says how many events the index holds, for
  example "0 of 210 events in index=… matched `sourcetype=…`", or that the index has no events,
  and names its largest sourcetypes with their counts, so a filter that names the wrong one shows it.
- **The filter is checked.** It takes field comparisons only, and may not name another index, a
  time range, a pipe, a subsearch or a macro. An index that does not exist is reported as such,
  not as an empty read, and already when you save, enable, run or verify the integration.

### Integrations that write the same events into an index again are flagged

- An index cannot be updated in place, so an integration that reads its whole source on every
  run (a source without a watermark) and writes into an index writes the same events again on
  each run. Adjutant now warns about
  this in the mapping's lint, on the integration's page, when you save, enable or run it, in the run's evidence, and in a
  system message for administrators (at most once a day per integration). A mapping with a
  snapshot watermark is not flagged.
- Events written into an index through the spool are checked for duplicates at the next run, once
  they are searchable: if the index holds any of the previous run's records more than once, the run
  says so, naming the previous run, and administrators get a system message (at most once a day per
  integration). Writes into a metric index (`index_metric`) are not checked for duplicates.

### Preview before write holds scheduled integration runs too

- A scheduled integration with preview before write switched on now stops before it writes and
  shows its preview on the run, instead of stopping with nothing to approve. Approve the preview,
  then choose **Send approved payload**: a new run writes exactly the records you approved.
- Sending an approved write sends exactly what was approved, even if new records arrived in the
  meantime; they follow in the next run. An approval is used once, and expires after an hour: an
  expired one is not sent, and the run shows a fresh preview instead.
- When an integration names an approver role, anyone with that role in the integration's own
  organisation can see, approve and send its previews. Without a named role, only the person who
  started the run or an administrator can, as before.
- Switching off the approval requirement for scheduled runs still lets them write without a
  preview. A scheduled reconciliation still needs that setting: it stops without a preview when
  approval is required.

### Reconciliation actions on the integration page

- Administrators can now act on a reconciliation integration from its page: **Reconcile now**, **Test
  write access** per ServiceNow table, **Check relationship types**, **Change a record's key…**,
  **Request promotion**, **Export**, and **Preview** with **Push all records, not only changes**.
- Promotions and key changes need two administrators: the requester sees **Waiting for a second
  administrator**, another administrator sees **Approve**, and either applies it once approved.
- Going live, applying a promotion or key change, and deciding a held run each ask for confirmation
  first, stating the preview's own numbers and id. A push-all preview can now go live; before, it
  was refused as out of date.
- A promotion or key-change request can be taken back with **Withdraw request** until it is
  applied, by the administrator who requested it or any other. A withdrawn request cannot be
  applied. Before, an approved request stayed open until it expired an hour later.
- **Test write access** takes optional **Probe fields** for a table whose records need mandatory
  fields. Each field is checked against the table before the probe is written.
- The page shows each test's and check's last recorded result when it opens: when, by whom, and
  whether it passed.
- When an Organisation has no audit index, the pages say these actions are not recorded, and so
  does each action's result. Before, they ran unrecorded without a word.

### The change log records the server's writes to agents, skills and connections

- Every write Adjutant AI's server makes to LLM connections, agents, skills, tool assignments, the
  knowledge library, the authoring audit log, ML models and the licence is now in the change log:
  a connection saved in the connection wizard, an agent the AI writes for a user, the shipped seeds
  and content packs, and the upgrade steps that rewrite these rows. Each write is read back.
- Unattended runs written to the shared conversation history, the retention prune of their step
  payloads and the Observability pack's custom tools are logged too. A run written to an Org's own
  history collection (`per_org_history`) is not.
- These events say where the change came from (`source`: `ui`, `llm_tool`, `seed`, `migration` or
  `system`). For agents, skills, tool assignments, the knowledge library's rules and the authoring
  audit log they hold the row as it was (`before`) as well as the row as it is. A connection's
  header values and a licence key are never in these events.
- An edit saved on an Admin screen (the connection editor, Agents, Skills, Tools, Knowledge) is logged
  too, with who made it: the screens save through Adjutant AI's server.
- When a connection the wizard or the connection editor saves still holds a credential in a URL it
  did not change, the save goes through and the field is named, so it can be moved to the
  credential field.
- While a restore is running, a save on an Admin screen is refused and nothing is written: save
  again when the restore has finished.
- The governance events in the Org audit index also cover the Admin screens' edits, a registered
  ML model, the licence (who activated or removed it; the licence key is never in the event) and
  Change Forensics source connections. A credential typed into a URL field named `endpoint`, or
  into a source's maps, is replaced by `[redacted]` there, as in a connection's URL fields.
- Four new capabilities say who may change LLM connections (`adjutant_edit_connections`), agents and
  skills (`adjutant_edit_agents`), tools (`adjutant_edit_tools`) and the knowledge library
  (`adjutant_edit_knowledge`). admin and sc_admin hold all four, and so does a role named
  splunk_admin. The setup wizard sets up a shared connection for a holder of
  `adjutant_edit_connections`; a personal connection still needs none. On a licence without user
  authentication (Splunk Free), which lists no capabilities, the admin role can still edit. The
  Admin screens show the edit, save and delete controls only to a holder of the capability they
  need. When a save is answered by another version of Adjutant AI than the page was loaded from,
  the page asks to be reloaded.
- The risk-scoring weight sets are in the change log, with their old and new weights. A restore is
  one change-log event per collection (`op=restore`, with the backup and the row counts).
- A change saved without going through Adjutant AI's server (from a page opened before the upgrade,
  or a direct KV Store write) is found within 5 minutes and logged as `op=unlogged_update`, without
  who made it; a system message counts them. The first check after the upgrade only records the current rows.
- Shipped agents and skills are added, brought up to date and retired by the server, when Splunk
  starts and then every 5 minutes, instead of when an administrator opens the app. Each of these
  writes is in the change log (`source=seed`); an agent or skill an administrator changed is still
  never overwritten.

### Records deleted outside Adjutant are held until you decide

- A record a reconciliation integration published to ServiceNow, and that someone deleted there, is
  now held. Before, it was created again as soon as its source data changed, as a new record without
  its relationships, and a changed relationship was sent to the deleted record (Table API) or
  refused (IRE).
- A held record is not sent, not retired, and its relationships wait. It is listed under **Deleted
  outside Adjutant** on the integration's page, and in the preview, with who deleted it and when.
- An administrator chooses **Re-create** (the next live run creates it again and sends its
  relationships again) or **Forget** (it is never sent again; this cannot be undone in this
  version). Each decision is recorded in the audit log first.
- Only a deletion the check is certain of is held. A record that may have changed class, or a check
  that could not read everything, is reported only.
- `[recon] on_deleted_outside = report` keeps the earlier behaviour.

### Build and run integrations as flows

- **Unattended → Flows** brings back the Integration Editor, and a flow you draw there now runs.
  Set each node's settings in the editor, save, and activate: a scheduled flow then runs on its
  schedule, and **Run now** runs it straight away.
- **Run draft** is a dry run of the version you are editing: it reads and maps, shows its steps, and
  writes nothing.
- The canvas shows how the last run went on every node.
- A flow with an MCP trigger can be started by another AI agent over MCP, with the new
  `adjutantai_list_flows` and `adjutantai_start_flow` tools. Only administrators can use them.
- A flow write held for approval can be approved and sent like an integration's: one preview for the
  whole run, then **Send approved payload** writes exactly what you approved to every destination.
  A send is refused when another version of the flow was activated in the meantime.
- Activating, deactivating and running a flow are recorded in your organisation's audit log first;
  when that is enforced and the event cannot be written, nothing changes.
- In this version a flow reads from ServiceNow, a Splunk lookup or a Splunk index, and writes
  through a mapping, or runs a reconciliation contract. Lookups and indexes are read as the business
  unit's service account when there is one, and only indexes that account can search are read.

### Two more ServiceNow write routes for reconciliation

- A reconciliation contract can now write with **`all_ire`** (CIs and their relationships through
  ServiceNow's identification engine) or **`tables_only`** (through the Table API, without it), as
  well as `hybrid`. Before, only `hybrid` could be saved.
- **`tables_only` runs attended only.** Unattended runs are refused for a contract with a
  `tables_only` view, at the request, at the approval and at every scheduled run; a person
  publishes each run. A run that loses ServiceNow's answer to an insert cannot adopt the record
  it created; the manual cleanup is in the reconciliation guide.
- A ServiceNow mapping still writes through the identification engine only (`all_ire`).

### Agent Observability export

- **Agent Observability export (off by default).** An administrator can send a trace of every
  finished agent question, including failed and refused ones, and background run to Splunk
  Observability Cloud or an OpenTelemetry Collector, from the new Agent Observability tab
  (Professional and higher). This release sends metadata only: agent, model and tool names, timings,
  statuses and token counts, never prompts, answers, SPL or results. A destination that is down or
  misconfigured never stops a question and delays it by at most 200 milliseconds.

### Change Forensics

- A change collector records every Splunk configuration, app and deployment change on every host,
  with where it came from, whether and when it took effect, and when it was first used. Secret
  values are kept only as fingerprints.
- The agent template *Change Forensics: what changed before it broke* and the **Change Forensics**
  Console tab rank the changes that most probably caused a problem with a deterministic scorer; a
  change counts only with a scope match, and each run writes one result bundle, once.
- A Change Forensics run reports its verdict as "not applicable": it answers what changed, not a
  security question. Such runs are left out of the Outcome Ledger's figures (time to verdict and
  failed runs included) and the Automation Outcomes verdict chart, so they no longer count as
  investigations that could not decide.
- Change Forensics needs the Splunk Platform edition (Enterprise or higher), Splunk Enterprise 9.4
  or newer, and an index you create (`adjutant_platform`). The ledger's sourcetypes count against the Splunk
  licence.
- Without the Splunk Platform edition the change collector collects nothing, quietly: administrators see a
  message about it only where the edition was licensed before and has lapsed. When the edition is back, the
  collector reads back the changes Splunk still holds from that period, and the coverage record names the
  period; anything older than Splunk keeps is named as not collected.
- The agent template *Change Forensics: what changed before it broke* is ready to use (operational). On upgrade,
  an installed copy you have not changed moves to operational and keeps your own settings; a copy you changed
  keeps its state.

### Long-prompt prices

- Some models charge more for a request whose prompt is longer than a set size, for example Claude
  Haiku 5.5 above 100K tokens and gpt-6-luna above 272K. Costs now use that higher price for each
  model call whose own prompt is longer. The other calls in the same request keep the normal price.
  Model pickers and the Models tab show such a model's price as "from $x".
- Refreshing prices now also updates the long-prompt prices, and removes one the list no longer
  gives. The shipped prices include the long-prompt prices of 10 models, for each provider that sells them.
- A price you set yourself with Set price on the Models tab applies at every prompt length. The
  list's long-prompt prices are not used for that model.
- An install that refreshed its prices after 3 November 2026 keeps those prices after the upgrade,
  and gets the long-prompt prices at its next refresh.

### Splunk 10.6, unattended runs on every provider, and current models

- **Splunk Enterprise 10.6 is supported.** Adjutant AI is supported on Splunk Enterprise 9.4.x to
  10.6.x. Splunk 10.6's KV store writes small stored records, which can include
  conversation history and settings, to the `_internal` index: limit search access to
  `_internal` to administrators.
- **Unattended agents run on OpenAI and Azure connections.** Alert-triggered runs, scheduled
  agents and agents started over MCP sent every connection a request in Claude's format, so a run
  on an OpenAI or Azure OpenAI connection always failed, and an OpenAI fallback could never take
  over from Claude. Each connection now gets a request in its own provider's format: Claude
  (Anthropic, and Bedrock through a gateway), OpenAI, Azure OpenAI, Groq, OpenRouter, Ollama and
  other OpenAI-compatible servers. Failover works across providers. A run's cost is priced per
  model call at the rates of the connection that answered, with cached prompt tokens charged once.

- **Editing a Simple XML dashboard the agent built now changes that dashboard:** an edit to a Simple
  XML dashboard whose panels share one search used to be refused; it is now made to the same
  dashboard. A Dashboard Studio dashboard cannot be revised this way; the agent offers to rebuild it.
  When an edit is refused, the agent says the original dashboard is unchanged.
- **Text with a NUL character is saved.** Splunk 10.6's KV Store refuses a NUL character in stored
  text, so a question, an answer or a search result containing one could not be saved, and the chat
  history save failed. Such a character is now stored as the replacement character (�), on every
  Splunk version.
- **The tuning summary's coverage on Splunk 10.6.** Coverage (dispositioned runs over unattended runs)
  was empty on Splunk 10.6. It is shown again.
- **Only the model's own mapping decisions expire.** Memory retention removed aged mapping decisions
  whoever had made them. A decision made by a person is now kept. In stateless mode, a decision a
  person made before 2.8.0 carries no record of who made it in the state store, so it can still
  expire there.
- **Stateless mode waits longer for KV Store.** At boot, KV Store is now given up to 300 seconds to
  start (`kv_ready_timeout_seconds` in `[stateless]`), instead of a fixed 120. On Splunk 10.6 it took
  more than two minutes, and a status read while it was starting is no longer kept.
- **Reconciliation (Preview): keys work on Splunk 10.6.** An entity key built from several fields was
  joined with a NUL character, which Splunk 10.6 cannot store. It is now joined with an invisible
  separator character. Keys stored by earlier versions are read in the new form, so entities keep their
  identity. A key field whose value contains a NUL character is refused with its own reason.
- **Fraud tools work without a ServiceNow connection.** In an Org with no ServiceNow connection the
  fraud analysis tools were hidden, and a call to one was sent to ServiceNow; they are now offered and
  run whenever the licence allows them.
- **The licence key is no longer written to a KV Store row or to an index.** The licence row in
  KV Store kept a copy of the full licence key, which nothing read; Splunk 10.6 logs small KV Store
  rows to `_internal`. On upgrade the copy is removed, but only once the key stored in Splunk's
  credential store is confirmed to be the same one. Separately, when the licence was within 30 days
  of expiry, the licence monitor wrote an event every 6 hours that held the **full licence key, the
  customer name and the environment GUID**, into `index=main` (`sourcetype=itmip_llm_license`,
  `source=itmip_llm_license_monitor`), or into the index set for the licence monitor's input in
  `inputs.conf` if you changed it. That event now carries only the tier and expiry fields the expiry
  alert uses.
  **Cleanup.** To find the old events, search over All time:
  `` `ai_assistant_license_index` source=itmip_llm_license_monitor key=* `` (the macro must point at
  the index the events went to). To remove them from search results, run the same search followed by
  `| delete`. Running it needs the built-in `can_delete` role, which no user has by default,
  including admin; assign it for the cleanup and remove it afterwards. `| delete` makes the events unsearchable, but it does not
  free disk space; they are removed when the index ages them out.
- **A typed password or token in a URL, header or template is refused when you save.** A user name
  and password in a URL, a credential as a URL parameter, a typed value in a credential header such
  as `Authorization`, and text that looks like a key or token are refused, naming the field, when
  saving an MCP server, a custom tool or a ServiceNow connection, and when saving in the LLM
  connection editor. Put the
  credential in the connection's credential field instead. Configurations saved earlier keep
  working.
- **MCP server registrations are no longer readable by the power role directly.** The KV Store
  collection that holds them is now readable by administrators only. Nothing in the app read it
  directly; the MCP pages and tools work as before for every role.
- **Extra HTTP header values of an LLM connection are kept in Splunk's credential store.** They
  were stored with the connection in KV Store, which Splunk 10.6 logs to `_internal` for small
  records. The connection now keeps only the header names. On upgrade, the values are moved within
  five minutes: each one is stored and read back before it is removed from the connection, and a
  connection waiting to be moved answers "being moved" instead of calling without its headers. In
  stateless mode with `secrets_write = operator`, the app cannot store them itself: connections keep
  working with their old values, and a system message lists the credentials to create. In the
  connection editor a stored header shows its name only; leave the value empty to keep it.
  Downgrading to 2.7.6 after the move loses the header values; enter them again there.
- **The KV Store change log no longer copies conversations.** The change log
  (`sourcetype=itmip:kvstore:change`, in `index=itmip_changes` unless you named another index under
  `[indexes] changes_index`) recorded the rows it tracked in full. For conversation history that was
  the whole turn: the question, the answer, the tool output and event text the tools returned. Now
  the change log keeps the row only for administrator settings; for conversation history,
  custom tools, MCP servers and knowledge connectors (updates only) it records who changed which
  row, how and when. Events already written stay as they are. Restrict read access
  to the change-log index to the people who audit the app. To remove the old copies, search over All
  time (use your index name):
  `index=itmip_changes sourcetype=itmip:kvstore:change collection IN (itmip_user_history, itmip_ai_knowledge_entries, itmip_llm_mltk_models, itmip_llm_license, itmip_llm_custom_tools, itmip_llm_configs, itmip_mcp_servers, itmip_knowledge_connectors) | spath output=old_before path=before | spath output=old_after path=after | where isnotnull(old_before) OR isnotnull(old_after)`,
  then run the same search followed by `| delete`. That needs the built-in `can_delete` role, which
  no user has by default, including admin; assign it for the cleanup and remove it afterwards. `| delete` makes the events unsearchable; they leave the disk when the index
  ages them out.
- **A question gets an answer, not a new object.** When you ask about your data ("how many failed logins per user?"), the agent runs the search and answers. It creates nothing, and offers once to save the search as a saved search, an alert or a dashboard. It builds a saved search, alert, report or dashboard only when you ask for one, or accept that offer. A request that names one ("can you show me a dashboard of …") still builds it.
- **A filter that starts at All offers All.** When a dashboard's dropdown or multiselect starts at All but its listed choices had no All among them, the list now starts with All. You can always return to every value after choosing one.
- **A dashboard's help text matches what it does.** When the agent writes a how-to-read panel that describes the dashboard wrongly, the dashboard is not published, and the agent rewrites the panel. Examples: "click again to clear the filter" when a click only sets it; "click to filter" when no click filters; "applies to all panels" when a panel does not follow the filter. A filter set by a click is cleared with the reset row under the panel, or through its input.
- **The answer is checked against what the tools did.** The agent rewrites an answer that misstates which panels share a search, how a dashboard's filter is cleared, an object's sharing, or whether an open page updates by itself. It also rewrites one that leaves out an object the request created.
- **Tool calls: a saved search's step shows its validation.** The step shows the search that validated it, not the sizing search that ran after it.
- **The answer is checked against what the tools returned, and what cannot be confirmed is shown.** Before you see an answer, Adjutant checks some of its claims against the tools' results. If a claim does not match, the agent gets one chance to correct it. 2.8.0 adds checks for four kinds of claim:
  - A saved search, alert or dashboard is said to work or to fire only when its check showed that. Describing the condition it fires on is always fine.
  - A filter is said to apply to every panel only when every panel uses it.
  - A host name, address or e-mail must come from a tool's result or from your request.
  - A dashboard's panel count, and a count of events, rows or saved objects of a named index, sourcetype or object, must match the result it describes.

  After that one retry, a link, name, address or figure that still could not be confirmed is listed under the answer as "Adjutant could not confirm this …". The answer text itself is never edited. Not every number is checked: only counts that can be tied to one result, about one in ten of the figures in an answer.
- **A question from the agent ends its turn.** When the agent asks you something, it waits for your answer before it runs anything else.
- **Two more agents revise the dashboard they built.** Build / improve an alert and AI Toolkit – Smart outlier detection (single metric) now change a dashboard they compiled with revise, as the dashboard agents do. A copy of either template that you edited keeps its own tool list: add splunk_revise_dashboard to it to get the same.
- **A filter can apply to one tab or some panels.** When you ask for a filter on one tab, or on named panels, the dashboard applies it only there, and the answer names the panels it filters.
- **Agents your licence includes are no longer shown as locked.** When the Console was opened before a
  licence was activated, or under a lower licence, agents that need a higher licence could stay locked
  after it was activated. A template's lock now follows the current licence each time it is loaded,
  and the upgrade removes the stale locks from the stored agents.
- **The shipped models are the current ones.** The catalogue, the defaults and the connection checks
  now use each provider's current models: Claude Sonnet 5.5 (the default), Opus 5.5, Haiku 5.5 and
  Fable 5.1; GPT-6 Luna, Terra, Sol and Astra; Gemini 3.8 Flash and 3.5 Flash-Lite; GPT-OSS on
  Groq; the Claude 5.5 models on Bedrock; GPT-6 on Azure; Gemma 4, Ministral 3, Qwen 3.8 and Llama 4
  on Ollama. Older models stay listed and priced for
  the connections that use them; retired ones are hidden. The connection check for Anthropic used
  a model Anthropic retired in February 2026 (Claude Haiku 3.5) and failed with "not found"; it now
  uses Claude Haiku 5.5.
- **A connection can follow a model family.** A connection on Anthropic, OpenAI or Gemini can name
  a family and then uses the newest version the catalogue holds and prices. In the connection editor
  and the Console the families come first, shown as "Claude Sonnet (latest) — currently
  claude-sonnet-5-5"; the versions follow under "Older versions", a model the provider still serves
  but no longer ships as current marked "(legacy)" and a deprecated one with "(retires <date>)". A
  retired model is not offered. Pick a version to pin it. On upgrade, a connection on a model of a
  family moves to that family's newest version (for example Claude Sonnet 4.6 to 5.5, a dated
  version such as claude-haiku-4-5-20251001 to Claude Haiku 5.5, gpt-4.1-mini and gpt-4o-mini to GPT
  Luna, gpt-4o and gpt-4.1 to GPT Sol); one system message lists each connection, the old and new
  model and the new price. A new connection starts on its provider's family. The connection made
  from a v0.1 key now follows Claude Sonnet.
- **A connection on a retired model is switched.** When a provider retires a connection's model,
  Adjutant AI moves it to the model's family or to the replacement the provider names, once that
  model is priced, and says so in a system message. Azure deployments are never switched: you are
  told to update the deployment in Azure. A connection that cannot be switched is named in its own
  message. In the Console, a turn started on a model that has since been retired uses the
  connection's current model, and one line under the answer says so; an administrator cannot save
  a retired model in the connection editor.
- **GPT-6 models are sent the right token-limit parameter.** Like GPT-5, they refuse `max_tokens`;
  they are now sent `max_completion_tokens` from the first call.
- **Dashboard agents work on Claude 5 models.** Claude 5 models, and Claude Opus 4.7 and later,
  refuse a `temperature` setting, and the agents that build dashboards set one, so each failed on
  its first call after a connection moved to a Claude 5 model. They are now sent no temperature, on
  the Anthropic and the Bedrock connections and through an OpenAI-compatible gateway such as
  OpenRouter. If another model refuses it, the call is repeated once without it.
- **Asks work on gpt-6-luna.** GPT-6 models refuse the agents' tools while they reason, and every
  request to them failed on its first call. A request with tools now asks them not to reason
  (`reasoning_effort: none`). If another model or an Azure deployment gives the same refusal, the call
  is repeated once that way.
- **Cached prompts on OpenAI, Azure OpenAI, OpenRouter and Gemini are costed correctly.** These
  providers count the cached part of a prompt inside its input tokens. Adjutant AI charged those
  tokens at the input price and again at the cache-read price, so the cost shown for a run that
  reused a cached prompt was too high. Cached tokens are now charged once, at the cache-read price,
  and the input token count shown for these providers is the uncached input, as it already was for
  Anthropic. Costs already recorded in History and Tokens & Costs are not recalculated.

### Dashboards, answer checks and MCP registration

- **An automatic model switch updates the connection's last-changed time.** A connection that
  Adjutant AI moved to another model kept its old last-changed time; it now shows the time of the
  move.
- **A dashboard on which every panel is empty is checked before it is published.** When the agent
  builds or revises a dashboard with its dashboard compiler and the render check sees every data
  panel come back empty over its time range, the dashboard is not published until the agent has
  looked at the data it filters on (for example, whether a field it filters on is in that data). It
  then fixes the filter or publishes the dashboard, and its answer must say that every panel is
  still empty and what the check found; the dashboard itself does not carry that note. A panel the
  check could not judge does not count as empty, and dashboards the agent writes directly as
  Simple XML are not checked this way.
- **Time words in a request set the time range.** "Today" is since midnight, "this week" since
  Monday, "yesterday", "last week" and "last month" are whole periods, and "the last 24 hours" counts
  back from now. A dashboard built for such a request uses that range. A saved search or alert uses
  it when it sets a time range of its own; one that sets none keeps Splunk's default, and the agent
  is told which range the request named. When the agent deliberately uses another range, it is told
  to say why in its answer; the answer is not checked for that reason. The agent can set a chart's
  interval when a request asks "per hour" or "per day"; the request's words are not checked against
  it. Ranges such as "today" are worked out in the time zone of whoever runs the search: the viewer
  for a dashboard, and the owner for a scheduled search. A search shared to its app keeps its owner;
  only a search owned by nobody (for example one shared to all apps) uses the search head's time
  zone.
- **A chart shows at most 10 values of a split.** A bar, column, line, area or pie chart split by one
  field (for example errors by component) draws 10 values, 5 on a pie. For a count or a sum these
  are the largest, and the rest are added up as OTHER. A time chart of an average shows the average
  of the rest's events as OTHER; of another aggregation, such as a maximum, it shows the rest
  together as OTHER. A category chart of another aggregation, or of several aggregations, leaves
  the rest out. Ask for every value by the split
  field's own name ("every component" for a split by component) to have them all drawn. Never
  capped: a search that sets its own limit, ends in `head`, `top` or `rare`, or has a stage after its
  last transforming command other than `sort`, `eval`, `fields`, `rename`, `fillnull` or `table`; a
  split by two fields; other chart types, such as a scatter chart; a
  panel whose search the compiler builds from one of its own patterns; and a split time chart that
  becomes the shared base search of several panels. Tables are not affected.
- **A filter on a field the data does not have is named.** When a dashboard panel comes back empty,
  Adjutant AI checks whether each field its search filters on is in that data (the most recent
  10,000 events of the panel's range; for a range that ends now, of its last 24 hours at most) and
  says which field is missing and
  which fields the data does have. A saved search or alert that filters on such a field is refused
  before it is saved, with the same finding; the agent can still save it when it gives a reason, for
  example a field that only appears during an incident.
- **Build a Dashboard Studio dashboard is no longer in preview.** Every Ask user can choose it; in
  2.7.6 only administrators saw it. On upgrade the shipped agent template becomes ready
  when an administrator next opens the app. One an administrator has changed keeps its own status,
  and copies made from it are not touched.
- **Switching agents no longer carries your answers over.** An agent's question form you have not
  filled in is replaced when you pick another agent. When you have typed your own text in **Your
  request**, Adjutant AI asks first: use the new agent's form, keep your text, or cancel the switch.
  Before, the first agent's answers could be sent with the second agent's instructions. Switching
  the LLM, which ends the conversation, now also resets **Your request** to the selected agent's
  form (or empties it).
- **The run status tool is enabled in Splunk MCP Server 2.1.0.** Splunk MCP Server 2.1.0 does not
  enable a tool whose description is too similar to one of its own, and it found
  `adjutantai_get_agent_status` too similar to its alert-action status tool, so the tool was
  registered but left disabled. The descriptions of the start, status and results tools are
  reworded, and the status tool is enabled at a following registration (within 10 minutes after
  the upgrade: the first round after a restart can skip).
- **The MCP registration logs what actually happened, and names each tool it enables.** Right
  after Splunk restarted, Splunk MCP Server 2.1 could refuse to enable Adjutant AI's tools, and the
  registration still logged `registered`. Each enable now names the tool, and the logged action
  says what happened: `registered`, `partial` (some tools failed) or `failed`; each failure is
  listed (`index=_internal sourcetype=itmip_llm_mcp_register`).
- **Two answer checks no longer send a correct answer back for rewriting.** A table's rank column
  (`#`, `No.`, `Rank`) is its position, not a count, so "| 1 | splunkd | 26,805 |" is no longer read
  as "1 event for splunkd". And a saved search or alert whose name has a word such as `_internal`
  counts as named when the answer names it, in bold or as a link.
- **The MCP Example health check asks for a verdict the result contract takes.** It asked for
  healthy, degraded or inconclusive, and the contract takes none of the first two, so a run either
  picked another value, or recorded one the contract does not take. It now asks for benign
  (healthy), suspicious (degraded) or inconclusive.
- **A run with no LLM connection says what to set for where it came from.** It always named the
  alert action's llm_config_id, also for a run started through MCP, which has none. An alert run
  still names the alert action, a scheduled run its job or integration, a REST run the request,
  and a run started through MCP or another path that uses only the default names the
  `[agent_runner] default_llm_config_id` setting.
- **A zoom on a chart built with tstats zooms to the clicked bucket.** In Simple XML a click on a
  chart of `tstats … by _time span=1h` (or `bin _time span=` with `stats`) set a time range of one
  millisecond, because such a search does not say how wide its buckets are. The compiler now adds
  the bucket width to the panel's search, so the click zooms to that hour. A chart over `_time` with
  no fixed span (tstats' automatic span) cannot zoom in Simple XML and is refused by name; use
  timechart or a span. Dashboard Studio zooms by dragging across a range and is not affected.
- **The render check of a Simple XML dashboard no longer reports a single value that is still
  loading.** A tile draws a preview while its search runs, and the check could read that preview
  as the tile's value, after which Adjutant AI told you
  a correct tile was wrong. The check now waits for the tile's search to finish (for a panel on a
  shared search, the shared search) within its time limit. A tile still running after that is
  reported as "the search was still running when the check read it; its value is not final", with
  no number, and is not compared with its data.
- **A link in an answer is checked by its host as well as its address.** Adjutant AI's tools return
  links as paths on your Splunk instance. An answer that puts an invented host in front of such a
  path (`http://splunk/…`, `https://localhost/…`) is still refused and rewritten. A link to the same
  path on the address you opened Splunk Web with is now accepted. A path no tool returned is refused
  on every host.
- **A dashboard can show two time windows again.** A request such as "the total over the last 30 days,
  and the count in the last 5 minutes" was refused every time, because the dashboard has one default
  range and the check held it to the request's last time phrase. Now the default may be any range the
  request names, and a panel can keep its own range in its search (`earliest=… latest=…`). A range no
  time phrase in the request names is still refused; a named range no panel uses is a note in the
  result, not a refusal. The dashboard's title and description may name the default range and any
  panel's own range, and "the last 30 days" also covers a range that starts at midnight 30 days ago
  (`-30d@d`). A dashboard was refused for saying the range it had.
- **"Not published" now says which dashboard.** When the compile's attempts for one name were used up,
  its message said nothing had been published, even when a dashboard under another name had been
  published in the same conversation. It now names the dashboard that was not published, and says
  the others are not affected. An answer that says nothing was published while something was gets one
  rewrite.
- **A "Sharing:" line in an answer is checked.** An answer that summed up a new private dashboard with
  "Sharing: app-wide." was not caught, because the line has no verb and does not name the dashboard.
  Such a line is now read as a statement about the object it is listed under.

### Security fixes

- The SPL review no longer passes a macro's text to the model as Adjutant's own words. When the review
  expands a macro, which any user who may edit that macro wrote, the parts of its findings that quote the
  search (where each finding is, the suggested fix, and the findings table for a dashboard) reach the
  model marked as untrusted data, so an instruction written into a macro is read as data. A search you
  type yourself, with no macro, reads as before.
- The ITSI root cause analysis view and the fraud readiness view no longer place what is typed into, or
  linked to, their text boxes directly into their searches. The run fingerprint from an e-mailed link and
  the index pattern are now quoted and escaped, so a crafted link cannot add its own search commands, and
  the fingerprint shown on the page is escaped too.
- A configuration package can no longer carry a credential. A package with a password, secret or key
  in any of its files (also a commented-out one, or a value shaped like a known key or token) is refused,
  naming the file, line and setting, never the value. Field extraction patterns that mention passwords
  stay allowed.
- A run started over REST (`POST /services/itmip_llm/agent/run`) can no longer pretend to come from
  another source. The run counts as a REST run unless the request names an alert source (an Enterprise
  Security notable, an ITSI episode or a native alert); any other source is refused. Before, a caller could name an internal
  source and so choose a different path or time budget for the run.
- A search the assistant writes can no longer read Splunk's credential store. Run as an
  administrator, `| rest .../storage/passwords` returns the stored secrets themselves, including
  Adjutant's own AI and connector keys, and the assistant's search can be steered by the data it
  reads. Such a search is now refused in the Console and in unattended runs, in every form
  (`storage/passwords` under any app or user, `authentication/users`, `conf-passwords`, encoded or
  inside another search). Other `rest` searches in the Console are unchanged. The agent template "AI
  Toolkit – Score against an AWS SageMaker endpoint" no longer builds a credential check panel on that
  search; its dashboard now says where to look when the endpoint's credentials fail.
- Passwords, secrets, keys and access tokens are now removed from what a tool returns before the
  assistant reads it, in the Console and in unattended runs, and so never reach the AI provider,
  the conversation history or the audit log. This covers fields named for a credential (such as
  `clear_password`, `client_secret`, `api_key` or `hec_token`), `password=` and `"password": "..."`
  pairs inside events, and values shaped like a known key or token. The assistant is told how many
  were removed ("[redacted: 2 credential fields]"). Token counts such as `tokens_in` are not
  affected.
- Searches the assistant writes are checked more strictly before they run. In a question in the
  Console, a search may no longer use `mcollect`, `meventcollect` or `dump`, which write metrics,
  events and files (unattended runs already refused them). In an unattended run, where searches run
  with the administrator's rights, a search the assistant writes may no longer use `savedsearch` or
  `loadjob` (they run another search's text unchecked), `dbxquery` or `dbxoutput` (they can change an
  external database) or `deletemodel`. Adjutant's own searches are not affected.
- Azure OpenAI endpoint discovery now sends a connection's stored key or token only to the
  connection's saved host, never follows a redirect, and is for those who may edit AI connections
  only. Before, a user allowed to use an Azure connection could have its stored credential sent to a
  host they named.
- Only someone who may edit AI connections, or the owner of a personal connection, can record,
  reset or start a connection check. Before, any user could do it for any connection by calling it
  personal, and so change the status badge others see.
- Sharing a trained AI Toolkit model with every app now works only on your own model, unless you
  are a Splunk administrator. Before, any user could make another user's private model global.
- A connection's key and header values now reach the browser only for people who may edit AI
  connections. Everyone else's calls to a connection set to call from the browser now go through the
  Splunk server, which must be able to reach the provider; if it cannot, the message says so and
  what to ask your administrator. Before, every user allowed to use such a connection received its
  key in the browser.
- The list of models available in the Console no longer names, to everyone, the AI connections
  that use each model. Only people who may edit AI connections see those names; before, every user
  saw the connections of every Organisation and Business Unit.
- Calls through the Splunk server now always use the stored connection's provider to decide how its
  key is sent, and a disabled connection is no longer called. Before, the request could choose the
  provider, and so the way the stored key was sent to the connection's host.
- An integration can no longer write one of Adjutant AI's own KV Store collections, such as the LLM
  connections, agents or skills. Before, a destination allowlist with a pattern (`itmip_*`), or a
  record that names its own destination, could reach them and overwrite them without a change-log
  event. Each record is checked, and the others in the batch still land. The collections the shipped
  network-policy and Observability mappings write into stay allowed. Collection names that begin
  with `itmip_` are reserved for Adjutant AI: an integration that wrote into a collection of your own
  with such a name is now refused, so give that collection another name and allow it instead.
- The store of integration writes waiting for approval is checked to be closed to administrators
  before it is read or written. An install whose permissions for it were changed by hand, which
  overrides the shipped ones, could otherwise keep the pending payloads readable by other roles.
- Every credential Adjutant AI stores (LLM connection keys and headers, MCP server headers and
  tokens, the licence, network device and Observability credentials) is now readable by
  administrators only. Before, only Splunk's `list_storage_passwords` capability kept other roles
  from reading them. Connection keys and headers, MCP server headers, the licence, the scheduled-job
  signing key and network device credentials stored before the upgrade are restricted once, at the
  next start; the others when they are next saved. An entry you created yourself, such as one your
  customer authorisation hook reads, is left as it is. A save whose credential cannot be restricted is reported as failed (the value stays stored),
  and administrators get a message.
- The key that signs the Unattended tab's scheduled agent jobs is now readable by administrators
  only. Before, only Splunk's `list_storage_passwords` capability kept other roles from reading it,
  and a role given that capability could sign a scheduled job of its own. If the key's access
  cannot be restricted, scheduled jobs are not run or signed, and administrators get a message
  saying so.
- A support bundle now holds only the request you report, not other requests from the same browser
  tab.
- A support bundle no longer carries text a tool returned in two more places: the search advisor's
  and the training check's notes, and the validation messages of objects the assistant saved. They are
  now recorded as decisions and counts.
- When the optional diagnostic capture is switched on, its one-hour limit is now enforced: an expired
  capture is deleted and never handed out.
- Reconciliation actions are now recorded in the audit log: reconcile, export, the write-access and
  relationship-type checks, previews and live runs, promotions, key changes and held-run decisions.
  Each is recorded before it changes anything; when the Org enforces audit logging and the record
  cannot be written, the action is refused and nothing changes.
- When an Org's audit settings cannot be read, Adjutant now treats the Org as enforcing audit
  logging, everywhere: a Console question, an unattended run, a reconciliation or workspace action is
  refused with "The audit settings could not be read, so this was not run. Nothing was changed. Try
  again in a moment." Before, it fell back to running unaudited. The one exception is the support
  bundle: it can still be downloaded, so a broken installation can be diagnosed. Its audit record
  is still attempted, and Adjutant logs a warning when it cannot be written.
- The governance audit record of a change to a custom tool, an MCP server or an LLM connection now
  also redacts a token typed into a field that should hold a secret reference (a field ending in
  `_ref`, or one about a credential), as `[redacted]`. A reference such as `splunk://…` or
  `awssm://…` is kept as it is.
- In the support bundle from the Help tab, a setting meant for a secret reference keeps a real
  reference (`splunk://…`, `awssm://…`) visible, so support can see which secret it points at, and
  any other value typed into it is removed.
- A question's concurrent-run slot can now be released or kept alive only by the user who started
  the question. Before, any signed-in user who knew the question's run id could do so. An
  administrator still clears a stuck slot by deleting its row from `itmip_concurrency_slots`.
- **Scheduled jobs run only when the Unattended tab manages them.** A scheduled job or scheduled
  integration now runs only when the Unattended tab created it and signed its settings. A saved
  search that carries Adjutant AI's scheduled-job action but was set up another way, or copied into
  another app, is not run. It
  is recorded as a refused run, and a Splunk message names it. The same holds for a follow-on, a
  send of an approved payload, and **Run now**. Only administrators can add the scheduled-job action
  to a saved search.
- **A scheduled job's actions are never wider than its agent allows.** The actions a scheduled job
  may take are limited to the tools its agent template allows; for an integration, to the actions
  its contract names.
- **An input source uses only its own Organisation's credentials.** A network-policy input source
  can no longer name a credential that belongs to another Organisation's source, or one stored for
  another purpose. Saving one cannot replace another Organisation's source.
- Text that does not come from Adjutant AI itself reaches the model fenced and labelled as untrusted
  data, so an instruction written into it is read as data: in unattended runs every tool result
  whose origin is not the app (ServiceNow results included), and in the Console the results of MCP
  tools, custom tools, ServiceNow and knowledge entries, error text included.

### Changed

- **An integration's failed count is records, not errors.** A landing's receipt counted the
  errors the destination reported, so one rejected batch of 60 records counted as 1 failed. It now
  counts the records not written, and a new receipt says so (`rows_failed_unit: rows`). Receipts
  from earlier versions keep their error count and have no `rows_failed_unit`; the Integration
  Ledger and CMDB Quality show those apart, as `errors_before_2_8_0`, and never add the two.
- **The overview of agents and built-in tools lists the agents by use case.** Each use case says
  what its agents are for and what they need (other apps, licence capabilities, connections), then
  gives each agent's status, what it does, its key tools and all its tags. A tag index follows. The
  page keeps its address.
- **Domain Workspace model edits made before 2.7.0 now go to the default Organisation's
  administrators.** On an installation with two or more Organisations, 2.7.0 held these edits and
  showed them to nobody. Now each one is copied to the default Organisation (DFLT), where only its
  administrators see it, until an administrator moves it to an Organisation or shows it to all of
  DFLT. An edit DFLT has made itself is kept, and the earlier one stays held. Edits held by 2.7.0
  are copied once, on the first read after the upgrade. Nothing is deleted. See the Administrator
  manual, Domain Workspace model edits after upgrading.
- **`llm_derive` is no longer a mapping operation**: derived fields come from rules.
  No mapping step consults a model. A mapping saved with an `llm_derive` step keeps working and writes
  exactly what it wrote before, its fallback value and `<field>_source` "fallback": the step is read as
  a `derive` with no rule, the fallback as `else` and the new `source: "fallback"`. Once, at the first
  start after the upgrade, the draft and operational versions of such a mapping are rewritten that
  way, with their clearance for unattended runs kept; earlier versions stay as they are. Each rewrite
  is in the Org's audit index (when one is set) and the app log. The mapping then shows a warning:
  *"transform N (field) was an AI-derived field; it now always writes its fallback value ..."*, and,
  when earlier AI decisions were stored for that field, *"N earlier AI decisions for this field no
  longer apply: the fallback value is written."* A new mapping with `llm_derive` is refused when it is
  saved. The editor has no `llm_derive` card and no **llm: cache_only → toggle** button.
  Mapping rows are not in the change log; this rewrite is recorded in the audit index and the app
  log instead.
- When the instance runs in stateless mode, an agent started over MCP waits until the instance is
  ready, like scheduled runs.
- A past question exported as OpenTelemetry is now one trace: the agent is the root span and every
  model round and tool call is its child, with trace and span ids that stay the same each time you
  export it. A model round that failed over shows one span per attempt. The IDs tab of a question
  opened from History shows the same trace id.
- An unattended run that is retried, because its first attempt stopped responding, no longer
  repeats work the first attempt already did. The first attempt stops writing as soon as the run
  is handed on; a retried landing replaces its receipt instead of adding a second one; and the
  evidence events of both attempts carry the same id for the same fact. On a search head cluster,
  exactly one member starts unattended runs, also while members join, leave or pause.
- A ServiceNow incident that an unattended run creates is now refused, not created, when
  Adjutant AI cannot first check whether an earlier attempt of the same run already created it.
  The run says the check failed and nothing was created, and the next attempt checks again.
- A Splunk search made by an unattended run is now given the time the run has left. Splunk stops
  reading events at that point, and the agent gets the rows found so far, marked "partial (the run's
  time ran out)". Before, Splunk went on running the search after the run had stopped waiting for
  it. Such a search can now also run for as long as the run has left, where before it failed after
  Splunk's connection timeout (30 seconds by default). Known issue: a search with heavy final
  processing, such as counting a great many distinct values, can go on past that point while Splunk
  finishes it. The agent then gets no partial rows; the watchdog stops the run, as the next entry
  describes.
- An unattended run whose call is still not answered 30 seconds after the run's time ran out is now
  stopped, and retried like any run that ran out of time. Before, such a run kept its place in the
  queue until the call returned by itself, however long that took. If the same call does not answer
  on the retry either, the run is not tried again. The run's queue record and its history entry name
  the kind of call that did not answer. The wait and the watchdog are set in
  `[agent_runner]` (`watchdog_grace_seconds`, `watchdog_enabled`).
- A run the watchdog stopped and that is not retried keeps "watchdog" as its end state in its run
  status and in Agent Observability. Before, the queue's sweep changed it to "timed out". The
  run's schedule is now freed at once, so the schedule's next run starts on time. Before, the
  schedule's next runs were skipped as overlapping for up to 15 minutes
  (`singleflight_stale_seconds`).
- A flow's read of a Splunk lookup or index is now given the time the run has left, as an agent's
  search is. A read that is cut short counts as incomplete, so the flow stops before it writes
  anything. Before, the read could take 5 minutes whatever time the run had left. Known issue: as
  with an agent's search, a read with heavy final processing can go on past the run's time; the
  watchdog then stops the run, and nothing is written. A flow's ServiceNow read now also uses the timeout and retry count set in `[agent_runner]`, and each
  attempt ends when the run's time runs out.
- An unattended run with less than 25 seconds left makes no further call to the AI model. It ends as
  timed out: "the run's time ran out before the next model attempt". Before, it kept calling with as
  little as 1 second per attempt, every attempt failed, and the run was put back in the queue as if
  the AI model were unavailable.
- A run started through the REST endpoint `itmip_llm/agent/run` now uses `runner_max_attempts` from
  `[agent_runner]`. Before, it was always tried at most twice, whatever was set there.
- Unattended runs now use the ServiceNow read timeout and retry count set in `[agent_runner]`
  (`servicenow_read_timeout`, `servicenow_max_retries`), as questions asked in the app already did.
  Before, unattended runs always used 20 seconds and 2 retries, whatever was set there.
- A Console question no longer counts against your concurrent-run limit while it waits for you: an
  approval dialog or a question card releases its slot, and the question takes it back after your
  answer. If no slot is free within two minutes of your answer, the question ends, your answer is
  kept, and you ask again to continue. A question that works for longer than 10 minutes now keeps
  counting for its whole length.
- A change to the risk-scoring weights (a tuning suggestion approved or reverted) is mirrored to the
  governance index only on an edition that includes the governance change-log mirror
  (`governance_logging`, Enterprise and higher), like every other change. Before, it was mirrored on
  every edition. It is still in the change log on every edition.

### Smaller fixes

- The LLM health dashboard shows **Suspended concurrency slots (released while waiting for a
  person)**, with their age, beside the slots running now. A request waiting for your answer holds
  such a slot until you answer, or for at most 24 hours after its tab was closed.
- A dashboard built with the Dashboard Studio builder is written in the theme of its session (dark
  or light). It was always written light.
- A comment in a search (between three backticks) is no longer read as part of it. An index named in a
  comment was counted as a source the search reads, and a commented search was marked as having
  references that could not be resolved. This affected the sources shown for ITSI root cause analysis
  and the Domain Workspace.
- An integration that writes to an index through a spool file (`index_spool`) wrote a header line
  that Splunk indexed as an event of its own, and wrote its records as CSV lines, from which Splunk
  takes no fields for this source type. Each record is now one JSON line with its fields, the same as
  on the other index destinations. A spool to an index that does not exist, or to a metric index, is
  now refused with the reason; before, the file was written anyway and its events could not land
  in that index.
- The mapping lint warns about a transform key its op does not read, for example `"case": "lower"` on
  `normalize`, which ran as if it were not there. It also warns about a `normalize` with no `ops`, or
  with a step other than `trim`, `lower` or `upper`. The warnings do not stop a save or a promotion.
  The mapping editor no longer flags a `default` that fills a field the source does not have; the
  server always accepted it.
- **"Per day" and "per hour" are checked on every chart and saved search.** A grain written only in a
  search (`span=1d`), with nothing else saying it, was not checked, so "per day for today" could be
  published as a chart with a single bar. A chart whose grain gives one point, or more than a chart
  draws, over its range is refused in the same words as before; a grain the request does not name
  is refused while the named one would fit; a missing one is a note. A saved search or alert is held
  to the same rule, with `time_reason` to keep a different grain on purpose.
- **An answer that mentions a time picker the dashboard does not have is caught.** An answer that
  said a tile "follows the dashboard's time picker" about a dashboard with a fixed range is
  rewritten once; an answer that says there is no time picker is never questioned.
- When Splunk's MCP Server does not take one of Adjutant AI's tools (a description too similar
  to another enabled tool's, or an enable or removal that failed), the **Published to MCP** card on
  the **Agent modes** tab says which tool and why. Before, it was written only to `_internal`.
- An LLM connection that Adjutant AI moved to another model says so on its row in **Settings**
  ("Switched from … to … on …, because the provider retired it") until an administrator dismisses
  it. Before, only a Splunk system message said so, and Splunk clears those when it restarts.
- The audit check no longer reports a false 'audit event not found' error for entries that were
  written correctly but indexed late.
- A scheduled integration created with an older version could not write anything: its permitted actions
  were empty, and each run ended without saying why. Integrations now take their permitted actions
  from their contract every time they run, and a run that is not allowed to write says so on the run
  and in a system message.
- A reconciliation that had not published for more than 7 days could never publish again. It can now
  resume: for every table it writes, pass a new write-access check, then make a new preview after
  those checks and publish it. The resume is recorded in the audit log. A run refused by these
  checks now says, per table, why.

### Cancel search stops the whole step

- **Cancel search** stops every search the step is running, not only the newest one, and no further
  search of that step starts. Before, a step that ran two searches at once (two counts it compares,
  the two sides of an equivalence check, the dashboard context's reads) kept the other one running,
  and its later checks still started.
- A check you cancelled is reported as not checked, never as a result: a cancelled comparison
  keeps the original search, an equivalence check gives no verdict, and a cancelled render check
  leaves its finding as it was. A cancelled validation is no longer read as a proof of 0 rows.
- A saved search, alert or Simple XML dashboard whose validation you cancelled is still saved, and
  the answer says it was saved without validation because you stopped the check. It is not opened
  to check it. Before, a Simple XML dashboard's stopped panel checks were counted as validated.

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

- **The check itself changes nothing.** Corrected in 2.8.0: the check does not change the run's
  verdict. What happens to a record deleted outside Adjutant is described under 2.8.0, *Records
  deleted outside Adjutant are held until you decide*.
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
- **A record deleted outside Adjutant comes back when its source changes, without its
  relationships (since 2.7.0).** A live run that has a change for such a record creates it
  again in ServiceNow, as a new record. Its relationships are not sent again while they are
  unchanged, so the new record does not get them. A relationship that changes before the
  record comes back is sent with the deleted record's id when it is written through the
  Table API, and is refused when it is written through IRE. To keep a record deleted, remove
  it from its source too.

---

*When a published fix resolves a tracked GitHub issue, it is summarised here with
its issue number — for example: "Fixed: a dashboard panel could display raw HTML
markup as text instead of formatting it (#123)."*
