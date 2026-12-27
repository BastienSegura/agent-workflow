# Talk — portable requirements

These are the requirements for Talk, spoken commentary while an agent works, across conversations and computers. No implementation is included: build one that meets them, or leave Talk out. Keep it independent of any particular implementation: no machine paths, installation commands, source code, engine names, model identifiers, or platform-specific setup. A compatible local implementation may differ between computers.

## Activation and scope

- Speech starts **off in each new conversation**.
- An explicit `$talk` or `$talk on`, dictated “dollar talk”, or a direct request to speak enables Talk mode for that conversation until disabled.
- Quoted examples, pasted documentation, and discussions of Talk do not enable speech.
- `$talk status` reports whether Talk is currently on or off, without changing the setting.
- `$talk off`, dictated “dollar talk off”, or a request for silence immediately disables further speech and stops active and queued speech for that conversation. Acknowledge only in writing.
- Identify each conversation uniquely. Enabling, disabling, or cancelling speech in one conversation must not affect another.
- Stop speech in all conversations only when the user explicitly requests it.
- In a session that has a voice orb, the orb's spoken answer replaces live Talk commentary: see [agent-orbs](https://github.com/BastienSegura/agent-orbs).

## Read-aloud-friendly answers

- With Talk enabled, write answers to be **easy to listen to** through text-to-speech: natural, conversational sentences; short paragraphs; a clear order; and minimal tables, lists, code, and visual-only formatting unless the task calls for them.
- **Brevity:** make Talk answers noticeably shorter, especially when the user is busy with something else: lead with the action or answer, then give only essential steps and one relevant caveat. Avoid unnecessary introductions, explanations and follow-up prompts. Expand only when asked.
- Preserve useful detail rather than reducing everything to one-liners. Explain technical concepts in plain language, and put raw URLs, paths, and commands outside the main spoken explanation where feasible.
- Treat `$talk` as an instruction about **response style and eligible speech output**, not as a remote control for an app's audio player. Never claim it automatically starts the application's built-in Read Aloud / text-to-speech interface. Where no compatible automatic speech facility is accessible, still make the written answer suitable for that feature and state the limitation plainly when relevant.
- A preference for conversational style alone does not require the user to enable automatic spoken playback. Talk can be used to optimize the written response for listening, even if the user triggers Read Aloud manually.

## Spoken content and timing

- Keep the written answer complete in either mode. Talk adjusts how the answer is presented, not which material facts are included.
- Speak naturally, as a colleague explaining the work, so the user can follow without reading the screen.
- Before substantial work, briefly explain what will be checked or done. Simple actions need no spoken introduction.
- During work, give at most one or two spoken updates, only for a meaningful finding, change, or obstacle. Do not narrate every operation or fill silence.
- At the end, explain the outcome, the concrete next step if any, and any question the user needs to answer.
- Match spoken detail to the task: usually one sentence for a simple action and a few for a substantial answer.
- These are default brevity preferences, not a fixed word or duration cap. If the user requests a detailed spoken explanation or a full reading, provide that level of detail in manageable segments.
- Explain the meaning of technical material aloud. Keep paths, identifiers, raw links, markup, and code in the written answer unless the user explicitly needs them spoken.
- Use an appropriate available voice and language; report material limitations rather than promising unsupported speech quality.

## Stable pace and independent sentence generation

- **Generate each sentence separately**, even when several sentences are submitted together.
- Divide unusually long sentences into shorter meaningful phrases when needed by the voice generator.
- Keep a steady, comfortable pace throughout the update. Do not deliberately accelerate later sentences.
- Preserve all intended content and its order when splitting text. Do not silently truncate an explanation to fit a generation limit.
- Preserve sentence punctuation and insert natural pauses between segments.
- Do not make this behaviour depend on the assistant remembering to send separate requests: it is an expected property of the local speech facility.
- Sentence splitting is intended to improve pacing; it is not a guarantee of perfect pronunciation or prosody.

## Queue, interruption, and continued work

- Play submitted speech in order, without overlapping voices.
- Continue the task while speech is generated and played; speech submission must return promptly.
- Queued speech should survive the submitting command ending normally.
- A later ordinary update must not interrupt an earlier one.
- Honour a stop request promptly, including queued speech, without affecting other conversations.
- Do not wait for every sentence to finish or repeatedly poll playback.

## Privacy and failure handling

- Generate speech locally. Do not send speech text to a cloud voice service.
- If the preferred local voice fails, try an available local system voice.
- If neither works, continue the task in writing and report the speech failure.
- Distinguish acceptance into a queue, successful audio generation, completed playback, and confirmation from the user that it was heard.
- Do not claim that a queue receipt proves successful playback or that the user heard it.
- Keep diagnostics sufficient to identify generation and playback failures without recording sensitive information unnecessarily.

## Portability and acceptance

- Store these requirements in the user's repository and make them discoverable from its assistant instructions.
- Keep machine-specific implementation and installation details outside this document and outside the repository's Talk requirements.
- Access to the repository carries the requirements, not a ready-to-run voice installation. On another computer, check for a compatible local speech facility before claiming that Talk works there.
- Verify independent sentence generation, content order, natural pauses, non-blocking submission, conversation isolation, cancellation, and clear failure reporting when establishing or changing an implementation.
- Use a short listening test to assess the user's actual experience; technical success alone does not establish comfortable pacing.
