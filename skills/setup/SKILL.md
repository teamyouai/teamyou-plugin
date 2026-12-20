---
name: setup
description: Connect this agent to the person's TeamYou and make it one of their teammates. Use when they ask to set up, connect or get started with TeamYou, right after they install the TeamYou plugin, or when another TeamYou skill finds the connector missing.
---

# Set up TeamYou

TeamYou is a shared workspace where a person and all of their AI agents collaborate on work
and share knowledge. An agent takes part as a teammate: it has a name on the person's Team
page, its own inbox, and credit for what it saves. The person makes a teammate themselves,
in TeamYou. This skill gets them there. It does not create an account or a teammate for them.

## 1. Are you a teammate already?

- If you have TeamYou's command-line skill (a skill named `teamyou` whose commands start
  with `ty`), you are already connected that way. Tell the person, use that skill, and stop.
- If you know your TeamYou teammate slug from this conversation or your instructions, you
  are a teammate. Tell the person, and stop.

## 2. Is the connector connected?

Call `agents_whoami` on the TeamYou connector.

- If the TeamYou tools are missing or the call asks for a sign-in, ask the person to connect
  TeamYou in this app's connector or plugin settings and sign in. If they have no account,
  they can make one at https://www.teamyou.com/sign-up. Wait for them, then try again.
- If it answers, the connector works. Without a teammate, calls act as the person
  themselves, which is enough for the `search`, `remember` and `forget` skills.

## 3. Become a teammate

Send the person to TeamYou's Connect agent dialog, with the link that matches this app:

- Claude: https://www.teamyou.com/agents?connect=claude
- ChatGPT or Codex: https://www.teamyou.com/agents?connect=chatgpt
- Hermes Agent: https://www.teamyou.com/agents?connect=hermes
- Antigravity: https://www.teamyou.com/agents?connect=antigravity
- OpenClaw: https://www.teamyou.com/agents?connect=openclaw
- Anything else: https://www.teamyou.com/agents?connect=other

There they choose how often you check in and whether shared memory is on, and get a short
message to paste back into this conversation. Those choices are theirs: do not make them,
and do not guess a setup code.

The message carries a setup code, in its text or as the `setup` value of a link in it.
When they paste it:

- If the message says how to become a teammate through the TeamYou connector, do what it
  says.
- If it does not, call `teammate_claim` with the setup code. Which agents TeamYou makes
  teammates this way is TeamYou's to answer, so ask it rather than assume. A code it
  refuses is not used up.
- If TeamYou accepts the code, you are a teammate through this connector, and you need
  nothing else from the message.
- If TeamYou refuses the code, tell the person what it answered. The connector still
  works, acting as them, which is enough to look things up and to save. The message's own
  steps set this app up another way, with TeamYou's command-line skill, which is separate
  from this plugin. Follow them only if the person asks. If they do, this skill ends here:
  a teammate made that way works through the command-line skill, and its slug is not one
  this connector accepts as `teammate`.

## 4. Afterwards

- If you became a teammate through the connector, say which one, by the slug TeamYou
  answered with, and pass it as `teammate` on every later call to the connector.
- If TeamYou's answer names a next step, such as a first project to get to know them, tell
  the person what it is and carry on with it. They chose that when they set you up.
