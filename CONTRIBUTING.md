# Contributing to Tailcove

Thanks for wanting to help. This guide covers every public Tailcove repository: the client libraries, the agent, the Terraform provider and the editor extension.

## Bugs

Open an issue in the repository of the package you're using and pick the bug template. Tell us the package version, your runtime (PHP, Node, Python, Dart, Rust, Go) and its version, what you ran, what you expected and what happened instead. A few lines of output or a short snippet that shows the problem saves a lot of back and forth.

If the problem is with the Tailcove app itself rather than a package, email hello@tailcove.dev.

## Features

Open an issue with the feature template before you write the code. Tell us what you're trying to do, not only the change you have in mind. A quick agreement on the shape of it means your pull request won't sit waiting on a design question.

## Pull requests

1. Fork the repository and branch from `main`.
2. Keep one change per pull request. A bug fix and an unrelated cleanup are easier to review as two.
3. Add or update tests for what you changed, and run the package's test suite before you push. How to build and test a package is in its `DEVELOPMENT.md` or `AGENTS.md`, and its CI workflow under `.github/workflows` runs the same commands.
4. If the change is something a user would notice (a new option, a changed default, a fixed bug), say so in the pull request description in a sentence or two.

`main` is protected, so every change goes in through a pull request, and CI has to pass where the repository runs it. We review as soon as we can.

## Security

Please don't open a public issue for a security problem. See [SECURITY.md](SECURITY.md).

## Conduct

Everyone taking part is expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contribution is licensed under the MIT license of the repository you're contributing to.
