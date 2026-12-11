# 🛰️ TWP-CF | Telegram Proxy on Cloudflare

[GitHub](https://github.com/MHDLabs/TWP-CF) · [Web Wizard](https://twp-wizard.mhdlab.workers.dev)

TWP-CF relays Telegram MTProto traffic through Cloudflare Workers to Telegram data centers. It does not require a traditional VPS.

The online Wizard provides the simplest deployment path. You can also deploy through Cloudflare's deploy button or Wrangler.

> ⚠️ Connectivity to Cloudflare and Telegram data centers depends on your network. Users connecting from Iran may experience interruptions. TWP-CF does not guarantee permanent availability.

## ⚙️ How It Works

The Worker receives a request, creates a session in a Durable Object, and connects the WebSocket relay to Telegram over TCP.

```text
Telegram client
      │ HTTPS
      ▼
Cloudflare Worker
      │ WebSocket
      ▼
Durable Object (WebProxySession)
      │ TCP
      ▼
Telegram Data Center
```

## ✨ Features

- Runs the proxy core on Cloudflare Workers.
- Relays MTProto traffic over WebSocket and TCP.
- Manages sessions with Durable Objects and SQLite-backed storage.
- Controls data flow and limits concurrent streams.
- Generates a Telegram connection link for each Worker.
- Deploys and manages Workers through the Web Wizard.
- Supports Cloudflare's deploy button and manual Wrangler deployment.

## 🚀 Quick Setup with the Web Wizard

This is the recommended setup for most users. No terminal is required.

**[Open TWP-CF Web Wizard](https://twp-wizard.mhdlab.workers.dev)**

1. Create an API Token from the [Cloudflare token page](https://dash.cloudflare.com/profile/api-tokens?permissionGroupKeys=%5B%7B%22key%22%3A%22workers_scripts%22%2C%22type%22%3A%22edit%22%7D%2C%7B%22key%22%3A%22user_details%22%2C%22type%22%3A%22read%22%7D%5D&accountId=%2A&zoneId=all&name=TWP-CF-Deployer). Review its permissions and account scope before creating it.
2. Paste the token into the Wizard. Choose a Worker name or keep the suggested name.
3. Start deployment and follow the live progress log.
4. When deployment completes, copy your Telegram connection link and open it on a device with Telegram installed.

The Wizard generates a random `PROXY_SECRET` and saves it as a Cloudflare secret for your Worker.

### 🧰 Manage Your Workers

After deployment, the Wizard shows your deployment history in the same browser. Each Worker card provides these actions:

- Copy the Telegram connection link.
- Check HTTP reachability with Live Probe.
- Generate and set a new `PROXY_SECRET`.
- Delete the Worker from your Cloudflare account.

Live Probe checks whether the Worker host returns an HTTP response. It does not test the complete MTProto connection to Telegram. Resetting the secret also invalidates the previous connection links for that Worker.

The Wizard's `/api/probe` endpoint performs a server-side HTTP GET to the URL supplied in the request body and currently has no destination allowlist. Use Live Probe only for Worker URLs you control; do not treat this endpoint as a general-purpose URL checker.

## 🛠️ Other Deployment Options

### 1. Deploy with Cloudflare

Use the button below and follow the Cloudflare setup steps.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/MHDLabs/TWP-CF.git)

Set `PROXY_SECRET` as a Worker secret. It must contain exactly 32 lowercase hexadecimal characters. Generate one with:

```sh
openssl rand -hex 16
```

### 2. Deploy with Wrangler

You need Node.js 18 or later and a Cloudflare account.

```sh
git clone https://github.com/MHDLabs/TWP-CF.git
cd TWP-CF
npm install

# Generate a random secret
openssl rand -hex 16

# Sign in to Cloudflare
npx wrangler login

# Save the secret
npx wrangler secret put PROXY_SECRET

# Deploy
npm run deploy
```

Enter the value printed by `openssl` when Wrangler asks for the secret. Never put it in a public file or commit it to Git.

### 🧪 Local Development

Copy the example file and replace its sample `PROXY_SECRET` with a random value of your own.

```sh
cp .dev.vars.example .dev.vars
npm install
npm run dev
```

The `.dev.vars` file contains a secret. Keep it out of Git.

## 📲 Connect Telegram

After deployment, copy the personal connection link from the Wizard. It follows this format:

```text
https://t.me/webproxy?server=<worker-host>&secret=<PROXY_SECRET>
```

Open the link on a device with Telegram installed, then confirm the prompt to add the proxy.

🔒 Keep your connection link and `PROXY_SECRET` private. Anyone with these credentials can use your proxy.

## 🔧 Configuration

The following settings are defined in `wrangler.toml`. Store `PROXY_SECRET` with `npx wrangler secret put PROXY_SECRET`.

| Variable | Default | Description |
| --- | --- | --- |
| `PROXY_SECRET` | None | Required. 32 lowercase hexadecimal characters, or `dd` followed by 32 lowercase hexadecimal characters. |
| `SESSION_TTL_SECONDS` | `300` | Bootstrap session lifetime, from 30 to 600 seconds. |
| `MAX_STREAMS` | `6` | Maximum concurrent streams per session. The supported configuration range is 1–6 because a Durable Object has a practical budget of approximately six concurrent TCP sockets. The Wizard currently submits `64` in its deployment metadata, but the Worker clamps it to the supported maximum of `6`; the effective limit is still six. |
| `DIAGNOSTICS` | `0` | Set to `1` to enable diagnostic logs. |

Do not put `PROXY_SECRET` under `[vars]` or commit it to the repository.

### Supported Secret Formats

- `Plain`: exactly 32 lowercase hexadecimal characters.
- `DD`: the `dd` prefix followed by 32 lowercase hexadecimal characters.
- `FakeTLS`: not supported in Web Proxy mode.

The Wizard generates a Plain secret automatically.

## 📁 Project Structure

| Path | Purpose |
| --- | --- |
| `index.js` | Worker entry point and request handling, including the default decoy page for ordinary visits to the Worker root. |
| `session.js` | Durable Object session and stream management. |
| `mtproxy.js` | MTProto handshake and AES-CTR encryption. |
| `protocol.js` | Internal protocol frame definitions and parsing. |
| `bridge.js` | Bridge between the client and WebSocket session. |
| `wizard/` | Web deployment Wizard and its API. |
| `wrangler.toml` | Cloudflare Workers and Durable Objects configuration. |

## 🔐 Security and Privacy

### API Tokens in the Web Wizard

The Wizard uses the Cloudflare API to create Workers, update secrets, and delete Workers. The token you enter is sent to the Wizard backend, which uses it to perform the requested Cloudflare operation.

- The Wizard UI saves the token in the current browser's `localStorage` so it is available for later actions.
- Deployment history, connection links, and `PROXY_SECRET` values are also stored in that browser's local storage.
- The current Wizard code does not send deployment history to a central user-history database. The token still passes through the Wizard backend during an operation.

Do not use the Wizard on a public or shared computer. Create a dedicated API Token with limited permissions and revoke it from Cloudflare when you no longer need the Wizard's management features. Token-based actions stop working after revocation.

### Proxy Traffic

- Client traffic passes through Cloudflare infrastructure.
- Keep `PROXY_SECRET` private and out of Git.
- The `/healthz` endpoint checks whether the Worker responds. It does not verify a complete connection to a Telegram data center.
- The Worker root path may return `404` for requests without valid Telegram or bridge parameters. This response alone does not mean the Worker is down.

## 🩺 Troubleshooting

| Problem | What to Check |
| --- | --- |
| Token or permission error | Check the token, its permissions, and the selected Cloudflare account. |
| Worker does not respond | Check deployment status and whether the `workers.dev` subdomain is enabled. |
| Live Probe succeeds, but Telegram does not connect | Live Probe checks HTTP only. Check the secret, connection link, and network access. |
| Unstable connection | Check network restrictions, Cloudflare access, and connectivity to Telegram data centers. |

## 📜 License

TWP-CF is licensed under the **GNU General Public License v3.0 only (GPL-3.0-only)**.

Copyright © 2026 MHDLabs (Mahdi).

You may use, study, modify, and redistribute this software, including for commercial purposes, subject to the terms of GPL-3.0. When distributing the original or a modified version, you must preserve applicable copyright and license notices and provide the Corresponding Source as required by the license. Merely running the software as a network service, without conveying a copy, does not by itself trigger GPL-3.0 source-distribution obligations. See [LICENSE](LICENSE) for the complete license text.

## 🤝 Contributions and Contact

- Repository: [MHDLabs/TWP-CF](https://github.com/MHDLabs/TWP-CF)
- Maintainer: [MHDLabs](https://github.com/MHDLabs)
- Telegram: [@MHDLabs](https://t.me/MHDLabs)

Made with ❤️ by MHDLabs.

---

## ⚠️ Limits and Practical Notes

- Each Durable Object has a practical budget of approximately **6 concurrent TCP sockets**.
- Cloudflare Free plan has duration and fairness limits; a Paid plan may be more suitable for sustained use.
- This is an MTProto proxy for Telegram, not a general-purpose VPN.
- Health endpoint: `GET /health` returns JSON containing `version`.
- Session creation is soft rate-limited per client IP.

Thanks to [jasaz](https://github.com/itsyebekhe/jasaz) for the obfuscation idea and deployment approach.
