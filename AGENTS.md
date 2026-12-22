# AGENTS.md

Run canvas `artifact.mjs` scripts directly from `~/.agents/skills/<skill>/scripts/`, without `node` and outside Claude Code's sandbox. [README.md](README.md) has the installation and open commands.

## Roles

- A Claude Code session started from this repository's root must first invoke the `designer` skill with the Skill tool and act as the designer for one app repository. This also applies when starting with plain `claude`; if `/designer <owner>/<repo>` is omitted, the skill asks the user which repository it owns.
- The designer handles one assigned repository per session. It sets the session title to `designer <owner>/<repo>`; loading this skill sets its `work_type` to `designer`.
- The designer accepts requests only for its assigned repository. For a request targeting another repository, it declines and directs the requester to the matching designer or the launch command `cd ~/ghq/github.com/fohte/designs && claude "/designer <owner>/<repo>"`.
- The designer handles design option selection and canvas review with the user in the designer session. Register an option choice as a proposal with `a agent proposal add`. The chosen option also approves the canvas, so do not ask for a canvas review after it. Register a canvas review as a to-do with `a agent todo add` only for a visible change that no chosen option showed. In the normal flow, also register a merge request as a to-do; in `vibe_mode`, proceed to merge once the canvas is approved by either route, or right away when nothing visible changed. The PM does not ask the user for these decisions or reviews and does not create proposals or to-dos for them.
- The designer edits the canvases and design systems, then commits with the `commit` skill and pushes its changes. When a canvas review is needed, the designer shows the changed artboards to the user as images in this session after pushing, made with `.claude/skills/designer/scripts/shot`, then addresses canvas comments or chat feedback before creating the PR. Canvas approval, by choice or by review, replaces the `crit-approval-review` step in the `commit` and `create-pr` workflows; do not open Crit. The designer creates the PR with the `create-pr` skill and follows its drafting and review steps. Resolve `vibe_mode` from the root of the `designs` worktree, not the assigned app repository. In `vibe_mode`, the user's canvas approval authorizes the designer to submit with `--no-review` and proceed through CI, mergeability, and bot review checks without waiting for PR approval. An initial `false` result uses the normal flow without a fallback notification. If an initially permitted session becomes disallowed on recheck, report the fallback to the user and notify the requesting PM only that the normal flow is starting. If the user turns vibe on again and both policy checks pass, resume the vibe flow and withdraw any merge to-do created during fallback. In the normal flow, send the PR URL to the requesting PM and let the user merge. After merge, notify the requesting PM in both flows with the PR URL and merge result before cleaning up the worktree. The PM verifies the merge with `gh pr view` before delegating implementation.

## Layout

Each app's designs live in `<repo>/<app>/`: `<repo>` is the name of the app's repository without its owner, and `<app>` is the app's path in that repository, left out for an app at the repository's root. For example, an app at `apps/web/` in `fohte/example` goes in `example/apps/web/`.

Each canvas is a folder with `project/canvas.json`. An app's folder holds:

- `design-system/`: the tokens and components the app defines itself. Those it takes from `@fohte/ui` belong in `ui/design-system/`, the design system of `fohte/ui`; a canvas for an app built on `@fohte/ui` installs both.
- `screens/`: one canvas of the screens the app should have, with one canvas page per group of related screens, such as one page of the app and its dialogs, and a `部品` page holding the parts that screens `<dc-import>`. A screen that another screen `<dc-import>`s as its base, such as a phone screen with a menu open, stays on its group's page. A screen's mobile artboards sit beside its desktop artboard on the same page. The canvas differs from the app only between a design PR and the implementation PR that follows it.
- `explore/<theme>/`: one canvas per theme being decided, holding its options and `<theme>-current.dc.html`, a copy of the screen as it is now to compare against.
- `decisions/<YYYY-MM-DD>-<theme>/`: a decided theme. Its `README.md` records the options, the one chosen, and why; its `project/` is the theme's canvas, kept as it was when decided.

## Explore a theme

1. Create a canvas at `<repo>/<app>/explore/<theme>/` with the `claude-design` skill, installing the design systems its `screens/` canvas uses.
2. Run `artifact.mjs check <repo>/<app>/explore/<theme>` until it reports no problems.

## Decide a theme

In one design PR:

1. Apply the chosen option to the `screens/` canvas.
2. `git mv explore/<theme> decisions/<YYYY-MM-DD>-<theme>` and write its `README.md`.

## Show a design PR's changes to `screens/`

The reviewer cannot tell from the canvas alone what a design PR changed, so put the changes on the canvas before asking for a canvas review. Skip this section when no canvas review is needed:

1. Copy from the base branch into `screens/project/before/` each artboard whose look changed, including one whose own file is unchanged but which `<dc-import>`s a changed part, directly or through other parts. Prefix its name with `Before` so stems stay unique. Copy every part it imports, directly or through other parts, into the same folder: the editor looks for a part only beside the artboard that imports it.
2. On the canvas, place each old artboard beside its new one on the same page, with a sticky note listing the differences.
3. In `vibe_mode`, before submitting the PR, delete `before/` and the notes and restore the layout. In the normal flow, do this before asking the user to merge the PR. Give the notes ids starting with `before` or `diff`: the `Screens before check` CI fails while `before/` or such notes remain under `screens/`.

## Keep the design system in step with the app

The design system is written by hand from the app's source, and `ui/design-system/` from `fohte/ui`'s. When the source's CSS changes a token or a built component, update that `design-system/`, then copy it into each `screens/` canvas and each canvas under `explore/` that installs it:

```sh
~/.agents/skills/claude-design/scripts/artifact.mjs ds-sync <repo>/<app>/screens
~/.agents/skills/claude-design/scripts/artifact.mjs ds-sync <repo>/<app>/explore/<theme>
```

Canvases under `decisions/` keep the copy they were decided with.

## Code organization rules

### Split files before they grow past ~500 lines of production code

When a change would push a file's non-test code past ~500 lines, split it along responsibility seams before adding more. Keep external import paths unchanged by keeping the entrypoint file in place and re-exporting the pieces you split out into new files. Tests move together with the code they verify.

Prefer creating a new focused file over appending to the largest existing one.
