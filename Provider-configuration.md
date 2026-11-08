# Provider configuration

Every setting a sign-in provider can have. Read [Single sign-on](Single-sign-on)
first for how they fit together.

Providers go in a JSON file named by `OIDC_PROVIDERS_FILE`:

```json
{
  "providers": [
    { "id": "…", … },
    { "id": "…", … }
  ]
}
```

A bare list (`[ {…}, {…} ]`) works too. JSON has no comments, so any key
starting with `_` is ignored. Use those for notes:
`"_note": "IT owns this client"`.

The file is checked strictly when the app starts. An unknown key, a
misspelling (`autocreate`), a wrong type or a non-https URL stops the app with
a message naming the provider and the setting. A mistake can't silently
switch a protection off.

---

## Settings

### Identity

| Key | Required | Default | Meaning |
|-|-|-|-|
| `id` | yes | — | Short name, used in the addresses `/images/oidc/<id>/login` and `/images/oidc/<id>/callback`. 1–32 of `a-z 0-9 - _`, starting with a letter or digit. `default` is reserved. **Changing it changes the redirect URI and drops existing links** (people re-link by email). |
| `preset` | no | — | Start from ready-made settings: `github`, `google`, `gitlab`, `discord`. Anything you set yourself overrides the preset. See [Presets](#presets). |
| `type` | no | `oidc` | `oidc` for OpenID Connect, `oauth2` for plain OAuth2. |

### Button

| Key | Default | Meaning |
|-|-|-|
| `label` | `Sign in with <id>` | Button text, up to 60 characters. |
| `color` | site navy | Button background, as hex: `#fd4b2d`. |
| `textColor` | `#fff` (with `color`) | Button text colour, as hex. |
| `icon` | none | Small image shown on the button (18×18): an `https://` URL or a path on this site such as `/images/AbCdEf1234.png`. You can upload the logo to the app itself and use its address. |

### Client credentials

| Key | Default | Meaning |
|-|-|-|
| `clientId` | — (required) | The client ID the provider gave you. |
| `clientSecretEnv` | — | **Recommended.** Name of an environment variable holding the secret, e.g. `"GITHUB_CLIENT_SECRET"`. Put the variable in `/etc/contactsheet.env`. |
| `clientSecretFile` | — | Path to a file containing only the secret (surrounding whitespace is trimmed). The service user must be able to read it. |
| `clientSecret` | — | The secret itself, written in the JSON. Works, but then the JSON file is a secret too. The app warns if it is world-readable. |
| `tokenAuthMethod` | `client_secret_basic` | How the secret is sent to the token endpoint: `client_secret_basic` (HTTP Basic) or `client_secret_post` (form fields). If the provider rejects the secret, try the other one. |

Set **exactly one** of `clientSecretEnv`, `clientSecretFile`, `clientSecret`.

### Endpoints: `"type": "oidc"`

| Key | Default | Meaning |
|-|-|-|
| `issuer` | — (required) | The issuer URL. Everything else is read from `<issuer>/.well-known/openid-configuration`. It must match the `issuer` value in that document **exactly**, so keep or drop the trailing slash to match. |
| `scopes` | `openid email profile` | Space-separated. Must include `openid`. Add `groups` (or similar) if the provider puts groups behind a scope. |
| `useUserinfo` | `false` | Also call the userinfo endpoint and merge its claims in. Needed by providers that keep email or groups out of the ID token (Authelia 4.39+, some Keycloak and GitLab setups). |

### Endpoints: `"type": "oauth2"`

| Key | Default | Meaning |
|-|-|-|
| `authorizationUrl` | — (required) | Where the browser is sent to sign in. |
| `tokenUrl` | — (required) | Where the app swaps the code for an access token. |
| `userinfoUrl` | — (required) | JSON API returning the signed-in user (e.g. GitHub's `/user`). |
| `emailsUrl` | none | Optional GitHub-style list of `{ "email", "primary", "verified" }`. When set, the app uses the primary address if it is verified, otherwise any verified one. |
| `scopes` | none | Space-separated, as the provider documents them. |
| `claims.subject` | — (required) | Which userinfo field is the account's **permanent** ID (e.g. `"id"`). Never use an email or username here, because those can change or be reused. |

Every URL must be `https://`.

### Who may sign in

| Key | Default | Meaning |
|-|-|-|
| `linkByEmail` | `true` | Link to an existing local account with the same verified email (set with `scripts/setemail.js`). |
| `autoCreate` | `false` | Create a local account on first sign-in when nothing matches. Read [Creating accounts automatically](Single-sign-on#creating-accounts-automatically) first. |
| `requireVerifiedEmail` | `true` | Only use an email the provider says is verified. `false` accepts any email the provider does not *explicitly* mark unverified. See [Verified emails](Single-sign-on#verified-emails). |
| `allowedEmails` | `[]` | Only these addresses may sign in with this provider (case-insensitive, must be verified). |
| `allowedEmailDomains` | `[]` | Only addresses at these domains: `["example.com"]`. Exact match, so subdomains must be listed separately. |
| `requiredGroups` | `[]` | Only people in at least one of these groups. |

If both `allowedEmails` and `allowedEmailDomains` are set, matching **either**
is enough. `requiredGroups` is checked as well, so with both kinds set a person
must pass the email rule *and* the group rule. The rules run on every sign-in,
including for accounts that are already linked.

### Claim mapping

Where to find each piece of information in the ID token or userinfo response.
Dotted paths reach into nested objects: `"realm_access.roles"`.

| `claims.…` | OIDC default | Used for |
|-|-|-|
| `subject` | `sub` | The permanent account ID that links are made on. Required for OAuth2. |
| `email` | `email` | Linking and allow rules. |
| `emailVerified` | `email_verified` | Whether the email counts. `true` or `"true"`. |
| `username` | `preferred_username` | Name for automatically created accounts. |
| `name` | `name` | Fallback name for automatically created accounts. |
| `groups` | `groups` | `requiredGroups`. A list of strings, or a single string. |

```json
"claims": { "groups": "realm_access.roles", "username": "nickname" }
```

---

## Presets

A preset fills in the settings below. You still add `id`, `clientId` and a
secret, and can override anything.

| `preset` | `type` | Fills in |
|-|-|-|
| `github` | oauth2 | GitHub's authorize, token, `/user` and `/user/emails` URLs; scopes `read:user user:email`; `client_secret_post`; claims `subject: id`, `username: login`; dark button |
| `discord` | oauth2 | Discord's authorize, token and `/users/@me` URLs; scopes `identify email`; claims `subject: id`, `emailVerified: verified`, `username: username`, `name: global_name`; blurple button |
| `google` | oidc | issuer `https://accounts.google.com`; white button |
| `gitlab` | oidc | issuer `https://gitlab.com` (override `issuer` for your own GitLab); orange button |

```json
{ "id": "github", "preset": "github", "clientId": "Iv1.…", "clientSecretEnv": "GITHUB_CLIENT_SECRET" }
```

---

## Examples

**Your own authentik / Keycloak, only one group, accounts made automatically:**

```json
{
  "id": "authentik",
  "label": "Sign in with authentik",
  "color": "#fd4b2d",
  "issuer": "https://auth.example.com/application/o/contactsheet/",
  "clientId": "…",
  "clientSecretEnv": "AUTHENTIK_CLIENT_SECRET",
  "autoCreate": true,
  "requiredGroups": ["image-uploaders"]
}
```

(and `LIBRARY_MODE=per-user`)

**Google, company addresses only:**

```json
{
  "id": "google",
  "preset": "google",
  "clientId": "….apps.googleusercontent.com",
  "clientSecretFile": "/etc/contactsheet/google-secret",
  "autoCreate": true,
  "allowedEmailDomains": ["example.com"]
}
```

**GitHub for people you have already added**, linked by their verified GitHub
email:

```json
{ "id": "github", "preset": "github", "clientId": "…", "clientSecretEnv": "GITHUB_CLIENT_SECRET" }
```

**Any other OAuth2 service** (here a made-up one):

```json
{
  "id": "acme",
  "type": "oauth2",
  "label": "Sign in with Acme",
  "authorizationUrl": "https://acme.example/oauth/authorize",
  "tokenUrl": "https://acme.example/oauth/token",
  "userinfoUrl": "https://api.acme.example/me",
  "scopes": "profile email",
  "clientId": "…",
  "clientSecretEnv": "ACME_CLIENT_SECRET",
  "claims": { "subject": "user_id", "email": "email", "emailVerified": "email_confirmed", "username": "handle" }
}
```

---

## Environment variables

| Variable | Meaning |
|-|-|
| `OIDC_PROVIDERS_FILE` | Path to the JSON file above. |
| `PUBLIC_ORIGIN` | Required for any SSO. Redirect URIs are `<PUBLIC_ORIGIN>/images/oidc/<id>/callback`. |
| `PASSWORD_LOGIN` | `false` hides the username/password form. |
| `LIBRARY_MODE` | `per-user` gives each account its own images. Recommended with `autoCreate`. |
| `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_SCOPES`, `OIDC_BUTTON_LABEL` | One OIDC provider without a file, the pre-1.2 way. It becomes provider `default` with redirect URI `<PUBLIC_ORIGIN>/images/oidc/callback`. Can be combined with the file. |