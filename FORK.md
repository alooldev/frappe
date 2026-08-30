# frappe — alool fork

A standalone fork of the Frappe framework. It shares **no git history** with
upstream. The commit below is the exact upstream point this content was taken
from — the one fact that cannot be re-derived, so it lives here.

    base     frappe/frappe@0be60be5dd9683d690ec3b89796fa44d7dadc048
    date     2025-11-14
    from     upstream `develop`, last commit before the Workspace Sidebar rework
    why      pinned to keep the pre-rework desk sidebar
    version  16.0.0-dev

## Creating a bench from this (any machine, incl. VPS)

    bench init --frappe-path git@github.com:alooldev/frappe.git \
               --frappe-branch alool \
               --python python3.12 \
               <benchname>

**Always pass `--python`.** Without it bench uses whatever `python3` it finds.
This code is from Nov 2025 and was never tested on 3.13/3.14. `pyproject.toml`
allows `>=3.10,<3.15`, so 3.15 will hard-fail outright.

Requirements: Python 3.10–3.12 (use 3.12) · Node >= 18 · MariaDB · Redis

## Remotes

`bench init` names the remote it cloned from **`upstream`**, and `bench update`
pulls from the remote called `upstream`. So in a bench, `upstream` is this fork
— which is correct. Never repoint it at frappe/frappe: `bench update --reset`
runs `git reset --hard upstream/<branch>` and would destroy the fork.

In the maintainer checkout the convention is:

    upstream   alooldev/frappe    this fork
    frappe     frappe/frappe      read-only supply line

## Attaching the supply line

Upstream history is not carried here. Attach it only when needed:

    git remote add frappe https://github.com/frappe/frappe.git
    git fetch frappe --filter=blob:none      # ~60MB; omit filter for full ~800MB

## What upstream has that this doesn't

    git log --oneline 0be60be5dd9683d690ec3b89796fa44d7dadc048..frappe/version-16-hotfix

Works without shared ancestry — both ends are upstream commits.

## Taking a fix

    git cherry-pick -x <sha>

Always `-x`. It stamps the source commit into the message, permanently.
Every commit above the root is one of two kinds:

    backport: <subject>    a cherry-pick from upstream
    local:    <subject>    own change, no upstream equivalent

Record what you evaluated and rejected in BACKPORTS.md, or you will re-read the
same thousands of commits every cycle.

## Detaching again

    git remote remove frappe && git gc --prune=now
