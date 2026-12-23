# Requests and Users

Marrow has its own users, roles and request portal, so there is no need for a separate app such as Overseerr for family and friends to ask for titles.

## Roles

Settings, Users. Each user has one of four roles, and each role includes everything the one before it can do.

| Role | Can |
| --- | --- |
| Viewer | Browse the library and play. |
| Requester | Also ask for titles. |
| Editor | Also add, change and remove titles, search, and manage the queue. |
| Admin | Everything, including settings, users, storage and deleting files in bulk. |

## Requests

A requester searches for a title and asks for it. What happens next depends on your settings under Settings, Requests:

- **Approval.** An editor or admin approves or declines each request on the Requests page. Approved titles are added to the library and searched for like any other.
- **Approve everything.** Turn this on and every request is approved on arrival. Individual users can also be trusted to have theirs approved automatically.
- **Quotas.** A default number of requests per window, with the window seven days long unless you change it. A quota of zero means no limit. A user can have a quota of their own. Someone over their quota is told when they may ask again.

## Signing in

Settings, Authentication.

| Method | Notes |
| --- | --- |
| Password | Stored as an Argon2id hash. Attempts are rate limited per address and per account. |
| Two-factor codes (TOTP) | Turned on per user, under Settings, Account. Turn it on for every admin before opening Marrow to the internet. |
| OpenID Connect | Your identity provider handles sign-in. An account is tied to the provider's subject, not its email address. |
| Reverse-proxy header | Trusts a user name header, but only from proxies on the trusted list. |
| Home network trust | Skips sign-in for devices on your LAN. Off by default, and never applied to traffic through a tunnel or proxy. |

[[Security]] says how each is protected.

### Locked out

On the server, run:

```bash
marrowctl auth reset
```

It gives the first admin (or the account named with `--user`) a new password, the admin role, no two-factor and no open sessions. `--disable-sso` also turns off OpenID Connect and proxy header sign-in. Where `marrowctl` lives on each system is in [[Installing]]; the full command is in [[Configuration]].

## API keys

Each user can make API keys under Settings, Account. A key has one of three scopes, and never has more access than the user it belongs to.

| Scope | For |
| --- | --- |
| `read` | Reading the library |
| `request` | Asking for titles |
| `admin` | Everything the owner can do |

Send it as an `X-Api-Key` header. The same keys work with the compatibility addresses for tools written for Radarr, Sonarr and Overseerr ([[Moving from Radarr and Sonarr]]).

## Notifications

Settings, Notifications. Add a channel, then choose which events it hears about.

Channels: Discord, Slack, Telegram, Pushover, ntfy, Gotify, and a plain webhook for anything else.

| Event | On for a new channel |
| --- | --- |
| A release is grabbed | Yes |
| A download is imported | No |
| A file is replaced by a better one | Yes |
| A download or indexer fails | Yes |
| Someone asks for a title | No |
| A requested title is ready | No |
| The remote access tunnel goes down | Yes |
| A health check starts failing | No |
| A backup fails | No |

## The audit log

Settings, Audit log keeps a record of sign-ins and changes: who did what, and when.

## Home tiles

Settings, Home tiles. The Home page can carry shortcuts to your other services, each with a health badge showing whether it is answering. That makes Marrow a start page for the whole server.

## Related

- [[Security]]: the detail behind sign-in, sessions and secrets.
- [[Remote Access]]: letting people in from outside the house.
- [[Configuration]]: `marrowctl` and API keys.
