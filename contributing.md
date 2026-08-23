# Contribution Guidelines

Thanks for helping make **Awesome Video Automation** better! This list curates tools for programmatic, scriptable, and AI-driven video. Quality over quantity.

## What belongs here

A tool qualifies if a developer can drive it **without a manual timeline** — from a CLI, a script, an API, an SDK, or an agent. Examples: programmatic editors, draft-JSON automators, FFmpeg pipelines, AI video generators, transcription/caption tools, and open-source editors with scriptable project formats.

A tool does **not** belong if it is:

- A purely manual GUI editor with no scripting/API surface.
- Abandoned with no usable releases (unless it is still widely referenced — then it may be listed with an explicit deprecation note).
- A paid SaaS with no developer-facing automation.
- Duplicative of an entry already on the list.

## Maintenance bar

There is **no minimum star count and no minimum repo age**. Good tools in this space are
often new, and popular repos are often manual GUIs that don't belong here anyway. What an
entry needs is to be usable *today*:

- A commit in the last 12 months, **or** a tagged release / published package.
- Something a developer can actually run: a CLI, an installable package, an API, or
  documented scripting entry points.
- Install instructions that work. If the README's setup steps are wrong, it isn't ready.

Older projects that no longer meet the first point can still be listed if they remain
widely referenced — with an explicit deprecation note, as described above.

## Submitting a project you work on

Self-submissions are welcome — plenty of good tools get listed by the people who built
them. Two conditions:

- **Disclose it** in the PR body ("I maintain this" / "submitting on behalf of X").
- **One entry per project, ever.** Not one per category, not one per related repo.

Submissions that are part of a bulk cross-list campaign — the same entry opened against
many awesome lists in a batch — will be closed regardless of the tool's quality. This list
is curated, not indexed.

## How to add a tool

1. Fork this repo and edit [`readme.md`](readme.md).
2. Add **one tool per pull request**.
3. Use this exact format, placed in the correct section. Sections are in curated order,
   not alphabetical — put the entry where it reads sensibly and the maintainer may move it:

   ```
   - [name](https://github.com/owner/repo) ![stars](https://img.shields.io/github/stars/owner/repo?style=flat&label=%E2%98%85&color=2b3137) — Factual one-line description under ~120 characters. `Language`
   ```

4. For non-GitHub or closed-source tools, omit the star badge and add a short `*(note)*` explaining the caveat (e.g. proprietary, archived).
5. Keep descriptions **factual** — what the tool does, not marketing. No "blazingly fast", no superlatives.
6. Make sure links resolve and the tool actually exists and works.

## Pull request quality bar

- The PR title should be `Add <tool>` or `Update <tool>`.
- One logical change per PR.
- Run a quick check that your markdown renders and links work.

By contributing you agree to license your contribution under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
