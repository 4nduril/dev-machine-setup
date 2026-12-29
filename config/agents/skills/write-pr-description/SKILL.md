---
name: write-pr-description
description: >-
  Write a pull-request description, adding a consumer-first "Suggested review
  path" when the diff is large or scattered. Use when the user asks to "write
  the PR description", "draft the PR body", "create a PR" (and it needs a
  description), or "add a review path" to a PR.
---

# Write a PR description

Produce a PR description that reads well for a reviewer, and — when the diff is
large or scattered — an ordered, **consumer-first "Suggested review path"** so
the reviewer knows where to start instead of following GitHub's alphabetical
file order.

## Defer to the repo's own convention first

Before applying anything below, check the repo for a documented convention:
`AGENTS.md` / `CONTRIBUTING.md` / `.github/pull_request_template.md`. If one
documents a review path, **follow that repo's exact thresholds, wording, and format** —
it may also have a `PreToolUse` hook that blocks `gh pr create` until the
section is present. The guidance here is the default when the repo says nothing.

## Steps

1. **Get the diff.** `git diff --stat $(git merge-base HEAD origin/<base>)..HEAD`
   (base is usually `main`). Read enough of the actual changes to describe them —
   don't summarize from the branch name.
2. **Write the body** the way you normally would: a conceptual summary, the
   changes, testing, and any reviewer notes. Match any repo PR template.
3. **Decide whether a review path applies** (see the gate below). If it does,
   add one **`## Suggested review path`** section. It is purely additive — it
   never replaces your usual structure.
4. **Output** the body to a file (e.g. the scratchpad) and, if the user asked to
   create the PR, `gh pr create --body-file <file>`. A body file keeps the
   heading intact for any enforcement hook.

## When to add a "Suggested review path"

By default, **do not**. Add it only when a reviewer can't easily tell where to
start — concretely, when the substantive changes **span ≥3 areas** *or* touch
**≥7 substantive files**.

- An **area** is the repo's natural unit of grouping: a top-level source module
  (`src/<module>`), a monorepo package, or a route/feature folder — whatever the
  repo uses. Use the repo's own threshold if it documents one.
- **Substantive** excludes tests, stories, lockfiles, generated files,
  vendored/binary assets, config & CI plumbing, and pure renames/deletions.
  Tests are still *referenced* in the path (pointing at what covers each step);
  they just don't count toward the gate.

## How to write it — consumer-first

Write the path **consumer-first**: start where the change is consumed from the
outside, then descend inward through its wiring to the logic underneath,
pointing at tests along the way. Who "the outside" is depends on the change —
but **every step anchors to a file**, because a reviewer navigates by files
(following code references within them), not by prose:

- **UI change → start from the user's perspective.** Begin at the file where a
  user first *reaches* the change, then trace inward the way they arrive. A new
  route, for example: the nav item that links to it (`sidebar.tsx`) → the page
  it opens (`app/create/page.tsx`) → the form that page renders
  (`CreateRunForm.tsx`) → the logic underneath. The reviewer walks in the way a
  user arrives.
- **No UI → the consumer is programmatic.** Start at the public exports / props
  / call-site contract — what a caller can now do and must provide — then how
  that contract is wired up and computed.

Rules for each path:

- **One bold role label per step** (`**Entry — path**`, `**Widget — path**`,
  `**Core — path**`), then a phrase saying what it does **and why it's on the
  path** — not just a label.
- **Anchor to files and concepts, never line numbers** (they rot on rebase).
- **Point at tests** for a step where it helps (`(test: Foo.spec.ts)`).
- End with a **`Skip:`** line naming the bulk/plumbing a reviewer can ignore
  (stories, config, lockfile, generated files).

**Default direction is surface → wiring → core.** The one exception: a **pure
internal refactor with no surface change** — there's no meaningful contract to
start from, so core-first reads better. Use it explicitly and say why in the
intro line.

## Examples

### UI change — start where a user meets it

    ## Suggested review path

    Follow the change the way a user meets it, then inward.

    1. **Entry — `src/viewer/WebWSIViewer.tsx`** — the new toolbar toggle a
       user clicks to reveal the results panel; where the feature is first
       encountered.
    2. **Widget — `src/widgets/AnalysisResultsPanel.tsx`** — the panel that
       opens and the props it accepts. (test: AnalysisResultsPanel.spec.tsx)
    3. **Core — `src/layers/buildPolygonLayer.ts`** — how the polygons the
       panel toggles are actually built and rendered.

    **Skip:** stories, config, and the lockfile.

### No UI — start at the public contract

    ## Suggested review path

    Start at what the library now exposes, then follow it inward to how it works.

    1. **Public surface — `src/index.ts`, `src/minimap/index.ts`** — what a
       consumer can now import and mount; start here to see the new API shape.
    2. **Wiring — `src/viewer/WebWSIViewer.tsx`** — where the minimap mounts
       into the viewer and the exported surface is actually consumed.
    3. **State — `src/hooks/useControlledState.ts`** — the controlled/
       uncontrolled contract the widget drives. (test: useControlledState.spec.ts)
    4. **Core — `src/minimap/resolveOrthographicZoom.ts`,
       `src/minimap/computeImageFitViewState.ts`** — the pure viewState math
       underneath; how the behavior above is actually computed.

    **Skip:** stories, config, and the lockfile.
