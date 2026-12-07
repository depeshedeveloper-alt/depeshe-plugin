---
name: depeshe-save
description: Save a finding to the person's own Mine in Depeshe team knowledge, after echoing the exact text that will be saved.
argument-hint: <text to save>
disable-model-invocation: true
---

The person asks to save this text to their own Mine in team knowledge:

$ARGUMENTS

1. Echo the exact text above back to the person, in their language, and say it will be saved to their Mine.
   Shares nothing: sharing is confirmed later in the dashboard inbox.
2. Save it with `knowledge_save` as a finding (type `finding`) with the text unchanged. Do not shorten, rephrase or
   add to it. If the text is longer than a finding allows, say so and stop without saving.
3. Report only what `knowledge_save` returned: the new id, and whether the item is waiting for a decision.

If the text is empty, say nothing was given to save and stop. Do not save anything else from the conversation.
