# contactsheet wiki

contactsheet is a small self-hosted image host. You upload an image and get a
short address you can paste anywhere, with per-image privacy, fail2ban-friendly
logging and optional single sign-on.

Installation, configuration and the reverse-proxy / fail2ban setup are in the
[README](https://github.com/AlexanderPenny/Simple-Self-Hosting-Images-for-Web-Deployment#readme). This wiki covers single sign-on in depth:

* **[Single sign-on](Single-sign-on)**: how it works, quick start, who gets
  in, automatic accounts, SSO-only installs, upgrading from the old
  single-provider setup, and troubleshooting.
* **[Provider configuration](Provider-configuration)**: every setting in
  the providers file, presets and examples.
* **[Provider guides](Provider-guides)**: step by step for authentik, Keycloak,
  Authelia, Google, GitLab, Microsoft Entra ID, GitHub, Discord and any
  other OIDC or OAuth2 service.

What changed in each version, including security fixes:
[CHANGELOG.md](https://github.com/AlexanderPenny/Simple-Self-Hosting-Images-for-Web-Deployment/blob/main/CHANGELOG.md).