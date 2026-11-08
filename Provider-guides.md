# Provider guides

Setup notes for common providers. Each one follows the same pattern:

1. Register an app/client at the provider with the redirect URI
   `https://example.com/images/oidc/<id>/callback`, using your own
   `PUBLIC_ORIGIN` and the `id` you will use in the file.
2. Add an entry to your providers file
   ([reference](Provider-configuration)).
3. Put the secret in `/etc/contactsheet.env` and restart.

The startup log prints each provider's exact redirect URI, so copy it from
there if in doubt. Provider dashboards change their menus from time to time,
so if a menu name below doesn't match, look for the nearest equivalent.

Jump to: [authentik](#authentik) · [Keycloak](#keycloak) ·
[Authelia](#authelia) · [Pocket ID, Zitadel, Kanidm and other OIDC](#other-openid-connect-providers) ·
[Google](#google) · [GitLab](#gitlab) · [Microsoft Entra ID](#microsoft-entra-id) ·
[GitHub](#github) · [Discord](#discord) · [Other OAuth2](#other-oauth2-services)

---

## authentik

1. **Applications → Applications → Create with provider.** Name it, and copy
   the **slug** (e.g. `contactsheet`).
2. Provider type **OAuth2/OpenID Provider**. Client type **Confidential**.
   Redirect URI (strict): `https://example.com/images/oidc/authentik/callback`.
   Leave the scopes at `openid`, `email` and `profile`.
3. Copy the **Client ID** and **Client Secret**.
4. To control who can use it, open the application's **Policy / Group / User
   Bindings** and bind the group(s) allowed in. authentik then refuses
   everyone else before they reach this app.

```json
{
  "id": "authentik",
  "label": "Sign in with authentik",
  "color": "#fd4b2d",
  "issuer": "https://auth.example.com/application/o/contactsheet/",
  "clientId": "…",
  "clientSecretEnv": "AUTHENTIK_CLIENT_SECRET"
}
```

* The issuer is `https://<authentik>/application/o/<slug>/`, **with** the
  trailing slash.
* authentik's `profile` scope includes a `groups` claim with group names, so
  `"requiredGroups": ["…"]` works without extra setup.
* With authentik restricting the app by binding, `"autoCreate": true` (plus
  `LIBRARY_MODE=per-user`) is a reasonable setup: whoever authentik lets in
  gets an account.
* If sign-ins fail with `sso_email_unverified`, your authentik email mapping
  isn't sending `email_verified: true`. Either change the mapping, or set
  `"requireVerifiedEmail": false`. If you do that, make sure users can't set
  their own email address in authentik (the *Allow users to change email*
  setting under System → Brands / Settings). Otherwise someone could set
  your address and link to your account.

## Keycloak

1. In your realm: **Clients → Create client**. Type *OpenID Connect*, a Client
   ID such as `contactsheet`.
2. **Client authentication: On**. Flow: *Standard flow* only.
3. **Valid redirect URIs:** `https://example.com/images/oidc/keycloak/callback`.
4. **Credentials** tab → copy the client secret.

```json
{
  "id": "keycloak",
  "label": "Sign in with Keycloak",
  "issuer": "https://keycloak.example.com/realms/myrealm",
  "clientId": "contactsheet",
  "clientSecretEnv": "KEYCLOAK_CLIENT_SECRET"
}
```

* The issuer is `https://<keycloak>/realms/<realm>`, with **no** trailing slash.
  Very old Keycloak versions use `/auth/realms/<realm>`.
* Keycloak sends `email_verified` per user, based on whether they verified
  their address in Keycloak.
* **Groups:** add a mapper under *Client scopes → contactsheet-dedicated → Add
  mapper → By configuration → Group Membership*. Set Token claim name to
  `groups` and turn *Full group path* off, then use
  `"requiredGroups": ["…"]`. For realm roles instead, use
  `"claims": { "groups": "realm_access.roles" }`.

## Authelia

In Authelia's configuration:

```yaml
identity_providers:
  oidc:
    clients:
      - client_id: 'contactsheet'
        client_name: 'contactsheet'
        client_secret: '$pbkdf2-sha512$…'   # hash of the secret: authelia crypto hash generate pbkdf2
        public: false
        authorization_policy: 'two_factor'
        require_pkce: true
        pkce_challenge_method: 'S256'
        redirect_uris:
          - 'https://example.com/images/oidc/authelia/callback'
        scopes: ['openid', 'email', 'profile', 'groups']
        token_endpoint_auth_method: 'client_secret_basic'
```

```json
{
  "id": "authelia",
  "label": "Sign in with Authelia",
  "issuer": "https://auth.example.com",
  "clientId": "contactsheet",
  "clientSecretEnv": "AUTHELIA_CLIENT_SECRET",
  "scopes": "openid email profile groups",
  "useUserinfo": true
}
```

* The secret in `AUTHELIA_CLIENT_SECRET` is the **plain** one; Authelia only
  stores its hash.
* Recent Authelia versions keep email and groups out of the ID token by
  default and serve them from userinfo, hence `"useUserinfo": true`.

## Other OpenID Connect providers

Pocket ID, Zitadel, Kanidm, Okta, Auth0, Gitea/Forgejo and the rest all work
the same way: create a confidential web client with the redirect URI, then
set `issuer` to the provider's base issuer URL. To find it, open
`<something>/.well-known/openid-configuration` in a browser; the `"issuer"`
value at the top is what goes in the file, character for character.

```json
{ "id": "pocketid", "label": "Sign in with Pocket ID", "issuer": "https://id.example.com",
  "clientId": "…", "clientSecretEnv": "POCKETID_CLIENT_SECRET" }
```

If email or groups go missing, try `"useUserinfo": true`.

## Google

1. [Google Cloud console](https://console.cloud.google.com/) → **APIs &
   Services → OAuth consent screen**: set it up (External, or Internal for a
   Workspace-only app).
2. **Credentials → Create credentials → OAuth client ID → Web application.**
   Authorized redirect URI: `https://example.com/images/oidc/google/callback`.
3. Copy the client ID and secret.

```json
{
  "id": "google",
  "preset": "google",
  "clientId": "….apps.googleusercontent.com",
  "clientSecretEnv": "GOOGLE_CLIENT_SECRET"
}
```

* **Anyone with a Google account can press this button.** Either leave
  `autoCreate` off and link people with `scripts/setemail.js`, or add
  `"autoCreate": true` with `"allowedEmailDomains": ["yourcompany.com"]`
  or an `allowedEmails` list.
* Google sends `email_verified`, so the default strict rule works.

## GitLab

1. **User Settings → Applications** (or a group's or the instance's
   Applications page). Add an application with redirect URI
   `https://example.com/images/oidc/gitlab/callback`, **Confidential**, scopes
   `openid`, `email` and `profile`.
2. Copy the Application ID and Secret.

```json
{ "id": "gitlab", "preset": "gitlab", "clientId": "…", "clientSecretEnv": "GITLAB_CLIENT_SECRET" }
```

* For your own GitLab, add `"issuer": "https://gitlab.example.com"`.
* GitLab's ID token lists the groups you belong to directly in
  `groups_direct`. Use `"claims": { "groups": "groups_direct" }` with
  `requiredGroups`, or `"useUserinfo": true` to read `groups` from userinfo.
* gitlab.com is open to anyone, so the Google advice above applies too.

## Microsoft Entra ID

1. **Entra admin center → App registrations → New registration.** *Accounts
   in this organizational directory only* (single tenant). Redirect URI,
   platform **Web**: `https://example.com/images/oidc/entra/callback`.
2. **Certificates & secrets → New client secret.** Copy the **Value** (not
   the Secret ID). Note its expiry date.
3. **Token configuration → Add optional claim → ID → `email`**, so the ID token
   includes an email address.
4. Copy the **Directory (tenant) ID** and **Application (client) ID** from
   Overview.

```json
{
  "id": "entra",
  "label": "Sign in with Microsoft",
  "color": "#2f2f2f",
  "issuer": "https://login.microsoftonline.com/<tenant-id>/v2.0",
  "clientId": "<application-id>",
  "clientSecretEnv": "ENTRA_CLIENT_SECRET",
  "requireVerifiedEmail": false
}
```

* **Use your tenant ID in the issuer, never `common` or `organizations`.**
  Multi-tenant issuers can't be checked this way, and they would let any
  Microsoft tenant sign in.
* Entra never sends `email_verified`, and in some setups users or guests can
  influence the `email` claim. `"requireVerifiedEmail": false` is reasonable
  **only for a single-tenant app where your admins set everyone's address**.
  If guests are invited to the tenant, don't link by email
  (`"linkByEmail": false`) and use `autoCreate` with `requiredGroups`.
  Entra sends group *object IDs* in `groups` once you add the groups claim
  under Token configuration.
* Secrets expire, so set a reminder to renew yours.

## GitHub

GitHub is plain OAuth2, not OpenID Connect; the `github` preset handles the
difference.

1. **Settings → Developer settings → OAuth Apps → New OAuth App.**
   Homepage URL: your site. **Authorization callback URL:**
   `https://example.com/images/oidc/github/callback`. An OAuth App only has
   one callback URL.
2. Copy the Client ID, then **Generate a new client secret** and copy it.

```json
{ "id": "github", "preset": "github", "clientId": "…", "clientSecretEnv": "GITHUB_CLIENT_SECRET" }
```

* The app reads the person's addresses from `/user/emails` (scope
  `user:email`) and uses the primary one if verified, otherwise any verified
  one. Private addresses work too.
* Links use GitHub's numeric user `id`, which never changes, so renaming the
  GitHub account doesn't matter.
* Anyone can create a GitHub account, so link people with
  `scripts/setemail.js` (the default) rather than `autoCreate`, or use
  `allowedEmails`.

## Discord

1. [Discord Developer Portal](https://discord.com/developers/applications) →
   New Application → **OAuth2**. Add the redirect
   `https://example.com/images/oidc/discord/callback` and copy the Client ID
   and Client Secret.

```json
{ "id": "discord", "preset": "discord", "clientId": "…", "clientSecretEnv": "DISCORD_CLIENT_SECRET" }
```

* Discord's `verified` flag says whether the account's email is verified, and
  the preset uses it.
* Links use the Discord user `id`. Anyone can create a Discord account, so the
  GitHub advice above applies.

## Other OAuth2 services

You need four things from the service's developer docs: the **authorize URL**,
the **token URL**, a **"current user" API URL** that accepts the access
token, and the field in that response that is the user's **permanent ID**.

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
  "claims": { "subject": "id", "email": "email", "emailVerified": "email_verified", "username": "login" }
}
```

* If the service has no "email verified" field, linking by email needs
  `"requireVerifiedEmail": false`. Only do that if the service really checks
  addresses; otherwise rely on `allowedEmails`, or don't link by email.
* If the token request is rejected, try
  `"tokenAuthMethod": "client_secret_post"`.