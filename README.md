# bashari (بشري)

**A Claude skill that makes AI-edited academic text read as if a person wrote it, with the meaning kept.**

By **Dr. Mohammed Tawfik** · [kmkholm.github.io](https://kmkholm.github.io/) · kmkhol01@gmail.com · ORCID [0000-0002-1227-387X](https://orcid.org/0000-0002-1227-387X)

Text edited with today's AI assistants has a voice that editors now recognise, and detectors flag it,
including drafts by non-native writers who only used an assistant to polish their English. bashari
(Arabic for "human") takes such a text and gives it back in the plain voice of a journal paper,
ready to paste.

![Copyleaks scores of the same content before and after bashari](docs/before_after.png)

## What the test showed

We took the introduction of a research proposal (about 400 words) that had been drafted with an AI
assistant and scored three rewrites of it on the free Copyleaks AI detector, at its default sensitivity.

| Rewrite | Copyleaks result |
|---|---|
| Light AI rewrite that kept the sentences and swapped words | 100% AI (397 of 397 words) |
| Rewrite that followed a long list of style rules | 100% AI |
| bashari | **0% AI (411 of 411 words human)** |

One detector on one text is not a guarantee. Detectors differ and they change over time.

## What it does

- Works on a whole paper section by section, and equally on a single paragraph, an abstract, a
  problem statement, a cover letter or a reply to reviewers. Arabic text is handled too.
- Keeps every fact, number, citation and technical term, and adds nothing that is not in your text.
- Checks the new text against the original, so that no claim becomes stronger or weaker and no
  hedge is lost.
- Rebuilds the text rather than paraphrasing it, and never copies long runs of words from any source.
- Works quietly, so the answer is only the finished text.

## Install

Download [`bashari.zip`](https://github.com/kmkholm/bashari/raw/main/bashari.zip) from this repository.

**claude.ai.** Upload `bashari.zip` under Settings → Customize → Skills.

**Claude Code (CLI or desktop app).** Extract `bashari.zip` into your skills folder (`~/.claude/skills/`,
or `%USERPROFILE%\.claude\skills\` on Windows), so that you have `skills/bashari/SKILL.md`.

Open `SKILL.md` once and fill in the author table in Section 0. Start a new session and type
`/bashari`, or just paste a paragraph and ask for it to be rewritten.

## Use it honestly

bashari changes how a text reads, not who did the work. The ideas and the data must be your own, and
you should follow your journal's or university's policy on declaring the use of AI tools.

## Support

If bashari saves you a rewrite, please ⭐ **star the repository** so that other researchers can find
it, and open an issue if a field or a text type does not come out well.

## License

MIT. See [LICENSE](LICENSE).

## Citation

If the skill helps your work, please cite it with the metadata in [CITATION.cff](CITATION.cff).
