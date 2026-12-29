# Contributing

These rules cover every public repository of [escarcelle](https://github.com/escarcelle).

## Pull requests

Open your pull request into `dev`. It is squash-merged under its title, so write the title in [Conventional Commits](https://www.conventionalcommits.org/) form, as the change users see: `fix: subtitles in mov_text tracks decode again`.

If users notice the change, say what changes for them in the `## Release note` section of the description. The notes of the next stable version are written from there.

A breaking change carries `!` in the title and ends the description with a `BREAKING CHANGE:` footer, one bullet per upgrade step.

Open an issue first to add a dependency, test-only ones included, to add what the README lists as unsupported by design, or to weaken a guarantee the README states. A library takes a new option or exported name when one of our apps benefits from it now or soon, or when the concept the library models expects it.

## Checks

One check has to pass, `ci / validate`. It runs the parts your change touches. [escarcelle/ci](https://github.com/escarcelle/ci#what-is-checked) lists its tools, which you can also run yourself. A merge queue then tests your change once more on the newest `dev` before it goes in.

## What your change becomes

- Each merge into `dev` that changes a published part becomes a test version, such as `v1.3.0-dev.4`.
- The maintainer decides when a test version becomes stable. It is published as it was tested, not built again.
- A branch such as `release/1.2` takes only updates of dependencies for the newest stable version. Do not open a pull request into it.
- `main` points to the newest stable version. Nobody works on it.

Version numbers come from the release workflow. Leave the placeholder `version` in a `package.json` as it is.

## Review

The maintainer reviews every pull request a person opens before it merges.

If an AI assistant wrote a change, have other AI agents review it in depth before you open the pull request. Ideally they run a model from a different provider than the one that wrote it. Use a top-tier model such as Claude Opus for that review, not a small fast one. Open the pull request from the reviewed version, never from the first draft.

## Conduct and security

The [Code of Conduct](CODE_OF_CONDUCT.md) applies to everyone. Report a vulnerability privately through the [security policy](SECURITY.md). [SUPPORT.md](SUPPORT.md) says where to ask.
