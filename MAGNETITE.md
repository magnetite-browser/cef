# Magnetite's CEF

This fork of [CEF](https://github.com/chromiumembedded/cef) holds
[Magnetite](https://github.com/magnetite-browser/magnetite)'s changes to CEF,
and through CEF to Chromium, one commit per change.
[magnetite-cef](https://github.com/magnetite-browser/magnetite-cef) builds CEF
with them, with the H.264, AAC and HEVC decoders, for every platform Magnetite
ships on.

## Branches

`magnetite/<CEF branch>`, for example `magnetite/8078` (Chromium 156): CEF's
release branch at the commit Magnetite builds, with Magnetite's commits on
top. The default branch is the one being built. `master` is CEF's, as the
fork brought it along.

## How the build takes it

magnetite-cef's `tools/build-cef.sh` pins a commit of this fork
(`CEF_FORK_COMMIT`). It checks CEF out at the upstream commit of the CEF
version it builds (`156.0.31+ge603d97` is `e603d97`) and applies the
difference between that commit and the pinned one. CEF computes its version
from the commit checked out (`tools/cef_version.py`), so the version stays
upstream's, which Magnetite's bindings and checks expect. The build stops if
the pinned commit is not based on that CEF commit.

## What a change looks like

- A change to CEF's own code is a plain commit.
- A change to Chromium is a CEF patch file,
  `patch/patches/magnetite_<name>.patch` (paths without `a/` and `b/`), with
  its entry in `patch/patch.cfg`, as CEF has its own. The entry goes next to
  a related one of CEF's, not at the end of the list, where CEF adds new
  ones.
- Two of our Chromium patches do not change lines within three lines of each
  other. CEF's patcher finds a patch that is in already by applying it in
  reverse with the lines around it, and a second platform that builds in the
  same tree (macOS on Intel, Linux on arm64) runs the patcher once more.
- Each change that Magnetite can ask about has a file
  `magnetite/patches/<name>.md`: what it does, for which platforms, how it
  was tried. The build lists these in the archive's
  `Release/magnetite-patches.txt` as `<name>.patch`, one a line, and Magnetite
  reads from that list what its CEF can do. Renaming such a file breaks that.
- The changes for the Windows build on Linux (the commits `build(windows):
  …`) have no such file. They act only when `MAGNETITE_TARGET_PLATFORM` is
  set, which only that build does: their Chromium patches have
  `'condition': 'MAGNETITE_TARGET_PLATFORM'` in `patch.cfg`, and CEF's tools
  read the variable.

## Making a change

1. A pull request against the branch being built, one commit per change. A
   fix to an existing change is a commit `fixup! <that change's subject>`,
   which is folded into it when the branch moves to a newer CEF.
2. "Rebase and merge", which keeps the commits as they are. A merge commit
   only for taking CEF's own commits (below).
3. In magnetite-cef, a pull request that sets `CEF_FORK_COMMIT` to the new
   commit; after it is merged, a build.

## Moving to a newer CEF

- **A newer version of the same CEF branch:** merge CEF's commit into the
  branch, pin the merge in magnetite-cef and build that CEF version.
- **A new CEF branch:** a new branch `magnetite/<branch>` from CEF's commit,
  with our commits on it (`git rebase --autosquash --onto <CEF commit> <old
  base>` on a copy of the old branch). A Chromium patch that no longer
  applies is refitted in a checkout of that version with CEF's
  `tools/patch_updater.py --resave --patch <name>`; name the patch, since the
  updater ignores `condition` and would resave the Windows ones from a tree
  that does not have them. Then the default branch, magnetite-cef's pin and
  Magnetite's bindings move along.
