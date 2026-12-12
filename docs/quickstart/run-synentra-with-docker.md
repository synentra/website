---
id: run-synentra-with-docker
title: Run Synentra with Docker
sidebar_label: Run with Docker
sidebar_position: 1
description: Run Synentra locally with Docker Compose, Keycloak identity, three demo users, and a mock HTTP target.
---

# Run Synentra with Docker

This guide explains how to run Synentra locally using Docker Compose and the published Synentra container image.

The environment includes:

- **Synentra** — the governance gateway.
- **Keycloak** — the local OpenID Connect identity provider.
- **Three demo users** — `admin`, `reviewer`, and `agent`.
- **Mock target** — a small HTTP service used to test outbound requests.

This is a local development setup. It uses HTTP and demo credentials to keep the setup simple. Do not use these settings in production.

## Prerequisites

Before continuing, install:

- Docker Engine
- Docker Compose v2
- `curl`
- `jq` (optional, for formatting JSON responses)

Verify Docker is available:

```bash
docker --version
docker compose version
```

## Step 1: Create the project directory

Create a directory for the local environment:

```bash
mkdir synentra-docker
cd synentra-docker

mkdir -p config keycloak examples data
```

The directory structure will look like this:

```text
synentra-docker/
├── compose.yaml
├── config/
│   └── appsettings.Development.json
├── keycloak/
│   └── realm-export.json
├── examples/
│   └── mock-target.py
└── data/
```

## Step 2: Configure Keycloak

Keycloak provides the identity provider for the local environment.

The realm is named `synentra` and contains three application users:

| Username | Password | Realm role |
|---|---|---|
| `admin` | `admin-pass` | `admin` |
| `reviewer` | `reviewer-pass` | `reviewer` |
| `agent` | `agent-pass` | `agent` |

These are application-level users, not the Keycloak server administrator.

Create `keycloak/realm-export.json`:

```json
{
  "realm": "synentra",
  "enabled": true,
  "displayName": "Synentra",
  "sslRequired": "none",
  "registrationAllowed": false,
  "resetPasswordAllowed": false,
  "loginWithEmailAllowed": true,
  "duplicateEmailsAllowed": false,
  "verifyEmail": false,
  "loginTheme": "",
  "bruteForceProtected": true,
  "roles": {
    "realm": [
      { "name": "admin" },
      { "name": "reviewer" },
      { "name": "agent" }
    ]
  },
  "users": [
    {
      "username": "admin",
      "firstName": "Synentra",
      "lastName": "Administrator",
      "enabled": true,
      "emailVerified": true,
      "requiredActions": [],
      "email": "admin@example.test",
      "credentials": [
        {
          "type": "password",
          "value": "admin-pass",
          "temporary": false
        }
      ],
      "realmRoles": ["admin"],
      "attributes": {
        "security_scope": ["demo"]
      }
    },
    {
      "username": "reviewer",
      "firstName": "Synentra",
      "lastName": "Reviewer",
      "enabled": true,
      "emailVerified": true,
      "requiredActions": [],
      "email": "reviewer@example.test",
      "credentials": [
        {
          "type": "password",
          "value": "reviewer-pass",
          "temporary": false
        }
      ],
      "realmRoles": ["reviewer"],
      "attributes": {
        "security_scope": ["demo"]
      }
    },
    {
      "username": "agent",
      "firstName": "Synentra",
      "lastName": "Agent",
      "enabled": true,
      "emailVerified": true,
      "requiredActions": [],
      "email": "agent@example.test",
      "credentials": [
        {
          "type": "password",
          "value": "agent-pass",
          "temporary": false
        }
      ],
      "realmRoles": ["agent"],
      "attributes": {
        "security_scope": ["demo"]
      }
    }
  ],
  "clients": [
    {
      "clientId": "synentra-agents",
      "name": "Synentra API audience",
      "protocol": "openid-connect",
      "enabled": true,
      "bearerOnly": true
    },
    {
      "clientId": "synentra-local",
      "name": "Synentra local development client",
      "protocol": "openid-connect",
      "enabled": true,
      "publicClient": true,
      "standardFlowEnabled": true,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": true,
      "serviceAccountsEnabled": false,
      "fullScopeAllowed": true,
      "redirectUris": [
        "http://localhost:7080/*"
      ],
      "webOrigins": [
        "http://localhost:7080"
      ],
      "protocolMappers": [
        {
          "name": "synentra-api-audience",
          "protocol": "openid-connect",
          "protocolMapper": "oidc-audience-mapper",
          "config": {
            "included.client.audience": "synentra-agents",
            "id.token.claim": "false",
            "access.token.claim": "true"
          }
        },
        {
          "name": "application-roles",
          "protocol": "openid-connect",
          "protocolMapper": "oidc-usermodel-realm-role-mapper",
          "config": {
            "claim.name": "roles",
            "jsonType.label": "String",
            "multivalued": "true",
            "id.token.claim": "false",
            "access.token.claim": "true",
            "userinfo.token.claim": "false"
          }
        },
        {
          "name": "security-scope",
          "protocol": "openid-connect",
          "protocolMapper": "oidc-hardcoded-claim-mapper",
          "config": {
            "claim.name": "security_scope",
            "claim.value": "demo",
            "jsonType.label": "String",
            "id.token.claim": "false",
            "access.token.claim": "true"
          }
        }
      ]
    }
  ]
}
```

The `synentra-local` client is a public development client. It enables the password grant so the three demo users can obtain access tokens using `curl`.

The token includes:

- `iss` — the Keycloak realm issuer.
- `aud` — the `synentra-agents` audience.
- `sub` — the Keycloak user subject.
- `roles` — the user's realm roles.
- `security_scope` — the demo security scope.

## Step 3: Configure Synentra

Create `config/appsettings.Development.json`:

```json
{
  "Kestrel": {
    "Endpoints": { "Http": { "Url": "http://0.0.0.0:7080" } },
  },
  "Identity": {
    "Provider": "oidc",
    "Claims": {
      "AgentId": "sub",
      "Roles": "roles",
      "SecurityScope": "security_scope"
    },
    "Providers": {
      "oidc": {
        "Authority": "http://keycloak:8080/realms/synentra",
        "Audience": "synentra-agents",
        "Issuer": "http://keycloak:8080/realms/synentra",
        "RequireHttpsMetadata": false
      }
    }
  },
  "System": {
    "Storage": {
      "Database": {
        "DefaultProvider": "Sqlite",
        "Providers": {
          "Sqlite": {
            "ConnectionString": "Data Source=/app/data/synentra.db"
          }
        }
      }
    }
  },
  "DataProtection": {
    "KeyRingPath": "/app/data/keys"
  },
  "OutboundHttp": {
    "AllowPrivateAddresses": true
  }
}
```

Important configuration details:

- `Authority` identifies the Keycloak realm's OIDC discovery endpoint.
- `Audience` identifies the intended Synentra API audience.
- `Issuer` must match the issuer in the access token.
- `SecurityScopeClaim` identifies the claim used for the security scope.
- `AgentIdClaim` identifies the claim used for the agent identity.
- SQLite data and Data Protection keys are stored under `/app/data`.
- `AllowedDestinations` permits the mock target as an outbound destination.

**OIDC HTTP compatibility note:** The current Synentra OIDC resolver requires an HTTPS authority. The HTTP authority above is therefore not sufficient to make OIDC authentication work with that resolver. Keycloak can run and issue tokens over HTTP in this demo, but Synentra's resolver must be changed to permit HTTP in Development, or Keycloak must be served over HTTPS, before the two can work together for token validation. Do not treat `AllowPrivateAddresses` as an OIDC HTTPS bypass.

## Step 4: Create the mock target

The mock target is a small HTTP server that receives requests from Synentra and returns a JSON response.

Create `examples/mock-target.py`:

```python
#!/usr/bin/env python3

import json
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


class MockTargetHandler(BaseHTTPRequestHandler):
    def _send_json(self, status, payload):
        body = json.dumps(payload, indent=2).encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def _read_body(self):
        length = int(self.headers.get("Content-Length", 0))

        if length <= 0:
            return None

        raw_body = self.rfile.read(length)

        try:
            return json.loads(raw_body)
        except json.JSONDecodeError:
            return raw_body.decode("utf-8", errors="replace")

    def _handle_request(self):
        if self.path == "/health":
            self._send_json(200, {
                "status": "healthy"
            })
            return

        body = self._read_body()

        self._send_json(200, {
            "service": "synentra-mock-target",
            "method": self.command,
            "path": self.path,
            "headers": {
                "content-type": self.headers.get("Content-Type")
            },
            "body": body,
            "timestamp": datetime.now(timezone.utc).isoformat()
        })

    def do_GET(self):
        self._handle_request()

    def do_POST(self):
        self._handle_request()

    def do_PUT(self):
        self._handle_request()

    def do_PATCH(self):
        self._handle_request()

    def do_DELETE(self):
        self._handle_request()

    def log_message(self, format_string, *args):
        print(
            "%s - %s" % (
                self.address_string(),
                format_string % args
            )
        )


if __name__ == "__main__":
    server = ThreadingHTTPServer(
        ("0.0.0.0", 8200),
        MockTargetHandler
    )

    print("Mock target listening on http://0.0.0.0:8200")

    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
    finally:
        server.server_close()
```

## Step 5: Create Docker Compose

Create `compose.yaml` in the project root:

```yaml
services:
  synentra:
    image: ghcr.io/synentra/synentra:latest
    container_name: synentra
    restart: unless-stopped
    ports:
      - "7080:7080"
    volumes:
      - ./config/appsettings.Development.json:/app/appsettings.Development.json:ro
      - ./data:/app/data
    environment:
      ASPNETCORE_URLS: http://+:7080
      ASPNETCORE_ENVIRONMENT: Development
    depends_on:
      - keycloak
      - mock-target

  keycloak:
    image: quay.io/keycloak/keycloak:26.8.1
    container_name: synentra-keycloak
    restart: unless-stopped
    command:
      - start-dev
      - --import-realm
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: keycloak-admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: local-keycloak-admin-password
      KC_HOSTNAME: http://keycloak:8080
      KC_HTTP_ENABLED: "true"
    volumes:
      - ./keycloak/realm-export.json:/opt/keycloak/data/import/synentra-realm.json:ro
      - keycloak_data:/opt/keycloak/data

  mock-target:
    image: python:3.12-slim
    container_name: synentra-mock-target
    restart: unless-stopped
    working_dir: /app
    command: ["python", "mock-target.py"]
    volumes:
      - ./examples/mock-target.py:/app/mock-target.py:ro
    expose:
      - "8200"

volumes:
  keycloak_data:
```

The Synentra image is pulled from GHCR. This setup does not build Synentra from source.

The Keycloak hostname is set to `keycloak` so its issuer matches the address Synentra uses inside the Docker network.

For host-side Keycloak access, add this entry to your hosts file:

```text
127.0.0.1 keycloak
```

On Linux and macOS, the hosts file is `/etc/hosts`. On Windows, it is `C:\Windows\System32\drivers\etc\hosts`.

You can then use `http://keycloak:8080` from your browser and host terminal.

## Step 6: Validate and start the stack

Validate the Compose configuration:

```bash
docker compose config
```

Pull the images:

```bash
docker compose pull
```

Start the services:

```bash
docker compose up -d
```

Check their status:

```bash
docker compose ps
```

Inspect logs:

```bash
docker compose logs -f
```

`depends_on` controls startup order; it does not guarantee that Keycloak or the mock target is ready when Synentra starts.

## Step 7: Open Keycloak

Open:

```text
http://keycloak:8080
```

Sign in to the Keycloak administration console with:

| Field | Value |
|---|---|
| Username | `keycloak-admin` |
| Password | `local-keycloak-admin-password` |

Select the `synentra` realm.

Open **Users** to find:

- `admin`
- `reviewer`
- `agent`

Open each user to inspect their assigned realm role.

The Keycloak bootstrap administrator is separate from the three application users.

## Step 8: Verify the Keycloak realm

Check the OpenID Connect discovery document:

```bash
curl --fail --silent \
  http://keycloak:8080/realms/synentra/.well-known/openid-configuration \
  | jq
```

The response should contain fields such as:

```json
{
  "issuer": "http://keycloak:8080/realms/synentra",
  "authorization_endpoint": "...",
  "token_endpoint": "...",
  "jwks_uri": "..."
}
```

The exact endpoint URLs are returned by Keycloak.

## Step 9: Get an access token

The local client supports the password grant for demo testing.

### Agent token

```bash
curl --fail --silent -X POST \
  http://keycloak:8080/realms/synentra/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=synentra-local" \
  -d "grant_type=password" \
  -d "username=agent" \
  -d "password=agent-pass" \
  | jq
```

### Reviewer token

```bash
curl --fail --silent -X POST \
  http://keycloak:8080/realms/synentra/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=synentra-local" \
  -d "grant_type=password" \
  -d "username=reviewer" \
  -d "password=reviewer-pass" \
  | jq
```

### Admin token

```bash
curl --fail --silent -X POST \
  http://keycloak:8080/realms/synentra/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=synentra-local" \
  -d "grant_type=password" \
  -d "username=admin" \
  -d "password=admin-pass" \
  | jq
```

Each successful request returns an access token and its expiration information.

For example:

```json
{
  "access_token": "<jwt-access-token>",
  "expires_in": 300,
  "token_type": "Bearer",
  "scope": "..."
}
```

Do not commit access tokens to source control or paste them into public logs.

## Step 10: Decode and inspect a token

For local inspection, save the agent token:

```bash
export ACCESS_TOKEN="$(
  curl --fail --silent -X POST \
    http://keycloak:8080/realms/synentra/protocol/openid-connect/token \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d "client_id=synentra-local" \
    -d "grant_type=password" \
    -d "username=agent" \
    -d "password=agent-pass" \
    | jq -r '.access_token'
)"
```

Decode its JWT payload locally:

```bash
python3 - <<'PY'
import os
import json
import base64

token = os.environ["ACCESS_TOKEN"]
payload = token.split(".")[1]
payload += "=" * (-len(payload) % 4)

decoded = base64.urlsafe_b64decode(payload)

print(json.dumps(json.loads(decoded), indent=2))
PY
```

The payload should include the configured issuer, audience, subject, security scope, and role claim.

JWT payload decoding does not verify the token signature. Synentra must perform signature and claim validation before trusting the token.

## Step 11: Verify the mock target

Check the mock target from inside its container:

```bash
docker compose exec mock-target \
  python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8200/health').read().decode())"
```

Expected response:

```json
{
  "status": "healthy"
}
```

The mock target is only exposed inside the Compose network. Synentra can reach it using:

```text
http://mock-target:8200
```

## Step 12: Verify Synentra

Check the gateway health endpoint:

```bash
curl --fail --silent http://localhost:7080/health | jq
```

Inspect the container logs:

```bash
docker compose logs --tail=100 synentra
```

If the current OIDC resolver requires HTTPS, the HTTP Keycloak configuration in this guide will not complete OIDC authentication successfully. The gateway health check alone does not prove that external token validation is working.

## Step 13: Stop the environment

Stop and remove the containers:

```bash
docker compose down
```

This preserves the named Keycloak data volume and the mounted Synentra data directory.

To remove the Keycloak volume as well:

```bash
docker compose down --volumes
```

To remove the local Synentra data:

```bash
rm -rf data/*
```

Only remove these directories if you no longer need the local database or Data Protection keys.

## Troubleshooting

### Keycloak realm or users are missing

Keycloak imports the realm when it is first created. The `--import-realm` option does not overwrite an existing realm on every restart.

For a disposable local environment, remove the Keycloak volume and recreate it:

```bash
docker compose down --volumes
docker compose up -d
```

This deletes Keycloak's persisted local data.

### Keycloak discovery returns an issuer mismatch

Check the configured hostname:

```yaml
KC_HOSTNAME: http://keycloak:8080
```

The `Authority` and `Issuer` values in Synentra must use the same issuer URL:

```text
http://keycloak:8080/realms/synentra
```

### Synentra cannot reach the mock target

Use the Compose service name, not `localhost`:

```text
http://mock-target:8200
```

Inside the Synentra container, `localhost` refers to Synentra itself.

### Synentra rejects the HTTP OIDC authority

The current OIDC resolver requires HTTPS. This is an application-side restriction, not a Keycloak realm-import issue. Use HTTPS for Keycloak or make a development-only change to the resolver's HTTPS requirement before expecting Synentra to validate these HTTP-issued tokens.

### Synentra cannot find its database

Check that the local data directory is mounted:

```bash
docker compose exec synentra ls -la /app/data
```

The configured SQLite database path is:

```text
/app/data/synentra.db
```

## Development security notes

This environment is intended only for local testing.

- Replace all demo passwords before using a shared environment.
- Do not expose Keycloak or Synentra HTTP endpoints publicly.
- Do not use the password grant in production applications.
- Use HTTPS and validate issuer, audience, signature, and token lifetime.
- Keep the Keycloak database and Synentra data persistent.
- Assign application permissions in Synentra; a Keycloak realm role alone does not automatically grant Synentra administrative or approval permissions.
- Do not assume the `admin`, `reviewer`, and `agent` role names are automatically mapped to Synentra authorization permissions. Configure and verify that mapping in the application.