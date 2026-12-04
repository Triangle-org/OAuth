# Security policy

## Supported versions

Security reports are reviewed against the current default branch. Check the installed `triangle/oauth` package, PHP, Triangle Engine, and Localzet HTTP versions before reporting.

## Report a vulnerability

Send reports privately to [security@localzet.com](mailto:security@localzet.com). Do not publish exploit details in issues or pull requests. Include affected versions, impact, and a minimal reproduction with synthetic provider responses. Never send client secrets, access tokens, authorization codes, or real account data.

There is no published response-time or backport SLA. Coordinate public disclosure after a fix or mitigation is available.

## Operational boundary

Applications must validate OAuth `state`, protect credentials, restrict redirect targets, and configure provider-specific authorization. The package does not replace application access control.
