<p align="center">
  <a href="https://swii.sh">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/swii-sh/.github/main/assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/swii-sh/.github/main/assets/banner-light.svg">
      <img alt="swii.sh — Public HTTPS apps. Zero ingress infra." src="https://raw.githubusercontent.com/swii-sh/.github/main/assets/banner-dark.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://swii.sh"><img src="https://img.shields.io/badge/website-swii.sh-38bdf8?style=flat-square&labelColor=0b0e14" alt="swii.sh"></a>
  <a href="https://swii.sh/docs/"><img src="https://img.shields.io/badge/docs-swii.sh%2Fdocs-34d399?style=flat-square&labelColor=0b0e14" alt="Documentation"></a>
  <a href="https://swii.sh/sdk/"><img src="https://img.shields.io/badge/SDKs-Go%20%7C%20TS%20%7C%20Py%20%7C%20Rust-cbd5e1?style=flat-square&labelColor=0b0e14" alt="SDKs"></a>
  <a href="https://swii.sh/compare/"><img src="https://img.shields.io/badge/compare-Tailscale%20%7C%20ngrok%20%7C%20CF-818cf8?style=flat-square&labelColor=0b0e14" alt="Compare"></a>
  <a href="https://github.com/swii-sh/swii.sh-examples"><img src="https://img.shields.io/badge/examples-runnable%20starters-cbd5e1?style=flat-square&labelColor=0b0e14" alt="Examples"></a>
  <a href="https://github.com/authpole/authpole"><img src="https://img.shields.io/badge/identity-Auth%20Pole%20%26%20OIDC-818cf8?style=flat-square&labelColor=0b0e14" alt="Auth Pole & OIDC"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/SDK%20license-MIT-34d399?style=flat-square&labelColor=0b0e14" alt="MIT License"></a>
</p>

---

**Zero-trust ingress as a library.** Embed a `swii.sh` SDK directly in your application so it dials **out** to the gateway over QUIC and receives public HTTPS traffic with automatic ACME TLS and verified [Auth Pole](https://github.com/authpole/authpole) or external OIDC login — **no load balancers, no open inbound ports, no sidecars, and no auth middleware.**

## Why swii.sh?

Integrating an in-process `swii.sh` SDK replaces six layers of cloud networking, TLS plumbing, and OAuth boilerplate between the internet and your code:

| Traditional Stack | With `swii.sh` |
|---|---|
| **ALB / NLB / NGINX / K8s Ingress** | Requests land directly in your process over outbound QUIC |
| **Public IPs, Security Groups & NAT** | Apps stay inside private VPCs or behind NAT with zero open ports |
| **Tunnel daemons & Envoy sidecars** | Ingress lives inside one library import — nothing extra to supervise |
| **cert-manager & ACME cron scripts** | Instant `*.swii.sh` HTTPS or automatic custom-domain ACME TLS |
| **Passport / OAuth2-Proxy / Redis** | Edge OIDC / Auth Pole login + stateless `swt1.` AEAD capability tokens |
| **Untrusted `X-Forwarded-*` headers** | Forged headers stripped; every SDK verifies `StreamAuthorizationProof` |

---

## Open-Source Ecosystem

| Repository | Package / Language | Description |
|---|---|---|
| [`swii.sh-sdk-typescript`](https://github.com/swii-sh/swii.sh-sdk-typescript) | `@swiish/sdk` · TypeScript / Node.js | In-process `net.Server` & Express middleware with verified identity |
| [`swii.sh-sdk-python`](https://github.com/swii-sh/swii.sh-sdk-python) | `swiish-sdk` · Python / ASGI | Native ASGI 3.0 (`FastAPI`, `Starlette`, `Litestar`) & asyncio streams |
| [`swii.sh-sdk-go`](https://github.com/swii-sh/swii.sh-sdk-go) | `github.com/swii-sh/swii.sh-sdk-go` · Go | Drop-in `http.Handler` / `net.Listener` with `RequestIdentity(r)` |
| [`swii.sh-sdk-rust`](https://github.com/swii-sh/swii.sh-sdk-rust) | `swiish-sdk` · Rust | Tokio / Quinn `SwiishListener` & `SwiishStream` with claim verification |
| [`swii.sh-examples`](https://github.com/swii-sh/swii.sh-examples) | Go · Node · Python · Rust · CLI | Ready-to-run app-builder starters across every supported stack |
| [`swii.sh-proto`](https://github.com/swii-sh/swii.sh-proto) | Protobuf · Go wire types | Shared `edge.proto` & `connect.proto` wire and proof definitions |

---

## Quick Start

### 30-second CLI preview

```bash
export SWIISH_GATEWAY=swii.sh:5858
export SWIISH_NETWORK_ID=my-network
export SWIISH_AUTH_TOKEN=swt1....

# Public HTTPS on https://my-app.swii.sh
swiish share :3000 --name my-app

# Or your own custom domain with automatic ACME TLS (CNAME -> swii.sh)
swiish share :3000 --name my-app --tls --sni app.example.com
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
  name: 'my-app', // → https://my-app.swii.sh
  // tls: { enabled: true, sni: 'app.example.com' },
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
    # tls_enabled=True, tls_sni="app.example.com",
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
	// PortalTLS: &swiish.PortalTLSConfig{Enabled: true, SNI: "app.example.com"},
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
    // .tls_enabled(true).tls_sni("app.example.com")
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
    C["Browser / API Client<br/>HTTPS"] -->|"TLS + SNI"| G["swii.sh Gateway<br/>ACME TLS + Auth Pole / OIDC"]
    G -->|"Strips forged headers<br/>Signs StreamAuthorizationProof"| Q["Outbound QUIC Tunnel<br/>swt1. AEAD / mTLS"]
    Q -->|"Zero open inbound ports"| S["In-Process App SDK<br/>Verifies proof & serves handler"]
```

1. **Edge HTTPS:** Clients connect to `https://my-app.swii.sh` or your own `CNAME` domain with automatic ACME certificate issuance (`tls-alpn-01` / `http-01`).
2. **Built-in Identity:** [Auth Pole](https://github.com/authpole/authpole) auto-provisions per-portal OIDC apps with federated SSO, or connect Okta, Auth0, Entra ID, Keycloak, Google, or Cognito directly via PKCE + JWKS.
3. **Outbound QUIC & Stateless Auth:** Your app dials out using an AEAD-sealed `swt1.` capability token or mTLS — no gateway session database required.
4. **Cryptographic Verification:** The SDK validates the signed `StreamAuthorizationProof` in-process and exposes verified user identity (`email`, `user`, `roles`, `groups`) directly in your request handler.

---

<p align="center">
  <strong>Start free with 5 portals (Auth Pole &amp; OIDC included)</strong> ·
  <a href="https://swii.sh">swii.sh</a> ·
  <a href="https://swii.sh/docs/">Documentation</a> ·
  <a href="https://github.com/swii-sh/swii.sh-examples">Examples</a>
</p>
