# Changelog

## 0.1.0 - 2026-12-07

Initial release.

- Submit PKCS#10 CSRs to cert-broker-core over mTLS.
- Validate returned leaf public key and requested DNS names.
- Install fullchains atomically.
- Validate nginx configuration before reload and roll back failed deployment.
- Provide dehydrated hook-compatible commands and CI-tested failure paths.
