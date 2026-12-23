---
name: template-backport
description: Backport improvements from the CDP service templates (Node.js frontend and backend, .NET, Java, Python) into an existing service. Use when asked to backport or copy template features or fixes, or catch up with the CDP template. Finds what changed in the template since the service was created, picks out what is relevant, lets the user choose, then applies and verifies each change.
---

# Template backport

Services are created from a snapshot of a CDP template and then drift from it. Bring the service to the same end
result as the template, in the service's own structure. Do not copy template files over the service's files: they
usually contain changes the team made on purpose.

## 1. Find the template and the start date

Run this from the root of the service's repository. If the current folder is not a service repository, ask which one to
use. Read its build files, its agent instructions (such as `AGENTS.md`) and `git status`.

| Template | Typical signs |
|---|---|
| `cdp-node-frontend-template` | `@hapi/hapi` and `govuk-frontend` |
| `cdp-node-backend-template` | `@hapi/hapi` and `mongodb`, no `govuk-frontend` |
| `cdp-node-backend-no-db-template` | `@hapi/hapi`, no `mongodb` or `govuk-frontend` |
| `cdp-dotnet-backend-template` | `*.csproj` |
| `cdp-java-backend-template` | `pom.xml` |
| `cdp-python-backend-template` | `pyproject.toml`, `app/main.py` |

Check the signs in the commit that applied the template (see below), not in the current code, because the team may have
added or removed dependencies since. If the first commit is called "initial commit from <template>@<tag>", use the
template it names. If it is still unclear, ask.

If the user gives a cut-off date, use it as the start date. Turn a relative one, such as "last 3 months", into a real
date, and add `T00:00:00`, because Git otherwise uses the current time of day and can miss commits.

Without a cut-off date, the start date is when the template was applied to the service. That is usually one of the first
commits, called "Applying template" or "Applying template changes". If there is none, use the first commit:

```bash
git log --reverse --date=iso-strict --format='%h %ad %s' | head -5
```

If the clone is shallow (`git rev-parse --is-shallow-repository`), the date is wrong: ask the user to run
`git fetch --unshallow`.

## 2. List what changed in the template since then

By default, make a fresh clone of the template in a new temporary folder (`mktemp -d`), because a copy already on the
machine can be out of date. If the clone fails, stop and say so. Do not work from memory.
Here `<template-repo>` is that folder and `<ref>` is `origin/main`.

```bash
git clone https://github.com/DEFRA/<template>.git <template-repo>
git -C <template-repo> log <ref> --first-parent --since=<start-date> --date=short --stat --format='%n%h %ad %s%n%b'
```

If the user names a local template folder or a branch, for example to try a template change before it is merged, use that
instead:

- **Local folder:** do not clone. `<template-repo>` is their folder, and `<ref>` is the branch they named or `HEAD`. Only
  read from it: never check out, pull or change anything there. Only committed changes are visible, so if `git status`
  shows uncommitted changes, tell the user they are not included.
- **Branch on GitHub:** clone as above, and `<ref>` is `origin/<branch>`.

Say in the results which start date, folder, branch and commit you used.

If the template's first commit is later than the service's first commit, the service was not created from it. Tell the user, and
treat every change as something to compare, not something the service once had.

## 3. Keep only what is relevant

Leave out:

- Dependency and runtime version bumps, unless a fix needs one or the bump is itself the fix (the commit message
  describes a bug or security problem).
- Changes to the template's own example code, README or housekeeping.
- Changes that were later reverted or replaced. The template's code at `<ref>` is the target, not each step on the way.

Many titles are vague, such as "Merge pull request #138". Judge those by the files changed and the diff, not the title.
`-m --first-parent` shows the diff of a merge commit:

```bash
git -C <template-repo> show -m --first-parent <commit> -- . ':!package-lock.json' ':!uv.lock'
```

If that prints no diff, only a lockfile changed: read the commit message and run it again without the exclusions.

Group commits that belong to the same improvement. Then check each improvement against the service's **current code**,
because the team may already have made the change themselves. Mark it as missing, already done, or not applicable (for
example a Redis fix in a service without Redis).

## 4. Let the user choose

Show the missing improvements, most valuable first: security and production problems, then reliability, then developer
convenience. For each one give:

- what it fixes, in one sentence
- the template commits
- the service files it would change
- the risk, including anything outside this repository, such as `cdp-app-config` or a GitHub or SonarQube Cloud setting

Then list, in one line each, what you left out and why, so the user can disagree. Change nothing before they choose.

## 5. Apply and verify, one improvement at a time

1. If files you need to change have uncommitted changes, ask before editing them.
2. Run the service's own tests and lint first, so existing failures are not blamed on the backport.
3. Make the change. Keep the service's folders, code style and test framework. Bring over the template's tests for it,
   adapted to the service. Leave out unrelated changes from the same commit.
4. Run the tests and lint again, and check the behaviour the change is meant to fix, not only that the tests pass. For
   a Dockerfile change, build the image, start it and call `/health`. Fix and repeat until there are no
   failures that step 2 did not already show. Report those existing failures, but do not fix them.

Stop and ask when:

- You cannot map the template's change onto the service's code with confidence.
- The change would remove behaviour the team added.
- An existing test has to be weakened or deleted to pass.

## 6. Report

For each improvement: files changed, how the service differed from the template, and the result of each check. If a
check could not run, or only a deployment or a GitHub workflow run can prove the change, say so and do not call it done.
Delete the temporary clone if you made one, never the user's own template folder. Leave committing, pushing and deploying to the user.
