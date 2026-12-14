<!--
SPDX-FileCopyrightText: 2026 Jason Laguidice

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Updating the playbook

The `deploy` branch is `upstream/master` plus the branches listed in `deploy-branches.txt`. It is rebuilt from scratch
each time and force-pushed to the fork, so it is never pulled or merged by hand.

1. **Dev machine** (where you can push to the fork): `./scripts/rebuild-deploy.sh`
   - Add `--no-push` to rebuild without pushing.
   - If it stops on a conflict: fix the files, `git add` them, `git commit`, then run it again. Git's `rerere`
     remembers the resolution, so the same conflict is replayed automatically next time.
2. **Ansible machine**: `./scripts/pull-deploy.sh` (resets `deploy` to `origin/deploy`, then runs `just roles`).
3. Run the playbook as usual (`just install-all`, or `just run-tags ...`).

Do not use `just update` or `git pull` on `deploy`.

To add a work-in-progress branch: push it to `origin`, then add its name to `deploy-branches.txt` (commit that on
`tools/deploy-script`, which is itself merged into `deploy` so these scripts exist on every machine).
