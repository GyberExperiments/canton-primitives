# Contributing

## Report a bug

[Open an issue](https://github.com/GyberExperiments/canton-primitives/issues) with the steps to reproduce it, what you expected, what happened and your DAML SDK version.

## Send a change

1. Fork the repository and create a branch.
2. Make the change and add a test for it.
3. Run `daml test` in the `daml` folder.
4. Open a pull request and say what changed and why.

## Where help is useful

- Porting the contracts to DAML 3 and the CIP-0056 token interfaces.
- Reading deadlines from ledger time instead of the `currentTime` argument.
- Reviewing who can exercise each choice and whether every change of status makes sense.
- Tests for deadline extensions, partial releases and settlement disputes.

## Code style

- Describe modules and choices with `-- |` comments.
- Give every `assertMsg` a message that says what went wrong.
- Explain a fix in a comment next to it, as the existing `FIX P0-..` notes do.
- Templates, choices and types use PascalCase, fields use camelCase.

By contributing you agree that your work is licensed under GPL v3.
