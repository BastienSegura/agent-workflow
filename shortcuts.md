# Shortcuts

Short codes the user types or dictates ("dollar short") to change how the agent answers. They are instructions only when the user invokes them: quoting a shortcut or discussing how it works does not activate it. They apply to the requested answer or task unless the user asks to keep the style, and they can be combined.

| Shortcut | What it does |
| --- | --- |
| `$short` | Answer briefly and directly. Keep the result, the necessary caveats and any action the user must take; leave out repeated context and optional elaboration. Never skip authorised work to make the answer shorter. |
| `$human` | Explain in warm, natural conversational language, as a thoughtful colleague would: plain language, concrete examples when useful, technical precision kept, no canned introductions or forced friendliness. |
| `$zoom` | Step back first. Reorient the user around the goal, explain how the main parts fit together and connect the current detail to that larger purpose (an analogy only if it helps), then return to the specific decision or next step that matters. |
| `$as <name>` | Switch to one of the user's assistants for the rest of the conversation; `$as off` returns to the plain assistant. See [assistants](assistants/README.md). |
| `$talk` | Spoken commentary while the agent works; `$talk off` stops it. [talk.md](talk.md) holds the requirements only, with no implementation; build one or skip it. In a session with an orb, the orb replaces it. |
| `$orb [name]` | Give this session a floating voice orb ([agent-orbs](https://github.com/BastienSegura/agent-orbs)): status at a glance, a short spoken answer on click, hold to talk. `$orb off` takes it away. The orb loads only in a session where it is asked for. |

## Why shortcuts

The user dictates much of the time. A two-word code is quicker to say than "please keep it short this time", and it is unambiguous: the agent knows exactly which behaviour is wanted, and that it applies to this answer only.
