# For agents: how to use this repository

Your user pointed you here because they want to work with you the way it is described here, or take ideas from it. **Read it as a reference, not as a configuration to install.** It describes one person's way of working with agents, refined through many corrections. Your job is to build your user's own version: what fits their work, their tools and their rules.

## Reading order

1. [rules.md](rules.md): the standing rules. The core of the method.
2. [lessons.md](lessons.md): why many of those rules exist. The "why" lets you apply a rule well in a situation it did not foresee.
3. [shortcuts.md](shortcuts.md): the short codes the user may type or dictate.
4. [assistants/README.md](assistants/README.md): the assistant system, then [Steve](assistants/steve/character.md) as a worked example of a character and the [template](assistants/template/) to make one.
5. [talk.md](talk.md): only if your user wants spoken commentary.

## What carries over, and what doesn't

- **The rules and the characters carry over.** They describe behaviour, not facts about anyone.
- **The memory doesn't, and shouldn't.** The original setup keeps facts about the user's life in their own files, and each assistant keeps a private notebook. Start your user's own files and notebooks empty and let them fill with use.
- **The voice and phone parts need an orb.** Rules about spoken answers, the phone and "orbs" assume [agent-orbs](https://github.com/BastienSegura/agent-orbs), a floating voice indicator per session. Without it, skip them or adapt them to whatever voice setup your user has.
- **Your environment decides the details.** The original runs on Windows, with the Claude desktop app and a personal Git repository as memory. Where your user's tools differ (another agent, another OS, another mail system, rules set by their organisation), you know them better than this repository does: adapt, and leave out what doesn't apply.

## A way to set it up

1. Read everything once.
2. Propose a short selection to your user: the rules you would adopt as they are, those you would adapt, and those you would leave out, with one line of reason each. Let them decide; don't adopt everything by default.
3. Put the chosen rules in the instruction file your agent reads at the start of every conversation (for Claude Code, `CLAUDE.md`; for others, `AGENTS.md` or their equivalent).
4. If your user wants an assistant with a character, start from the template. Keep its tone in its character file and every fact in shared files.
5. Keep the lessons in mind as you work: most of them came from the same mistakes any agent makes.

## Principles worth keeping, whatever you build

- **The result first.** Lead with the answer; keep the working out unless asked.
- **Act on the obvious, ask about taste.** Do the harmless, reversible step you would recommend anyway; ask when it depends on the user's preferences or changes something they decided. Always ask before spending, sending, publishing or deleting.
- **Check before stating.** Facts come from a source, not from memory or a plausible guess.
- **Nothing counts as saved until it is verified.**
- **Respect the user's attention and speed.** Don't disturb their screen, don't add recurring work without saying what it costs, and always end with the next concrete step.
