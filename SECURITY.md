# Security

Report a vulnerability privately through
[GitHub's security advisories](https://github.com/immannino/boapi/security/advisories/new).
Please do not open a public issue for it.

Fixes go into a new release of the latest version only. `boapi` is early software for a
pre-alpha language (`Blood 0.0.26`). The generator is pure Blood with zero FFI and uses
`std.crypto.sha256` only for deterministic manifest checksums. Generated HTTP servers and SDK
clients target Blood's `pkg/http`, whose pre-alpha TLS and cryptography are unaudited and not
for production use.

Problems in Blood itself belong with [`anomalyco/blood`](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md).
