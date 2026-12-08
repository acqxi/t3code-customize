# Porting the patches to a new T3 Code nightly

If the user only asks how to update T3 Code or the patches, do not port anything. Read
[Update in README.md](README.md#update) ([繁體中文](README.zh-TW.md#更新)), run
`t3code-customize status` to find the customized build's version, pick case A or B, and
give every step for that host, including the checks and how to restart T3 Code
(**Settings > About > Restart** where the steps allow it). First find out which machine
the user means: if the name is not this machine (`echo $WSL_DISTRO_NAME`, `hostname`),
look for it in T3's linked environments, and do not apply this machine's versions to it.

These instructions are for a coding agent. A person can follow them too.

There are two versions. The **T3 Code version** (0.1.13) is the official release, and each
one has a patch set in `patches/<T3 Code version>/`: the patches, `base.txt` (the upstream
commit they were made against) and `checks.json`. The **patch version** (`PATCH_VERSION`)
is this repo's own; one patch release covers every T3 Code version in the tree.

The tree holds the sets of the newest three stable T3 Code releases (0.1.12 is the oldest
one so far). They carry the same patches in the same order; a set leaves out a patch only when its release ships the feature, and lists it in the set's `upstream.txt`. The tool picks the set made
for the installed commit, or the closest older one to port from. Upstream moves fast, so a
new release often needs a port. Your job is to carry the patches onto the user's release
with every feature still working.

## Start

1. Run `python t3code-customize build` from this repo on Windows, or
   `python3 ./t3code-customize build` on Linux and macOS. It finds the installed
   application (AppImage, macOS app or Windows executable), reads its exact upstream
   commit, and applies the patches in the private source checkout. Use `--app` for a
   nonstandard installed path. The source checkout is `<cache>/t3code`; platform cache
   locations are in [README.md](README.md#good-to-know), and the build prints its log path.
2. If it reports a conflict, a rebase is stopped in that checkout. If it reports a
   failing test or typecheck, the commits are in place and the checks failed.

## Fix

Work only in that private source checkout and this repo.

- Conflicts: resolve each file, `git add` it, then `git -c core.editor=true rebase --continue`.
  Keep upstream's change and port the patch on top of it. When upstream moved or split
  a file, carry the change to the new location and follow the new APIs.
- Failing checks: fix the relevant commit with `git commit --fixup=<sha>`, then
  `git -c sequence.editor=true rebase -i --autosquash <nightly commit>`. Keep one
  commit per patch.
- If a test file moved upstream, update its path in the set's `checks.json`.
- Keep one feature per patch. If you split, merge, reorder or rename patches, update
  the patch table in [README.md](README.md#the-patches) and
  [README.zh-TW.md](README.zh-TW.md#patch-清單) to match.
- `git log <base>..<nightly commit>` and `git show` explain what changed upstream.
- To install dependencies, use exactly `pnpm install --frozen-lockfile --ignore-scripts`
  in the source checkout, the same as the tool.

Do not drop a patch, delete or weaken a test, or skip a check to get green. If a
feature can't be ported sensibly, stop and explain why.

## Releasing a change to the patches

- Make the change in **every** set in `patches/`, not only the newest. If an older release
  lacks what a feature builds on, say so in the README's version table.
- Raise `PATCH_VERSION`: the last number for fixes, the middle one for features. Until the
  owner has tried the change in the real app and confirmed it, the version is a prerelease,
  such as `1.0.1-alpha.1`; each new build to try raises the alpha number. Tell the owner what
  to try. Only their confirmation makes it `1.0.1`.
- Run `t3code-customize verify`, which checks every set.
- After the owner approves the push, tag the pushed commit `release-<patch version>`
  (confirmed versions only, never an alpha). Never
  move or reuse a pushed tag: `git fetch --tags` then fails in every existing checkout, and
  those stop getting updates.
- For a new stable T3 Code release, add its set and drop the fourth-oldest folder. The tool
  reads a dropped set from the newest release tag that still has it.

## Finish

If `t3code-customize` started you, stop once the tests and typechecks in the set's `checks.json`
pass (run them from the source checkout with `node_modules/.bin/vp test run <files>` and
`node_modules/.bin/effect-tsgo tsrs --noEmit` inside each package directory; older bases used `tsc`). It continues the build itself.

Otherwise run the same Python entry with `build --resume`. It reruns the checks on the checkout as you
left it, builds, installs the result and writes the ported commits to a new set,
`patches/<installed version>/`, keeping the set it came from for older installs. Leave
the checkout clean with no rebase in progress. When the new set is committed, tag the
last commit that still has the previous set as `patches-<previous version>` and remove
that folder from the tree, so only the newest set stays.

End with a short report: what changed upstream, what you changed and in which files,
and whether the final build succeeded. Separate fixture tests, native process
checks and real desktop startup evidence.
