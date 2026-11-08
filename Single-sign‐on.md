# Single sign-on

contactsheet can let people sign in through other services, alongside or
instead of a username and password. You can add as many as you like, and each
one gets its own button on the sign-in page:

* **OpenID Connect (OIDC):** authentik, Keycloak, Authelia, Pocket ID, Zitadel,
  Kanidm, Google, GitLab, Microsoft Entra ID, Okta, Auth0, and anything else
  that publishes `/.well-known/openid-configuration`.
* **Plain OAuth2:** GitHub, Discord, and any service with an OAuth2 login and a
  "who am I" (userinfo) API.

This page explains how it works and how to switch it on.
[Provider configuration](Provider-configuration) lists every setting, and
[Provider guides](Provider-guides) has step-by-step instructions for common
providers.

---

## Quick start

1. **Set `PUBLIC_ORIGIN`** to the address people use, e.g.
   `PUBLIC_ORIGIN=https://example.com`. Single sign-on refuses to start without
   it (see [Why PUBLIC_ORIGIN is required](#why-public_origin-is-required)).

2. **Register this app with the provider.** Give it this redirect (callback)
   URI, where `<id>` is the id you will give the provider in step 3:

   ```
   https://example.com/images/oidc/<id>/callback
   ```

   The provider gives you a **client ID** and a **client secret**.

3. **Create the providers file**, e.g. `/etc/contactsheet/oidc-providers.json`:

   ```json
   {
     "providers": [
       {
         "id": "authentik",
         "label": "Sign in with authentik",
         "issuer": "https://auth.example.com/application/o/contactsheet/",
         "clientId": "paste the client ID",
         "clientSecretEnv": "AUTHENTIK_CLIENT_SECRET"
       }
     ]
   }
   ```

   Lock it down: `sudo chown root:contactsheet /etc/contactsheet/oidc-providers.json && sudo chmod 640 /etc/contactsheet/oidc-providers.json`.

4. **Point the app at it and add the secret.** In the service unit:

   ```ini
   Environment=OIDC_PROVIDERS_FILE=/etc/contactsheet/oidc-providers.json
   ```

   and in `/etc/contactsheet.env` (root-only, already holds `SESSION_SECRET`):

   ```
   AUTHENTIK_CLIENT_SECRET=paste the client secret
   ```

5. **Link an account**, unless you are using [`autoCreate`](#creating-accounts-automatically):

   ```bash
   cd /opt/contactsheet
   sudo -u contactsheet node scripts/setemail.js alice alice@example.com
   ```

6. **Restart** (`sudo systemctl restart contactsheet`). The log lists each
   provider and its exact redirect URI. Check that it matches what you
   registered in step 2:

   ```
   sso:      authentik (oidc) -> redirect URI https://example.com/images/oidc/authentik/callback
   ```

The full example file is
[`deploy/oidc-providers.example.json`](https://github.com/AlexanderPenny/Simple-Self-Hosting-Images-for-Web-Deployment/blob/main/deploy/oidc-providers.example.json).

---

## Who gets in

Signing in with a provider proves *who someone is*. Whether they get in is
decided by this app, using these steps in this order on every sign-in:

1. **Allow rules.** If the provider has `allowedEmails`,
   `allowedEmailDomains` or `requiredGroups`, the person must pass them.
   Anyone who doesn't is refused, even if they already have an account.
2. **Already linked?** If this provider account has signed in before, it
   signs in to the same local account. Links use the provider's permanent
   account ID (`sub` for OIDC), not the email, so changing or reusing an
   address at the provider cannot move access to someone else.
3. **Link by email.** If a local account has the same *verified* email (set
   with `scripts/setemail.js`), the provider account is linked to it and
   signs in. Turn this off per provider with `"linkByEmail": false`.
4. **Create an account**, only if `"autoCreate": true` for this provider.
5. Otherwise, **refused**: "there is no account here for …".

With the defaults (`autoCreate` off), a provider that lets anyone register can
never hand out access on its own. An admin has to have opted each person in.

Each local account can be linked to one account per provider, and to several
providers at once (alice can use both authentik and GitHub).
`node scripts/lsusers.js` shows the links:

```
  1  alice                    created 2026-07-18  email=alice@example.com  sso=authentik,github
```

`scripts/setemail.js` (new address, or `--` to remove it) clears all of an
account's links, so it re-links by the new address next time.

### Verified emails

An email address is only used for linking (step 3) and allow rules if the
provider says it is **verified**: an OIDC `email_verified: true` claim,
GitHub's verified flag from `/user/emails`, Discord's `verified`, and so on.
Otherwise someone could add your address, unverified, to their own account
at the provider and use it to sign in as you.

Some providers never send the flag, for example authentik setups whose
mapping leaves it out, or Microsoft Entra. For those you can set
`"requireVerifiedEmail": false`. Then an email counts unless the provider
explicitly marks it unverified. **Only do this when users cannot pick their
own address at that provider**, for example a company directory where
admins set the addresses.

The provider set up with the old `OIDC_*` variables uses that lenient rule
already, because that is how versions before 1.2 behaved.

### Creating accounts automatically

```json
"autoCreate": true,
"allowedEmailDomains": ["example.com"]
```

The first sign-in creates a local account named after the provider's username
(`preferred_username`, GitHub `login`, …), the email's first part, or the
provider id, with a number added if the name is taken. It has a random
password nobody knows, so it can only sign in through SSO until an admin sets
one with `scripts/passwd.js`.

Two things to get right:

* **Limit who it lets in.** Without `allowedEmails`, `allowedEmailDomains` or
  `requiredGroups`, *anyone who can sign in to that provider* gets an account.
  That is fine for your own authentik or Keycloak if *the provider* only lets
  the right people use this app (an authentik policy binding, a Keycloak
  client role). It is never fine for Google, GitHub or Discord, where anyone
  can sign up. The app logs a warning at startup when no rule is set.
* **Use `LIBRARY_MODE=per-user`.** In the default `shared` mode every account
  can see, retitle and delete *every* image. The app warns at startup if a
  provider creates accounts in shared mode.

### Groups

`"requiredGroups": ["image-uploaders"]` lets in only people whose groups
include at least one of those names. Groups come from the `groups` claim by
default. Change that with `"claims": { "groups": "…" }`, for example
`"realm_access.roles"` for Keycloak realm roles. Some providers only put groups
in the userinfo response, not the ID token. Add `"useUserinfo": true` for
those. See [Provider guides](Provider-guides) for each provider.

The rules are checked at every sign-in, so removing someone from the group
stops their *next* sign-in. A session that is already open lasts until it
expires (`SESSION_MAX_AGE_MS`, 12 hours by default). Sign-out only ends the
session here, not at the provider.

---

## SSO-only installs

```ini
Environment=PASSWORD_LOGIN=false
```

hides the username/password form and makes `POST /images/login` return 404.
Accounts made with `scripts/adduser.js` still work through SSO once linked.
If you also have no providers, nobody can sign in, and the app warns about
that at startup.

---

## Keeping the old single-provider setup

Installs from before 1.2 used three variables:

```ini
Environment=OIDC_ISSUER_URL=https://auth.example.com/application/o/contactsheet/
Environment=OIDC_CLIENT_ID=…
# and OIDC_CLIENT_SECRET=… in /etc/contactsheet.env
```

That still works unchanged. It becomes a provider with the id `default`, keeps
its old redirect URI `https://example.com/images/oidc/callback`, and existing
links carry over automatically (logged once as
`[migration] moved N single sign-on link(s)`). `OIDC_SCOPES` and
`OIDC_BUTTON_LABEL` still apply.

You can use it together with a providers file. To move it into the file
instead, give it a new id there and update the redirect URI at the provider
to `/images/oidc/<new id>/callback`. People will be linked again by email on
their next sign-in.

---

## Security details

* **Authorization code flow with PKCE (S256)** for every provider, plus a
  random `state`, and a `nonce` for OIDC. These live in a signed, HttpOnly,
  10-minute cookie scoped to `/images/oidc`. The cookie also records which
  provider the sign-in started at, so a code from one provider cannot be
  replayed at another provider's callback ("mix-up").
* **ID tokens** are checked by
  [openid-client](https://github.com/panva/openid-client): issuer, audience,
  expiry and nonce.
* **HTTPS only.** Issuer and endpoint URLs must start with `https://`.
* **Strict config.** Unknown settings, misspelt keys, bad URLs, colours or
  icons, duplicate ids and a missing `PUBLIC_ORIGIN` all stop the app at
  startup with a message naming the problem.
* **Secrets** come from `clientSecretEnv` (best) or `clientSecretFile`.
  `clientSecret` written into the JSON works too, but the app warns if that
  file is world-readable.
* **Logging.** Every refused SSO sign-in is written to the auth log as
  `LOGIN_FAILED … reason="sso_…"`, which the supplied fail2ban filter counts.
  Successful ones are logged as `LOGIN_OK … user="alice (sso:github)"`.

### Why PUBLIC_ORIGIN is required

The redirect URI tells the provider where to send the one-time code after
sign-in. If the app built it from the request's `Host` header, a forged header
could make the provider send the code somewhere else. So it is always built
from `PUBLIC_ORIGIN`, and SSO will not start without it.

---

## Troubleshooting

The auth log (`/var/lib/contactsheet/log/auth.log`) records why each sign-in
was refused, and `journalctl -u contactsheet` shows provider errors.

| What you see / `reason=` | Cause | Fix |
|-|-|-|
| Provider says *redirect_uri mismatch* | Registered URI ≠ the one in the startup log | Copy it exactly from the log, including `https` and no trailing slash |
| "*… is not reachable right now*" (502) | Discovery failed: wrong `issuer`, or the server can't reach the provider | `curl <issuer>/.well-known/openid-configuration` from the server. The `issuer` must match the `"issuer"` in that file exactly, trailing slash included |
| `sso_exchange_failed` | Wrong client secret, wrong `tokenAuthMethod`, clock skew, or `issuer` mismatch | Check the journal for the exact message. Try `"tokenAuthMethod": "client_secret_post"` |
| `sso_email_unverified` | The provider didn't confirm the address | Verify it at the provider. If it never sends the flag, see [Verified emails](#verified-emails) |
| `sso_no_email` | No email in the token / userinfo | Add the `email` scope. For OAuth2, check `claims.email`. Some providers need `"useUserinfo": true` |
| `sso_no_matching_account` | Nobody here has that email | `scripts/setemail.js <user> <email>`, or use `autoCreate` |
| `sso_subject_mismatch` | That local account is already linked to a *different* account at this provider | Intended. To re-link, run `scripts/setemail.js` again for that user (it clears the old link) |
| `sso_email_not_allowed` / `sso_group_not_allowed` | Allow rules | Check the provider's groups claim name, and `useUserinfo` |
| `sso_handshake_missing_or_expired` | Sign-in took over 10 minutes, the back button, or cookies blocked | Try again. In development over plain `http://`, leave `NODE_ENV` unset so cookies aren't `Secure` |
| `sso_account_disabled` | The local account is disabled | — |