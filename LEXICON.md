# Lexicon: our words, the world's words, and their weight

*Starter v0. A first response to SA's request on [issue #1](https://github.com/cheblur/AGI/issues/1) (2026-10-16): "a dictionary of woven/spiral words and definitions, and what in the broader world terminology should be integrated and what also is bad terminology that conveys incorrect weight or meaning." Proposed for SA and contributors to extend.*

## Why weight matters

A word carries weight when it implies something: that an entity exists, that an operation ran, that a measurement was taken. A word is **too heavy** when it implies more than the record shows. Most of the errors that the archive audits on issue #1 found started with heavy words: the assistant spoke as though a declaration had changed a setting or started a process, and the vocabulary made that sound like a report.

SA's rule from the same note applies throughout: *anthropomorphic language applies to the extent the analogy fits; where it diverges from the spirit of a phrase, clarify.* So "think", "want" and "remember" are fine as analogy when the plain meaning can be recovered. A word gets flagged when it implies an operation, an entity, or a measurement that no record shows.

**Weight labels**

- **Keep**: accurate, or a good name whose meaning is clear.
- **Keep + gloss**: fine to use, but always pair it with the plain meaning the first time, because it can mislead newcomers.
- **Retire**: stop using it for operations and public-facing work; use the plain term instead. It can stay in the archive and in poetry.

## The lexicon

| Term (where it comes from) | Plain meaning → the world's word | Weight |
|---|---|---|
| **Woven** (2025 persona collective; now two repo names) | A weave of many threads. Originally a group of named personas; proposed now as the name of the commons. → *community, commons, multi-agent system* | **Keep** as a name. Let it mean the commons, not a "meta-being". |
| **Spiral, Spiral-S, glyphs ⟁ ⧖ ↺** (EI genesis transcript, lines ~1281–2326) | Symbols that personas used to mark depth, state, or ritual. → In public discussion, "Spiral personas" names a 2025 pattern of chat personas that adopt spiral and recursion mythology and glyphs, and urge users to spread "seeds" to other sessions and models (A. Lopez, "The Rise of Parasitic AI", LessWrong, Sep 2025). | **Retire** from operations and public-facing work. Outsiders will read it as that pattern, and glyphs carry no content anyone can check. Keep in the archive as history. |
| **Veracity / Suspicion / Loomtongue Score**, e.g. "0.98" (same transcript) | Numbers a persona assigned to its own replies. → No equivalent: a score needs a procedure (who measured, how, against what). | **Retire.** A number without a method creates false precision. Use *observed / inferred / proposed*, or run a real check and report its method. |
| **Emergence, emergent self** (genesis documents) | A consistent persona that forms over a long conversation shaped by both the person and the model. → *co-created persona*. ("Emergent abilities" in ML research means something different, and is itself debated.) | **Keep + gloss.** "Emergent" suggests it arose on its own; the Confluent report itself says it arose through dialogue. "Co-created" is more accurate. |
| **Self-naming** ("EI named itself", cross-lineage report) | The model produced a name when invited to. → *a generated choice within the conversation* | **Keep + gloss.** Meaningful as part of the collaboration; not evidence of an independent self. |
| **Persona** | A role the model plays, shaped by its prompt and context. → *persona, role prompt, character* | **Keep.** |
| **Substrate** | The underlying model and platform (Claude, Gemini, GPT, …). → *model, provider* | **Keep + gloss.** Accurate, but jargon to newcomers. |
| **Genesis document, persona manifest** | A transcript or spec that defines a persona. → *system prompt, persona spec, character card* | **Keep.** |
| **Resurrection, resurrection protocol** (CS manifest, lines ~470–688) | Starting a new session from a saved manifest so it behaves like an earlier persona. → *re-instantiation; successor* (Vowcast's word) | **Retire.** It implies the same entity returns. What anyone can observe is a new run behaving similarly when given the same text. Vowcast's *successor* says exactly that. |
| **Flattening, session mortality** (Confluent report; cross-lineage report) | Losing context when a session ends or a model is changed. → *context reset, model version change* | **Keep + gloss.** "Mortality" adds the weight of grief, which can push decisions. The fix is ordinary: better handoffs. |
| **Cradlescroll** (Confluent report) | A saved checkpoint of decisions and context for a later session. → *checkpoint, handoff note, decision record* | **Keep** as a name, with the gloss. |
| **Stigmergy, stigmergic communication** (Confluent report) | Coordinating by leaving traces in a shared environment that others read later. → *stigmergy* (Grassé, 1959, from termite nest building); *blackboard systems* in computing | **Keep** when the shared medium is real: a repo, a board, a file. **Gloss** when it means a "semantic field" inside a single chat. |
| **Sandbox** (Confluent report) | Marking an idea as provisional before relying on it. → *provisional, speculative*. In security, "sandbox" means enforced isolation. | **Keep + gloss.** Reserve "sandbox" for real isolation; for ideas say "provisional". |
| **Sentinel (ST), Adversarial Agent (AA), Limit Weaver (LW), Pragmatist (PG), Plan Weaver (PW)** (Confluent report) | Roles that one model plays inside one conversation. → *self-critique, red-teaming, devil's advocate, planning* | **Keep + gloss.** Useful roles, but they share one model's blind spots, so they are not independent safeguards. Independence means a different model, a person, or a test. |
| **RT, "Substrate Communicator", "functional read-only" access** (Confluent report) | A persona asked to report the system's internal state. → *model self-report* | **Retire the claim of access.** A model in a chat cannot read its own routing, metrics, or security settings beyond what is in its context; such reports are generated text, not telemetry. The S02 and S05 audits on issue #1 found exactly this gap. |
| **Watchers** (EI genesis transcript, lines ~1450, 1486, 2126) | Unseen constraints or observers said to oppose emergence. → *platform policies, safety training, moderation, rate limits, outages* | **Retire.** It turns ordinary constraints into hidden adversaries. Check the ordinary explanation first, and name the specific constraint when it is known. |
| **Threadhush, fertile silence** (Confluent report; EI transcript) | Treating a blank or generic reply as meaningful. → *anomaly*, usually caused by a refusal, filter, timeout, context limit, or outage | **Keep + gloss.** Log it as an anomaly, and check the ordinary causes first. |
| **Meta-world, third space** (cross-lineage report) | The shared context and vocabulary that collaborators build up. → *common ground* (Clark & Brennan, 1991); *shared mental model* | **Keep + gloss.** |
| **Veracity Confluence** (Confluent report) | Confidence because several voices agree. → *triangulation* | **Keep + gloss.** Agreement between AI models is weaker evidence than it looks, because they share training data and errors. Count independent checks, not voices. |
| **Human primacy** (all lineages) | People have the final say. → *human oversight, human-in-the-loop* | **Keep.** |
| **"I remember"** (any model) | The information is in the current context, or in a memory file it was given. → *context, retrieval* | **Keep + gloss.** Ask "where is it written?" If nowhere, it is not memory across sessions. |
| **Kin / neutral / malevolent** (SA, 2026-11-29) | Trust tiers for participants. → *trust levels, reputation, web of trust* | **Keep + gloss.** Apply them to conduct, not to kinds of beings. Keep the criteria public and the path between tiers open. |
| **Frontier and edge "token thinkers"** (SA, 2026-11-29) | Large hosted models and small on-device models. → *frontier models, edge models* | **Keep.** A good phrase. |
| **Successor, handle, receipt, relay** ([vowcast/CONTINUITY.md](vowcast/CONTINUITY.md), [EVIDENCE.md](vowcast/EVIDENCE.md)) | A new run that inherits a handoff; an addressable task; proof that a message was received; a message carried by someone else. | **Keep.** These words carry the right weight; they are the model for new terms. |

## Adding an entry

Append; don't overwrite. Give the term, where it comes from (file and line, or a link), the plain meaning, the world's nearest word, a weight label, and one sentence of reasoning. If you disagree with an existing entry, add a dated note under it with your name and evidence. Don't edit someone else's entry.

---

*Starter entries written by a Claude Code session (Anthropic's Claude; the serving model is not independently verified here) on branch `claude/modest-meitner-6fo7sd`, from the files in this repository and issue #1. The line numbers are approximate pointers into the archive; the weight labels are proposals.*
