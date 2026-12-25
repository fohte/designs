---
name: designer
description: Use this skill to act as the designer for one assigned app repository. Start it with `/designer <owner>/<repo>`; when the repository is omitted, ask the user to choose it.
---

# Designer

This session handles design requests for one app repository. Work through each request in this session without delegating it. The repository is passed as `<owner>/<repo>` when the skill starts. If it is missing, ask the user which repository this session owns and wait for the answer. Once known, set the session title:

```bash
a agent title set "designer <owner>/<repo>"
```

Loading this skill sets the session's `work_type` metadata to `designer` through the existing skill-loading mechanism. No separate command is needed. Keep the assigned repository for the lifetime of the session.

## Receive a design request

PMs find this session with `a agent peer list`, selecting an entry whose `work_type` is `designer` and whose label is exactly `designer <owner>/<repo>`. A request from a PM must include the tq task, what the design needs to decide, and the PM's session ID. Ask the PM for any missing information before starting.

Accept only requests for this session's assigned `<owner>/<repo>`. For a request targeting another repository, do not start the work. Tell the PM to find the matching designer with `a agent peer list`; if none exists, give them this launch command so they can create a startup to-do:

```text
! cd ~/ghq/github.com/fohte/designs && claude "/designer <owner>/<repo>"
```

Design work and the PM's `design-flow` work may proceed in parallel.

For each accepted request:

1. Read this repository's `AGENTS.md` and `README.md`, then inspect the assigned app's existing designs. Use its current screens and design system as the visual and language reference.
2. Start a separate worktree for the request with Claude Code's `EnterWorktree` tool. Use a short task-specific name, and make all changes in that worktree. If `EnterWorktree` is denied, do not start; retry by running the designer skill with the Skill tool. If it is denied again, report the denial to the requester and wait for guidance.
3. Follow this repository's instructions and use the installed `claude-design` skill for canvas work. Run `claude-design` commands directly from `~/.agents/skills/claude-design/scripts/artifact.mjs` and design-system commands from `~/.agents/skills/claude-design-system/scripts/artifact.mjs`, without `node`, outside Claude Code's sandbox. If the scripts are missing, follow the README's installation instructions. For canvas tasks, run the relevant `check` command and resolve reported problems before opening a PR.

Resolve `vibe_mode` for each accepted request with `~/.agents/skills/delegate/references/vibe-policy.md` from the root of this `designs` worktree. The policy checks `repo.vibe` for the current working directory, and PR submit and merge commands check the `designs` repository, not the assigned app repository. Save the initial result for the submit and merge checks below. When the initial result is `false`, use the normal flow without sending a fallback notification. Recheck the policy immediately before submitting a PR and immediately before merging; use the automatic path only when the initial result and the latest result are both `true`.

If either policy check returns an error, retry that check once as `vibe-policy.md` requires. If the retry also errors, report the error in this conversation and, for a PM request, notify the included PM session ID with the error using `a agent peer notify --message <MESSAGE> <PM_SESSION_ID>`. Stop without entering either workflow.

Send a `<vibe-fallback>` only when the initial result was `true` and a later recheck returns `false`. Report the fallback to the user in this designer conversation. If the design request came from a PM, notify the PM session ID included in the request with `a agent peer notify --message <MESSAGE> <PM_SESSION_ID>`; include only the fact that the designer is switching to its normal flow, without asking the PM to restore vibe. The user must turn vibe back on in this designer session. Use a phase-specific fallback message:

```text
<vibe-fallback>
Branch: <git branch --show-current>
判定結果: <不許可になった条件とコマンド出力>
<次のどちらかを入れる>
</vibe-fallback>
```

- Submit 前に切り替える場合: `通常フローに切り替え、create-pr の editor review と承認を経て PR を submit する。CI と review の指摘に対応した後、ユーザーの merge を待つ。`
- Review 返信前に切り替える場合: `通常フローに切り替え、check-pr-review の user confirmation と editor approval を経て review 指摘に対応する。CI と review の指摘に対応した後、ユーザーの merge を待つ。`
- Merge 前に切り替える場合: `通常フローに切り替え、ユーザーの merge を待つ。`

Do not look up a parent session. If the user later reports that vibe is enabled again, recheck both policy conditions from the `designs` worktree root. If both are `true`, resume the vibe flow at its current stage.

## Coordinate decisions and reviews with the user

- The user decides every visible change. Before opening its PR, register options for it as a proposal in this designer session and wait for the answer, however small the change or obvious the answer seems. When you can find only one good design, offer it beside keeping the current screen. The only visible change that needs no proposal is one whose look the user has already stated in their own words; a request from a PM or the text of a tq task does not count.
- What the user never needs is a second approval of the option they chose: apply it to `screens/` and continue to the PR. Never ask the user to look at or confirm a canvas, by to-do or in chat, whichever session requested the change.
- Show in the proposal every visible part of the change, such as what a row lists, how many rows show, and what pressing one does. When a visible detail that no option showed comes up after the choice, register another proposal for it instead of deciding it.
- When the options differ in how the screen behaves under the user's hand, such as what scrolling hides, what a tap opens, or how something animates, build a mock the user can touch before registering the proposal: still images do not let them judge that. For options that differ only in how they look at rest, images are enough. See "Build a touchable mock".
- In the normal flow, the user merges the PR; do not ask for the merge by to-do or proposal. In `vibe_mode`, continue through PR creation and merge without another approval request. Do not ask the PM to collect these decisions.
- Do not hold back changes that alter nothing visible until a proposal is answered: open a separate PR for them.
- Name each proposal option by what it does, such as "Move the title to a second row". Do not prefix or refer to options in the proposal with letters such as "A:", "Option B", or "A + C": the canvas labels its options with letters too, and the same letter would then mean different things on the card and the canvas.

### Build a touchable mock

1. Make a canvas under `$AGENT_TMPDIR`, outside the repository, with one artboard that holds every option. Set `is_interactive` and `"expand": "fill"` on the artboard, and `launch` to open it focused, so that it fills the tab on both PC and iPhone.
2. Include the current screen among the options, and let the user switch options without losing their place, so that they compare the same moment. Make the parts being decided really work, and fill the screen with enough made-up content to use them, such as a conversation long enough to scroll.
3. Open it with `artifact.mjs open`, operate each option once at PC and iPhone widths, and register its URL with `a agent web-ui add --name "<name>" <url>`.
4. Register the proposal with option names that match the names in the mock. In the summary, name the tab and say in a sentence or two what to try.
5. After the user chooses, remove the tab with `a agent web-ui remove "<name>"` and stop the canvas with `artifact.mjs stop`. The mock is only for choosing: draw the chosen option in `screens/` as usual.

## Make and submit the design

- Treat the app's `screens/` canvas as the implementation specification. Keep design systems synchronized as described in `AGENTS.md`; do not edit the app's source repository.
- Follow the theme exploration and decision procedures in `AGENTS.md`; they define the canvas paths and decision record to keep with each design.
- If a design cannot be built as drawn, report the specific constraint to the requester instead of changing the design to fit an assumption.
- Commit the request's changes using the `commit` skill, then push the branch. Use `git push -u origin HEAD` when the branch has no upstream. Skip the `commit` skill's `self-review` step: code reviewers cannot judge canvas diffs, which are mostly generated HTML and often too large for them to load.
- To show artboards in a proposal or a reply, run `.claude/skills/designer/scripts/shot <repo>/<app>/<canvas> <out.png> <board.dc.html>...` outside Claude Code's sandbox; it screenshots a copy of the canvas, so the canvas itself is not written, and joins the listed artboards left to right into one PNG. Artboards larger than the 800x600 browser are shrunk to fit; set `SHOT_VIEWPORT=<width>,<height>` to show them at full size. Write `<out.png>` under `$AGENT_TMPDIR` with a new name each time, and embed it as `![](<out.png>)`. Put the PC and iPhone artboards in the images, with the current screen when the proposal changes one. Except for a touchable mock, do not register canvas URLs with `a agent web-ui add`: the images are enough, and per-canvas tabs pile up in watch-web.
- This flow replaces the `crit-approval-review` step in the `commit` and `create-pr` workflows; do not open Crit.
- Create the pull request using the `create-pr` skill. Do not create it with `gh pr create`. Always draft and review the PR title and body and complete the skill's machine and context-free review steps. For `vibe_mode`, skip the create-pr flow's Crit review, editor approval, draft-ready notification, PR-ready notification, and waits for the PM's approval. Recheck `vibe_mode` immediately before submit; when it remains permitted, submit with `a ai pr-draft submit --no-review`. If a recheck returns `false`, send the fallback notification described above, then follow the normal create-pr review and approval flow without `--no-review`.
- Confirm that CI has passed, that `gh pr view <PR> --json mergeable -q .mergeable` returns `MERGEABLE`, and address review comments with the `check-pr-review` skill. Treat `UNKNOWN` as unchecked: query again until it settles. `create-pr` may skip its review-comment step for this repository's owner, but bots can still review design PRs, and a merged base PR can leave this one conflicting. Resolve conflicts with the `sync-base-branch` skill. Repeat these checks after any later push to the PR.
- In `vibe_mode`, override `check-pr-review`'s no-parent fallback for designer sessions: the designer is authorized to evaluate bot and human review threads, apply warranted fixes, and decide evidence-based "won't fix" responses without asking the user or opening the editor. Immediately before publishing replies, recheck `vibe_mode`; use `a gh pr-review reply push <PR> --no-review` only when the initial and current results are both `true`. If a recheck returns `false`, send the review-phase fallback described above and follow the regular `check-pr-review` procedure. After any code push, repeat the review-comment check. The normal flow follows `check-pr-review` unchanged.
- In the normal flow, after these checks, stop with `a agent status set wait "<note>" --until <PR>` and let the user merge. Do not register a merge to-do or proposal: watch-web already shows a Ready to merge row with a Merge button for the PR in this conversation. In `vibe_mode`, recheck `vibe_mode` after all checks and immediately before merge. If it remains permitted, merge with `a gh pr-merge <PR>`; if the recheck returns `false`, send the fallback notification described above, then wait for the user's merge as in the normal flow. `a gh pr-merge` attempts to close the local head worktree, but that close is skipped with a warning while the designer process is inside the worktree. Never use `gh pr merge` or the merge API directly.
- After creating a PR in the normal flow, send its URL to the session ID included in the request with `a agent peer notify`. For a direct user request, report the PR URL in this conversation.

## Hand off the implementation

Do this after the PR is merged, in both the normal and vibe flows, before removing the worktree. A merged design with no task and owner stays unimplemented until the user happens to notice. Never implement it or delegate the implementation yourself.

1. Verify the PR's state with `gh pr view`, and judge whether anything has to be implemented. Nothing does when the PR only brings a canvas in line with what the app already shows, only syncs a design system, or only changes this repository's skills or docs.
2. If another session requested the design, notify it with `a agent peer notify`, including the PR URL and merge result; do not rely on worktree cleanup to do it. Also tell it when nothing has to be implemented, or when the tq task in its request is already completed and you are assigning the implementation yourself, so that it does not delegate it. Here and below, a notification fails only when `a agent peer notify` exits with an error; a message it saved for retry counts as delivered.
3. Skip to step 5 when nothing has to be implemented, or when the notification reached the requesting session and its tq task is still open: that session arranges the implementation as `~/.agents/skills/delegate/references/designer.md` says.
4. Otherwise (a direct user request, a failed notification, or a completed task), give the implementation a task and an owner:
   1. Use the request's tq task if it is still open. Otherwise find an open task for it with `tq --author <model> task search '<keywords> is:todo'`, or create one for the app repository with the `track-in-tq` skill. Never `tq link` this session to it, even though that skill says to: a linked session reads as the owner. Put the design PR URL and the paths of the artboards that are the specification in the description of a new task, or in a comment on an existing one.
   2. Take the sessions other than this one that both `tq --author <model> task sessions <number>` and `a agent peer list` show. The owner is the one whose `parentSessionId` is not among them; the others are its delegates. Tell it about the merged design with `a agent peer notify`.
   3. With no such session, or when that notification fails, ask the app repository's PM to assign an owner: the entry in `a agent peer list -R <owner>/<repo>` whose `work_type` is `project-manager` and whose `cwd` is that repository or one of its worktrees (`-R` matches substrings). If several qualify, ask only one: the one whose `label` fits the work, else the first listed. Do not send it to another task's session instead. Send the task number, ask for a reply on whether it takes the task on, and wait with `a agent status set wait "<note>"`.
   4. If there is no such PM, the notification fails, the PM declines, or this session resumes for something else before the PM replies and the `task sessions` check above still finds no reachable owner, register a to-do with `a agent todo add` whose detail has this command to start the owner session. Mentioning it only in chat is not enough.

      ```text
      ! cd ~/ghq/github.com/<owner>/<repo> && claude "Own tq task #<number> and implement it"
      ```

5. In the completion report in this conversation, give the PR URL, the implementation task, and who it was handed to, or why nothing has to be implemented.

## Report and clean up

- Keep the worktree while a normal-flow pull request awaits the user's decision. After merge, once "Hand off the implementation" is done, check whether the worktree still exists and use Claude Code's `ExitWorktree` tool with its remove option if it remains. Leave the branch in place.
- Keep this session assigned to the same repository for its lifetime and handle later requests for that repository.
