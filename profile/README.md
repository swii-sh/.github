<p align="center">
  <a href="https://swii.sh">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/swii-sh/.github/main/assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/swii-sh/.github/main/assets/banner-light.svg">
      <img alt="swii.sh — Zero-trust SSO for every app and operation." src="https://raw.githubusercontent.com/swii-sh/.github/main/assets/banner-dark.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://swii.sh"><img src="https://img.shields.io/badge/website-swii.sh-38bdf8?style=flat-square&labelColor=0b0e14" alt="swii.sh"></a>
  <a href="https://swii.sh/docs/"><img src="https://img.shields.io/badge/docs-swii.sh%2Fdocs-34d399?style=flat-square&labelColor=0b0e14" alt="Documentation"></a>
  <a href="https://swii.sh/sdk/"><img src="https://img.shields.io/badge/SDKs-Go%20%7C%20TS%20%7C%20Py%20%7C%20Rust-cbd5e1?style=flat-square&labelColor=0b0e14" alt="SDKs"></a>
  <a href="https://swii.sh/compare/"><img src="https://img.shields.io/badge/compare-Teleport%20%7C%20CF%20%7C%20Tailscale-818cf8?style=flat-square&labelColor=0b0e14" alt="Compare"></a>
  <a href="https://github.com/swii-sh/swii.sh-examples"><img src="https://img.shields.io/badge/examples-runnable%20starters-cbd5e1?style=flat-square&labelColor=0b0e14" alt="Examples"></a>
  <a href="https://github.com/authpole/authpole"><img src="https://img.shields.io/badge/identity-Auth%20Pole%20%26%20OIDC-818cf8?style=flat-square&labelColor=0b0e14" alt="Auth Pole & OIDC"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/SDK%20license-MIT-34d399?style=flat-square&labelColor=0b0e14" alt="MIT License"></a>
</p>

---

**Zero-trust SSO for every app and operation.** Extend Okta, Entra ID, Google Workspace — or built-in [Auth Pole](https://github.com/authpole/authpole) — to HTTP/HTTPS apps, TLS endpoints, SSH hosts, TCP services, and upcoming Kubernetes & database resources through one outbound-only gateway. **No VPNs, no bastions, no open inbound ports, no sidecars, and no central user database.**

## One Gateway for Apps & Operations

| Surface | Status | What `swii.sh` Replaces |
|---|---|---|
| **HTTP / HTTPS Apps** | **Live** | ALB / NLB / NGINX, OAuth2-Proxy, Redis sessions, spoofable `X-Forwarded-*` headers |
| **SSH Hosts & Web SSH** | **Live** | VPNs, bastion hosts, static SSH keys (auto short-lived SSH CA certs) |
| **TLS Passthrough & Custom Domains** | **Live** | `cert-manager` & ACME crons (5 TLS modes: `managed_acme`, `custom_acme`, `byoc`, `ssm`, `passthrough`) |
| **TCP Services & HTTP Proxy** | **Live** | Jump boxes, port forwarding, open firewall ports |
| **Kubernetes API** | **In dev** | Static kubeconfigs & per-cluster auth sprawl |
| **Postgres & Databases** | **In dev** | Shared DB passwords & separate PAM tools |

---

## Open-Source Ecosystem

| Repository | Package / Language | Description |
|---|---|---|
| [`swiish`](https://github.com/swii-sh/swiish) | Go single binary | Core ZTNA overlay gateway, relay nodes, SSH CA & Terraform stack |
| [`swiish-cli`](https://github.com/swii-sh/swiish-cli) | CLI binaries | `swiish login`, `share`, `access` (HTTP, TLS, SSH, TCP, proxy) |
| [`swii.sh-sdk-typescript`](https://github.com/swii-sh/swii.sh-sdk-typescript) | `@swiish/sdk` · TypeScript / Node.js | In-process `net.Server` & Express middleware with verified identity |
| [`swii.sh-sdk-python`](https://github.com/swii-sh/swii.sh-sdk-python) | `swiish-sdk` · Python / ASGI | Native ASGI 3.0 (`FastAPI`, `Starlette`, `Litestar`) & asyncio streams |
| [`swii.sh-sdk-go`](https://github.com/swii-sh/swii.sh-sdk-go) | `github.com/swii-sh/swii.sh-sdk-go` · Go | Drop-in `http.Handler` / `net.Listener` with `RequestIdentity(r)` |
| [`swii.sh-sdk-rust`](https://github.com/swii-sh/swii.sh-sdk-rust) | `swiish-sdk` · Rust | Tokio / Quinn `SwiishListener` & `SwiishStream` with claim verification |
| [`swii.sh-examples`](https://github.com/swii-sh/swii.sh-examples) | Go · Node · Python · Rust · CLI | Ready-to-run starters across every supported stack |
| [`swii.sh-proto`](https://github.com/swii-sh/swii.sh-proto) | Protobuf · Go wire types | Shared `edge.proto` & `connect.proto` wire and proof definitions |

---

## Quick Start

### 30-second CLI workflow (apps + operations)

```bash
curl -fsSL https://swii.sh/install.sh | sh
swiish login --org acme

# Wrap SSH hosts, HTTP apps, TLS endpoints, and TCP services behind SSO
swiish share ssh prod-box --authpole
swiish share http :3000 admin --org acme --domain acme.com --authpole
swiish share tls :8443 vault --org acme --domain acme.com

# Discover and access org resources with browser SSO + auto SSH CA certs
swiish access list
swiish access prod-box
```

### Embed directly in your app

<details open>
<summary><strong>TypeScript / Node.js (Express)</strong> — <code>npm install @swiish/sdk</code></summary>

```typescript
import express from 'express';
import { startServer, identityMiddleware } from '@swiish/sdk';

const app = express();
app.use(identityMiddleware());
app.get('/', (req, res) => res.send(`Hello ${req.user?.email ?? 'world'}!`));

await startServer(app, {
  name: 'my-app', // → https://my-app.acme.swii.sh
  // domain: 'acme.com', tls: { enabled: true },
  oidc: { issuer: 'https://authpole.swii.sh/organizations/acme', clientId: 'my-app' },
});
```

</details>

<details>
<summary><strong>Python (FastAPI / ASGI)</strong> — <code>pip install swiish-sdk</code></summary>

```python
from fastapi import FastAPI, Request
from swiish_sdk import serve_asgi, get_asgi_identity

app = FastAPI()

@app.get("/")
async def root(req: Request):
    user = get_asgi_identity(req.scope)
    return {"user": user.email if user else None}

server = await serve_asgi(
    app,
    name="my-app",
    # domain="acme.com", tls_enabled=True,
    oidc={"issuer": "https://authpole.swii.sh/organizations/acme", "client_id": "my-app"},
)
```

</details>

<details>
<summary><strong>Go</strong> — <code>go get github.com/swii-sh/swii.sh-sdk-go</code></summary>

```go
handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
	if id, ok := swiish.RequestIdentity(r); ok {
		fmt.Fprintf(w, "Hello %s!\n", id.Email)
		return
	}
	fmt.Fprintln(w, "Hello from Go!")
})

log.Fatal(swiish.ListenAndServeHTTP(ctx, swiish.Config{
	Name:     "my-app",
	// Domain: "acme.com", PortalTLS: &swiish.PortalTLSConfig{Enabled: true},
	AuthPole: &swiish.AuthPoleConfig{Organization: "acme"},
}, handler))
```

</details>

<details>
<summary><strong>Rust (Tokio / Quinn)</strong> — <code>swiish-sdk = "1.0"</code></summary>

```rust
use swiish_sdk::{Config, SwiishListener};

let config = Config::builder()
    .name("my-app")
    // .domain("acme.com").tls_enabled(true)
    .build();

let listener = SwiishListener::bind(config).await?;
loop {
    let stream = listener.accept().await?;
    if let Some(email) = stream.client_claim("email") {
        println!("verified request from {email}");
    }
}
```

</details>

---

## How It Works

```mermaid
flowchart LR
    C["Browser / Engineer / API<br/>HTTP · TLS · SSH · TCP"] -->|"Single IdP"| G["swii.sh Gateway<br/>Auth Pole / OIDC · SSH CA · ACME"]
    G -->|"Strips forged headers<br/>Signs StreamAuthorizationProof"| Q["Outbound QUIC Tunnel<br/>swt1. / swk1. / OIDC / mTLS"]
    Q -->|"Zero open inbound ports"| S["App SDK or Host<br/>Verifies proof / cert & serves"]
```

1. **Zero Central User DB:** Org state is compressed and AEAD-encrypted (`AES-256-GCM`) in `_swiish.<org>.swii.sh` DNS TXT records with isolated per-org runtimes and certs.
2. **Single Identity Boundary:** [Auth Pole](https://github.com/authpole/authpole) auto-provisions per-portal OIDC apps, or connect Okta, Entra ID, Auth0, Keycloak, Google, or Cognito directly via PKCE + JWKS.
3. **Humans & Workloads:** Combine stateless `swt1.` capability tokens, revocable `swk1.` app keys, OIDC workload identity exchange, mTLS, and short-lived SSH CA certificates.
4. **Cryptographic Verification:** In-process SDKs validate the signed `StreamAuthorizationProof` and expose verified claims (`email`, `user`, `roles`, `groups`) directly in your request handler.

---

<p align="center">
  <strong>Free: 1 user &amp; 5 portals · Team: $5/user/mo + $1/extra public portal · Self-host MIT</strong><br>
  <a href="https://swii.sh">swii.sh</a> ·
  <a href="https://swii.sh/docs/">Documentation</a> ·
  <a href="https://swii.sh/compare/">Compare</a> ·
  <a href="https://github.com/swii-sh/swii.sh-examples">Examples</a>
</p>
