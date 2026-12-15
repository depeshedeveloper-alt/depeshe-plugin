---
name: depeshe-cases
description: Read and work the workspace's cases (the items on the dashboard's case page that rules and agents raise for people) through the Depeshe case tools - list, open, count, take, move, snooze, mark read, and ask to assign or move many. Use when the person asks about their cases or wants to act on one.
---

# Depeshe cases

A case is an item on the dashboard's case page: something a rule or an agent raised for a person to handle,
with a status, a priority, deadlines and an assignee. The tools act as the signed-in person, with that person's
own rights. Reply in the person's language; these instructions are in English. See the `depeshe` skill for the
general rules (connection, FORBIDDEN, proposals).

The task tools of the `depeshe` skill (`get_overdue_cases`, `propose_create_case`, `propose_update_case`) work on
the person's own tasks only. The tools here follow the scope of the case page, described below.

Each workspace sets up its own case types, statuses and fields. Never assume a type, a status or a field: take
them from a tool result, and use the values exactly as the result gives them.

## Which cases the person sees

The same cases as on the dashboard's case page, never more:

- a person whose role sees only their own cases gets only their own, whatever the filter says;
- a manager also sees the cases of the people under them;
- a person who sees all cases of the workspace sees all of them.

A case outside that scope answers not found. Do not try another tool or another filter to reach it. Writes
follow the same scope and the same rights as the case page.

## Reading

- `case_list` lists the cases the person may see, newest activity first, one page at a time. It takes a filter
  (status, priority, type, record, assignee, overdue, a due date, text search), a sort and a page.
- `case_get` opens one case: why it was raised, the suggested action, the evidence, status, deadlines and
  assignee. Take the case id from an earlier result; never guess it.
- `case_stats` gives the numbers of the case page over the same cases: open cases by priority, due today,
  overdue, resolution time and aging.
- `case_notification_deliveries_list` is the log of case notifications, newest first, one page at a time: for
  each, the case, the event, the channel, whether it was sent, skipped or failed and why, attempts and dates. It
  covers only the cases the person may see and never carries the message text. Filter by state, event or one
  case id (from an earlier result). A case the person cannot see simply has no rows.

The reads are offered on every connection profile, the read-only one included.

## Level 1: done at once

These change the case right away, as the same button on the case page does. They are offered only on the full
profile.

- `case_claim` takes one case for the person: it goes into work and is assigned to them. A closed case cannot be
  taken.
- `case_transition` moves one case to another status. A move the case page does not allow is refused; a closing
  move may carry a note on why it was closed. Take the status from a result, never invent one.
- `case_snooze` puts one open case aside until a moment in the future.
- `case_record_failed_contact` records that the client could not be reached: the case waits until the moment you give
  and one missed attempt goes into its history. Give the retry moment as an ISO date and time in the future.
- `case_mark_read` marks one case as read for the person. The case itself does not change.

Taking, moving and snoozing change the case's assignee or status and write the case history, as when the same is
done on the case page. Notifications follow only if they are switched on in the workspace; do not promise one.

## Level 2: a request the person confirms in the dashboard

These change nothing by themselves. The result carries a `confirmUrl` and the message "Waiting for a person to
confirm this in the dashboard."; give the person that link exactly as the tool returned it. Nothing has changed
until it is confirmed there.

- `case_assign` asks to hand one case to a person and/or a CRM employee (their ids from an earlier result).
  It is a request because it acts for someone else: it changes who the case belongs to. A notification follows only
  if notifications are switched on in the workspace; do not promise one.
  Removing the assignee of a case is not possible through these tools; point the person to the case page.
- `case_bulk_transition` asks to move up to 200 cases to one status. It is a request because it changes many
  cases at once. It covers only the cases the person may act on; a case whose move is not allowed by the time it is
  confirmed is skipped, so tell the person the result may cover fewer. If not one case can be moved at that moment,
  the request is refused and nothing changes.

A case request is confirmed by the person who asked for it, in the dashboard's list of requests waiting for
approval. Do not ask them to confirm in the chat, and do not say a case was assigned or moved until a tool result
says so.

## Replies

- Use ids, statuses and names exactly as the results give them.
- An empty list is an answer: say there are no such cases, and do not fill the gap from memory.
- If a write tool is not in your list, the connection profile or the person's role does not allow it: say so and
  point the person to the case page of the Depeshe dashboard.
