# Contributing

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) in English, with optional scopes and meaningful descriptions. Examples: `docs: clarify the guide`, `fix(web): correct a link`, and `chore(deps): update dependencies`.

Install the pinned development tool:

```sh
uv tool install commitizen==4.20.1
cz commit
```

All PR titles are validated by Commitizen. Preserve the validated title and useful body when squash merging. Automated commits must also follow the convention.

Follow the [Siderust organization release policy](https://github.com/Siderust/.github/blob/main/RELEASES.md). This repository is not a versioned library distribution; it uses the commit convention without creating artificial package versions or tags. Any existing build and deployment workflow remains unchanged.
