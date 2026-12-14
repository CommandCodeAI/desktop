# Security

Please do not report security vulnerabilities in public GitHub issues or
Discord channels. Use GitHub's
[private vulnerability report](https://github.com/CommandCodeAI/desktop/security/advisories/new)
so the Command Code team can investigate with you privately.

If GitHub reporting is unavailable, email
[team@commandcode.ai](mailto:team@commandcode.ai). Include:

- A clear description of the issue and its potential impact
- The affected Command Code GUI version and operating system
- Reproduction steps or a minimal proof of concept
- Any relevant logs with credentials and private project data removed

We will acknowledge the report, investigate it, and coordinate disclosure with
you when appropriate.

## Build integrity and signing

Get Command Code only from the official
[CommandCodeAI/desktop repository](https://github.com/CommandCodeAI/desktop)
or its one-line installers, which verify GitHub's published SHA-256 digest
before installing.

macOS releases are signed with a Developer ID and notarized; the macOS
installer stops if either check fails. The Windows installer is not yet
Authenticode signed, so the PowerShell installer asks for explicit
confirmation after the SHA-256 check passes. A digest confirms that a download
matches the file published on GitHub; it complements, but does not replace,
operating-system code signing.
