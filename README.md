# WordPress SSO: SAML to Okta OIDC Migration

> **Loom walkthrough (5 min):** _link coming soon_

**Real work project (Oct to Nov 2026).** Company WordPress sites signed in through a paid SAML plugin. When its license expired, SSO stopped working. I rebuilt sign in on **OpenID Connect (OIDC)** with Okta, one Okta app per environment, and fixed the errors along the way.

**Tools:** Okta (OIDC app integrations, org authorization server), WordPress, miniOrange OAuth/OIDC plugin
**My role:** Designed and configured the Okta side and the WordPress side, tested each environment
**Status:** ✅ Dev, Stage and Prod on OIDC

## The problem

The SAML plugin's license expired, and its grace period ended. The plugin's own banner said it plainly: SSO had stopped working, so users could not sign in through Okta.

![License expired](screenshots/01-saml-plugin-license-expired.png)

## The fix

```
WordPress site (Relying Party)            Okta (OpenID Provider)
"Login with Okta" ──── authorize ────────▶ org authorization server
                                            sign in + sign on policy (MFA)
callback URL ◀──── authorization code ─────┘
WordPress ──── code + client secret ─────▶ /oauth2/v1/token
           ◀──── ID token (email, preferred_username)
preferred_username ──▶ WordPress username
```

| Setting | Value |
| --- | --- |
| Okta app type | OIDC, Web application, one per environment (Dev, Stage, Prod) |
| Grant type | Authorization Code |
| Scopes | `openid email profile` |
| Endpoints | Okta **org** authorization server: `/oauth2/v1/authorize`, `/token`, `/userinfo` |
| Client authentication | Client secret, sent in the header |
| User matching | `preferred_username` claim mapped to the WordPress username, `email` to email |
| Default WordPress role | Subscriber, with existing users' roles kept |

## How I built it

1. **Created an OIDC web app in Okta** for each environment, with the site's callback URL as the sign in redirect URI.
   ![New OIDC app](screenshots/02-okta-new-oidc-web-app.png)
2. **Configured the plugin** with the client ID, client secret, scopes and Okta endpoints.
3. **Tested,** which hit the first error (below), then fixed the endpoints.
4. **Confirmed the ID token.** The test showed the claims Okta sent, including `amr` values `mfa`, `pwd` and `hwk`, which proves the sign in went through MFA.
   ![Test success](screenshots/05-sso-test-success-claims.png)
5. **Mapped attributes** (`preferred_username`, `email`) so each Okta user lands on the right WordPress account.
6. **Repeated per environment** and rolled out to Prod.
   ![Prod config](screenshots/08-prod-config-and-attribute-mapping.png)

## Problems I hit and how I fixed them

| Error | Cause | Fix |
| --- | --- | --- |
| **400 Bad Request: "The requested feature is not enabled in this environment"** | The plugin's wizard defaults to the `/oauth2/default/` **custom** authorization server, which is not enabled in our Okta org | Pointed every endpoint at the **org** authorization server, `/oauth2/v1/...` |
| **"No such app found configured. Please check if you are sending the correct app_name"** | The app name in the IdP initiated login URL did not match the app name saved in the plugin (`Okta` vs `okta`) | Made the names match exactly |

![400 error](screenshots/04-error-400-feature-not-enabled.png)
![Default endpoints](screenshots/03-plugin-default-auth-server-endpoints.png)
![No such app](screenshots/07-error-no-such-app-name.png)

## Why OIDC instead of renewing SAML

- **One Okta app per environment** gives separate client credentials, so a Dev change or secret rotation never touches Prod.
- **Standard flow:** Authorization Code with a client secret is the recommended pattern for server side web apps.
- **Claims are easy to inspect** in the ID token when troubleshooting.

## Key takeaways

- **Know which authorization server you are using.** Okta has an org server (`/oauth2/v1`) and custom servers (`/oauth2/default/v1`). Plugins and tutorials often assume `default`, which needs API Access Management.
- **Read the ID token.** The claims show who signed in and how (`amr`), which is the fastest way to confirm MFA and attribute mapping.
- **Names must match exactly** across both sides of an integration, including case.
- **Licenses are an availability risk.** A third party plugin license lapsing took down sign in, so renewals belong on the same calendar as certificate expiries.

*Screenshots are redacted: client IDs, user and IdP IDs, token values, hostnames, emails and license details are covered.*
