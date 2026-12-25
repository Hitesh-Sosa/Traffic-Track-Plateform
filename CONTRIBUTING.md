# Contributing to TrafTrack 3.0

Thank you for contributing to TrafTrack 3.0.

## Branch Structure

- `main`: stable branch.
- `develop`: integrated development branch.
- `feature/*`: new features.
- `fix/*`: bug fixes.
- `docs/*`: documentation changes.

## Development Workflow

1. Update your local `develop` branch.
2. Create a new feature, fix, or documentation branch.
3. Implement your changes.
4. Run relevant tests.
5. Commit your work with a meaningful message.
6. Push your branch to GitHub.
7. Open a pull request targeting `develop`.
8. Request review from another team member.
9. Resolve review comments before merging.

## Commit Message Convention

Use these prefixes:

- `feat:` new functionality.
- `fix:` bug fixes.
- `docs:` documentation changes.
- `test:` test-related changes.
- `security:` security improvements.
- `refactor:` code restructuring.
- `chore:` maintenance and configuration.

Examples:

- `feat: add vehicle search API`
- `fix: resolve authentication error`
- `docs: update system architecture`
- `chore: add GitHub issue templates`

## Code Quality

- Write readable and maintainable code.
- Use meaningful names.
- Avoid committing generated files unnecessarily.
- Add tests for important functionality.
- Update documentation when behaviour or APIs change.

## Security Requirements

- Never commit secrets or real personal data.
- Validate user input.
- Enforce authentication and authorization on protected operations.
- Follow secure coding practices.

## Legal and Enforcement Requirements

Changes affecting warnings, challans, traffic offences, evidence, appeals, payments, or citizens' legal rights must be documented and reviewed against the applicable legal requirements.

Do not assume that a software rule automatically has legal authority. Record the relevant jurisdiction and legal basis, and request legal review before approving such changes.
