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
  password or a token, and never write a link yourself. It also takes the access level of the new connection
  (`accessLevel`: read only, read and write, or a custom set of the service's tools in `accessTools`), and with
  `connectionId` instead of a service it changes the access level of an active connection: a new connection with
  that level waits for the same browser sign-in, and the old one stays until then. With `connectionId` and
  `reconnect: true`, and nothing else, it reconnects a service that lost access (an expired, failed or revoked
  connection): the result is a NEW connection id with its own link, and the author, the access level and the
  agent grants carry over. An active or pending connection cannot be reconnected.
- `integration_status` lists the workspace's connections: service, state, whether the person made it, and
  which agents may use it. Call it after the person says they authorized (it refreshes a pending connection, so
  an authorized one shows as active), and before a grant or a disconnect,
  to take the connection id and the agent ids from the result.
- `integration_grant_agent` lets one agent use one connection. Pass the connection id and the agent id from
  earlier results.
- `integration_revoke_agent` takes one agent's access to one connection away; the connection stays. Pass both
  ids from earlier results.
- `integration_disconnect` removes one connection (pass `connectionId` from `integration_status`), or every
  connection of one integration (pass `integrationKey`, the service's `toolkit` from `integration_status`).
  Pass exactly one of the two. It is always a request.
- `integration_disconnect_crm` asks to disconnect a built-in CRM integration (pass `integrationType`): the
  stored CRM access is erased and synchronisation stops. It needs the right to manage integration credentials
  and is always a request. The person who asked is the one who confirms it.
- `integration_remove_own_key` asks to remove the space's own API key of one integration (pass `integrationKey`). It
  needs the right to manage integration credentials and is always a request. The person who asked confirms it.

## Level 2: the person confirms in the dashboard

`integration_grant_agent`, `integration_revoke_agent`, `integration_disconnect`, `integration_disconnect_crm` and `integration_remove_own_key` do not change anything by themselves when the result is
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
- `secret_check` checks one LLM key with the provider right now. Pass the key name as `secrets_list` shows it. It runs
  at once. A key that works loses the «out of credits» and «invalid» marks; a key the provider rejects gets the
  «invalid» mark. It does not read the balance, so a key with no credits can pass the check. The next real request
  marks it again.

The link is one-time and lives 15 minutes. Give it to the person as the tool returned it, say that the key is
entered there and nowhere else, and say what happens when it expires: ask for a new link. Never try to read,
copy or reuse a value, and never write a link yourself.

If a key link expired, was already used or its page went out of date, tell the person to open a new one from
a new request; do not retry the same link.

## Кастомна інтеграція

A custom integration is the workspace's own third-party service: a stable key-name, a display name, a full public
https address (no query, no fragment), an auth scheme (`BEARER`, or `CUSTOM_HEADER` with a header name), the allowed
methods, and at most one key from the vault bound to it. It is not in the catalog and has no connection.

- `custom_integrations_list` (level 1) lists them: id, key-name, name, address, auth, methods, and the name and
  fingerprint of the bound key. It never shows a value. Needs the right to manage integrations.
- `custom_integration_rename` (level 1) changes only the display name; the key stays bound.
- `custom_integration_create`, `custom_integration_update`, `custom_integration_bind_key` and
  `custom_integration_delete` are level 2: each returns a request (`proposedActionId`, with the text the person
  reads), and nothing changes until the person who asked confirms it in the dashboard. An unsafe address (plain
  http, an IP address, a local host, credentials or a query in the address) is refused at once with `URL_UNSAFE`.
- ANY change of address, auth scheme, header name or methods unbinds the key: after `custom_integration_update`
  the key has to be bound again. Say so before asking for the change.
- `custom_integration_delete` revokes the bound key in the same operation. Say so before asking.
- `custom_integration_bind_key` needs the right to manage integrations AND the right to manage keys. A person with
  only one of them is refused (`FORBIDDEN`), both when asking and when confirming. The key must already be bound,
  through its own binding, to this integration's key-name and exact address.

The key value is given only through the one-time key request (`secret_request_create` for a new key,
`secret_request_rotate` to replace one): the person types it on the entry page. Never ask for it in the chat, and
never pass it to any of these tools; a tool that receives an unknown argument refuses with `INVALID_ARGUMENTS`.
A request that changed under the person (the address or the key moved after it was made) is expired and applies
nothing: make the request again.

## Giving an agent a custom integration

A custom integration (above) is not reachable by an agent until someone gives it. A connected service (a connection)
is reached by an agent's scripts only when it is marked "allowed for scripts". Tools:

- `agent_service_grants_list` (level 1) lists what an agent has: the custom integrations given to it, and for each
  service whether it is marked for scripts and whether the standing permission is on.
- `custom_integration_agents_list` (level 1) takes `integrationId` and lists the agents of this workspace that have
  that custom integration: each agent's name and status, whether its scripts may use the service, and whether the
  standing permission is on. Archived agents are not listed. Use it to answer "which agents use this service?".
- `custom_integration_grant_agent` gives an agent a custom integration. For an agent that already has a published
  version it is level 2: it returns a request (`proposedActionId`) and nothing changes until the person confirms it
  in the dashboard. For an agent with no published version it is done at once.
- `custom_integration_revoke_agent` (level 1) takes it away at once.
- `agent_service_script_access_set` takes `serviceType` ("custom_integration" or `connection`), `serviceId`,
  `agentId` and `allowed`. This is the mark "allowed for scripts". Turning it on is level 2 for a published agent
  (a request the person confirms); turning it off is done at once.
- `custom_integration_standing_write_set` takes `integrationId`, `agentId` and `allowed`. This is the standing
  permission: the agent's scripts then write to that integration's address without anyone confirming each write.
  Turning it ON is ALWAYS a request confirmed in the dashboard, and only a workspace admin may confirm it; say so
  before asking. Turning it off is done at once.

With the mark, the agent's scripts read the service at once. Without the standing permission, every write they make
is a proposal that waits for a person's confirmation in the dashboard; with it (custom integrations only), the write
goes through without that step. Never describe the permission as a small thing: it lets the agent change data in
the third-party service on its own.
