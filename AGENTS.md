# Working on Tactical Board

Soccer tactics board that runs entirely in the browser: React 19, TypeScript, Vite and Tailwind v4. [README.md](README.md) has the setup and all commands. This file covers how we work and what is easy to get wrong.

## Before calling work done

- Run `npm test`, `npm run lint` and `npm run build`.
- Also run `npm run test:e2e` (Playwright) after changing pointer or touch handling, zoom, export, storage, share links or a dependency.
- Add a [CHANGELOG.md](CHANGELOG.md) entry under **Unreleased** for anything a user can see.

## Rules the code depends on

- There is no server and there are no accounts. Boards live in `localStorage`, project files and share links, and nothing is uploaded.
- Boards saved by earlier versions must keep opening. A format change needs a migration and a higher schema version.
- Usage events carry counts, booleans and fixed categories, never board content. See `openspec/specs/usage-analytics/`.
- [docs/agent/](docs/agent/) describes the `.tacticalboard` file format and is shipped to users, so keep it exact. A change to the format or its validation must update it. After changing it, run `npm run build:ai` and commit the files in `public/ai/`.

## Specs come first

Changes in behavior are planned with [OpenSpec](https://github.com/Fission-AI/OpenSpec).

- Propose the change in `openspec/changes/` (`/opsx:propose` in Claude Code), wait for the user to approve it, build it (`/opsx:apply`), then archive it (`/opsx:archive`). Do not edit code for a behavior change without an approved proposal.
- Bug fixes that restore specified behavior, refactors, dependency updates and documentation need no proposal.
- Where the truth is:
  - [openspec/specs/](openspec/specs/): anything added or changed since v1.6.0. It takes precedence.
  - [docs/specs/](docs/specs/): the v1.6.0 baseline for everything else.
  - [docs/roadmap.md](docs/roadmap.md): ideas, not committed work.
- When code and spec disagree, say so and ask which one is wrong. Do not quietly change either to match the other.
- Rules for proposals, specs and tasks are in [openspec/config.yaml](openspec/config.yaml).

## Review by another model

Before a change reaches `main`, have a different model than the one that wrote it do the review: Sonnet 5.6, or Opus 5.5 if Sonnet wrote the change. It follows [.claude/agents/pr-reviewer.md](.claude/agents/pr-reviewer.md). In Claude Code, run the `pr-reviewer` agent, which uses Sonnet 5.6. For Opus 5.5, start `claude --agent pr-reviewer --model claude-opus-5-5` (Claude Code 2.1.280 or newer). In other tools, start a fresh session with one of these models and give it that file and the branch or pull request number.

Check each finding yourself. Fix the real ones, and give a reason for each one you dismiss.

## Branches and publishing

- Work happens on `develop` or a branch. Cloudflare Pages builds a preview of each; `develop` is at https://develop.tactical-board-bkp.pages.dev/.
- Every push to `main` publishes https://tacticalboard.app/. Do not push or merge there without the user's approval, or before CI has passed.
- After merging something straight into `main`, such as a Dependabot update, bring `develop` up to date.
- Commit messages start with a type: `feat:`, `fix:`, `docs:`, `test:`, `ci:` or `chore:`.
- To release: raise the version in `package.json` and `package-lock.json`, move the **Unreleased** entries in the changelog under the new version and update the compare links at the bottom, tag the commit `v<version>`, and publish a GitHub Release. The tag and files of a published release can't be changed.

## GitHub

- The repository belongs to the `tamsler` account. If `gh` is signed in to another account, use this one for single commands instead of switching: `GH_TOKEN=$(gh auth token --user tamsler) gh ...`
- Only GitHub's own actions are allowed, and each must be pinned to a full commit with the version in a comment. Dependabot updates actions and packages.
- Dependabot's npm pull requests all edit `package-lock.json`, so merge them one at a time. If one conflicts, comment `@dependabot rebase` on it.
- Never commit secrets. Vulnerabilities are reported privately, see [SECURITY.md](SECURITY.md).
