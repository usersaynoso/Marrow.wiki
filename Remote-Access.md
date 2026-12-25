# Remote Access

Two ways to reach Marrow from outside the house: the built-in Cloudflare Tunnel, or a reverse proxy you already run. Either way, read the checklist at the bottom first.

## Cloudflare Tunnel (built in)

Settings, Remote access. A tunnel makes an outbound connection from Marrow to Cloudflare, so nothing needs opening on your router and your home address is not exposed.

- Marrow runs `cloudflared` as a child process. The Docker image already contains it; elsewhere, install it.
- The tunnel token is handed to `cloudflared` through its environment, never on the command line where other users of the machine could read it. It is stored encrypted.
- If the tunnel stays down, Marrow can notify you ([[Requests and Users]]).
- To check a tunnel from the command line:

```bash
marrowctl tunnel check
```

Visitors arriving through the tunnel always have to sign in. Home network trust never applies to them.

The page offers four choices: **Off**, **Quick link**, **My domain** and **Already set up**.

## Behind a reverse proxy

Marrow works behind nginx, Caddy, Traefik and the like. Three things matter:

1. **Set `MARROW_BASE_URL`** to the public address, such as `https://marrow.example.com`. It is used for single sign-on redirects and calendar links ([[Configuration]]).
2. **List your proxy under Trusted proxy CIDRs** (Settings, Authentication). Marrow only believes `X-Forwarded-For` and similar headers from addresses on that list, so nobody can pretend to be on your home network by sending the header themselves.
3. **Let long-lived connections through.** The interface uses Server-Sent Events at `/api/v1/events`, and playback uses range requests. With nginx, turn off `proxy_buffering` for Marrow.

### Signing in through the proxy

If your proxy already authenticates people (Authelia, Authentik and the like), Marrow can trust a user name header from it. It does so only for proxies on the trusted list. Or use OpenID Connect and let the identity provider handle sign-in directly.

## Keeping it local

To make sure Marrow answers only on the machine it runs on, set `MARROW_ADDR=127.0.0.1:7373`.

## Before you open Marrow to the internet

Opening Marrow makes every account reachable from anywhere.

1. Give every account a strong password.
2. Turn on two-factor for every admin.
3. Consider putting Cloudflare Access in front.
4. Check that home network trust is doing what you expect: [[Security]] explains when a request counts as local.

## Related

- [[Security]]: rate limits, sessions, cross-site protection.
- [[Requests and Users]]: roles and sign-in methods.
- [[Troubleshooting]]: a live page that never updates behind a proxy.
