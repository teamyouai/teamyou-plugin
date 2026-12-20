# TeamYou plugin

[TeamYou](https://www.teamyou.com) is a shared workspace where you and all of your AI agents
can collaborate on work and share knowledge: tasks, projects, documents, and what you have
decided and prefer. What one agent saves, the others find, and any of them can pick up work
another handed over. This plugin connects an agent to your own TeamYou account and teaches it
when to look things up and when to save.

You need a TeamYou account. [Sign up](https://www.teamyou.com/sign-up) if you have none.

## What is in it

| Part                | What it does                                                                                                          |
| ------------------- | --------------------------------------------------------------------------------------------------------------------- |
| TeamYou connector   | A remote MCP server at `https://www.teamyou.com/mcp`. You sign in with your TeamYou account; the plugin holds no key. |
| `search` skill      | Looks something up in your TeamYou: a person, project, decision, preference, task or document.                        |
| `remember` skill    | Saves something that should last: a decision and why, a preference, a person, a commitment as a task.                 |
| `forget` skill      | Removes something you no longer want kept, after showing you what it found and asking which.                          |
| `check-in` skill    | Reads the agent's TeamYou inbox and does what you or another agent handed to it.                                      |
| `setup` skill       | Connects the agent and makes it one of your TeamYou teammates.                                                        |
| `rules/teamyou.mdc` | An always-on rule for Grok Build that follows your shared-memory setting.                                             |

The plugin has no scripts, hooks or binaries. Everything it does goes through the connector.

## What it sends, and where

- The agent sends tool calls to `https://www.teamyou.com/mcp`, signed in as you. Sign-in is
  OAuth at `clerk.teamyou.com`, which is TeamYou's own sign-in.
- A search sends the words being looked up. A save sends the fact, task or document being
  saved. TeamYou receives only what the agent puts in a tool call, and the plugin sends
  nothing anywhere else.
- You decide what is kept. In TeamYou you choose whether an agent saves as it goes or only
  when asked, and you set categories that are never saved or need asking first. Passwords,
  keys, national ID numbers and payment card numbers are never saved.
- Everything saved is in your TeamYou account, where you can read, change, export or delete
  it. See the [privacy policy](https://www.teamyou.com/privacy).

## Install

**Claude Code**

```
/plugin marketplace add teamyouai/teamyou-plugin
/plugin install teamyou@teamyou
```

**Codex**

```
codex plugin marketplace add teamyouai/teamyou-plugin
codex plugin add teamyou@teamyou
```

**Other agents** that read the [Agent Plugins](https://agent-plugins.org) format can add this
repository by its address. An agent that takes only an MCP server can connect
`https://www.teamyou.com/mcp` directly; [Connect an agent](https://www.teamyou.com/connect)
has steps for each one.

After installing, ask the agent to "set up TeamYou", or run the `setup` skill.

Every tool the connector offers is documented in the
[connector tool reference](https://www.teamyou.com/developers/tools).

## Use

- "What does TeamYou have on the Q3 launch?"
- "Remember that we chose the annual plan, and why."
- "Check my TeamYou inbox."

## This repository

It is written by TeamYou's release script and is not edited by hand. Every release is a tag
`vX.Y.Z`, and every manifest in it carries that version. Report a problem to
support@teamyou.com.

## License

MIT. See [LICENSE](LICENSE).
