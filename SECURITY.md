# Security Policy

`wickra-shazam` is analysis software: it fingerprints market states and computes
similarity over historical data, and places no orders. It holds no order-secret
material and opens no authenticated connections on its default path (the optional
`live` fingerprint feature only reads public data). The attack surface is
therefore narrow — principally the parsing of untrusted `FingerprintSpec` /
history data as it crosses the C ABI and WASM boundary. See [THREAT_MODEL.md](THREAT_MODEL.md) for the asset
inventory and trust boundaries.

## Supported versions

Security fixes land on `main` and ship in the next release. We support the latest
release, `0.2.4`, and nothing older.

| Version | Supported |
|---------|-----------|
| 0.2.4 (latest) | ✅ |

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for security
problems.** Report privately through either channel:

- GitHub → the repository's **Security** tab → **Report a vulnerability**
  (private advisory), or
- email **support@wickra.org**.

Include a description, affected version/commit, reproduction steps and impact.

We acknowledge a report within 5 working days, agree a disclosure timeline, and credit
reporters who wish to be named once a fix ships.

## Scope

In scope: memory-safety or panic-across-FFI flaws in the C ABI hub and its
buffer protocol, denial-of-service through a hostile `FingerprintSpec` or dataset (for
example unbounded allocation while parsing), and any input that makes a binding
return a corrupted or non-deterministic report. Out of scope: incorrect indicator
mathematics (a functional bug, not a vulnerability) and advisories in third-party
crates that are already tracked and triaged.

## Fingerprinting the release itself

This one is a digest GitHub has on record: it ties a crate, wheel, sdist, NuGet
package, jar or C ABI archive to the workflow run that produced it.

```bash
gh attestation verify <file> --repo wickra-lib/wickra-shazam
```

For a good answer to compare with, for npm packages and signed tags, and for how the
dependencies are vetted, read
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).

## Vulnerability disclosure (VEX)

This repository ships a machine-readable VEX record in
[`osv-scanner.toml`](osv-scanner.toml), kept in lock-step with the cargo-deny
advisory ignore list in [`deny.toml`](deny.toml). Any advisory assessed as not
affecting `wickra-shazam` is documented there with a reason, so downstream
scanners see an explicit, auditable justification rather than an unexplained
suppression.
