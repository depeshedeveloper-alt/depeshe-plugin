---
name: depeshe-agent
description: Create a Depeshe agent from scratch, configure its draft, test it, read the result and ask to publish it, using the agent tools.
argument-hint: <what the agent should do>
disable-model-invocation: true
---

Follow the general rules in the `depeshe` skill (`skills/depeshe/SKILL.md`): connection, FORBIDDEN, proposals.
The person's goal:

$ARGUMENTS

Each step is one tool call. Take every id from an earlier result; never guess one. A result with a
`confirmUrl` and its waiting message (in the space's language) changed nothing yet:
give the person that link exactly as the tool returned it and say where the approval happens.

1. **Create.** If the goal names one of the person's existing agents, find it with `list_agents` and open it
   with `agent_get`. Otherwise create a new one with `agent_create`, giving it the name the person chose (a name is required). It is a private draft of the person, with
   neutral starter settings, and nothing runs until it is published. It starts with no tools: before the first test, add the CRM read tools the goal needs with `agent_update_draft` (field `tools`). Keep the `agentId` and the `versionId`.
2. **Configure the draft** with `agent_update_draft`. Pass the `agentId`, the latest `versionId` as
   `expectedVersionId`, and only the sections that change.
   - Saved at once: instructions, prompt template, name, description and domain, models, and a tool list
     without a tool that goes outside the platform. The result has a new `versionId`: pass it with the next edit.
     A stale one is refused; open the agent again with `agent_get` and retry on the latest version.
   - Becomes a request: write rights, budget, whose records the agent sees, adding a tool that goes outside, or
     widening which agents this agent may call (the `callableAgents` argument: a mode of none, selected or all visible, plus `agentIds`).
     These change what the agent may do or spend, so a person with the right confirms them in the dashboard.
     Nothing of that edit is saved until then, not even the other sections in the same call.
   - `callableAgents` sets only WHICH agents this agent may call. Taking agents out of the list, or `none`, is saved
     at once; adding an agent, the all-visible mode, or a mix of both becomes a request. An agent the person cannot see or
     that is not in this workspace is refused (`CALLABLE_AGENT_NOT_AVAILABLE`). `agent_get` shows the list as
     `callableAgents` — `mode`, the agents the person sees, and `hiddenCount` for the rest. Switching the
     tool that lets an agent call others on is not possible here.
   - **Scripts** (up to five named scripts per version): pass `scripts` as the WHOLE list, each item `{name, description, code}`
     (all three required); `[]` removes them all, and an absent `scripts` leaves the stored list unchanged. A name is
     lowercase letters, digits and underscores, starting with a letter, up to 40 characters; `description` is 1 to 500
     characters, not blank. Check each script with `agent_script_test` first. Saving a changed list is a request: the
     result answers a `confirmUrl`, and nothing is saved until a person with the right to manage agents confirms it in
     the dashboard. Refusals carry a code: `AGENT_SCRIPTS_TOO_MANY` (a sixth script), `AGENT_SCRIPT_NAME_INVALID`,
     `AGENT_SCRIPT_NAME_DUPLICATE`, `AGENT_SCRIPT_DESCRIPTION_INVALID`, `AGENT_SCRIPT_CODE_BLANK`, `AGENT_SCRIPT_CODE_TOO_LARGE`; without the right to manage agents the save is `FORBIDDEN`.
     During its run the agent calls a script by name and passes only an input.
   - Hooks are set with `agent_update_draft` (field `hooks`); a hook is a request the person confirms (see "Hook kinds" below).
   - Lead-category bounds are set with `agent_update_draft` (field `categoryThresholds`: `{hot, warm, cold}`, each 0…100 with hot > warm > cold; `null` removes the agent's own bounds and the platform defaults apply).
   - Free text in Results is switched with `agent_update_draft` (field `freeTextInResults`: `false` hides the free-text answer of an agent without a result form from the Results list, its counts and the unread filter only — the result is still stored, the run and its text stay readable to whoever may open them, and search, read_agent_results, entity analysis, links and file delivery are not filtered; `null` returns the default — shown).
   - Scoring is also set with `agent_update_draft` and saved at once: `criteria` and `weights` (each the whole list; `null` removes it), `stageScoring` (the whole section; its computation script stays and is edited only in the dashboard), `qualityTrend` (the nightly quality snapshot), and in `models` the `autorunModel`, `escalation` and `escalationEffort` keys.
   - **Other sensitive sections** of `agent_update_draft`: `classification`, `privacy`, `memory`, `skills`, `cascade`, `batchApi`, `skipUnchangedRecord`, `personalKnowledge`, `toolSettings`, `sourceSettings` (each entry `{…, key, number}`; `number: null` removes that setting), `guards`, `surfaces`. Any difference from the stored value is a request a person confirms in the dashboard; sending the stored value is not a change. Read the stored sections with `agent_get` before you send them. `classification` must be sent WHOLE: an optional key left out is removed or reset to its default (only `taxonomyId`, `cases`, `fields`, `reviewUnverifiedQuotes` and a rule's `createCase` keep their stored value). `privacy` clears a `maskPii` or `rawTextRetentionDays` left out; `memory` is replaced whole; in `guards` a guard left out is kept and `null` removes it. `classification` and `privacy` need the right to manage agents. When such a change would make the agent write into records by itself or make its passes cost more, the tool refuses it (`AGENT_DRAFT_CONSENT_IN_DASHBOARD`): the person switches it on in the dashboard, and the other changes are sent separately.
   - **Triggers** (what starts a run: a schedule, an event, a batch, an after-sync) are set with `agent_update_draft` (field `triggers`, the WHOLE list: a trigger left out is removed, `enabled: false` switches one off). Any change to the list is a request: a person confirms it in the dashboard, and the draft stays unchanged until then. For a trigger of kind event, first list the events the agent can start on with `agent_event_catalog` (pass the agent, and optionally the locale `uk` or `en`). Each event gives the key the trigger takes, its title and description, the integration it needs (when it needs one), the fields its conditions may name (`conditionFields`, each with `name`, `type` and `title`; a condition's `field` is one of the `name` values) and, for an integration event, the settings it takes (`configSchema`, which go in the trigger's `config.providerConfig`). A trigger of kind event takes config like `{"eventTypes":["<key>"],"principalMode":"service","conditions":[{"field":"<name>","op":"<operator>","value":"<value>"}]}`; the operators and the limit on conditions are in that tool's description. A trigger of kind schedule takes config `{"cron":"<5 fields>","timezone":"<IANA zone, e.g. Europe/Kyiv>","principalMode":"perUser" or "service"}`; a missing or invalid timezone or mode is refused. Without an agent it lists every event of the workspace. Read the current trigger list with `agent_get` before you change it.
   - **Check a script on an example** with `agent_script_test`: the `agentId`, the script text as `code`, and an
     example `input` (any JSON, optional). Nothing has to be saved first. It needs the right to manage agents and it
     is paid like a script run (no model is used), so run it once per question, not in a loop. It answers
     `{ok: true, output, cpuMs, wallMs}` or `{ok: false, errorCode, errorMessage}` with a closed error code (the
     script raised an error, ran out of time, got too large an input, or the workspace balance is used up). The
     script cannot use tools there. The workspace has a daily limit of these checks (200 by default, set by the
     platform administrator); when it is spent the call is refused with the code `AGENT_SCRIPT_PREVIEW_DAILY_LIMIT` and a
     text that gives the limit and the reset time (00:00 UTC) — say so and stop, do not retry. Publishing a version
     that carries scripts also needs the right to manage agents; without it the request is `FORBIDDEN`.
3. **Test** with `agent_test_run`: the `agentId` and one trigger (a manual message is the simplest). The test
   runs on the latest draft. It answers a `runId` as soon as the run starts and goes on by itself.
   - Every test uses one of the workspace's daily test runs. When none are left it is refused with the reason
     and the reset time; say so and stop. Do not retry in a loop.
   - Send your own `clientRequestId` (a new uuid per test) and send the same one again if you retry that test
     after a lost answer: the retry then answers the run already started instead of a second paid one.
   - A draft with a tool that goes outside answers a `confirmUrl` on its first test instead. After a person
     confirms, tests of that same draft run directly. Any change to the draft or to its connections asks again. Give the person that link, wait for their confirmation, and do not start another test while it is pending.
4. **Read the result** with `agent_run_get` and the `runId`. A run that has only started is not finished:
   say so and read it again later. Right after the start it may even answer not found for a short while; read
   it again later and do not tell the person the run does not exist. `agent_runs_list` lists the agent's runs, newest first, one page at a time.
   Both show only what the person may see on the dashboard. A refused run with no result gives the cause in a sentence after its status line (the model's refusal, with its quote when one was kept; the write policy; or a scope that was not resolved); pass it on as it is.
   When the earlier result this one is compared with has some rows that changed, the answer also has a «what changed» part: the previous agent version and its time, and those rows — in the markdown text, and as `changes` inside `result` in the structured copy. It is the same comparison the result page shows; when the part is absent, there was nothing to compare or nothing changed, so do not make one up.
5. **Publish** with `agent_publish` only when the person asks for it. It always answers a `confirmUrl`: a
   person with the right sees the full change in the dashboard and confirms it. The agent is live only after
   that. Do not say it is live before `agent_get` shows the new published version. Editing the draft after `agent_publish` voids that pending request: ask for publish again once the edit is done.
6. **Run on a record** with `agent_run_on_record`: a published agent, a lead, deal or call the person can see
   (its kind and id from an earlier result), run as the person. It is a paid run. It counts against the
   workspace budget and a daily limit of runs from an assistant per person; at the limit it is refused with the
   reason. It answers a `runId`: read the result with `agent_run_get`. A record the person cannot see is not
   found.

**Run lists.** `agent_run_results_list` lists the runs of the space, newest first, with its status, verdict, version, whether it is unread and its summary; by default only the live, scheduled and index-cold runs (`runModes` names the modes to keep, from the closed list). A run with no saved collection is included too. `mine` keeps only the runs of agents you own. `agent_run_skips_list` and `agent_run_deferrals_list` take an `agentId` and list, respectively, the runs the platform did not start and the runs it put aside for a later try because a budget or limit refused them. `agent_run_origins_list` takes no argument and answers the origin values the `origin` filter of `agent_runs_list` accepts; a golden replay origin (`golden:<id>`) also exists, but it is not listed, because its id is not enumerable. `agent_golden_list` takes an `agentId` and lists the goldens of that agent (the saved examples it is checked against), oldest first, with each golden's source run, expectations, latest check and trigger; it needs the right to read the agent, the agent must be reachable to you, and an archived agent stays readable. The origins list and the skip and deferral lists need the right to manage agents. All of them are paged where the tool takes a page.

**Quality of the runs.** `agent_quality_report` gives the run-quality numbers of the workspace's agents, or of one
agent (`agentId`), optionally in a `from` / `to` window: per agent version and model, the runs, the runs that could
not be judged, and each error class with its flagged count and rate. `agent_quality_examples` lists the runs behind
one error class of one agent (`agentId`, `errorClass`, optionally `agentVersionId`, `from` / `to`), one page at a
time (`page`, `pageSize` up to 100, `orderBy`: `CAPTURED_AT_DESC`, `CAPTURED_AT_ASC`, `FINDINGS_DESC` or
`FINDINGS_ASC`): for each, the run's id and snapshot id, its version, the model, the time and the number of findings
of that class. Only numbers and ids, never a record or an answer. Both need the right to manage agents. The report
reads the newest saved runs of the window only; when it answers `truncated: true`, say that older runs are not
counted. An archived agent is not found.

**Results list.** `agent_results_list` lists the saved results of the agents, newest first unless `orderBy` says
otherwise, one page at a time. Each row carries the result id, the agent, the run with its status and verdict, the
document verdict, the conclusion, the linked record, the classification and the delivery state of each destination.
The answer also gives `totalCount`, `page` and `pageSize`, and `counts` under the same filters: the total, the items,
the unread ones, and the number per collection and per document verdict. Every argument is optional and they
combine: `agentId`, `runId` and `projectId` (take them from earlier results); `runModes` (a list of `live`,
`live:index-cold`, `scheduled`, `test`, `chat-agent-thread`); `collectionName` and `label` (text); `verdict` (`ok`,
`refused`, `empty`, `invalid`, `integration`, `budget`, `failed`, `unverified`, `pending`); `outcome` (`labeled`,
"out_of_taxonomy"); `decision` (`accept`, "needs_human", `clarify`, "no_action"); `documentVerdict` (`good`, `mixed`,
`concerning`); `fieldStatus` (`FILLED`, `NOT_MENTIONED`, `OUT_OF_LIST`, `NEEDS_REVIEW`, `UNVERIFIED`); `unreadOnly`
(true for the unread results only); `from` and `to` (ISO-8601 date and time); `page` (from 1); `pageSize` (1 to 100,
20 when none is asked); and `orderBy`: `CREATED_AT_DESC`, `CREATED_AT_ASC`, `AGENT_ASC`, `AGENT_DESC`, `VERDICT_ASC`,
`VERDICT_DESC`, `LABEL_ASC` or `LABEL_DESC`. An unknown value is refused with the reason, never answered with an empty
list. Only results the person may see in the dashboard are returned and counted. It needs the right to read agents.
Reading marks nothing as read. An agent the person cannot see is not found.

**Compare two versions.** `agent_quality_comparison` shows the quality numbers of two versions of one agent
(`agentId`, `beforeVersionId`, `afterVersionId`, optionally a `from` / `to` window) on the same replayed runs:
for each version the runs and the error classes with their rates and label counts. Only numbers, never a record
or an answer. It needs the right to manage agents. Zero paired sources means the two versions have not been
replayed on the same runs yet; say so instead of reading a trend into it.

**Replay a version on past runs (paid).** `agent_quality_replay_request` asks to run one version of an agent
(`agentId`, `versionId`) on saved runs of the same agent (`snapshotIds`), so the two versions can then be compared.
Each replay is a test run and costs money, so it is only a request: the limits are checked now, and a refusal comes
back under its name (`DAILY_LIMIT`, `BUDGET`, `OVER_CEILING`, `REPLAYS_FORBIDDEN`, `TOO_MANY_SNAPSHOTS`,
`UNSUPPORTED`, `NOT_FOUND` …) with nothing written. Otherwise it answers a `confirmUrl` with `paid: true`: tell the
person it is paid, that the request in the dashboard's inbox shows the number of runs and the cost estimate, and that
the replays start only when they confirm it there, where everything is checked again. It needs the right to manage agents.

**Discard the draft.** `agent_discard_draft` drops the unpublished changes of an agent that has a published version: pass the
`agentId` and the draft's latest `versionId` as `expectedVersionId`. It is saved at once, with no confirmation link. Afterwards
the draft is the live version, and the next `agent_update_draft` starts from the live config. Use it only when the person asks
to drop their unpublished changes. Refusals carry a code: `AGENT_DRAFT_DISCARD_NOT_PUBLISHED` (the agent was never published),
`AGENT_DRAFT_NOTHING_TO_DISCARD` (the draft already equals the live version), `AGENT_CONFIG_CONFLICT` (the draft changed since
you read it: open the agent again with `agent_get` and decide again).

**Stop, archive, delete.** `agent_stop`, `agent_archive` and `agent_delete` change nothing by themselves: each
answers a `confirmUrl` for the dashboard. An agent with runs cannot be deleted; offer to archive it instead.
Resuming a stopped agent and restoring an archived one are done only in the dashboard; there is no tool for them.

**Delete a golden.** `agent_golden_delete` takes a `goldenId` from `agent_golden_list` and deletes nothing by itself: it returns a confirmation link that a person with the right to manage agents confirms in the dashboard. Deleting a golden also deletes the results of every check of it and cannot be undone, so say that before asking. If a new check result arrives or the agent is archived before the confirmation, the request expires and you ask again.

**Submit an agent to the public catalog.** `agent_catalog_submit` takes an `agentId` and submits nothing by itself: it returns a confirmation link that a person with the right to manage agents confirms in the dashboard. A confirmed submission sends the active (published) version to platform review and, once approved, other spaces can see it, so say that before asking. If the published version, the name or the archive state changes before the confirmation, the request expires and you ask again.

**Change who sees an agent.** `agent_level_publish` takes an `agentId`, a `level` (`project` with a `projectId`, or `space`) and changes nothing by itself. The answer's `confirmer` says who decides in the dashboard: the person themself when they could publish it there, and the answer has a confirmation link to give them; otherwise another person with the right, and the answer has no link, only words that the request is waiting in their approvals — pass those words on. Say who will see the agent and its results before asking. If the audience, the published version or the archive state changes before the confirmation, the request expires and you ask again.

**Publish an agent as a template of your space.** `agent_template_publish` takes an `agentId` and publishes nothing by itself: it returns a confirmation link that a person with the right to manage agents confirms in the dashboard. It takes the active (published) version; an existing template of this agent gets a new version. It is not the public catalog. If the published version, the name or the template changes before the confirmation, the request expires and you ask again.

**Marketplace templates.** `agent_template_list` lists the marketplace templates the person sees on the dashboard: each card has its name, a short description and whether the person can install it. Pass a search text to narrow the list; a next-page cursor is given when there is more. To install one, use `agent_template_install` with the template id from that list; the result is always an unpublished draft of the person, and the person still publishes it themselves. A CATALOG publication card has no template id: it is not added over MCP, the person adds it from the dashboard marketplace page. A card marked `installOnlyFromDashboard` gives the agent an autonomous write, which an install over MCP does not confirm: the person installs it from the dashboard marketplace page.

**Agent memory.** `agent_memory_list` lists the memory rows of the workspace's agents (filter by agent, kind,
status, text), one page at a time; `agent_memory_stats` counts them, for the whole workspace or one agent.
`agent_memory_status_change_request` asks to approve or reject one draft row of an agent's own memory (`action: approve | reject`,
the row's `id`). It changes nothing by itself: it opens a request in the dashboard's inbox, and the status changes only when the
person confirms it there, as with `agent_memory_delete_request`. The person's token needs the right to manage agent memory; a row
of another workspace is NOT_FOUND. A knowledge row (a page or finding of a person) is not decided here: it is refused and stays
for the dashboard's approval inbox.

**Hooks and their journal.** An agent version may hold hooks of four kinds (see "Hook kinds" below). A run-end hook does one of two things after a
run ends (`event: run_end`, `moment: after`): `script` runs a script of the agent (`scriptName`), `notify` sends a short
letter to chosen users of the space (`userIds`, 1 to 10; the letter names the agent, the run's status and links the run,
and never carries the result), for the run statuses the hook names (COMPLETED when none is
named), and can be switched off (`enabled: false`). `agent_get` returns the agent's hooks as they are stored.

**Setting hooks through `agent_update_draft`** (field `hooks`, the WHOLE list, up to ten; `[]` removes them all; an absent
`hooks` leaves the stored list unchanged). Each item is `{hookId, event, moment, description?, tools?, onError?, statuses?, enabled?, action}`, where `action`
is `{kind: "script", scriptName}` or `{kind: "notify", userIds}` (notify only on a run-end hook). `description` is an optional human note on why the hook exists, up to 500 characters; it is shown to people only and never changes how the hook runs. The rule is the same as for scripts:

- **Removing** a hook (a list that only drops hooks, or `[]`) is saved at once as a new draft version.
- **Adding** a hook, or **changing** one (its event, moment, tools, onError, statuses, enabled flag or action), is a request: the answer
  carries `proposedActionId` and `confirmUrl`, nothing is saved, and the person confirms it in the dashboard. A
  `hooks` list that both removes one hook and adds or changes another is a request as a whole, never a partial write.
- The request needs the right to manage agents; without it the request is `FORBIDDEN`. Hook shape errors are refused
  by the schema before anything is written. A `script` hook names a script of the draft; a `notify` hook names recipients
  of the person's own space, and the confirming person's space judges them.
- Pass `hookId` once per hook and keep it stable: the confirmation compares hooks by `hookId`.
  Do not put a hook's script code or a recipient's address into a message to the person; a preview shows only the
  hook's id, statuses, action kind, script name and the number of recipients.
  The journal of firings is read with `agent_hook_executions_list` (`agentId`, optional `first` and `after`, newest first,
  a page at a time; to read on, pass the `id` of the last row as `after`), and in the dashboard (`agentHookExecutions`). A row says which
  run and which hook, what kind of action, whether it ran (`mode: EXECUTED`) or only would have run (`mode: WOULD_FIRE`, a
  test or observation run), its `state`, a closed `reasonCode` when there is one, and its duration. A notify hook has its own row and one row per
  recipient (`recipientUserId`). Reason codes you may meet: `BALANCE_EXHAUSTED` (the space balance stopped the script),
  `SCRIPT_NOT_FOUND`, `SCRIPT_FAILED`, `RECIPIENT_UNAVAILABLE` (not an active member), `RECIPIENT_CANNOT_SEE_AGENT` (that
  user may not see the agent, so no letter went), `NOTIFY_SEND_FAILED`, `TRANSPORT_NOT_CONFIGURED` (no real mail transport). A person without the
  right to read the agent's runs gets the same `AGENT_NOT_FOUND` as for an agent they cannot see. Say what the journal
  shows; do not read a row as proof that the script's own work succeeded.

**Hook kinds.** `event` + `moment` must be one of these four pairs; any other pair is refused (`AGENT_HOOK_EVENT_MOMENT_INVALID`):

- `event: run_end`, `moment: after` — the hooks above (`statuses`, `script` or `notify`).
- `event: run_start`, `moment: before` — runs a script before the run starts. The script gets the request text. It may **stop** the run
  (with a reason; the run ends as refused by policy, with no model use) or **change the request text**. It
  cannot do anything else. Only a `script` action.
- `event: tool_call`, `moment: before` — runs a script before the agent uses one of the tools the hook lists (`tools`, 1 to 20 different
  names; required). The script may **stop** the tool use (with a reason, which the agent sees) or **change** some of its
  input fields. Only these fields can be changed, and only these: the search text (`query`) of the six search tools
  (deals, leads, contacts, accounts, calls, employees); the title and description of `propose_create_case`; the title
  and rationale of `propose_save_agent_action`. Any other field the script returns is dropped. A custom-integration
  or connector tool can only be stopped, never changed. Only a `script` action.
- `event: tool_call`, `moment: after` — runs a script after the tool answered. It only **watches**: it sees the input and the result
  and changes nothing, and the result goes on to the agent as it was. It can be set only on a tool a script may call
  (otherwise `AGENT_HOOK_AFTER_TOOL_NOT_SCRIPT_CALLABLE`). Only a `script` action.

Fields by kind: `tools` only on a tool-use hook (`AGENT_HOOK_TOOLS_REQUIRED`, `AGENT_HOOK_TOOLS_INVALID`,
`AGENT_HOOK_TOOLS_NOT_ALLOWED`); `statuses` only on a run-end hook (`AGENT_HOOK_STATUSES_NOT_ALLOWED`); `onError` only on
run-start and tool-use hooks (`AGENT_HOOK_ON_ERROR_NOT_ALLOWED` on a run-end hook); a notify action only on run-end
(`AGENT_HOOK_ACTION_NOT_ALLOWED`).

`onError` is the "skip on error" switch: `stop` (the default) means that when the hook itself fails (error, timeout,
unusable answer) the run or the tool use is stopped; `skip` means the failed hook is ignored and the run goes on.

Good to know, and to tell the person:

- A hook script has **5 seconds**. A slower hook counts as failed.
- A hook script counts in the run's script count and cost ceiling, like any script of the agent, and is paid like one.
  When the ceiling is reached the hook fails, and `onError` decides.
- A hook gives the agent **no new rights**: it cannot add a tool, turn on writes, change a record id, an assignee, a
  recipient or another space's data, and what it changes goes through the same checks as the agent's own tool use.
- On an agent with an active version, saving any added or changed hook goes through a confirmation link in the dashboard
  (as above). Removing hooks is saved at once.
- The journal rows (`agent_hook_executions_list`) also carry `event`, `moment`, `toolName` (null for a run-start or
  run-end row), `decision` (`CONTINUED`, `STOPPED` or `MODIFIED` for a before hook) and `callKey` (one id shared by the
  before and after rows of one tool use). The reason text of a stop is not in the journal: it is in the run's trace.

Finish with what the person can do next: the draft is private, and every request above waits in the dashboard's
list of requests for approval.

An agent's script can call a connected service that is marked "allowed for scripts" (see the integrations skill):
reads happen at once, writes become proposals that a person confirms in the dashboard.
