---
name: depeshe-find
description: Find Depeshe agents, CRM records and saved team results.
argument-hint: <what to find>
disable-model-invocation: true
---

Follow the search rules in the `depeshe` skill (`skills/depeshe/SKILL.md`). The person is looking for:

$ARGUMENTS

1. Search what the team saved with `search_tenant`. It includes the agents' saved result documents, so use it
   for the latest results of an agent. Search the CRM with `semantic_search`.
2. If the search names a deal, lead, contact, account or call, look it up with the matching `search_*` tool:
   `search_deals`, `search_leads`, `search_contacts`, `search_accounts` or `search_calls`. For a deal or a lead
   from a result, get its context with `get_deal_context` or `get_lead_context`.
3. If the search is about a file, search the text of the person's files with `search_attachments`, and read a
   hit with `read_attachment`. To browse the files library itself, list the files the person may read with
   `attachment_list`, open one file's card (status, processing, summary) with `attachment_get`, and count files by
   status with `attachment_status_counts`. No tool gives a download link.
4. If the search is about agents, list them with `list_agents`, and read the status of a match with
   `get_agent_status`.

Report only what the tools returned, with the handles they gave. If nothing matched, say nothing was found
and stop; do not guess a result.
