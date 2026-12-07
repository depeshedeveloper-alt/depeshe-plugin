---
name: depeshe-integrations
description: Connect, check, share with an agent and disconnect the workspace's integrations (connected services) through the Depeshe integration tools. Use when the person wants to connect a service, see what is connected, let an agent use a connection, or remove one.
---

# Depeshe integrations

An integration is a service the workspace connects so that its agents can use it. The tools act as the
signed-in person, with that person's own rights. Reply in the person's language; these instructions are in
English. See the `depeshe` skill for the general rules (connection, FORBIDDEN, proposals).

## Which tool when

- `integration_catalog` lists the services that can be connected. Use it first when the person has not said
  which service they mean, and take the service name for the next call from its result. Never invent one.
- `integration_connect` starts connecting one service and returns an authorization link. Authorization
  happens in the browser, not in the chat: give the person the link as the tool returned it, ask them to open
  it and finish the sign-in there, and say that the connection stays pending until they do. Never ask for a
  password or a token, and never write a link yourself.
- `integration_status` lists the workspace's connections: service, state, whether the person made it, and
  which agents may use it. Call it after the person says they authorized (it refreshes a pending connection, so
  an authorized one shows as active), and before a grant or a disconnect,
  to take the connection id and the agent ids from the result.
- `integration_grant_agent` lets one agent use one connection. Pass the connection id and the agent id from
  earlier results.
- `integration_disconnect` removes one connection. Pass the connection id from `integration_status`.

## Level 2: the person confirms in the dashboard

`integration_grant_agent` and `integration_disconnect` do not change anything by themselves when the result is
a pending request (a request id and an expiry time). The person confirms or rejects it in the Depeshe
dashboard, in the list of requests waiting for approval. The result carries a `confirmUrl` and the message
"Waiting for a person to confirm this in the dashboard."; give the person that link exactly as the tool returned
it. Say exactly that: the request is waiting, nothing has changed yet, and where to approve it. Do not ask the person to confirm in the chat, and do not say a
connection was shared or removed until a tool result says so. One case is immediate: giving a connection of
the person's own to an agent that has no published version yet returns `granted: true` at once, when the person is the author of the connection or a workspace admin.

## Whose connection it is

Only the author of a connection, or an admin of the workspace, may give it to an agent or remove it. If a
tool answers that the person is not the author, tell them that the author or a workspace admin has to do it,
and offer to leave the request for them. If it answers FORBIDDEN, the person has no right to manage
connections: tell them to ask an admin of their workspace, and do not try another tool to get around it.

## A short path

1. `integration_catalog`, if the service is not clear.
2. `integration_connect`, then give the link and wait for the person to authorize in the browser.
3. `integration_status` to see that the connection is active and to read its id.
4. `integration_grant_agent` for each agent that should use it, then say where the request is approved.

An empty list from `integration_status` means nothing is connected yet; say so and offer to connect one.

## Keys

A key (an API key the workspace's services use) is never passed through the chat or the MCP tools, and the
person is never asked to type or paste it here. The tools only ask for a link to the key-entry page, which
the person opens and fills in themselves.

- `secrets_list` lists the workspace's keys: name, bound service and address, and when each was stored. It
  never shows a value.
- `secret_request_create` asks for a new key. It returns a one-time link to the entry page. Pass the key
  name, the service it is for and the full https address the key is used against.
- `secret_request_rotate` asks to replace the value of a key that already exists. It returns the one-time entry
  link at once, with no dashboard step before it. The entry page shows which key is overwritten and where it is
  bound; the person types the new value there, and that is their confirmation.
- `secret_revoke` removes a key. It is level 2: it returns a `confirmUrl`, and nothing is removed until the person
  confirms it on that page.

The link is one-time and lives 15 minutes. Give it to the person as the tool returned it, say that the key is
entered there and nowhere else, and say what happens when it expires: ask for a new link. Never try to read,
copy or reuse a value, and never write a link yourself.

If a key link expired, was already used or its page went out of date, tell the person to open a new one from
a new request; do not retry the same link.
