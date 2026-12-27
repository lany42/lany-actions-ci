# Mirror runbook

Checklists for bringing a repository onto GitHub as a mirror and for rotating
the credentials the mirrors share. `REPOSITORY` stands for the repository
name, which is the same on `git.colorized.life` and under `lany42` on GitHub.

Token values belong in a password manager and in GitHub Actions secrets.
Never write them, or the lists of repositories, into Git. This repository
ignores `mirrors.txt` and `publishers.txt` for that reason.

| Setting | Kind | Purpose |
| --- | --- | --- |
| `REPO_MIRROR` | Secret | Fine-grained PAT that writes branches and tags to the mirror. |
| `MIRROR_ENABLED` | Variable | `true` lets the mirror job run. |
| `REGISTRY_ACCESS_TOKEN` | Secret | Comfy registry key, only where the project publishes. |
| `REGISTRY_PUBLISH_ENABLED` | Variable | `true` lets the publish job run. |

## Onboard a new mirror

These steps take a repository that exists only on `git.colorized.life` to a
working GitHub mirror. Do them in order.

### 0. Preflight

The canonical repository must be public and must allow anonymous HTTPS
clones, because the mirror action fetches without credentials. Check it with
credentials switched off:

```sh
GIT_TERMINAL_PROMPT=0 git -c credential.helper= ls-remote --refs --heads --tags \
  https://git.colorized.life/REPOSITORY.git
```

The output must list `main`.

### 1. Commit the mirror setup to origin

In the local project, commit:

- A README line naming the canonical home, such as "The canonical home of
  this repository is at https://git.colorized.life/REPOSITORY/".
- The origin-only rule at the top of `AGENTS.md`:

  ```text
  If a push is requested, only push to `origin`. Never push to a mirror remote unless the user explicitly overrides this rule.
  ```

- `.github/workflows/mirror.yml` from the [README](../README.md#install).
  Replace `REPOSITORY` and `COMMIT_SHA`, and pick a cron minute no other
  mirror uses. Add `publish.yml` or `preflight.yml` when the project needs
  them.

Push the commit to `origin`, then repeat the preflight command and confirm
it shows the new commit on `main` and every tag meant to be public. The
action refuses to run when canonical `main` lacks the commit GitHub runs the
workflow from, so origin must have everything before GitHub does.

### 2. Create the empty GitHub repository

```sh
gh repo create lany42/REPOSITORY --public \
  --description 'Mirror of https://git.colorized.life/REPOSITORY/' \
  --homepage https://git.colorized.life/REPOSITORY/
```

The description and homepage fill the repository's About section, so a
visitor sees at once that this is a mirror and where the canonical home is.

Leave it empty: no README, license or `.gitignore`. Anything GitHub adds
would diverge from the canonical history.

### 3. Manual: provision the PAT

This step is done by hand in the GitHub web interface, and it needs the
repository from step 2 to exist.

1. Add `lany42/REPOSITORY` to `mirrors.txt`.
2. Open the fine-grained PAT used for mirroring and add the new repository
   under **Only select repositories**.
3. Regenerate the PAT and store the new value in the password manager.
4. Set the new value on every mirror, as in
   [Rotate the mirroring PAT](#rotate-the-mirroring-pat):

   ```sh
   python3 scripts/set_shared_secret.py --repos mirrors.txt --name REPO_MIRROR
   ```

Regenerating invalidates the old value everywhere, which is why every mirror
gets the new one. This is simpler than keeping the old value around to upload
to one more repository.

If the project publishes to the Comfy registry, also set
`REGISTRY_ACCESS_TOKEN` on the new repository. Leave
`REGISTRY_PUBLISH_ENABLED` unset until the first release is ready.

### 4. Seed GitHub once over SSH

```sh
git remote add github git@github.com:lany42/REPOSITORY.git
git push github main --tags
```

Push any other branch that origin carries as well. This is the one explicit
exception to the origin-only rule. Every later update goes to `origin` and
reaches GitHub through the workflow.

Confirm that both hosts now hold the same branches and tags. The command
prints nothing when they match:

```sh
diff \
  <(git ls-remote --refs --heads --tags https://git.colorized.life/REPOSITORY.git | sort) \
  <(git ls-remote --refs --heads --tags https://github.com/lany42/REPOSITORY.git | sort)
```

### 5. Watch the workflow run while disabled

```sh
gh workflow run mirror.yml --repo lany42/REPOSITORY --ref main
gh run list --repo lany42/REPOSITORY --workflow mirror.yml --limit 1
```

With `MIRROR_ENABLED` unset, the run finishes with the `mirror` job skipped.
That shows Actions is on and GitHub has picked up the workflow from `main`.
Nothing is fetched or pushed, so this does not exercise the action or the
PAT.

### 6. Enable mirroring

```sh
gh variable set MIRROR_ENABLED --body true --repo lany42/REPOSITORY
```

### 7. Run the workflow once more

Dispatch it again with the commands from step 5. The `mirror` job now runs
and reports "The mirror already matches the canonical branches and tags",
with **Update GitHub branches and tags** skipped.

A run without changes never uses the PAT. The token is first tested by the
next push to `origin`: on the run after it, confirm that **Update GitHub
branches and tags** succeeds.

## Rotate the mirroring PAT

Pick an expiry about twice as long as the rotation interval, so a missed
maintenance day is recoverable. Keep the secret name fixed, so that rotation
never needs a workflow change.

- [ ] Review `mirrors.txt`. Add new mirrors and remove retired ones.
- [ ] Check the PAT's settings: resource owner `lany42`, **Only select
      repositories** with exactly the mirrors, **Contents** and
      **Workflows** read/write, and the automatic read-only **Metadata**.
      See [managing personal access tokens][github-pat].
- [ ] Regenerate the PAT and store the new value in the password manager.
- [ ] Set it on every mirror. The script reads the value from a hidden
      prompt and checks that each secret's timestamp changed:

  ```sh
  python3 scripts/set_shared_secret.py --repos mirrors.txt --name REPO_MIRROR
  ```

- [ ] Test a real write. Push a legitimate update to `origin` in at least
      one mirrored project, then dispatch the mirrors:

  ```sh
  python3 scripts/run_mirrors.py --repos mirrors.txt
  ```

- [ ] Confirm that **Update GitHub branches and tags** succeeded in a run
      that had changes. A green run without changes proves nothing about
      the token.
- [ ] Confirm that scheduled runs are still enabled in each mirror. GitHub
      can disable schedules in an inactive repository, and setting a secret
      does not count as activity.

Use the administrative `gh` login to set secrets. The mirroring PAT needs no
permission to manage them.

Between regenerating the PAT and setting the secret, a mirror run with
changes fails at the push. It changes nothing and the next run retries.

A mirror run with changes dispatches `publish.yml` where one is configured.
That publishes only when a tag is newer than every registry version, so a
branch update made to test the token releases nothing.

## Rotate the Comfy registry key

- [ ] Create a replacement key under the publisher and keep the old one for
      now. Store the replacement in the password manager. See
      [registry publishing][comfy-publishing].
- [ ] List the repositories that publish in their own file, then set the
      key on each:

  ```sh
  python3 scripts/set_shared_secret.py --repos publishers.txt \
    --name REGISTRY_ACCESS_TOKEN
  ```

- [ ] Confirm the key with the next planned release. A skipped publish step
      does not test it. Do not republish an existing version, or invent
      one, only to test the rotation.
- [ ] After a release has published with the new key, and running workflows
      that hold the old key have finished, revoke the old key.

Registry keys have no documented expiry, so do not assume GitHub's PAT
lifetime applies to them. The rotation can share the PAT's calendar, but its
verification waits for a real release.

[github-pat]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
[comfy-publishing]: https://docs.comfy.org/registry/publishing
