# Security Policy

This repository is the demonstration application for
[`code_secure_flutter`](https://github.com/ChristophJP5/code_secure_flutter).
It exists to show the lint rules in action. It is not a production app, is not
hardened for deployment, and should not be published as-is.

## Supported versions

| Version | Supported |
| ------- | --------- |
| `main`  | ✅        |
| older   | ❌        |

Only the current `main` branch receives fixes.

## Reporting a vulnerability

**Do not open a public issue for security problems.**

Use GitHub's private vulnerability reporting on this repository:

- [Report a vulnerability](https://github.com/ChristophJP5/code_secure_flutter_example/security/advisories/new)

If private reporting is unavailable, contact the maintainer
([@ChristophJP5](https://github.com/ChristophJP5)) through GitHub and ask for a
private channel. Please do not include exploit details in a public issue,
discussion, or pull request.

A useful report includes:

- the affected file or dependency;
- steps or a minimal example that reproduces the problem;
- the impact you expect;
- any suggested fix.

## What counts as a security issue here

- an example that demonstrates an unsafe practice as if it were recommended;
- a misconfigured lint setup that silently disables a security rule;
- accidental inclusion of secrets, tokens, or personal data;
- a vulnerable dependency or GitHub Actions workflow configuration.

The lint rules themselves are maintained in
[`code_secure_flutter`](https://github.com/ChristophJP5/code_secure_flutter);
report bugs or bypasses of a rule there.

## A note on the security model

The example app is a teaching aid. It has no backend, no user accounts, and no
sensitive data, and it does not claim to be secure when copied into a product.
Findings that only apply to a deliberately deployed copy are out of scope.

## Our response

We aim to acknowledge reports within a few business days and will keep you
updated while we investigate. Fixes are applied on `main` and, where relevant,
announced in a GitHub Security Advisory. Disclosure timing is coordinated with
the reporter.

## Safe harbor

We will not pursue legal action against researchers who act in good faith,
test only against their own copies of the project, avoid privacy violations,
data loss, and service disruption, and report findings privately through the
process above.
