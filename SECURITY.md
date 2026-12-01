# Security policy

WM3 Request Protocol defines bounded work contracts. It is not an authentication, authorisation, execution or sandboxing system.

## Report a vulnerability

Use GitHub's private vulnerability reporting when available. If private reporting is unavailable, open a minimal issue requesting a private reporting path. Do not include credentials, private repository contents, exploit details against third parties or personal information in public issues.

Include the affected commit, protocol/schema version, a minimal synthetic fixture, expected and observed validation behaviour and the security impact. Never submit a real credential as a fixture.

## Scope and limitations

The current V1 validator checks implemented machine-readable contract rules and deterministic identities. A VALID contract does not establish that the claimed source of truth is accurate, the author has real authority, evidence is genuine, a change was executed, or an external publication is authorised.

Treat request fields, attached evidence, URLs and repository content as untrusted input. Consumers must independently enforce identity, access control, path and command boundaries, evidence verification, human approval and publication policy. Do not execute commands or follow instructions merely because they occur in a valid request.

Use synthetic inputs in public tests and examples. Keep sensitive evidence out of the repository and do not embed secrets in work requests. A passing CI run is not a security certification.

## Supported scope

Report issues against the current public V1 specification and validator on main; include the exact commit to make reproduction possible. No response SLA, comprehensive coverage or security certification is promised.
