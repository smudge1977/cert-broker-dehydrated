# cert-broker-dehydrated

A Dehydrated-compatible client for obtaining certificates from [cert-broker-core](https://github.com/smudge1977/cert-broker-core) without moving ACME, DNS credentials, or service private keys off their required trust boundaries.

## Trust boundary

- The requesting host creates and retains the service private key.
- The client sends only a signed PKCS#10 CSR to the broker over mTLS.
- The broker owns ACME account state and DNS/API credentials.
- The returned leaf public key and every DNS name are validated before installation.
- nginx configuration is validated before reload, with rollback on validation or reload failure.

## Installation

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install git+https://github.com/smudge1977/cert-broker-dehydrated@v0.1.0
```

## Request a certificate

The CSR and its matching private key remain on the requesting host:

```sh
cert-broker-dehydrated request \
  --broker-url https://broker.example.com/renew \
  --csr ./site.csr \
  --client-cert ./broker-login.crt \
  --client-key ./broker-login.key \
  --output ./site.fullchain.pem
```

The broker's HTTPS certificate is verified normally. For a private broker CA, provide `--server-ca` explicitly.

## Deploy to nginx safely

```sh
cert-broker-dehydrated deploy-nginx \
  --fullchain ./site.fullchain.pem \
  --destination /etc/nginx/tls/site.fullchain.pem \
  --nginx-command nginx \
  --reload-command 'nginx -s reload'
```

The hook stages the new fullchain, backs up the current file, atomically replaces it, runs `nginx -t`, and reloads nginx. If validation or reload fails, the previous file is restored. A consumer-specific hook should arrange its CSR/key paths and invoke this command only after broker response validation succeeds.

For containerized nginx, set the commands to wrappers appropriate for that environment, for example a wrapper passed as a single executable path.

## Dehydrated use

This project intentionally does not implement ACME or DNS-01 hooks. It is a broker client that can be called from a Dehydrated deployment/certificate workflow:

1. Dehydrated or local automation creates the private key and CSR.
2. `cert-broker-dehydrated request` obtains and validates the fullchain.
3. A `deploy_cert` hook invokes the safe nginx installation command.
4. Existing-service validation is performed before reload.

## Security

- Do not disable broker HTTPS verification.
- Never provide a service private key to the broker command; only `--csr` is transmitted.
- Protect broker login private keys separately from service private keys.
- Keep `request_id` in operational logs, but do not log certificate PEM or credentials.
- `/renew` authorization remains enforced by the broker.

## Development

```sh
python -m pip install -e '.[dev]'
pytest -q
```

Licensed under Apache-2.0. See [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md).
