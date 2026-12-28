---
name: depeshe-start
description: Walk a new person through Depeshe step by step - connect the MCP server and sign in, understand why a tool may be missing (connection profile and role limit), connect a service, store a key, build an agent with the builder, test and publish it through a confirmation link, then read the result. Use when the person is new to Depeshe, asks how to start, or is stuck on one step of the path.
---

# Depeshe: the path for a new person

Depeshe is a CRM assistant for one company. The tools act as the signed-in person and show only what that
person may see. Reply in the person's language; these instructions are in English. The general rules (login,
FORBIDDEN, proposals) are in the `depeshe` skill; services and keys are covered in `depeshe-integrations`.

Go through the steps in order and start from the first one that is not done. Do not jump ahead to building
an agent while the connection or a needed service is still missing.

## 1. Connect and sign in

- The first tool call starts the sign-in with a consent page: in Claude Code the terminal asks first, in other
  clients the browser opens. That is the normal path: wait for the person to finish it, then retry the call.
  Never ask for a token or a password.
- Once consent is given, the tools in the person's list are the ones their connection and role allow.
- At the start of every task, call `context_recall` once with the person's prompt, before you answer or call another tool.
- Sign-in in the terminal: Claude Code asks "Sign in to plugin:depeshe:depeshe?". Press Enter, then choose «Дозволити» (Allow) in the browser. Claude Code may also ask for permission to call `context_recall`; allow it, and choose the option that does not ask again. To sign in again, run `/mcp`, then `plugin:depeshe:depeshe`, then `Re-authenticate`.

## 2. When a tool is missing from your list

Three things decide the list, and the narrowest one wins:

- The connection profile, chosen for this MCP connection.
  - Read-only: reads only. No writes and no management; reading the key list stays allowed.
  - Agents and integrations: reads, plus managing agents and integrations.
  - Full: everything the person's role allows.
- The role limit: the most the person's role may have on MCP. A tool needs both the connection profile and
  the role limit to allow it.
- Tools the person switched off on this connection.

If a write or a builder tool is missing, check the profile first. The person changes the connection profile
themselves in the Depeshe dashboard, up to their role limit. Only the role limit needs the administrator of
their Depeshe workspace. Neither can be changed from the chat, and no tool does it. If the person calls a
tool above their connection's level, the server answers with the level that is needed. Pass that answer on
as it is. Do not keep calling a tool that is not in your list.

## 3. Connect a service

Follow the `depeshe-integrations` skill: `integration_catalog` if the service is not clear, then
`integration_connect`, which returns the authorization link. The person opens that link in the browser and
finishes the sign-in there. Call `integration_status` once they say they are done, to read the connection
and its id. An agent can use a service only after the connection is given to it.

## 4. Store a key, when a service needs one

- `secrets_list` shows the keys that already exist: name, service, address and when each was stored. It never
  shows a value.
- `secret_request_create` returns a one-time link, valid for 15 minutes, to a page where the person types the
  key. The key never passes through the chat or the tools: give the link as the tool returned it.
- If the link expired or was already used, ask for a new one. Do not retry the old link.

## 5. Build an agent with the builder

Each step is one tool call. Over MCP there is no chat thread, so pass the thread id that `constructor_start`
returned to every later call.

1. `constructor_start` opens a builder session: blank, from a template, or on one of the person's own agents.
2. `constructor_create_draft` creates a private draft from the goal, in the person's words.
3. `constructor_commit_stage` saves one stage at a time: sources, tools, result or trigger. Nothing is
   published by this step. Repeat it for each stage.

## 6. Test and publish: a confirmation in the dashboard

4. `agent_test_run` tests the draft (its agent id and a trigger). It returns a run id at once; a draft with a
   tool that goes outside returns a `confirmUrl` the first time instead.
5. `agent_publish` asks to publish the draft. It always returns a `confirmUrl`.

A result with a `confirmUrl` carries its waiting message (in the space's language). Give
the person the `confirmUrl` exactly as the tool returned it and say where it leads: the test or the publish
happens only after they confirm there. Nothing has changed yet, so do not say the test
ran or that the agent is live until a tool result says so.

## 7. Read the result

- `read_agent_results`, if it is in your list: the latest result documents of agent runs the person can see,
  with the headline metric, the verdict and a short excerpt, newest first. Pass an agent id or a slot, not both.
- If `read_agent_results` is not in your list, use `search_tenant`. It searches the agents' saved result
  documents along with the team's other saved material.
- `get_agent_status` gives one agent: its status, active version, newest draft and last run. `list_agents`
  lists the company's agents.
- An empty result is an answer. Say that no result exists yet, and do not fill the gap from memory.

## Replies

Keep tool names out of the reply unless the person asks how the tools work. Use ids and names exactly as the
tool results give them, and never invent an id.
