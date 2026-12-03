---
name: release
description: Prepare a NETSIM release - check CI, ABI and that the Goby3/DCCL it needs are released, bump the version in CMakeLists.txt, commit "Release X.Y.Z", draft the GitHub release notes and the openocean-build debian/changelog PR (dropping packaging workarounds the release fixes), then follow the packages.gobysoft.org and openocean-build releases. The maintainer signs and pushes the tag. Use when asked to make, cut or prepare a NETSIM release.
argument-hint: "[version, e.g. 1.4.0]"
---

# NETSIM release

A release is published two ways, both from the same signed tag:

- **packages.gobysoft.org** (Ubuntu/Debian, `gobysoft-release`): CircleCI's `release-upload` job
  on the tag, with the packaging from https://github.com/GobySoft/netsim-debian.
- **apt.oceansoft.org** (Debian trixie, `release` channel):
  https://github.com/openocean-software/openocean-build, `projects/netsim/`, when a new
  `debian/changelog` entry is merged.

**Never create, sign or push the release tag, and never publish the GitHub release.** The
maintainer signs the tag with their GPG key (openocean-build only builds tags signed by a key in
`projects/netsim/maintainers.yaml`). Stop at each "Maintainer" step and hand over the exact
commands.

## Versions and tags

- Tags are bare versions (`1.4.0`), annotated, signed, message `Release X.Y.Z`.
- The version is `PROJECT_VERSION_MAJOR/MINOR/PATCH` in `CMakeLists.txt`; there is no separate
  version file or release date.
- SOVERSION is `MAJOR.MINOR` (derived in `CMakeLists.txt`). A patch release must keep the ABI of
  its series (`scripts/abi_check.sh`); an ABI break needs a new minor version, and with it a new
  Debian library package `libnetsimMAJOR.MINOR`.
- The release branch is `master` (the default branch).
- No prereleases: openocean-build has no beta channel for netsim (`release.beta_tags` isn't set in
  `projects/netsim/project.yaml`) and the CMake version is numeric only. If the user wants one, say
  so and stop.

## 1. Pick the version and check the branch

1. `git fetch origin --tags --force` and check out an up-to-date `master` with a clean tree.
2. Last release: `git describe --tags --abbrev=0`. Changes since: `git log --oneline <last>..HEAD`.
3. Version: use the argument if given. Otherwise propose one and confirm with the user:
   - `CMakeLists.txt` already ahead of the last tag (e.g. moved to a new minor for an ABI break)
     → that version.
   - Otherwise a patch bump, unless the changes call for a minor (new features / ABI change).
4. Open pull requests into `master`:
   `gh api "repos/GobySoft/netsim/pulls?state=open&base=master&per_page=100" --jq '.[] | "#\(.number) \(.title)"'`.
   List them and ask which (if any) must be merged first. Don't merge them yourself.
5. Open issues labelled or titled as release blockers, and issues fixed since the last release
   that openocean-build works around (see step 7.3): note them for the release notes.

## 2. Check build, tests and ABI

1. CI on the `master` head: `gh api repos/GobySoft/netsim/commits/<sha>/status` (CircleCI) and
   `.../commits/<sha>/check-runs`. Everything must be green, including every `*-deb-build` and
   `amd64-resolute-abi-check`; report anything pending or failed.
2. Build and run the tests locally if the dependencies (Goby3, DCCL, MOOS, JACK) are available
   (`cmake -S . -B build && cmake --build build -j$(nproc) && ctest --test-dir build --output-on-failure`);
   say so if they aren't.
3. For a patch release: `scripts/abi_check.sh` (needs `abidiff`) must exit 0. CircleCI's
   `amd64-resolute-abi-check` also runs on the tag, and `release-upload` won't run without it.
   On a tag the script skips a release tag on HEAD itself (#23) and the step has a 60-minute
   `no_output_timeout`: keep both. Without them a tag compares against itself, builds silently
   for over 10 minutes and times out, which is what held back goby3 3.8.0's upload.
4. openocean-build continuous: netsim's snapshot builds run only when the head changes, so most
   runs have no netsim jobs. Find the latest run that does:

   ```bash
   R=openocean-software/openocean-build
   for id in $(gh api "repos/$R/actions/workflows/continuous.yml/runs?per_page=100" \
       --jq '.workflow_runs[] | select(.conclusion=="success" or .conclusion=="failure") | .id'); do
     out=$(gh api "repos/$R/actions/runs/$id/jobs?per_page=100" --jq '.jobs[] | select(.name|startswith("netsim")) | "\(.conclusion) \(.name)"')
     [ -n "$out" ] && { echo "run $id"; echo "$out"; break; }
   done
   ```

   A failure is often a `debian/patches/` patch that no longer applies because upstream fixed
   what it patched (`dpkg-source: error: ... patch ... subprocess failed` in the build log). The
   release PR removes such patches (7.3), but if snapshots should build before the release, fix
   the patch so it applies to both the last release and `master` in its own PR, and stack the
   release PR on it (7.4).
5. Dependencies: a tag build uses only the **release** repositories, never continuous, so any
   newer Goby3 or DCCL this release needs must already be released in both:
   - **packages.gobysoft.org** (CircleCI tag build): a mini-dinstall tree, one directory per
     distribution, so check the listings:

     ```bash
     for d in resolute noble jammy bookworm; do
       echo "$d: $(curl -sS https://packages.gobysoft.org/ubuntu/release/$d/ | grep -o 'libgoby3-dev_[^"]*_amd64.deb' | sort -uV | tail -1)"
     done
     ```

     If a tagged dependency is missing, its tag pipeline's `release-upload` probably didn't run:
     check that project's CircleCI runs (e.g. `gh/GobySoft/goby3`) for the tag. Don't tag netsim
     until it's there; the netsim tag pipeline would build against the old version.
   - **openocean-build release channel**: the dependency's `release.yml` run must have finished
     (its last job is `Publish <project> <version> to release`). apt.oceansoft.org may be blocked
     from a cloud session; that job's log (`... has been successfully published`) is the evidence
     instead. It must be released in a separate openocean-build PR
     (`ci/project-config release-conflicts` refuses releasing a project with one it build-depends
     on).

   If the user asks to wait for a dependency, check back on a schedule (e.g. `send_later` every
   30–60 minutes) rather than polling, and stop after a few hours with a report.

Stop and report if anything fails.

## 3. Bump the version

1. `CMakeLists.txt`: set `PROJECT_VERSION_MAJOR`, `_MINOR`, `_PATCH` to the new version (usually
   only `_PATCH`, or nothing if `master` is already at the version being released).
2. Optionally, for a minor or major release, ask whether to refresh the source headers' copyright
   years with `scripts/update_copyright.sh` (run from `scripts/`; 1.3.0 did). Review its diff:
   it rewrites every header from `git blame`.
3. Configure once (`cmake -S . -B build`) and check the reported version.
4. Commit only those changes: `Release X.Y.Z` (no other text, matching earlier releases). If
   nothing changed (version already set), there is no release commit: the tag goes on the current
   `master` head.

Where the commit goes:
- **Local session, user can push `master`:** commit on `master` and don't push. The maintainer
  pushes it with the tag (step 5).
- **Cloud session (can't push `master`):** commit on `release-X.Y.Z`, push it, and offer a PR into
  `master` titled `Release X.Y.Z`. The maintainer merges it in GitHub's web UI; the tag goes on
  that PR's `merge_commit_sha` (`gh api repos/GobySoft/netsim/pulls/<n> --jq .merge_commit_sha`).
  Wait for CircleCI on that commit to go green before handing over the tag commands.

## 4. Draft the release notes

Write `release-notes-X.Y.Z.md` to the scratchpad (not the repo). Earlier netsim notes are a single
line (`gh api "repos/GobySoft/netsim/releases?per_page=3"`); use this fuller layout unless the
user prefers that:

- Hand-written sections first, grouped by topic, as needed: `## Features`,
  `## ABI and SOVERSION`, `## Bugs`, `## Build`, `## Packaging`, `## Documentation`: what changed
  for users, one short paragraph each. Call out ABI/SOVERSION changes (new `libnetsimX.Y`
  package name) and anything needing action from users or downstream CMake projects.
- `## Packaging`: the Goby3 and DCCL versions the release is built against (from step 2.5).
- Then `## What's Changed`: one line per PR merged between the last tag and the commit being
  tagged (`git log <last>..<release commit>`),
  `* <title> by @<author> in https://github.com/GobySoft/netsim/pull/<n>`
  (PR numbers from the `Merge pull request #N` subjects; authors from
  `gh api repos/GobySoft/netsim/pulls/<n> --jq .user.login`). List direct commits to `master`
  that weren't in a PR too. A PR still open isn't in the release; if the commit to tag changes
  (a PR merged first), redo this list.
- Last line: `**Full Changelog**: https://github.com/GobySoft/netsim/compare/<last>...<tag>`

Show the notes to the user.

## 5. Maintainer: sign and push the tag

Hand over these, filled in with the release commit's **full hash** (never a branch name such as
`origin/master`, which may be stale in the maintainer's clone):

```bash
git fetch origin master
git tag -s X.Y.Z -m "Release X.Y.Z" <full hash of the release commit>
git push origin X.Y.Z
```

(For a release commit made locally on `master` and not yet pushed, also push the branch:
`git push origin master X.Y.Z`.)

Then wait for the user to say the tag is pushed. Verify with
`gh api repos/GobySoft/netsim/git/ref/tags/X.Y.Z` and check it points at the release commit and
is a signed annotated tag (`gh api repos/GobySoft/netsim/git/tags/<tag-object-sha> --jq .verification`).

Then follow the tag's CircleCI pipeline (`gh/GobySoft/netsim`, tag `X.Y.Z`) to the end:
`amd64-resolute-abi-check`, every `*-deb-build` and `release-upload` (around 30 minutes). On a
failure, the CircleCI MCP's `get_run_failure_report` names the failed step. Once it passes, check
that the packages are listed, e.g.
`curl -sS https://packages.gobysoft.org/ubuntu/release/resolute/ | grep -o 'libnetsimMAJOR.MINOR_X.Y.Z[^"]*_amd64.deb'`
for each of resolute, noble, jammy and bookworm.

If it points anywhere else, stop at once: cancel the tag's CircleCI pipeline before
`release-upload` uploads to packages.gobysoft.org (which won't take a second upload of the same
version), and have the maintainer delete the tag (`git push origin :refs/tags/X.Y.Z`) and re-sign
it on the right hash.

## 6. GitHub release (draft)

Once the tag exists, offer to create a **draft** release from the notes:

```bash
gh api repos/GobySoft/netsim/releases -f tag_name=X.Y.Z -f name="Release X.Y.Z" \
  -F draft=true -F body=@<notes file>
```

Give the user the draft's `html_url`; they review and publish it. Once they say it's published,
check with `gh api repos/GobySoft/netsim/releases/tags/X.Y.Z --jq '"\(.draft) \(.html_url)"'`.

A cloud session can't create or edit releases (the GitHub proxy returns 403). There, send the
notes file to the user to paste into "Draft a new release".

## 7. Packaging

### 7.1 netsim-debian (packages.gobysoft.org)

CircleCI builds the tag with the default branch of `GobySoft/netsim-debian` and writes its own
changelog entry, so there is no changelog to edit. For a new minor version, check that
`control` names the library package `libnetsimMAJOR.MINOR` (in `Package:` and the `Depends` of
`libnetsim-dev` and `netsim-apps`) and that `libnetsimMAJOR.MINOR.install` exists; normally done
when `master` moved to the new SONAME. If not, that's a PR to netsim-debian that must merge
before the tag is pushed (attach the repository with push access first).

### 7.2 openocean-build changelog

In `openocean-software/openocean-build` (default branch `main`), `projects/netsim/`. Merging a
`debian/changelog` change to `main` starts `release.yml`, which fetches the signed tag, builds
every target and waits for approval in the `release` environment. So the PR must merge **after**
the tag is pushed; it can be opened earlier as a draft.

Prepend a `debian/changelog` entry (distribution always `trixie`, maintainer as in the previous
entry, RFC 2822 date):

```
netsim (X.Y.Z-1) trixie; urgency=medium

  * New upstream release X.Y.Z.
  * <packaging changes, if any>

 -- Toby Schneider <toby@gobysoft.org>  <date -R>
```

For a new minor version, check `debian/control` and the `.install` file as in 7.1 (the package
name `libnetsimMAJOR.MINOR` and the `Depends` of `libnetsim-dev` and `netsim-apps`).

### 7.3 Drop workarounds the release fixes

openocean-build carries fixes for upstream bugs until a release contains them. For each, check
whether the new tag fixes it (the upstream issue/PR is usually named in the patch header, the
changelog, or a comment), and remove it in the same PR, with a changelog line per removal:

- `debian/patches/*` and `debian/patches/series` (delete `debian/patches/` if it becomes empty).
  1.4.0 removed `drop-b64-link` (GobySoft/netsim#16) and `protobuf-literal-source-dir-prefix`
  (GobySoft/netsim#17), and with them `debian/patches/`.
- `debian/rules` overrides, e.g. skipped tests.
- `project.yaml` `install_test` workarounds. 1.4.0 dropped the consumer test's own
  `find_package(Boost ...)`, since `netsim-config.cmake` now finds Boost.Serialization
  (GobySoft/netsim#16). It still finds Goby3 first: `netsim-config.cmake` doesn't, and the
  exported targets link it. The PR's install test shows whether the consumer still links.

Patches whose fix isn't in this release stay; check they still apply to the tag
(`quilt push -a` in an unpacked tag with `debian/` copied in, if quilt is available).

### 7.4 Open the PR

1. Check locally if possible: `ci/project-config netsim release-tag` gives `X.Y.Z`, and
   `ci/project-config netsim channel` gives `release`.
2. Push to a branch named `netsim-X.Y.Z` (attach the repository with push access first if needed)
   and open a PR titled `Release netsim X.Y.Z`, as a draft if the tag isn't pushed yet. Its checks
   build and install-test the tag on Ubuntu 26.04, so they fail until the tag exists; they run
   again on the next push to the branch (a rebase, or GitHub's own update after a base PR merges).
3. If another openocean-build PR for netsim must merge first (e.g. a patch fix for the snapshots,
   see 2.4), stack this PR on it: rebase `netsim-X.Y.Z` onto that branch (a patch the other PR
   edits and this one deletes conflicts; keep the deletion), force-push, and set this PR's base to
   that branch (`gh api -X PATCH repos/openocean-software/openocean-build/pulls/<n> -f base=<branch>`).
   Say in the description that the base PR must merge **with a merge commit, not a squash**: after
   a squash, `main` holds its own copy of the edit to the patch this PR deletes, and this PR then
   conflicts. GitHub retargets this PR to `main` when the base branch is deleted on merge.
4. Mark it ready (`gh api -X POST repos/openocean-software/openocean-build/pulls/<n>/ccr/ready_for_review`)
   only when the tag is pushed, its checks have passed on the tag, and the dependencies' openocean
   releases have finished (2.5). Update the description to match: drop "don't merge until the tag"
   and stacking notes once they no longer apply.

Remind the user that after merging they must approve the waiting `release` environment job in
openocean-build's Actions, and that CircleCI's `release-upload` publishes to packages.gobysoft.org
from the tag.

## 8. Follow the openocean-build release

After the PR merges, find its run
(`gh api "repos/openocean-software/openocean-build/actions/workflows/release.yml/runs?per_page=3"`,
titled after the merge commit) and follow it: every `netsim (release) / Build`, the `Install test`
and `Publish netsim X.Y.Z-1 to release`. `.../actions/runs/<id>/pending_deployments` shows whether
it's waiting for approval. If apt.oceansoft.org isn't reachable from the session, the publish job's
log is the evidence: `libnetsimMAJOR.MINOR_X.Y.Z-1_<arch> added` and `Local repo <distro> has been
successfully published` for each distribution.

## Checklist to report at the end

- [ ] Open PRs reviewed
- [ ] CircleCI green, ABI check passed (patch releases), openocean-build continuous green
- [ ] Goby3/DCCL versions needed are on packages.gobysoft.org and in openocean-build's release channel
- [ ] Version bumped in `CMakeLists.txt`, `Release X.Y.Z` committed
- [ ] netsim-debian package name matches the SONAME (minor releases)
- [ ] Tag signed and pushed (maintainer)
- [ ] GitHub release drafted → published (maintainer)
- [ ] CircleCI `release-upload` succeeded, packages listed on packages.gobysoft.org
- [ ] openocean-build PR (changelog + dropped workarounds) merged → `release` environment approved (maintainer)
- [ ] openocean-build `Publish netsim X.Y.Z-1 to release` succeeded for every distribution
