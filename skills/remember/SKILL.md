---
name: remember
description: Save something to the person's TeamYou so their other AI agents can find it - a decision and why, a preference or correction, a person and their role, a commitment as a task. Use when they ask you to remember, save or note something, or to update or correct what TeamYou holds. To remove something, use the forget skill.
---

# Remember in TeamYou

This skill saves something to the person's TeamYou with the TeamYou connector's tools. If
those tools are not available, say so and offer the `setup` skill.

## When to save

- **When the person asks.** "Remember this", "save that to TeamYou", "note that I prefer...",
  "that's wrong, it is...". Always.
- **As things come up, only if they chose that.** A person can turn on shared memory for an
  agent in TeamYou. When it is on for you, the TeamYou connector's instructions say so and
  name your teammate. Then also save what is settled or stated during the conversation,
  without being asked each time. When the connector does not say it is on for you, save only
  when asked.

The person's instruction in this conversation always wins. If they say not to save
something, don't.

## What is worth saving

What will still matter next week: decisions and why, commitments and next steps, people and
organisations and their roles, routines, preferences and corrections. Most conversations
have nothing to save. Do not save a transcript or a summary of the conversation.

## What may not be saved

1. Never save passwords, keys or tokens, national ID numbers or payment card numbers.
2. Call `never_save_get` once before your first save. It lists the person's setting for each
   sensitive category (health, money, family, contact details and others): `never`,
   `ask_first` or `ok`. Follow it. `never` has no exceptions, and `ask_first` means ask them
   before saving that one thing.
3. If the person tells you never to keep something, call `never_save_set` for its category,
   tell them which category in one line, and do not repeat their words anywhere.

## How to save

1. Call the connector's `search` tool first. If TeamYou already holds the fact, update it; never save a second
   copy or a fact that contradicts one already there.
2. A fact about a person, project or subject goes on its topic: `details_add` to add,
   `details_update` to correct. One fact per detail, written to stand on its own (who or
   what, and when). If no topic fits, create one with `topics_create`.
3. Something to do becomes a task: `tasks_create`, with the context in its description.
4. Tell the person in one line what you saved and where.

A tool that changes something that exists may ask the person to confirm. That is expected:
let them decide. When they ask you to forget or remove something, use the `forget` skill.
