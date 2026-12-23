#  Maintaining

The checklist for the recurring maintainer pass. Nothing in it loads
a model. One step restarts a service: step 5 moves this Mac's Ollama
to the pin, and only while no model is loaded.

This is not a fork. Every patch is a commit on an open PR against
ollama/ollama, and the patch set exists only until upstream releases
each one. One patch per PR is the rule.

##  Where things are

| Thing | Where |
| --- | --- |
| Patches, build script, CI | github.com/saxby-tools/ollama-saxby, checked out at `~/Workspaces/ollama-saxby` |
| PR branches | github.com/saxby-tools/ollama, a GitHub fork that exists to hold PR heads; its `main` never gets commits of its own, the upstream branches it was forked with are left alone, and Actions are off |
| Local Ollama clone | `~/Workspaces/ollama`: remote `origin` is ollama/ollama, remote `saxby` is the PR-branch fork, remote `fork` is the older personal fork that still holds the three PRs opened from it |
| Production binary | `~/.local/opt/ollama-saxby/current/bin/ollama`, started by the `local.ollama` LaunchAgent, log at `/opt/homebrew/var/log/ollama.log` |
| `ollama` in the shell | `~/.local/bin/ollama`, a link to the production binary. It sits ahead of Homebrew's `/opt/homebrew/bin/ollama` on the path, so the client is always the build the server runs |

##  Each pass

1. **PR state.** For every file in `patches/`, the `-prNNNNN` suffix
   names its PR. Check each one:

   ```bash
   gh pr list --repo ollama/ollama --author nikolowry --state all
   ```

   Merged: nothing to do; on the next release that contains it, the
   rebase leaves the patch empty and `release-check` drops it. Closed
   without merge: read why, and decide whether to carry it or drop it.
   Conflicting with `main`: merge `origin/main` into the PR branch now;
   do not wait for a release to break the patch. New review comments:
   answer them, fix on the PR branch in `~/Workspaces/ollama`, push to
   the remote that holds that PR's head, then regenerate the patch
   (next section). The PRs do not all live in one fork:
   [`AGENTS.md`](AGENTS.md) has the map.

   Someone else may open a PR against a fork instead of ollama/ollama.
   GitHub sent no notice of the first one, so look:

   ```bash
   gh pr list --repo nikolowry/ollama --state open
   ```

   ```bash
   gh pr list --repo saxby-tools/ollama --state open
   ```

   One that targets a branch behind an open PR of ours is a
   contribution to that PR. Check it against the source it mirrors,
   run the tests on the merged result, and if it is right merge it
   with a merge commit, cut the patch again and credit the author in
   the upstream PR's description. Anything else belongs on
   ollama/ollama: draft the reply that says so and ask before posting
   or closing.

2. **Patch set equals PR set.** `ls patches/` should show one file per
   open PR. Two files with the same suffix mean a review fix was added
   as its own file; cut the PR's whole diff as one commit instead
   ("Adding or regenerating a patch", step 3). A file with no suffix
   is missing its `Ollama-PR:` trailer.

3. **Fork main.** Nothing reads `main` on either fork. A PR is
   compared with ollama/ollama's `main`, and a PR branch is brought up
   to date by merging `origin/main`. A fork whose `main` is behind is
   not a finding and is not reported. The one rule is that it never
   gets commits of its own. To tidy it:

   ```bash
   gh repo sync saxby-tools/ollama --source ollama/ollama
   ```

4. **Release pin.** `ollama.version` is the newest release CI has
   verified. If `release-check` opened an issue in ollama-saxby, a
   patch stopped rebasing onto a new release; see "When a patch
   conflicts" below. Also read the release's changes to the files the
   patches touch even when CI passed: a clean merge does not show that
   a patch still does its job. A llama.cpp bump (`LLAMA_CPP_VERSION`)
   is the usual cause, since several patches mirror its allocation or
   parse its log.

5. **Production version.** This Mac runs the pin, and this step is
   what keeps it there. Do it last, after the pass's final push, and
   do not hand it back as commands to run. Compare the installed build
   and the running server with `ollama.version`:

   ```bash
   ~/.local/opt/ollama-saxby/current/bin/ollama --version
   ```

   ```bash
   curl -s http://127.0.0.1:11434/api/version
   ```

   The version reads `<tag>+saxby.<patch set id>`; the id is a hash of
   the patch files, so a refresh that only renumbers headers changes it
   too. Rebuild and restart when the pin moved or a patch's diff
   changed, not for a header-only refresh.

   **Build.** Two to four minutes at full CPU. It installs into a new
   folder and moves `current`; the old folder stays for rollback, and
   the running server keeps its old binary until restarted:

   ```bash
   ./build.sh
   ```

   Exit 4 means an Xcode update removed the Metal Toolchain. Download
   it, about 840 MB from Apple, and build again. Never pass `--no-mlx`
   to get past it:

   ```bash
   DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
       xcodebuild -downloadComponent MetalToolchain
   ```

   **Restart, only when no model is loaded.** A restart unloads every
   model and cuts off a request in flight:

   ```bash
   curl -s http://127.0.0.1:11434/api/ps
   ```

   `{"models":[]}` means go. Anything else: leave the build installed,
   skip the restart and say so in the report. The installed build and
   the running server then disagree, and the next pass restarts.

   ```bash
   launchctl kickstart -k gui/$(id -u)/local.ollama
   ```

   **Confirm.** `kickstart` reports success even when the launch
   fails, so read the running version afterwards:

   ```bash
   curl -s http://127.0.0.1:11434/api/version
   ```

   Give it 15 seconds before calling it failed. On Nov. 8, 2026, macOS
   refused the first launch of a new build (`OS_REASON_CODESIGNING`,
   launch constraint violation) and launchd started it again 10
   seconds later; issue 2 tracks why.

   **Roll back** if the new build still does not answer after a
   minute. Point `current` at the folder it left, restart, confirm the
   old version answers, and put the failure first in the report with
   the tail of `/opt/homebrew/var/log/ollama.log`:

   ```bash
   ln -sfn <previous folder name> ~/.local/opt/ollama-saxby/current
   ```

   The version check shows the server started. It does not show a
   model loads; this step loads none.

##  Adding or regenerating a patch

1. In `~/Workspaces/ollama`, branch off `origin/main`, commit the
   change, and push the branch to `saxby`.
2. Open the PR with the fork as head:

   ```bash
   gh pr create --repo ollama/ollama --base main --head saxby-tools:<branch>
   ```

3. Cut the patch: the PR's whole diff against `origin/main` as one
   commit, however many commits and merges the branch holds. In
   `~/Workspaces/ollama`:

   ```bash
   git checkout --detach origin/main
   ```

   ```bash
   git merge --squash <branch>
   ```

   Commit it with the PR's title and reasoning as the message, then:

   ```bash
   git format-patch -1 --zero-commit --no-signature \
       -o ~/Workspaces/ollama-saxby/patches
   ```

   Add an `Ollama-PR:` trailer to the patch's commit message, after
   the `Co-Authored-By` line and before the `---`:

   ```
   Ollama-PR: https://github.com/ollama/ollama/pull/<number>
   ```

4. Apply the set and let the refresh name the files:

   ```bash
   ./build.sh --prepare-only --refresh
   ```

   That runs Ollama's `llm` and `server` tests, rewrites `patches/`
   against the pinned tag and adds the `-prNNNNN` suffix from the
   trailer.

   The patch must apply on the pinned release, in its place in the
   set. A PR branch sits on `origin/main`, which may be ahead of the
   pin; if the patch does not apply there, move the pin first with
   `--tag <newer release> --refresh`, or use the conflict steps below.

5. Add a row to the README table, commit one file per commit, push.

##  When a patch conflicts

The alert issue's log names the patch and shows git's conflict.

1. Reproduce it. This leaves the rebase stopped in
   `src/ollama-<tag>`:

   ```bash
   ./build.sh --prepare-only --tag <tag>
   ```

2. Fix it on the PR first, since the patch is that PR's diff: in
   `~/Workspaces/ollama`, merge `origin/main` into the PR branch,
   resolve, add any further fix as a new commit, run
   `go test ./llm ./server`, and push to the remote that holds that
   PR's head ([`AGENTS.md`](AGENTS.md) has the map). Merge, never
   rebase: a pushed PR branch is not rewritten. The PR conflicts with
   `main` for the same reason, so this is owed upstream anyway.

3. Cut the PR's whole diff as one commit ("Adding or regenerating a
   patch", step 3). If it applies on the pinned release, replace its
   file in `patches/` and run:

   ```bash
   ./build.sh --prepare-only --tag <tag> --refresh
   ```

4. If it cannot apply on the old release, resolve inside the stopped
   rebase in `src/ollama-<tag>` so the result matches the PR commit,
   run `git rebase --continue`, then:

   ```bash
   ./build.sh --prepare-only --tag <tag> --resume --refresh
   ```

Either way the refresh moves `ollama.version` to `<tag>`, and the
patches and the pin are committed together.
