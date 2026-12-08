# Dehydrated hook outline

The broker client does not replace Dehydrated's certificate ownership or deployment lifecycle. A deployment can use a hook around the generated CSR and local private key.

```sh
#!/usr/bin/env bash
set -euo pipefail

if [[ "${1:-}" == "deploy_cert" ]]; then
  domain="$2"
  key_file="$3"
  cert_file="$4"
  fullchain_file="$5"

  # Generate a CSR from key_file locally if the workflow does not already provide one.
  # The CSR path and broker mTLS identity must be supplied by deployment configuration.
  cert-broker-dehydrated request \
    --broker-url "$CERT_BROKER_URL" \
    --csr "$CSR_FILE" \
    --client-cert "$CERT_BROKER_CLIENT_CERT" \
    --client-key "$CERT_BROKER_CLIENT_KEY" \
    ${CERT_BROKER_SERVER_CA:+--server-ca "$CERT_BROKER_SERVER_CA"} \
    --output "$fullchain_file.new"

  cert-broker-dehydrated deploy-nginx \
    --fullchain "$fullchain_file.new" \
    --destination "$fullchain_file" \
    --nginx-command nginx \
    --reload-command 'nginx -s reload'
fi
```

The exact Dehydrated hook shape depends on how the consuming deployment manages keys and certificate locations. The invariant is that the client receives a local CSR, never the service private key, and performs no ACME or DNS-provider operation.
