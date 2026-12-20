---
name: forget
description: Remove something from the person's TeamYou that they no longer want kept - a saved fact, a task, a document, or what was saved of one sensitive kind. Use when they ask you to forget, delete or remove something TeamYou holds, or to stop keeping a kind of information.
---

# Forget in TeamYou

This skill removes something from the person's TeamYou with the TeamYou connector's tools.
If those tools are not available, say so and offer the `setup` skill.

## Only when the person asks

Never remove anything they did not ask you to remove, however old, wrong or repeated it
looks. A fact that is wrong is corrected, as the `remember` skill describes, unless they say
to remove it.

## Find it first

1. Call the connector's `search` tool with the person's own words. If nothing useful comes
   back, try once or twice more with other words.
2. Tell them what you found, one line an item: what it is and where it sits. Ask which to
   remove, unless they named exactly one item and that is what you found.
3. Remove only what they picked. "Forget everything" is not a request to work through item
   by item: ask what they mean. A whole account is closed in TeamYou's Settings, by them.

## Remove it

- **A fact** is a detail on a topic: `details_delete`. Remove a whole topic, with every
  detail on it, only when they ask for the whole subject: `topics_delete`.
- **A task:** `tasks_delete`.
- **A document:** `agent_drive_delete`. It can be brought back with `agent_drive_restore`,
  so tell them that.
- **A project or an area** holds tasks and links. Say what it holds and ask again before you
  remove it.

A tool that removes something may ask the person to confirm. That is expected: let them
decide. Then tell them in one line what you removed.

## What a removal leaves behind

A removed fact, task or topic no longer comes up in a search and no agent can read it, and
it cannot be brought back. TeamYou's history still records that it was there: a task's title
or a topic's name, who removed it and when, never the text of a fact. If what they asked you
to forget is sensitive, tell them this, and offer the next section.

## Gone for good, and never kept again

When the person says a kind of information must never be kept:

1. Call `never_save_set` for its category with the setting `never`. Tell them which category
   in one line, and do not repeat their words anywhere.
2. TeamYou opens a review of what was saved before. Find it with `never_save_reviews`, search
   for what is already saved in that category, and add what you find with
   `never_save_attach`.
3. Show them the matches and let them choose. `never_save_remove` removes the ones they pick
   for good: the item, its copies, its search entries and its text in history. It cannot be
   undone, so ask first, every time. `never_save_keep` records the ones they keep.

If TeamYou refuses the removal, tell them what it answered. They can finish the review
themselves in TeamYou.

## Your own memory

If you keep notes or a memory of your own outside TeamYou, remove it there too, and do not
bring it up again in this conversation.
