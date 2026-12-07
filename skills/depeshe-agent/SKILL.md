---
name: depeshe-agent
description: Build or change a Depeshe agent from a goal, using the builder tools.
argument-hint: <what the agent should do>
disable-model-invocation: true
---

Follow the builder flow in the `depeshe` skill (`skills/depeshe/SKILL.md`). The person's goal:

$ARGUMENTS

1. If the goal names one of the person's existing agents, find its `agentId` with `list_agents` and start
   the session with it. Otherwise start a blank session.
2. Create the draft from the goal with `constructor_create_draft`. Ask the person a question only when the
   goal cannot be drafted without one.
3. Save the sources, tools, result and trigger with `constructor_commit_stage`, one stage per call.
4. Ask for a test run with `constructor_request_test`, then report that the test waits for approval in the
   Depeshe dashboard. Do not request a publish unless the person asks for one.

Finish with what the person can do next: the draft is private, and the test and any publish are approved in
the dashboard.
