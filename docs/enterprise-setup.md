# Bringing the skills into your organization

This repository is a **template**. You are not meant to use it as it is. A platform
team makes its own copy, writes the organization's rules into one file, and publishes
that copy internally. Engineers then install from the internal copy.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart LR
    template["📦 This template"]
    fork["🏢 Your internal copy<br/>organization.md filled in"]
    teams["👥 Teams and engineers<br/>install the skills"]
    result["📄 Work done your way"]

    template -- "1 · copy once,<br/>merge updates later" --> fork
    fork -- "2 · publish" --> teams
    teams -- "3 · ask the agent" --> result

    classDef src fill:#FFF4E5,stroke:#F59F00,color:#5C3D00
    classDef own fill:#F3F0FF,stroke:#7950F2,color:#2B1B66
    classDef people fill:#E8F0FE,stroke:#4C6EF5,color:#1B2559
    classDef done fill:#E6FCF5,stroke:#12B886,color:#0B4F3C
    class template src
    class fork own
    class teams people
    class result done
```

## Who does what

| Role | Does this | How often |
|---|---|---|
| **Platform team** | Copies the template, fills in `organization.md`, publishes the internal repository | Once, then when a URL or policy changes |
| **Application teams and engineers** | Install the skills from the internal repository and ask their agent for help | Once per repository or per laptop |

Engineers do not need Chainguard Console or `chainctl` access for the migration and
FIPS skills. Images arrive through your internal registry, and the platform team owns
the relationship with Chainguard. The Chainguard Libraries skills use `chainctl` only
where `organization.md` §13.2 says engineers have it.

## Step 1: make your copy

Fork the repository into your internal git (GitHub Enterprise, GitLab, Bitbucket), or
clone it and push it there:

```bash
git clone git@github.com:fastcast-dev/example-skills-cgr-ent-adoption.git chainguard-skills
cd chainguard-skills
git remote rename origin upstream
git remote add origin git@git.example.com:platform/chainguard-skills.git
git push -u origin main
```

## Step 2: fill in `organization.md`

[`organization.md`](../organization.md) is the only file you have to edit. Every value
marked `EXAMPLE — REPLACE`, and every `🔧 CUSTOMIZE` comment, is yours to fill in.

| Section | What you write there |
|---|---|
| §1 Registry | The internal registry path that images are pulled from |
| §2 Image catalog | Where engineers look up which images exist, and any renamed images |
| §3 Authentication | How builds sign in to the registry and to artifact repositories |
| §4 Artifact repositories | Your Maven, npm, PyPI, NuGet, Go, RubyGems and C/C++ endpoints |
| §5 Network policy · §6 Certificates · §7 Ports | The rules a build and a running container must respect |
| §8 Tags and digests · §9 Image labels | How images are pinned and labelled |
| §10 FIPS | When FIPS applies, which modules you accept, and the crypto check mode (§10.6) |
| §11 Escalation | Who an engineer contacts when something is missing |
| §12 Local developer loop | How a migration is verified on a laptop |
| §13 Chainguard Libraries | Which ecosystems are adopted, what engineers may run, append or replace |

Three rules make this manageable:

- **Fill in only what you use.** Each skill reads only the sections listed for it in
  the table at the top of `organization.md`.
- **A skill refuses to guess.** While a value it needs is still an example, the skill
  stops and says which value is missing.
- **"No" is an answer.** Write `not used` or `not adopted` for anything you have
  deliberately switched off, and the skills treat that as settled.

## Step 3: make the two policy decisions

Most of `organization.md` is facts (URLs, paths). Two settings are decisions, and
they are worth making on purpose:

| Decision | Where | Choices |
|---|---|---|
| Should weak cryptography found during a migration hold the migration up? | §10.6, `{{FIPS_CHECK_MODE}}` | `mandatory` holds it up · `info` only reports · `not used` skips the check |
| How should lockfile hashes move to Chainguard Libraries? | §13.3 | *Append* keeps the old hash beside the new one · *replace* leaves only your repository's hash |

[How the skills work](./how-the-skills-work.md) explains both.

## Step 4: check the image names

Each migration skill has an "Image selection" table with default image names and tag
forms. Check them against what your mirror really carries: your internal catalog
page, the Harbor, Nexus or Artifactory UI, or `docker manifest inspect`. Record any
renamed images in `organization.md` §2.

Delete the skills for stacks you do not use.

## Step 5: publish, and tell people

Commit and push to your internal repository. That repository is now what everyone
installs from. Send teams the link to [Installing the skills](./install.md), with your
repository's address in place of the example one.

## Step 6: keep the checks running

The repository checks itself on every pull request: skill format, undefined
`organization.md` values, broken links, the crypto patterns, Markdown and leaked
secrets. Keep them running in your copy so that an edit to `organization.md` or to a
skill cannot quietly break things. The checks run on Chainguard Checks, and a GitHub
Actions workflow with the same checks is kept beside them. [Checks and CI](./ci.md)
explains each check and what your organization needs for either one to run.

## Staying current

Your values live only in `organization.md`, never in the `SKILL.md` files. That is
what lets improvements to the skills merge cleanly:

```bash
git fetch upstream
git merge upstream/main     # conflicts, if any, stay inside organization.md and README.md
git push origin main
```

Teams that installed with a git submodule pick the change up with one command. The
others copy again. See [Installing the skills](./install.md).

## What to edit for what

| You want to change… | Edit |
|---|---|
| Registry, proxy endpoints, authentication, network, certificates, ports, tags, labels, contact | `organization.md` |
| Image names your catalog uses (Custom Assembly renames) | `organization.md` §2 |
| FIPS policy: scope, accepted modules, algorithm and TLS rules, evidence, sign-off | `organization.md` §10 |
| Whether the crypto check holds a migration up | `organization.md` §10.6 |
| Chainguard Libraries: ecosystems, what engineers may run, append or replace, repository URLs, verification, exceptions | `organization.md` §13 |
| How a migration is done (rules, procedure, templates) | The `SKILL.md` of that skill |
| Java FIPS rules | `skills/chainguard-java-migration/references/java-fips.md` |
| The FIPS module snapshot (it is dated: refresh it from Chainguard's FIPS commitment page) | `skills/chainguard-fips-review/references/fips-modules.md` |
| FIPS code-scan rules, including your own in the `ORG-` ID range | `skills/chainguard-fips-review/references/fips-code-patterns.md` |
| The weak-crypto patterns a migration checks | The "Crypto check" section of each migration skill, with a matching line in `tests/crypto-check/` |
| Whose signed commits a pull request to this repository may carry | `.chainguard/source.yaml` (see [Checks and CI](./ci.md#commit-signing)) |

## Restricted and air-gapped networks

The skills were written for networks where engineers cannot reach the internet:

- A skill is Markdown. Installing one is copying files; nothing is downloaded when it
  runs.
- Every `FROM` line and every dependency download goes through the internal
  endpoints in `organization.md`. `cgr.dev` and the public package registries are
  treated as unreachable.
- **No egress is the default.** A `curl`, `wget`, `ADD <url>` or `git clone` in an
  existing Dockerfile that reaches outside the organization is never carried into
  `Dockerfile.chainguard`. To allow a host, name it in `organization.md` §5.
- When something is not available inside the network, the agent prints a `MISSING:`
  line for the platform team instead of reaching outside.
- `scripts/lint.py` needs only Python 3 and `grep`, so the main check runs in any
  pipeline. Chainguard Checks and the GitHub Actions workflow need more: see
  [Checks and CI](./ci.md#restricted-networks-and-github-enterprise-server).
