# Security Policy

## Supported versions

Security fixes are currently intended for the latest version on the default branch.

## Reporting a vulnerability

Please do not report security vulnerabilities in public issues or discussions.

If GitHub's private vulnerability reporting is enabled for this repository, use the **Report a vulnerability** option on the repository's Security tab.

If private vulnerability reporting is unavailable, contact the maintainer privately through the contact links on the maintainer's GitHub profile:
https://github.com/farhannaeem00

Please include:
- A clear description of the potential vulnerability.
- Steps to reproduce it or a proof of concept.
- The affected component, endpoint, or version.
- Any suggested mitigation, if known.

Please allow reasonable time for investigation and a fix before publicly disclosing the issue.

## Secret handling

Never commit real API keys, passwords, access tokens, private keys, or production credentials. Use environment variables and keep local `.env` files out of version control. The committed `.env.example` contains placeholders and local-development defaults only; replace them before using the application in any shared or production environment.
