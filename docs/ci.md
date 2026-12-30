# Checks and CI

Every pull request, and every merge to `main`, runs five checks. Together they answer
one question: is this change safe to hand to every engineer who installs these skills?

The checks run on
[Chainguard Checks](https://www.chainguard.dev/docs/chainguard/checks/overview/). Each
one gets its own short-lived microVM on Chainguard's infrastructure, with **no network
access**. There is no runner to host, and a pull request from a fork never runs on a
machine inside your network.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart LR
    pr(["🔀 Pull request<br/>or merge to main"])

    subgraph checks["Five checks · each in its own microVM · no network"]
        direction TB
        lint["📘 skills-lint<br/>scripts/lint.py"]
        fmt["📗 skills-format<br/>chainctl skills validate"]
        md["📝 markdown<br/>markdownlint"]
        sec["🔑 secrets<br/>TruffleHog"]
        wf["🛡️ workflows<br/>actionlint, zizmor"]
    end

    ok(["✅ Safe to merge"])

    pr --> lint --> ok
    pr --> fmt --> ok
    pr --> md --> ok
    pr --> sec --> ok
    pr --> wf --> ok

    classDef edge fill:#E8F0FE,stroke:#4C6EF5,color:#1B2559
    classDef job fill:#F3F0FF,stroke:#7950F2,color:#2B1B66
    classDef done fill:#E6FCF5,stroke:#12B886,color:#0B4F3C
    class pr edge
    class lint,fmt,md,sec,wf job
    class ok done
    style checks fill:none,stroke:#7950F2,stroke-dasharray:4 4
```

The configuration is [`.chainguard/ci/repo.yaml`](../.chainguard/ci/repo.yaml).

## What each check does

| Check | Fails when | Where its tools come from |
|---|---|---|
| **skills-lint** | A skill breaks one of the repository's own rules (below) | Packages `python-3.14` and `grep` |
| **skills-format** | A skill does not pass `chainctl skills validate --strict` | Chainguard's public `chainctl` image, pinned by digest |
| **markdown** | A Markdown file breaks a lint rule, for example a code block with no language | The upstream `markdownlint-cli2` image, pinned by digest |
| **secrets** | A commit in the change contains something shaped like a credential (TruffleHog) | Packages `git` and `trufflehog` |
| **workflows** | The GitHub Actions workflow has a syntax error (actionlint) or a known risky pattern such as an unpinned action (zizmor). Runs only when `.github/` changes | Packages `actionlint` and `zizmor` |

On a pull request, look for **Chainguard Checks (presubmit)**. It passes only when
every check passes. A check that fails also appears under its own name, for example
**presubmit / repo / skills-lint**.

### The repository's own rules: `scripts/lint.py`

`scripts/lint.py` is plain Python with no packages to install. It checks that:

1. Every skill has front matter, its `name` matches its directory, and its
   description is short enough to be loaded.
2. Every `{{TOKEN}}` a skill uses is defined in `organization.md`. An undefined token
   would leave the agent with nothing to read.
3. Every skill is listed in the "Sections it reads" table of `organization.md` and
   named in the README.
4. Every relative link between Markdown files points at a file that exists.
5. Every weak-crypto pattern in a migration skill has a rule ID that exists in the
   FIPS reference, **matches** its line of weak code in `tests/crypto-check/`, and
   **does not match** the safe equivalent beside it.
6. Every migration skill still carries its "No egress" rule, and no test sample shows
   a download from anything but a made-up internal host.
7. Every skill has a step in the **skills-format** check.

Check 5 is what stops a typing mistake in a regular expression from switching a
crypto check off without anyone noticing.

## Run the checks yourself

```bash
python3 scripts/lint.py                                            # needs Python 3 and grep
chainctl skills validate --strict skills/chainguard-python-migration   # one skill at a time
markdownlint-cli2 "**/*.md"                                        # Markdown
actionlint                                                         # workflow syntax
zizmor --offline .                                                 # workflow security
chainctl checks validate .                                         # the Chainguard Checks file itself
```

`chainctl skills validate` and `chainctl checks validate` read local files only. They
work without signing in to Chainguard.

To run all five on Chainguard itself before you open a pull request, push your branch
and start an advisory run. It needs a Chainguard sign-in, and it never counts as the
pull request's result:

```bash
chainctl checks run . --base origin/main --watch
```

## How the checks are set up

- **No network.** A check can reach a host only when it lists that host under
  `network.egress`. None of these checks does, so nothing is downloaded while they
  run. It is the same default the skills apply to a build.
- **Packages first, pinned images where there is no package.** Tools come from
  Chainguard's package repositories. Two tools are not packaged, so their checks start
  from a container image named by digest: `chainctl` from Chainguard's public image,
  and `markdownlint-cli2` from its upstream image, because Chainguard has no package
  or image for it.
- **One step for each skill.** The `chainctl` image has no shell, so **skills-format**
  lists a step for every skill. When you add a skill, add its step. Rule 7 of
  `scripts/lint.py` fails if you forget.
- **The secret scan cannot confirm what it finds.** TruffleHog normally tries a
  credential against the service it belongs to. With no network it cannot, so every
  match fails the check. If a match is a deliberate placeholder, end its line with a
  comment that contains `trufflehog:ignore`.
- **The directory layout is deliberate.** Chainguard Checks also accepts a single
  `.chainguard/ci.yaml`, but then it refuses any other file directly in
  `.chainguard/`. That would include an `organization.md` placed there for the skills.

To move a pinned image to a newer build, look up its digest and replace it in
`.chainguard/ci/repo.yaml`:

```bash
docker buildx imagetools inspect cgr.dev/chainguard/chainctl:latest
docker buildx imagetools inspect davidanson/markdownlint-cli2:<release>
```

## What your organization needs

Chainguard Checks works with repositories on github.com.

1. **A Chainguard organization with Chainguard Checks turned on.** An owner runs
   `chainctl develop init` once. It turns the product on and asks them to accept its
   terms.
2. **The Chainguard App on GitHub.** Install it on the GitHub organization or account
   that owns your copy, give it access to the repository, and link it to your
   Chainguard organization. `chainctl develop init` walks through this as well.
3. **The `.chainguard/ci/` directory.** Your copy already has it.

The steps are described in full in
[Set up Chainguard Checks](https://www.chainguard.dev/docs/get-started/checks-and-workspaces/set-up/).

**A pull request shows no Chainguard Checks result?** Installing the App is not
enough: the GitHub account that owns the repository must also be linked to your
Chainguard organization. `chainctl develop doctor` reports the App as installed either
way, so list the links instead, and add the one that is missing:

```bash
chainctl guardener github status --parent <Chainguard organization>
chainctl guardener github link --parent <Chainguard organization> --github-org <GitHub organization>
```

Linking needs an owner of both organizations. While it runs, GitHub may show a page
titled **Single sign-on to your organizations**. That page lists only organizations
that enforce SAML single sign-on. If yours is not on it, select **Continue**.

Afterwards, push a new commit to any pull request that was opened before the link, so
that it gets a run.

To stop a pull request from merging until the checks pass, add
**Chainguard Checks (presubmit)** as a required status check on `main` only. Require
that one summary check, not the individual checks: a check that passes, or that is
skipped, reports no result of its own.

Pull requests from forks are checked too, without waiting for approval. These checks
hold no credential and cannot reach the network.

## Commit signing

Linking the Chainguard App adds a second result to every pull request:
**Enforce - Commit Signing**, from Chainguard Guardener. It reads
[`.chainguard/source.yaml`](../.chainguard/source.yaml), which lists whose signatures
count.

In this repository, every commit in a pull request must be signed with
[gitsign](https://github.com/sigstore/gitsign) by a `chainguard.dev` email address
that signed in through Google. Nothing else is accepted. That includes the key GitHub
signs with when it creates a commit for you, so make changes on your own machine and
sign them there, not in the web editor.

**In your own copy, replace the address pattern** in `.chainguard/source.yaml` with
your organization's. Without the file, the check reports "no policy found" and is
skipped. To make a failing result block a merge, add **Enforce - Commit Signing** as a
required status check on `main`.

Chainguard documents the policy format under
[Commit Verification](https://www.chainguard.dev/docs/chainguard/guardener/github/commit-verification/).

## Prefer GitHub Actions?

The repository keeps a workflow that runs the same checks:
[`.github/workflows/ci.yml`](../.github/workflows/ci.yml). Here it starts only when
someone runs it by hand. To make it your CI, uncomment the `pull_request` and `push`
lines at the top of the file. Without the Chainguard App, `.chainguard/ci/` does
nothing. Leave it, or delete it together with the link to it on this page.

This repository does not run the workflow. The **workflows** check keeps it free of
syntax errors and risky patterns, but it has not been run on a GitHub runner here.
Run it once by hand (**Actions > CI > Run workflow**) before you rely on it.

### Which actions the workflow uses, and why

The workflow follows three rules:

1. **Chainguard Actions first.** Where the
   [Chainguard Actions catalog](https://github.com/chainguard-actions) has a hardened
   copy of an action, the workflow uses it.
2. **Everything is pinned to a full commit SHA**, with the release in a comment.
   A tag can be moved to point at different code; a commit SHA cannot.
3. **Least privilege.** The workflow grants no permissions by default, each job asks
   only for `contents: read`, and checkouts do not keep the token on disk.

| Step | Action in the workflow | Upstream action it stands in for |
|---|---|---|
| Check out the code | `chainguard-actions/actions-checkout` | `actions/checkout` |
| actionlint | `chainguard-actions/raven-actions-actionlint` | `raven-actions/actionlint` |
| zizmor | `chainguard-actions/zizmorcore-zizmor-action` | `zizmorcore/zizmor-action` |
| markdownlint | `chainguard-actions/DavidAnson-markdownlint-cli2-action` | `DavidAnson/markdownlint-cli2-action` |
| TruffleHog | `chainguard-actions/trufflesecurity-trufflehog` | `trufflesecurity/trufflehog` |
| Harden the runner | `step-security/harden-runner` | Used from upstream: it is not in the Chainguard Actions catalog |
| Install `chainctl` | `chainguard-dev/setup-chainctl` | Chainguard's own action |

### What your GitHub organization needs for the workflow

**Runners.** The jobs ask for `ubuntu-latest`. If your organization does not use
GitHub's hosted runners, change the four `runs-on` lines to your own runner labels.
On a public repository, think twice before using self-hosted runners: a pull request
from a fork can change the workflow and run its own code on that runner.

**The Chainguard Actions entitlement.** Chainguard Actions is a Chainguard product.
An owner of your Chainguard organization switches it on once:

```bash
chainctl actions entitlements create
chainctl actions entitlements list
```

**The actions on your allowed list.** If your GitHub organization restricts which
actions may run (**Settings > Actions > General > Allow select actions**), add
`chainguard-actions/*`, `step-security/harden-runner` and
`chainguard-dev/setup-chainctl`. Without them the workflow fails with a policy error
on its first run.

**No Chainguard Actions?** Change each `chainguard-actions/…` line to the upstream
action in the table above, pinned to a commit SHA in the same way. Nothing else in
the workflow changes.

To look up the commit SHA behind a release:

```bash
gh api repos/chainguard-actions/actions-checkout/commits/<release tag> --jq '.sha'
```

### Harden-Runner: from watching to blocking

[StepSecurity Harden-Runner](https://github.com/step-security/harden-runner) is the
first step of every job. It watches what the job does on the runner, above all which
network addresses it connects to.

The workflow starts it in **audit** mode: it records and reports, and blocks nothing.
That is deliberate. A block list written by guesswork breaks builds.

To move to blocking:

1. Let the workflow run a few times.
2. Open the Harden-Runner link in a job summary. It lists every address the job
   reached.
3. Copy that list into the workflow and change the mode:

   ```yaml
   - name: Harden the runner
     uses: step-security/harden-runner@<commit SHA> # <release>
     with:
       egress-policy: block
       allowed-endpoints: >
         github.com:443
         api.github.com:443
   ```

From then on, a step that tries to reach anywhere else fails. That is the behavior you
want when a dependency has been tampered with.

Harden-Runner reports what it sees to StepSecurity's service. Check StepSecurity's
plans before using it on private repositories.

### What the actions send out

- **Chainguard Actions** record a usage event with Chainguard each time one runs. This
  workflow does not grant `id-token: write`, so the event holds the repository name, a
  timestamp and an "unverified" flag, and nothing more. The call has a two-second
  timeout and cannot fail the build. Chainguard documents this under
  [telemetry and privacy](https://edu.chainguard.dev/chainguard/actions/telemetry/).
- **Harden-Runner** sends its observations of the job to StepSecurity.

### Keeping the pins up to date

[`.github/dependabot.yml`](../.github/dependabot.yml) checks the actions once a week
and opens **one** pull request for all of them. It waits seven days after a release
before proposing it, so that a release which turns out to be bad has time to be
withdrawn first.

## Restricted networks and GitHub Enterprise Server

- **Chainguard Checks** needs a repository on github.com. On GitHub Enterprise Server,
  or on a network that cannot reach Chainguard, use the workflow or run the checks in
  your own pipeline.
- **GitHub Enterprise Server** can use actions from github.com only when GitHub
  Connect is switched on. Otherwise the actions have to be copied into your server
  first; GitHub provides the `actions-sync` tool for that.
- **Several workflow steps download their tool when they run**: `chainctl`,
  actionlint, zizmor and TruffleHog. On a network that blocks those downloads the
  steps fail. Running Harden-Runner in audit mode once, somewhere with access, gives
  you the full list of addresses to allow or mirror.
- **Neither one?** `python3 scripts/lint.py` needs only Python 3 and `grep`. Run it
  from Jenkins, GitLab CI or anything else, and add `chainctl skills validate --strict`
  where `chainctl` is available.
