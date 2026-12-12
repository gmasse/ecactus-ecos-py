# Contributing

Thanks for your interest in improving the eCactus ECOS Python client! Contributions of all kinds — bug fixes, new features, and documentation — are welcome.

## Branching and pull requests

- **Target the `dev` branch.** Create your branch from `dev` and open pull requests against `dev`.
- **`main` only receives releases and maintainer hotfixes.** Please do not open feature or fix PRs against it.
- **Pull requests are squash-merged.** The PR title becomes the commit subject on `dev`, so please write it as a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) (`fix: ...`, `feat(client): ...`).
- **Mark breaking changes.** Add `!` to the title (`feat(model)!: ...`) and describe the change under `BREAKING CHANGE:` in the description. Declaring a field that the API already returns counts: it leaves `model_extra` and is renamed in `model_dump()`.

```bash
git checkout dev
git pull
git checkout -b my-feature   # or fix/my-bug
```

## Development setup

Development uses [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/gmasse/ecactus-ecos-py.git
cd ecactus-ecos-py
uv sync   # creates .venv from uv.lock, dev tools included
```

The project supports Python **3.11 through 3.14**.

## Before submitting a pull request

Run the same checks CI runs:

```bash
uv run ruff check                        # linting
uv run ruff format --check               # formatting
uv run mypy                              # type checking
uv run pytest                            # tests
uv run python scripts/unasync.py --check # sync client is in sync with the async one
```

### Keeping the sync client in sync

The synchronous `ecactus.Ecos` class (`src/ecactus/client.py`) is **automatically generated**
from the asynchronous `ecactus.AsyncEcos` class via [`scripts/unasync.py`](scripts/unasync.py).
If you change `AsyncEcos`, regenerate the sync client and commit the result:

```bash
uv run python scripts/unasync.py
```

CI runs `uv run python scripts/unasync.py --check` and will fail if the generated code is out of date.

## Documentation

Preview the documentation locally with:

```bash
uv run mkdocs serve
```

See [README.md](README.md) for more development details and [TODO.md](TODO.md) for pending tasks.

## Dependency updates

Dependabot proposes updates weekly ([`dependabot.yml`](.github/dependabot.yml)). A minor or
patch update merges by itself once the required `ci-ok` check passes
([`dependabot-auto-merge.yml`](.github/workflows/dependabot-auto-merge.yml)); a major update
waits for a maintainer. Version updates land on `dev`. A security update targets `main` and
merges there too, so merge `main` back into `dev` afterwards, as for a hotfix below.

## Releasing

Maintainers only.

1. Bump `version` in `pyproject.toml` on `dev` and refresh the lockfile (`uv lock`).
2. Open a `dev` -> `main` pull request titled `chore(release): X.Y.Z` and merge it with a
   merge commit, never a squash or a rebase. Pass the subject explicitly, since GitHub's
   default is `Merge pull request #N from ...`:

   ```bash
   gh pr merge N --merge --subject "chore(release): X.Y.Z (#N)" --body "One line per highlight."
   ```

   The merge commit keeps `dev` an ancestor of `main`, so the next release only carries
   new work and `dev` needs no syncing afterwards.
3. Tag the merge commit and push the tag:

   ```bash
   git tag -a vX.Y.Z -m "Release X.Y.Z"
   git push origin vX.Y.Z
   ```

4. Publish the GitHub release for that tag.

Publishing the release triggers [`publish.yml`](.github/workflows/publish.yml),
which builds the distributions and uploads them to PyPI through [trusted
publishing](https://docs.pypi.org/trusted-publishers/). There is no API token to
manage: PyPI verifies the workflow's OIDC identity and issues a short-lived
upload credential.

Before building, the workflow checks that the tag is `v` followed by the `version` in
`pyproject.toml` and that the tagged commit is on `main`, and fails otherwise. PyPI never
accepts a version number twice, so a wrong tag must stop there: delete the release and the
tag, then tag the right commit and publish a new release.

## Hotfixes

Maintainers only.

An urgent fix can go straight to `main`. Dependabot security updates always do, since
they ignore the `target-branch: dev` setting. Squash-merge the pull request into `main`,
then merge `main` back into `dev` right away so that `dev` keeps everything `main` has:

```bash
git switch main && git pull --ff-only
git switch dev && git pull --ff-only
git merge main
git push
```

To publish a code fix, bump `version` in the same pull request, then tag `main` and publish
the release as in steps 3 and 4 above.

Never rebase or force-push `main` or `dev`: contributors' clones and forks track them.
