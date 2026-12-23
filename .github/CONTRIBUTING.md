# Contributing

First of all, **thank you** for contributing, **you are awesome**! 🎉

Bug reports, feature requests, documentation fixes and code are all welcome.

## Before you start

- **Bugs:** [open an issue](https://github.com/fre5h/transliteration-go/issues) with the input text, the output you
  got and the output you expected. When the result goes against the official transliteration rules, link the rule.
- **New features or larger changes:** open an issue first so we can agree on the approach before you write code.
- **Small fixes** (typos, docs, obvious bugs): just open a pull request.

## Development setup

You need the Go version from [`go.mod`](../go.mod) or newer, and optionally
[golangci-lint](https://golangci-lint.run/welcome/install/) v2.

```bash
git clone https://github.com/<your-username>/transliteration-go.git
cd transliteration-go
go test ./...
```

## Before you open a pull request

Run the same checks as [CI](workflows/ci.yml):

```bash
gofmt -l .                     # must print nothing
go vet ./...
go mod tidy -diff              # must print nothing
go test -race -shuffle=on ./...
golangci-lint run
```

Also make sure that:

- you **added or updated tests**: every change in the transliteration rules needs test cases in
  `transliteration_test.go`;
- you **updated the documentation** (`README.md`, Go doc comments) when behavior or the public API changes;
- the public API stays **backward compatible**; a breaking change needs a discussion first.

## Commits and pull requests

- Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org/) style, for example
  `feat: improve transliteration`, `fix: handle apostrophe before "є"`, `docs: update examples`.
- Keep a pull request focused on one change, and describe what it changes and why.
- Rebase your branch on the latest `main` instead of merging `main` into it.
- Pull requests are squash-merged, so there is no need to tidy up `fix tests` commits yourself.
- CI must pass before a pull request can be merged.

## License

By contributing, you agree that your contributions are licensed under the project's [MIT License](../LICENSE).

Thank you! 💙💛
