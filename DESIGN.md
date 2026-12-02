# SDK release → private runner-agent → web-content API Reference

> Current design and implementation status: 2026-10-27.
>
> The implementation source of truth is:
>
> ```text
> .github/workflows/update-sdk-api-reference.yaml
> ```
>
> This document describes why that workflow is structured this way, how SDK repositories trigger it,
> which parts have already been deployed, and which operational gaps remain.

## Goal

When a supported Milvus SDK publishes a release tag, the SDK repository sends a minimal
`repository_dispatch` event to the private orchestrator repository:

```text
yhmo/runner-agent
```

The private repository starts a GitHub Actions runner, validates and pins the exact SDK release,
installs the Milvus skills, runs opencode against a shallow checkout of the current
`milvus-io/web-content` master, and republishes a restricted patch as a personal-account PR. The
same workflow creates and immediately rebase-merges that PR.

The receiver supports all current Milvus SDK families:

```text
pymilvus
java
go
cpp
rust
csharp
node
```

It has two trigger modes:

```text
repository_dispatch  exact release tag from an SDK repository
workflow_dispatch    operator selects SDK + release line; runner resolves latest stable tag
```

## Responsibility and trust boundaries

```text
public SDK repository
  ├─ validates that the tag push happened in the canonical repository
  ├─ resolves the exact tag commit
  ├─ stores only PRIVATE_DISPATCH_TOKEN
  └─ calls repository_dispatch on yhmo/runner-agent

yhmo/runner-agent
  ├─ stores OPENCODE_* secrets
  ├─ stores WEB_CONTENT_PERSONAL_PAT
  ├─ validates SDK, source repository, release line, tag, and commit
  ├─ installs skills and runs opencode
  ├─ exports a release-line-restricted patch
  └─ creates and merges the web-content PR as the maintainer's personal account

milvus-io/web-content
  └─ stores no model credentials and runs no opencode; it only receives API Reference PRs
```

This split keeps the LLM key out of both the public SDK repositories and web-content. The workflow
that can read the model credentials exists only on the default branch of the private repository.

The boundary is not absolute. A malicious workflow merged to `runner-agent/main` could read its
secrets, and SDK/web-content/skills content can still attempt prompt injection. The design therefore
combines secret isolation, exact source pinning, patch restrictions, short-lived credentials, model
quota controls, and auditability.

## Supported SDK mapping

The receiver normalizes both short SDK names and the legacy full names used by the first four
senders:

| Receiver SDK | Legacy alias | Canonical source repository | Skill name | Normal release tags |
|---|---|---|---|---|
| `pymilvus` | `milvus-sdk-python` | `milvus-io/pymilvus` | `pymilvus` | `vX.Y.Z` |
| `java` | `milvus-sdk-java` | `milvus-io/milvus-sdk-java` | `milvus-sdk-java` | `vX.Y.Z` |
| `go` | `milvus-sdk-go` | `milvus-io/milvus` | `milvus-sdk-go` | `client/vX.Y.Z` |
| `cpp` | `milvus-sdk-cpp` | `milvus-io/milvus-sdk-cpp` | `milvus-sdk-cpp` | `vX.Y.Z` |
| `rust` | `milvus-sdk-rust` | `milvus-io/milvus-sdk-rust` | `milvus-sdk-rust` | `vX.Y.Z` |
| `csharp` | `milvus-sdk-csharp` | `milvus-io/milvus-sdk-csharp` | `milvus-sdk-csharp` | `vX.Y.Z`, including preview suffixes |
| `node` | `milvus-sdk-node` | `milvus-io/milvus-sdk-node` | `milvus-sdk-node` | `vX.Y.Z` |

Go is special because the Go SDK is maintained under `client/` in the Milvus server repository. Its
Go SDK release tags use the `client/vX.Y.Z` prefix; ordinary Milvus server `vX.Y.Z` tags must not be
treated as Go SDK releases.

## Release-line selection

Manual runs expose two choices:

```text
SDK:          pymilvus / java / go / cpp / rust / csharp / node
release_line: 3.1 / 3.0 / 2.6
```

There is deliberately no manual tag input. A manual run always resolves the newest stable tag within
the selected release line.

GitHub Actions `workflow_dispatch` choice values are static and cannot be populated dynamically from
another repository when the Run workflow form is opened. The design therefore uses:

```text
static SDK/release-line choices
  -> receiver resolves the exact latest tag at run start
  -> GitHub API pins the exact commit
  -> skill resolver checks out that exact tag
```

The current release-line choices are:

```text
3.1
3.0
2.6
```

`3.1` is preconfigured for future use. Selecting a line that a particular SDK has not published
fails during validation with an error such as:

```text
no stable release tag found for 3.1
```

The run does not fall back to another release line and does not start opencode.

### Exact-tag mode

`repository_dispatch` events continue to carry the exact released tag:

```json
{
  "event_type": "sdk-release",
  "client_payload": {
    "sdk": "rust",
    "tag": "v3.0.3",
    "commit": "26631bf3a24b691df2207c76bc180d23fae91619",
    "source_repo": "milvus-io/milvus-sdk-rust"
  }
}
```

For an automatic dispatch, the receiver derives the release line from the tag's major and minor
version. It does not need a separate `release_line` payload field. After validating the exact tag
and commit, the receiver also resolves the latest stable tag in that line. An incoming automatic tag
older than that line latest is skipped successfully; it does not roll the shared documentation line
backward.

## Receiver workflow

The receiver lives at:

```text
.github/workflows/update-sdk-api-reference.yaml
```

### 1. Validate and pin the target

For every run, the receiver:

1. Normalizes the SDK name.
2. Maps it to exactly one canonical source repository.
3. Rejects malformed tag names.
4. Derives the release line from the tag.
5. For manual runs, resolves the latest stable tag in the selected line.
6. Queries GitHub for the tag's actual commit SHA.
7. Compares an automatic dispatch's supplied commit with that SHA.
8. For automatic dispatches, resolves the selected line's latest stable tag and rejects stale work
   as a successful skip.
9. Publishes the selected `SDK`, `TAG`, `COMMIT`, `SOURCE_REPO`, skill name, release line, and
   documentation directory to subsequent steps.

Manual latest-tag resolution uses `git ls-remote --tags`, not model judgment. It accepts only stable
release forms:

```text
Go:    client/vMAJOR.MINOR.PATCH
Other: vMAJOR.MINOR.PATCH
```

It excludes prerelease, beta, RC, and development suffixes and chooses the largest semantic version
within the selected major/minor line.

Automatic exact-tag events use the same line-latest calculation as a monotonic guard. For example,
if a repository's stable line latest is `v3.0.2`, a later dispatch for `v3.0.1` exits successfully
without running opencode:

```text
Skipped stale <sdk> v3.0.1; current 3.0 line latest is v3.0.2.
```

An equal or newer stable tag proceeds. A prerelease with the same numeric version as the stable
line latest is also considered stale, while a prerelease with a higher numeric patch than the known
stable latest may proceed.

### 2. Install language toolchain and skills

The runner installs the required language toolchain conditionally:

| SDK | Additional setup |
|---|---|
| Java | Temurin 8 |
| Rust | stable Rust via a plain `rustup toolchain install` run step (no third-party action) |
| PyMilvus | Python 3.11 |
| Go | stable Go |
| C# | .NET 8.x |
| C++ / Node | use the preinstalled runner toolchain; Node is also installed for opencode |

It clones `yhmo/milvus-skills` over public HTTPS and executes:

```bash
./install.sh
```

This symlinks skills into opencode's skill directory. Because the repository is public, no SSH
deploy key or `MILVUS_SKILLS_DEPLOY_KEY` secret is required. The docs flow tracks the mutable
default branch of `milvus-skills`.

### 3. Resolve the exact SDK checkout

The workflow does not manually clone the SDK repository. It invokes the selected skill's resolver:

```bash
python3 \
  "$HOME/.config/opencode/skills/${SKILL_NAME}/scripts/resolve_repo.py" \
  --sdk "$SDK" \
  --branch "$TAG"
```

The helper automatically performs a depth-1 clone of the canonical repository when no valid local
checkout exists. The receiver requires all of the following:

```text
resolver.repository == selected canonical repository
resolver.commit     == pinned tag commit
```

The resolver's returned path is exported as `SDK_REPO_DIR`, and the prompt refers to that exact
checkout.

### 4. Clone web-content and run opencode

The first web-content clone is always the current tip of master:

```bash
git clone --depth 1 --branch master --single-branch \
  https://github.com/milvus-io/web-content.git
```

The workflow combines `ci/opencode.base.json` with:

```text
OPENCODE_BASE_URL
OPENCODE_API_KEY
OPENCODE_MODEL
```

The resulting model configuration is passed through a masked GitHub environment value. opencode runs
inside the web-content checkout:

```bash
opencode run \
  --dir "$GITHUB_WORKSPACE/web-content" \
  --auto \
  --model "$OPENCODE_FULL_MODEL" \
  "$PROMPT"
```

The prompt explicitly identifies:

```text
SDK label
selected release line
exact tag
exact SDK checkout path and commit
single allowed documentation-line directory
```

For example, a Java 3.0 run may modify only:

```text
API_Reference/milvus-sdk-java/v3.0.x/
```

A Rust 2.6 run may modify only:

```text
API_Reference/milvus-sdk-rust/v2.6.x/
```

### 5. Export a restricted patch

After opencode exits, the receiver runs:

```bash
git add --intent-to-add -- API_Reference
```

It then rejects every changed path outside:

```text
API_Reference/<sdk-label>/v<release-line>.x/
```

This is stricter than the original design, which allowed any path under `API_Reference/`. The current
guard prevents the model from changing another SDK, another release line, repository metadata, or
any non-documentation file.

Only a binary patch for the selected documentation line is written to:

```text
$RUNNER_TEMP/api-reference.patch
```

If the patch is empty, the workflow records "No API Reference changes" and exits successfully.

### 6. Republish from a clean clone

The opencode working tree and its `.git` directory are never reused for publication. The trusted
publication step performs a second shallow clone of current `web-content/master`, then:

```text
git apply --check
git apply
git checkout -b <unique-branch>
git add <selected-doc-line-directory>
git commit --no-verify -s
git push
gh pr create
gh pr merge --rebase --delete-branch
```

The second clone protects the publication token from Git configuration or hooks modified in the
opencode workspace. `git apply --check` also causes a safe failure if web-content master changed
incompatible files between the generation and publication clones.

## SDK sender workflows

### Common behavior

Implemented senders live in the SDK repositories as:

```text
.github/workflows/notify-runner-agent.yaml
```

They have two triggers:

```yaml
on:
  push:
    tags:
      - 'v*.*.*'

  workflow_dispatch:
```

The tag trigger sends:

```text
event_type   = sdk-release
sdk          = short receiver SDK name
tag          = github.ref_name
commit       = github.sha
source_repo  = canonical source repository
```

The manual trigger accepts an existing exact tag and full commit SHA. It is used to validate the
dispatch token and receiver integration without creating or moving a release tag.

The receiver accepts an automatic exact tag only when it is current for its release line. Re-pushing
an older patch tag after a newer stable release produces a successful skip rather than downgrading
the shared `vX.Y.x` documentation directory.

The sender performs these checks:

1. The canonical repository guard passes.
2. `PRIVATE_DISPATCH_TOKEN` is configured.
3. The tag matches the SDK's expected format.
4. The commit is a full SHA.
5. The dispatch API call succeeds.

A repository-dispatch PAT is required because events generated by a job's default `GITHUB_TOKEN`
do not trigger a workflow in another repository.

### Important tag/commit rule

For a pushed tag, GitHub runs the workflow file present at the commit pointed to by that tag. A
sender workflow merged after an existing tag was cut does not retroactively trigger that old tag.

Future release tags must point to commits that contain `notify-runner-agent.yaml`.

### Implemented repository status

| SDK repository | Implemented release branches | Sender status |
|---|---|---|
| `milvus-io/milvus-sdk-java` | `master`, `3.0`, `2.6` | deployed and token configured |
| `milvus-io/milvus-sdk-cpp` | `master`, `2.6` | deployed and token configured |
| `milvus-io/milvus-sdk-rust` | `main`, `2.6` | deployed and token configured |
| `milvus-io/milvus-sdk-csharp` | `main`, `2.6` | deployed and token configured |
| `milvus-io/pymilvus` | none yet | pending sender workflow/token rollout |
| `milvus-io/milvus` for Go | none yet | pending `client/v*` sender workflow/token rollout |
| `milvus-io/milvus-sdk-node` | none yet | pending sender workflow/token rollout |

Current deployed sender commits include:

```text
Java master: cbb6a010
Java 3.0:    dd533271
Java 2.6:    7ba23d38

C++ master: cd73007b
C++ 2.6:    7918bff9

Rust main: 6548bcb
Rust 2.6:  d6cd618

C# main: 9b1a350b
C# 2.6:  d92ceeee
```

For Java, the `3.0` branch is the current v3.0 stabilization line, while `master` is the future
development line. For C++, Rust, and C#, the current development branch represents the active 3.0
line. When a future 3.1 or 4.0 line forks, the sender workflow must be present on that new release
branch as well.

### Go sender requirement

The future Go sender in `milvus-io/milvus` must trigger only on:

```yaml
tags:
  - 'client/v*.*.*'
```

It must not trigger on ordinary Milvus server `vX.Y.Z` tags.

## Repository configuration

### `yhmo/runner-agent`

Required repository secrets:

```text
OPENCODE_BASE_URL
OPENCODE_API_KEY
OPENCODE_MODEL
WEB_CONTENT_PERSONAL_PAT
```

Required repository variables:

```text
GIT_AUTHOR_NAME
GIT_AUTHOR_EMAIL
```

Current Actions permissions:

```text
Actions enabled
Allowed actions: selected
GitHub-created actions: allowed
Verified creators: not allowed
Default workflow token: read-only
```

There is no third-party action in the allowlist: the Rust toolchain is installed with a plain
`run` step (`rustup toolchain install stable --profile minimal`), and all remaining actions
(`actions/checkout`, `actions/setup-node`, `actions/setup-java`, `actions/setup-python`,
`actions/setup-go`, `actions/setup-dotnet`) are GitHub-created and covered by
`GitHub-created actions: allowed`. Keeping the allowlist empty of third-party entries avoids the
class of startup failure where a workflow's pinned third-party action SHA and the repository's
allowed-actions pattern drift out of sync.

### `WEB_CONTENT_PERSONAL_PAT`

The preferred credential is a fine-grained PAT limited to:

```text
milvus-io/web-content
```

Permissions:

```text
Metadata        Read-only
Contents        Read and write
Pull requests   Read and write
Checks          Read-only
```

A classic PAT with `repo` scope is currently working as a fallback, but it has a broader permission
surface and should be replaced with a fine-grained PAT when organizational policy allows it.

### SDK repository dispatch token

Every SDK sender repository stores:

```text
PRIVATE_DISPATCH_TOKEN
```

This token needs only enough permission on `yhmo/runner-agent` to call:

```text
POST /repos/yhmo/runner-agent/dispatches
```

The GitHub token's display name is irrelevant to Actions; the secret name read by the sender is
always `PRIVATE_DISPATCH_TOKEN`.

Do not reuse this token for model access or web-content publication.

## Concurrency and failure behavior

The receiver groups runs by the SDK identifier supplied by the trigger:

```yaml
concurrency:
  group: sdk-docs-${{ sdk }}
  cancel-in-progress: false
```

All deployed senders use the normalized short IDs (`java`, `cpp`, `rust`, and so on), so their
runs for the same SDK and all of that SDK's release lines are queued serially.

The receiver still accepts legacy full names such as `milvus-sdk-java` for compatibility. A raw
dispatch using a legacy name does not share the concurrency group with the normalized short name;
operators should use short names for manual/raw dispatches. Removing this compatibility alias or
normalizing the concurrency key is a possible future hardening change.

For normalized IDs:

```text
same SDK, including different release lines: queued serially
different SDKs: may run in parallel
```

Important edge cases:

1. **Unsupported release line**: manual validation fails before opencode starts.
2. **No tag in selected line**: manual validation fails; no fallback.
3. **No documentation changes**: empty patch exits successfully.
4. **Tag moved between sender and receiver**: supplied and GitHub API commits must match.
5. **Resolver returns another repository or commit**: run fails.
6. **Patch outside selected line**: run fails; no PR is created.
7. **web-content master changed incompatibly**: `git apply --check` fails safely.
8. **Old release tags**: do not retroactively trigger a newly added sender.
9. **Stale automatic tag**: if an exact tag is older than the latest stable tag in its release line,
   the run exits successfully with a summary and skips opencode/publication.
10. **New release line**: if a stable SDK tag exists, the current implementation may create the
   corresponding `vX.Y.x` documentation directory. If automatic creation is undesired, add an
   existence check for the selected documentation directory before opencode.
11. **Temporary SDK files**: only the selected documentation-line directory is exported into the
    publication patch.

## Validation history

The end-to-end receiver/publication path has been validated with real web-content PRs:

| SDK | Release | Result |
|---|---|---|
| Java | `v2.6.27` | real tag-push dispatch; PR [#1236](https://github.com/milvus-io/web-content/pull/1236), merged |
| Java | `v3.0.12` | real tag-push dispatch; PR [#1237](https://github.com/milvus-io/web-content/pull/1237), merged |
| Java | `v3.0.11` | PR [#1225](https://github.com/milvus-io/web-content/pull/1225), merged |
| Rust | `v3.0.3` | PR [#1233](https://github.com/milvus-io/web-content/pull/1233), merged |
| Rust | stale `v3.0.2` | successful skip; no opencode/publication |

Java and C# sender handshakes were also validated through their manual sender mode. Both dispatch
runs succeeded; the receiver runs were then cancelled before model use to avoid unnecessary cost.

The Java `v2.6.27` and `v3.0.12` runs are the first validation of the newly deployed sender's real
`push tag` path. Both sender runs completed in approximately seven seconds. Because both events used
the normalized `java` SDK ID, the receiver queued them serially under the Java concurrency group and
processed the 2.6 line before the 3.0 line.

The stale Rust `v3.0.2` dispatch was later sent while `v3.0.3` was the 3.0 line latest. The receiver
completed successfully, wrote the skip reason to the step summary, and skipped every model, patch,
and publication step.

## Operational notes

### Branch-push CI is not sender activity

Adding or merging a sender workflow can trigger each SDK repository's existing build workflows.
Those Actions may display the commit title:

```text
Notify runner-agent for SDK documentation updates
```

but their workflow name remains, for example, `Build and test`. They are not notifying
runner-agent. The actual sender workflow name is:

```text
Notify runner-agent SDK docs
```

and it runs only for matching tag pushes or manual validation dispatches.

### PR and merge assumptions

The workflow assumes current web-content policy:

```text
base branch: master
rebase merge allowed
no required reviews
no required checks
```

If web-content later adds required checks, insert:

```bash
gh pr checks "$PR_NUMBER" --watch --fail-fast
```

before `gh pr merge`. If required reviews are added, direct self-merge must be replaced by a review
or approval workflow.

## Remaining risks and hardening tasks

| Risk | Current mitigation | Remaining task |
|---|---|---|
| Malicious `runner-agent` workflow change | private repo and read-only workflow token | enable branch/rule protection for `main`; currently unavailable on this personal free-plan private repository |
| Mutable skills source | both workflows clone the latest `yhmo/milvus-skills` default branch | pin to a reviewed commit if this risk is accepted |
| Dispatch token abuse | minimum-purpose PAT and receiver validation; owner allowlist (`milvus-io`, `zilliztech`) | quota, RPM/TPM limits, expiry, rotation, and spend alerts |
| Prompt injection from SDK/web-content/skills | exact checkout, no publication token in model step, restricted patch, clean publication clone | retain model allowlist and audit generated changes |
| Automatic merge of generated content | one-commit personal PR and strict path guard | retain rollback procedure; move to PR-only mode if review becomes mandatory |
| Unpinned third-party actions | all actions referenced by full commit SHA | update pins when action releases are deliberately adopted |
| Sender rollout incomplete | four SDK repositories deployed | deploy PyMilvus, Go, and Node senders |

## Rollout status and next steps

Already completed:

1. Private `yhmo/runner-agent` receiver deployed.
2. Model and web-content secrets configured.
3. Manual SDK/release-line trigger deployed.
4. Seven-SDK receiver support deployed.
5. Rust and Java end-to-end publication validated.
6. Rust, C++, Java, and C# senders deployed to all currently relevant 2.6/3.0 release branches.
7. Java sender tag-push behavior validated with both the `v2.6.27` and `v3.0.12` release tags.

Next:

1. Add the Python sender to `milvus-io/pymilvus`.
2. Add the Go sender to `milvus-io/milvus`, restricted to `client/v*.*.*` tags.
3. Add the Node sender to `milvus-io/milvus-sdk-node`.
4. Exercise future tag-push dispatches for Rust, C++, C#, and the remaining SDK senders after those
   repositories cut new release tags.
5. Pin `yhmo/milvus-skills`.
6. Move private-repo branch protection to a plan/organization that supports it.
7. Replace the classic web-content PAT with a fine-grained PAT when available.

# PR review → private runner-agent → PR review comments

> Design and implementation status: 2026-11-28.
>
> The implementation source of truth is:
>
> ```text
> .github/workflows/review-pull-request.yaml
> templates/notify-pr-review.yaml
> ```

## Goal

When a supported SDK repository receives a pull request, the repository sends a minimal
`repository_dispatch` event to the private orchestrator repository:

```text
yhmo/runner-agent
```

The private repository starts a GitHub Actions runner, installs the Milvus skills (including the
`pr-review` and `react-review` skills), checks out the exact PR head commit, and runs two opencode
passes against it: `react-review` first closes the loop on existing review threads (acknowledges
verified fixes, agrees with sound author positions, rebuts unreasonable ones, and resolves threads),
then `pr-review` reviews the PR and posts inline review comments as the maintainer's personal GitHub
account.

The receiver does not keep a watch list of repositories. It trusts the notification; the dispatch
payload carries the PR URL and the pinned head commit. Currently planned senders are:

```text
milvus-sdk-cpp
milvus-sdk-java
milvus-sdk-rust
milvus-sdk-csharp
```

Unlike the SDK docs flow, there is no publication step. The review output is the only write
performed, and it consists exclusively of GitHub PR comments posted by the `pr-review` skill and
review-thread resolutions and replies made by the `react-review` skill.

## Responsibility and trust boundaries

```text
public SDK repository
  ├─ triggers on pull_request_target (opened / synchronize / reopened)
  ├─ stores only PRIVATE_DISPATCH_TOKEN
  ├─ sends event_type = pr-review with the PR URL and pinned head SHA
  └─ never checks out or executes PR code in the sender workflow

yhmo/runner-agent
  ├─ stores OPENCODE_* secrets
  ├─ stores PR_REVIEW_PAT (personal account, PR write only)
  ├─ validates the PR URL and pins the exact head commit
  ├─ installs skills and runs opencode
  └─ posts inline comments as the maintainer's personal account
```

The split keeps the LLM key out of the public SDK repositories. The workflow that can read the
model credentials and the PR-comment credential exists only on the default branch of the private
repository.

### Why pull_request_target

A `pull_request` workflow triggered from a forked repository does not receive repository secrets,
so it cannot read `PRIVATE_DISPATCH_TOKEN` for external-contributor PRs. The sender therefore uses
`pull_request_target`, which runs the workflow file from the base branch and has access to secrets.

`pull_request_target` is safe here only because the sender never checks out or executes the PR's
code. It reads event metadata and sends a dispatch. A malicious PR author can neither replace the
workflow file (it comes from the base branch) nor inject shell or build steps into the sender.

## Sender workflow

Implemented senders live in the SDK repositories as:

```text
.github/workflows/notify-pr-review.yaml
```

Trigger:

```yaml
on:
  pull_request_target:
    types: [opened, synchronize, reopened, ready_for_review]
```

The sender validates that the canonical repository guard passes and that
`PRIVATE_DISPATCH_TOKEN` is configured, then dispatches:

```json
{
  "event_type": "pr-review",
  "client_payload": {
    "pr_url": "https://github.com/milvus-io/<repo>/pull/<number>",
    "repo": "milvus-io/<repo>",
    "pr_number": "<number>",
    "head_sha": "<head commit SHA>",
    "base_sha": "<base commit SHA>",
    "action": "opened"
  }
}
```

`synchronize` events carry the new head SHA, so a pushed update triggers a fresh review of the new
head. `ready_for_review` is included so a PR opened as draft is still reviewed once it is marked
ready; the draft filter below suppresses it only while it remains a draft.

### Important sender rule

A `pull_request_target` workflow file is resolved from the base branch. The sender must be merged
to the repository's default branch before PR events will dispatch it.

GitHub requires a maintainer to approve workflow runs for the first PR of a first-time contributor
to a public repository. That first sender run is therefore not automatic; subsequent PRs from the
same author dispatch without approval.

### Sender deployment checklist

To deploy the sender to a SDK repository:

1. Copy `templates/notify-pr-review.yaml` into the repository as
   `.github/workflows/notify-pr-review.yaml`.
2. Replace `<SDK_REPO>` in the canonical-repository guard
   (`if: github.repository == 'milvus-io/<SDK_REPO>'`) with the actual repository name.
3. Confirm the `PRIVATE_DISPATCH_TOKEN` secret exists in that repository; the SDK docs flow already
   configures it, so it can be reused as is.
4. Merge the sender to the default branch **and to every currently active release branch**
   (`2.6`, `3.0`, and so on). A `pull_request_target` workflow file is resolved from the PR's base
   branch, so a PR targeting a release branch dispatches only if the sender is present on that
   branch.
5. Validate with a test PR against each base branch that should be reviewed; confirm the dispatch
   reaches `yhmo/runner-agent` and the receiver posts inline comments.

The sender needs no new credential: it reuses the existing `PRIVATE_DISPATCH_TOKEN`.

## Receiver workflow

The receiver lives at:

```text
.github/workflows/review-pull-request.yaml
```

### 1. Validate, pin, and filter the target

The receiver:

1. Reads `pr_url` from the dispatch payload (or the manual `workflow_dispatch` input).
2. Parses it with a strict pattern and derives the repository and PR number.
3. Queries GitHub once for the PR metadata and extracts the current head commit, draft state, title,
   and author.
4. Compares a supplied `head_sha` with that value; when the PR head moved since the dispatch, it
   adopts the current head and notes the change instead of failing, so the review always targets the
   PR's latest state.
5. Skips PRs that do not need review. A skip exits successfully and records the reason on the step
   summary, without installing tools, running opencode, or consuming model quota.
6. Publishes `REPO`, `REPO_NAME`, `PR_NUMBER`, and `HEAD_SHA` to subsequent steps.

There is no repository allowlist beyond an owner check: the receiver rejects any dispatch whose
repository owner is neither `milvus-io` nor `zilliztech`. This prevents a leaked or compromised
dispatch token from triggering reviews of arbitrary repositories, while still accepting PRs from
either organization without maintaining a per-repo list.

### PR skip filters

The receiver skips a PR when any of the following is true. Draft, bot, cherry-pick, and
release-preparation PRs skip the whole run; an already-reviewed head only suppresses the
`pr-review` pass (details below).

| Condition | How it is detected |
|---|---|
| Draft PR | `pull.draft == true` |
| Bot-authored PR | `pull.user.type == "Bot"` — covers Dependabot, Renovate, Snyk, and other bots |
| Cherry-pick PR | title starts with `[cherry-pick]` (case-insensitive) |
| Release preparation PR | title matches `Prepare for vX.Y.Z` (case-insensitive), e.g. `Prepare for v3.0.4` |
| Already-reviewed head | an inline review comment by the `PR_REVIEW_PAT` owner exists whose `commit_id` equals the PR head SHA; this filter skips only the `pr-review` pass, not `react-review` |

The filters are evaluated in the receiver, not in the sender, so they apply to manual
`workflow_dispatch` runs as well and remain a single source of truth. The hard filters (draft, bot,
cherry-pick, release preparation) write their reason to the step summary, set `RUN_REVIEW=false`,
and terminate the run before any model cost. The already-reviewed-head filter instead writes its
reason to the step summary and sets only `RUN_PR_REVIEW=false`, so the `react-review` pass still
runs to close the loop on existing threads while the fresh `pr-review` pass is suppressed.

The already-reviewed-head dedup matches on `original_commit_id` (falling back to `commit_id`),
because it is the exact content address of the PR head: the same SHA implies the same tree, so a
re-dispatched run for a head that already produced review comments would only repeat them. The
check deliberately ignores `commit_id` alone: GitHub re-anchors a review comment's `commit_id` to a
newer PR head when the commented line still exists in the new diff, so matching only on `commit_id`
would wrongly treat a force-pushed head as already reviewed. `original_commit_id` records the
commit the comment was originally created on and is never rewritten. The check counts only comments
authored by the `PR_REVIEW_PAT` owner, so comments by GitHub Copilot or other humans on the same
commit do not suppress a review. New pushes change `head_sha` and are still reviewed; a squash or
rebase also rewrites the SHA and is still reviewed. A head that produced zero comments
(clean PR) is not deduped by this check and would be re-reviewed if the identical head is
dispatched again.

### 2. Install tools and skills

The runner installs Node.js, installs a pinned `opencode-ai` version, clones the latest
`yhmo/milvus-skills` over public HTTPS, and executes `./install.sh`, which symlinks the skills into
opencode's skill directory. The `pr-review` and `react-review` skills and the repository skills for
the SDK senders must be present in `milvus-skills`.

### 3. Check out the exact PR head

The receiver checks out the canonical repository at the pinned head commit:

```text
actions/checkout@v4
  repository = <repo>
  ref        = <HEAD_SHA>
  fetch-depth = 1
  persist-credentials = false
```

This checkout gives the repository skill a working tree to navigate for surrounding-code and
history context. The `pr-review` skill still treats `gh api` as the source of truth for the current
head.

### 4. Inject opencode configuration and run the review

The receiver combines `ci/opencode.base.json` with `OPENCODE_*` secrets in the same masked
configuration-value pattern used by the SDK docs flow. Two opencode passes run sequentially inside
the PR head checkout.

#### 4.1 react-review: close the loop on existing threads

Before posting a fresh review, the receiver runs the `react-review` skill against the same PR:

```bash
GH_TOKEN="$PR_REVIEW_PAT" opencode run \
  --dir "$GITHUB_WORKSPACE/$REPO_NAME" \
  --auto \
  --model "$OPENCODE_FULL_MODEL" \
  "react-review the PR: ${PR_URL}"
```

A cheap `Check for react-review threads` step first counts review threads rooted by the
`PR_REVIEW_PAT` owner or an automated review bot (Copilot /
`copilot-pull-request-reviewer` / `chatgpt-codex-connector`). When there are none, it sets
`RUN_REACT_REVIEW=false` and the react-review pass is skipped, avoiding a wasted model run on PRs
with no review history. `react-review` itself skips PRs whose in-scope threads are all resolved.

`react-review` evaluates every open in-scope thread against the current head: it verifies claimed
fixes in the code rather than trusting prose, agrees with and resolves sound author positions,
posts evidence-backed rebuttals to unreasonable positions, and inspects unanswered threads against
the current head. It only mutates threads rooted by the `PR_REVIEW_PAT` owner or an automated
review bot, and every mutation goes through `resolve_thread.py`, which revalidates thread state
immediately before posting or resolving.

#### 4.2 pr-review: post the fresh review

After react-review has closed the loop, the receiver runs the exhaustive review:

```bash
GH_TOKEN="$PR_REVIEW_PAT" opencode run \
  --dir "$GITHUB_WORKSPACE/$REPO_NAME" \
  --auto \
  --model "$OPENCODE_FULL_MODEL" \
  "pr-review the PR: ${PR_URL}"
```

The pr-review pass is gated on `RUN_PR_REVIEW == 'true'` in addition to `RUN_REVIEW`. The
already-reviewed-head dedup sets `RUN_PR_REVIEW=false` instead of skipping the whole run, so an
author reply that did not change the head still gets the react-review pass but is not re-reviewed.

`GH_TOKEN` is set only for these steps to the personal PR review PAT and masked with
`::add-mask::`. The `pr-review` skill performs the exhaustive review with `gh api` only, validates
each comment anchor against the current diff, and posts dedicated inline comments
(`High` / `Medium` / `Low`) as the PAT owner.

Before opencode starts, a dedicated `Validate PR review token` step fails the run when
`PR_REVIEW_PAT` is invalid: it runs `gh auth status` (which exits non-zero for a rejected token)
and reads the target PR with the token. An invalid token therefore fails the workflow loudly
instead of letting opencode exit successfully without posting anything.

Both review passes set `PR_REVIEW_CONCURRENCY=2`, so the skills skip their provider rate-limit
probe (the probe would read the model API key out of the opencode configuration into the model
context) and use a fixed subagent concurrency budget of 2. Tune this value if provider rate limits
require a different budget.

There is no publish or merge step. No commit, branch, or PR is created.

After the `pr-review` pass, a `Record review summary` step queries the PR's inline comments authored
by the reviewer on the reviewed head and writes a `## Review summary` block (reviewed target,
posted comment count, `path:line` list) to the step summary, so the run page shows the outcome
without opening the opencode log. It is gated on `RUN_PR_REVIEW` and is skipped for
react-review-only runs, whose outcome is reported by the react-review pass itself.

### 5. Manual trigger

The workflow can also be started manually from GitHub to test without a sender:

```text
https://github.com/yhmo/runner-agent/actions/workflows/review-pull-request.yaml
```

`pr_url` is required; `head_sha` is optional and, when empty, the receiver resolves the current
head.

## Repository configuration

### `yhmo/runner-agent`

The SDK docs flow secrets (`OPENCODE_BASE_URL`, `OPENCODE_API_KEY`, `OPENCODE_MODEL`) are reused.
The additional secret is:

```text
PR_REVIEW_PAT
```

This is a fine-grained PAT owned by the maintainer's personal account, scoped per target SDK
repository to:

```text
Metadata        Read-only
Pull requests   Read and write
```

No `Contents: write` permission is granted. The runner never pushes; limiting the credential to PR
writes means even a prompt-injected model can only post comments, never change repository content.

The receiver pins every third-party action to a full commit SHA.

### SDK repository dispatch token

The four sender repositories reuse the existing `PRIVATE_DISPATCH_TOKEN`. It needs only enough
permission on `yhmo/runner-agent` to call:

```text
POST /repos/yhmo/runner-agent/dispatches
```

Do not reuse the token for model access or for posting PR comments.

### Skills prerequisite

`yhmo/milvus-skills` must install:

```text
pr-review              SKILL.md + scripts/ + references/checklists/
react-review           SKILL.md + scripts/
milvus-sdk-cpp         already present for the docs flow
milvus-sdk-java        already present for the docs flow
milvus-sdk-rust        already present for the docs flow
milvus-sdk-csharp      already present for the docs flow
```

## Concurrency and failure behavior

The receiver groups runs by the PR URL supplied by the trigger:

```yaml
concurrency:
  group: pr-review-${{ pr_url }}
  cancel-in-progress: true
```

A `synchronize` event for a PR whose review is still running cancels the in-flight run and starts a
fresh review of the new head. A cancelled run may leave the inline comments it already posted in
place; that is normal review-bot behavior and the fresh run reviews the updated diff.

Important edge cases:

1. **Malformed URL**: validation fails before opencode starts.
2. **Head moved between sender and receiver**: the receiver adopts the PR's current head and
   records the change on the step summary instead of failing; the review targets the latest state.
3. **Fork PRs**: supported, because `pull_request_target` runs the sender with secrets; the head
   checkout is the canonical repository at the fork-provided head commit.
4. **First-time contributor PR**: the sender waits for maintainer approval once.
5. **Draft / bot / cherry-pick / release-preparation PR**: skipped successfully at validation with
   the reason recorded on the step summary; no model cost.
6. **Draft PR later marked ready**: the `ready_for_review` sender event dispatches it and the
   receiver reviews the new head.
7. **No react-review threads**: the thread pre-check sets `RUN_REACT_REVIEW=false` and the
   react-review pass is skipped; the run proceeds straight to `pr-review`.
8. **Already-reviewed head**: react-review still runs to close the loop; the `pr-review` pass is
   skipped via `RUN_PR_REVIEW=false`.
9. **Large PRs**: the review skills are exhaustive and time is not a stopping condition; the
   workflow timeout must accommodate two sequential model passes.
10. **No findings**: `pr-review` completes the review workflow and posts nothing; react-review-only
    runs post nothing when every thread is already handled.

## Validation history

Not yet validated end to end. Planned validation:

1. Add `pr-review` and `react-review` to `yhmo/milvus-skills`.
2. Configure `PR_REVIEW_PAT` in `yhmo/runner-agent`.
3. Deploy the sender to one repository and merge to its default branch.
4. Open a test PR and confirm the dispatch, react-review pass, review, and inline comments.
5. Push a new head and confirm react-review closes fixed threads before pr-review re-reviews.

## Remaining risks and hardening tasks

| Risk | Current mitigation | Remaining task |
|---|---|---|
| Dispatch spam from public PR events | sender guarded by canonical-repository check | add author-membership or size gates in the sender if cost becomes an issue |
| Prompt injection from PR content | review token limited to PR write; sender never executes PR code | audit posted comments; keep `PR_REVIEW_PAT` fine-grained and rotated |
| `pull_request_target` misuse | sender never checks out or runs PR code | keep the sender minimal; add CI lint that fails if a checkout step is introduced |
| In-flight reviews superseded | `cancel-in-progress: true` serializes by PR | document partial-comment behavior for maintainers |
| First-time contributor friction | GitHub approval gate | document in sender README notes |
| Model cost of two passes per dispatch | thread pre-check skips react-review when there are no threads; already-reviewed heads skip pr-review | size caps or opt-in label if cost becomes a concern |
| Model cost per large PR | exhaustive review is required by the skill | size caps or opt-in label if cost becomes a concern |

## Rollout status and next steps

Next:

1. Add the `pr-review` and `react-review` skills to `yhmo/milvus-skills`.
2. Configure the `PR_REVIEW_PAT` secret in `yhmo/runner-agent`.
3. Deploy the sender workflow to `milvus-sdk-cpp`, `milvus-sdk-java`, `milvus-sdk-rust`, and
   `milvus-sdk-csharp`.
4. Validate end to end with a test PR, including a pushed head that react-review should close
   before pr-review re-reviews it.
