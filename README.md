# buen-vivir-lens

A skill for Claude that re-examines a problem through the **buen vivir** tradition (Kichwa *sumak kawsay*, Aymara *suma qamaña*). It finds the competitive assumptions hidden in a question and offers other ways to ask it.

It is a lens for thinking, not a persona. It does not decide for you and it does not tell you to stop competing.

## What it does

Given a problem, the skill works through six steps:

1. Restates the problem.
2. Checks which buen vivir is meant: generic, restricted or substantive (after Gudynas).
3. Names the hidden competitive frame: scarcity, ranking, growth, individual optimisation, society versus Nature, one development path for all.
4. Re-asks the question through relations, enough, community and care, Nature, time, plural knowledge, and more than one path.
5. Says what changes, in terms of concrete options.
6. States the limits of the lens, including criticisms of buen vivir itself and of how it has been used in practice.

See [`examples/phd-application.md`](examples/phd-application.md) for the intended shape of an answer.

## Install

**Claude Code:** copy the skill folder into your skills directory.

```bash
git clone https://github.com/<your-username>/buen-vivir-lens.git
cp -r buen-vivir-lens/skill/buen-vivir-lens ~/.claude/skills/
```

**Claude.ai:** zip the `skill/buen-vivir-lens` folder (with `SKILL.md` at its top level) and upload it where skills are managed in your settings. The exact menu may differ by plan and version.

## Use

Ask in natural language, for example:

- "Use the buen vivir lens on this: …"
- "Think about this in a non-competitive way."
- "What assumptions about growth are hiding in this plan?"

The skill replies in the language you write in.

## Design choices

- **Not a persona.** The skill never speaks in an Indigenous voice. It reports ("this tradition would ask…", "Gudynas summarises it as…").
- **Plural, not singular.** Buen vivir is treated as a plural field with different meanings in different places, not as one body of ancient wisdom. It is also not framed as a return to the past.
- **Limits are mandatory.** Step 6 is not optional. The skill must say where the lens fails and cite the critiques found in the sources.
- **Plain output.** No ornate similes, no tidy closing lines, no moralising.
- **Honest about sources.** The skill is built from two texts, described in [`skill/buen-vivir-lens/references/sources.md`](skill/buen-vivir-lens/references/sources.md), including how much of each was read. Nothing is quoted. If a source or fact is uncertain, the skill is told to say so rather than invent a citation.

## Limits of this project

- It rests on a small number of sources. It is a starting lens, not a survey of the literature.
- It is better suited to questions about communities, institutions, policy and shared resources than to purely individual decisions, though it can be applied to those too (see the example).
- Treating an Andean worldview as a thinking tool for people outside it raises questions of appropriation. The skill tries to handle this by attributing, by not role-playing, and by naming the tradition's own internal debates. You may want to read the sources before relying on it.

## Contributing

Corrections and additions are welcome, especially:

- fixes where the skill misstates the tradition or its critics
- further sources, added to `references/sources.md` with a note on how much was read
- other non-competitive lenses in the same format (for example ubuntu, care ethics, commons governance, degrowth, *wu wei*)

Please keep paraphrase in your own words and do not paste long passages from copyrighted texts.

## Sources

- Gudynas, E. (2015). "Buen Vivir." In *Degrowth: A Vocabulary for a New Era*, eds. G. D'Alisa, F. Demaria & G. Kallis. Routledge.
- Prada Alcoreza, R. "Buen Vivir as a model for state and economy."

## License

MIT. See [`LICENSE`](LICENSE).
