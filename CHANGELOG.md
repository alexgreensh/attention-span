# Changelog

Versioning: single rightmost number bumps (0.2 → 0.3 → 0.4 …).

## 0.15

- **The styles know who is reading.** Replies, and the notes you read yourself, get the style. A README, docs page, product text or a comment in shared code is written for the people who will read it: complete, in the conventions they expect, not trimmed to one person's attention budget. All three styles say so now.
- **Attention-kind's opening says it plainly.** Dropped "Read that twice, it matters more than any rule below". The sentences around it already set the stakes, and newer models follow a plain statement closely enough that the emphasis is not needed.

## 0.14

- **Listed in the Claude plugin directory.** The `/style` command no longer pre-approves its own settings edits, which the directory accepts only from verified organizations. Picking a style now asks you once before it writes to your settings file. Nothing else changed.

## 0.13

- **Files get the same care as replies.** Attention-kind has a new "Files you write" section: write a file only when someone will come back to it, open with what it is and what to do with it, one job per file, the conclusion in and the evidence linked, no empty template sections, and never trim a number or a warning to make it shorter. It also reminds Claude to pass these rules on when it hands file-writing to other agents, since they don't load your style. Code-comment guidance moved into the same section.

## 0.12

- **Lists you can skim by their first two words.** Attention-kind's points now open with the word that sets each one apart (**Blocked:**, **Ship it:**, **Risk:**), share one shape, vary only when the difference matters, and use verbs that say whether it's good news or bad. Rundown's checklist rows follow the same rules. Based on research collected in "Five Principles for Generating Readable AI Text in Bulk" (Shankar et al., Oct 2026).

## 0.11

- **Clearer plugin description.** The `/plugin` menu now says what attention-span is in one line: ADHD-friendly output styles that get straight to the point.

## 0.10

- **`/style` finds the plugin's styles.** If you installed attention-span as a plugin, `/style` now lists its three styles and switches between them, instead of saying none are installed.

## 0.9

- **Ready for Anthropic's plugin directory.** The plugin now installs from its own clean folder, with just the styles, skills and commands, plus an icon.
- **Install in one line:** `/plugin install attention-span --marketplace alexgreensh/attention-span`. Every README language has it, including Spanish and Chinese.
- **`/style` can only write your two settings files**, nothing else on disk.

## 0.8

- **One-step install as a plugin.** `/plugin marketplace add alexgreensh/attention-span` then
  `/plugin install attention-span` gets all three styles, the `/style` switcher, and the skills.
  (The manual install still works.)
- **The styles work in the Claude apps now, not just Code.** Type `/attention-kind`, `/spartan`, or
  `/rundown` in any Claude chat. User-invoked only, so they cost near-zero context until you call one. (#5)
- **New `/tldr`.** Turns a doc, thread, or transcript into a briefing you can read in seconds. Rundown
  shapes how Claude reports its own work; `/tldr` compresses what someone else wrote.
- **Rundown reads clearer.** A `❔ unknown` state, distinct from `⬜ not started` (#9), and numbered
  choices you can pick by number (#8).
- **Attention-kind: brevity governs the reply, not the work.** Being brief no longer leaks into doing
  less or handing back a step you could have taken. (#7, thanks @npwalker)

## 0.7

- **A blocking question can no longer get buried.** Spartan and attention-kind gain a placement
  rule: a question the model must wait on before an irreversible step is the last block, with
  nothing after it, and line one carries it when the reply has other content. A question you can
  proceed without stays inline, so ordinary "want me to also…" offers don't turn into false
  halts. Rundown already did this (blocker in the TL;DR, ends on a pick-one) and is unchanged.
- **Tested on the real target.** A new placement checker plus six side-effect scenarios under
  `benchmarks/blocking/`: real Claude lands the ask last 6/6, while a buried-question control
  still fails 6/6, so the check discriminates. A non-regression probe confirms deliverables
  still ship bare and ordinary answers are untouched. (Fixes #6.)

## 0.6

- **~30% shorter deep in a session.** The wall-of-text answers that piled up late in a long
  conversation are trimmed and broken into clean blocks.
- **Every essential stays.** Shorter never means dropped: key numbers, risks, and conditions are
  kept and stated exactly.
- **Depth on demand.** Ask it to "really explain" and brevity steps aside, you get the whole
  picture.
- **A clear first line, every time.** Each reply opens with the one sentence that carries the
  answer.

## 0.5

- **Sharper styles.** All three styles get four rules: deliverable purity (produce a
  message/email/commit and you get just that, no "here's a draft" wrapper), never trim a
  warning when compressing, keep every essential point (brevity is shorter points, not fewer),
  and the bold/TL;DR alone must carry the whole answer.
- **Benchmark: honest and reproducible.** Measures the work and the output separately; the
  headline claims use no LLM judge. Work is unchanged (hidden-test coding A/B, pass rates
  equal), output ~43% shorter on average (50-71% on verbose answers), and you reach the point
  in ~6 words vs ~40 (answer in the first line 75% vs 3%). Deliverable purity 88%. Full writeup
  and runnable harness under `benchmarks/`.

## 0.4

- **`/style` command.** Sets your output style for you, no editing `settings.json` by hand.
  `/style` opens a popup of your installed styles; `/style spartan` sets one directly;
  `/style default` restores Claude Code's built-in style. It reads both the global and the
  project `output-styles/` folder and writes whichever settings file matches, so a project
  style never leaks outside its project. New `commands/` folder, one-line install in the
  README. (PR #3, tkrevh)
- **Safer settings writes.** `/style` edits the settings file as JSON, not by line, so
  clearing a style from a single-key `settings.local.json` leaves `{}` instead of an empty
  (invalid) file that Claude Code would fail to load.
- **Dynamic styles badge.** The README styles count is now a live file-count, so it never
  goes stale as styles are added or removed.

## 0.3

- **Use with other agents.** The style body is provider-agnostic; only Claude Code's YAML
  frontmatter is Claude-specific. New README section with one-line installs for Devin, Codex,
  and Antigravity CLI (agy), stripping the frontmatter at a `<!-- body-start -->` marker. No
  duplication, no drift. (PR #1, danikdanik)
- **Version marker in every style file.** Each style now carries a `<!-- attention-span vX.Y -->`
  line so you can tell whether your downloaded copy is current: `grep attention-span
  ~/.claude/output-styles/*.md`, then compare to the version badge.
- **README badges** (version, license, styles, token savings) and a `release.yml` workflow that
  fails the release if VERSION, the in-file markers, and the tag ever drift.
- **Spanish README** (`README.es-ES.md`), with a language switcher on both. (PR #2, webbrain-one)

## 0.2

- **Attention-kind + Spartan: answer vs deliverable split.** An *answer* (explaining, deciding,
  advising, reporting) says its point and stops; a *deliverable* (doc, plan, spec, reconstruction,
  code) runs as long as the work needs. Ambiguous defaults to "answer, keep it lean."
- **Tightened the expansion bar.** "Expand only what's vital" now requires that cutting the
  expansion would cost the reader, not merely that it's relevant.
- Both styles state explicitly that brevity trims the reply, never the internal reasoning. No word
  ceiling by design (a hard cap makes the model optimize for the number over the answer).
