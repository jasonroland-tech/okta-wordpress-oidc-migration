# WordPress SSO: Migrating from SAML to Okta OIDC

> **Loom walkthrough (6 min):** _link coming soon_

**Lab 13: a real production project from my current role (Oct to Nov 2026).**

**The problem:** the company WordPress sites signed in through a paid SAML plugin. When its license expired and the grace period ended, SSO stopped working, and users could no longer sign in through Okta.

**What I built:** I rebuilt sign in on **OpenID Connect (OIDC)** with Okta, using the Authorization Code flow and one Okta app per environment (Dev, Stage, Prod). I fixed two integration errors along the way and confirmed from the ID token that every sign in goes through MFA.

**Outcome:** all three environments are back on Okta SSO with separate credentials per environment, verified MFA, and correct user mapping.

| | |
| --- | --- |
| **Tools** | Okta OIDC app integrations, Okta org authorization server, WordPress, miniOrange OAuth/OIDC plugin |
| **Skills** | OIDC and OAuth 2.0, Authorization Code flow, claims and attribute mapping, environment separation, integration troubleshooting |
| **My role** | Designed and configured both the Okta side and the WordPress side, tested each environment |
| **Status** | ✅ Dev, Stage and Prod on OIDC |

---

## Architecture

```mermaid
sequenceDiagram
    actor U as User
    participant WP as WordPress<br/>(Relying Party)
    participant OK as Okta org<br/>authorization server
    U->>WP: Click "Login with Okta"
    WP->>OK: /oauth2/v1/authorize
    OK->>U: Sign in + sign on policy (MFA)
    OK->>WP: Authorization code to the callback URL
    WP->>OK: Code + client secret to /oauth2/v1/token
    OK->>WP: ID token (email, preferred_username, amr)
    WP->>U: Signed in as the matching WordPress user
```

| Setting | Value |
| --- | --- |
| Okta app type | OIDC, Web application, one per environment (Dev, Stage, Prod) |
| Grant type | Authorization Code |
| Scopes | `openid email profile` |
| Endpoints | Okta **org** authorization server: `/oauth2/v1/authorize`, `/token`, `/userinfo` |
| Client authentication | Client secret, sent in the header |
| User matching | `preferred_username` → WordPress username, `email` → email |
| Default WordPress role | Subscriber, with existing users' roles kept |

---

## Prerequisites

| Need | Details |
| --- | --- |
| Okta | Application Administrator or Super Admin to create OIDC apps |
| WordPress | Admin access on each environment's site |
| Plugin | miniOrange OAuth/OIDC SSO |
| Per environment | That site's callback URL for the sign in redirect URI |

---

## How it works

### 1. The outage
The SAML plugin's own banner said it plainly: the license had expired, and SSO had stopped working.

<img src="screenshots/01-saml-plugin-license-expired.png" width="850" alt="SAML plugin banner: license expired, SSO stopped">

### 2. One OIDC app per environment
Created an OIDC web app in Okta for each environment, with that site's callback URL as the sign in redirect URI. Separate apps mean separate client credentials, so a Dev change or secret rotation never touches Prod.

<img src="screenshots/02-okta-new-oidc-web-app.png" width="850" alt="Creating a new OIDC web app in Okta">

<img src="screenshots/06-okta-oidc-app-settings.png" width="850" alt="Okta OIDC app settings">

### 3. Configure WordPress and hit the first error
The plugin's wizard filled in the **default custom authorization server** endpoints, which aren't enabled in our org. The test returned **400 Bad Request: "The requested feature is not enabled in this environment."**

<img src="screenshots/03-plugin-default-auth-server-endpoints.png" width="850" alt="Plugin defaulted to /oauth2/default endpoints">

<img src="screenshots/04-error-400-feature-not-enabled.png" width="850" alt="400 error: feature not enabled">

### 4. Fix the endpoints and verify the ID token
Pointed every endpoint at the **org** authorization server (`/oauth2/v1/...`). The test then succeeded, and the ID token's `amr` claim showed `mfa`, `pwd` and `hwk`, proof the sign in went through MFA.

```text
Wrong (custom server, not enabled):  https://<org>.okta.com/oauth2/default/v1/authorize
Right (org server):                  https://<org>.okta.com/oauth2/v1/authorize
                                     https://<org>.okta.com/oauth2/v1/token
                                     https://<org>.okta.com/oauth2/v1/userinfo
Scopes:                              openid email profile
```

<img src="screenshots/05-sso-test-success-claims.png" width="850" alt="Successful test showing ID token claims including amr">

### 5. Fix the second error
IdP initiated login returned **"No such app found configured."** The app name in the login URL (`Okta`) didn't match the name saved in the plugin (`okta`). Making them match exactly fixed it.

<img src="screenshots/07-error-no-such-app-name.png" width="850" alt="Error: no such app found configured">

### 6. Map attributes and roll out to Prod
`preferred_username` and `email` map each Okta user to the right WordPress account. Repeated per environment and rolled out to Prod.

<img src="screenshots/08-prod-config-and-attribute-mapping.png" width="850" alt="Prod configuration and attribute mapping">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Dev, Stage, Prod | Each signs in through its own Okta OIDC app | ✅ |
| Authorization server | Org server endpoints, no custom server required | ✅ |
| MFA | `amr` claim shows `mfa` | ✅ |
| User mapping | Okta user lands on the matching WordPress account | ✅ |
| Existing roles | Kept; new users default to Subscriber | ✅ |

---

## Verification checklist

- [x] One Okta OIDC app per environment with its own client secret
- [x] Every endpoint uses the org authorization server
- [x] Test sign in succeeds and the ID token's `amr` claim includes `mfa`
- [x] App name in the login URL matches the plugin exactly
- [x] `preferred_username` and `email` map users to the right WordPress accounts
- [x] Existing roles kept; new users default to Subscriber
- [x] Dev, Stage and Prod all signing in through Okta

---

## Troubleshooting and lessons learned

| Error | Cause | Fix |
| --- | --- | --- |
| **400 Bad Request: "The requested feature is not enabled in this environment"** | Plugin defaulted to the `/oauth2/default/` custom authorization server, which isn't enabled in the org | Pointed every endpoint at the org server, `/oauth2/v1/...` |
| **"No such app found configured"** | App name in the login URL didn't match the plugin (`Okta` vs `okta`) | Made the names match exactly |

- **Know which authorization server you're using.** Okta has an org server (`/oauth2/v1`) and custom servers (`/oauth2/default/v1`). Plugins and tutorials often assume `default`, which needs API Access Management.
- **Read the ID token.** The claims show who signed in and how (`amr`), the fastest way to confirm MFA and attribute mapping.
- **Names must match exactly** across both sides of an integration, including case.
- **Licenses are an availability risk.** A third party plugin license lapsing took down sign in, so renewals belong on the same calendar as certificate expiries.

---

## Why OIDC instead of renewing SAML

- **Separate credentials per environment** limit the blast radius of a change or a leaked secret.
- **Authorization Code with a client secret** is the recommended pattern for server side web apps.
- **Claims are easy to inspect** in the ID token when troubleshooting.

## What I'd do next

- **Rotate client secrets** on a schedule, or move to private key JWT client authentication.
- **Track plugin licenses and certificates** in one renewal calendar with owners.
- **Assign the apps to groups** and review membership quarterly.

More detail: [build log](docs/build-log.md).

*Screenshots are redacted: client IDs, user and IdP IDs, token values, hostnames, emails and license details are covered.*

---

## My identity portfolio

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | **okta-wordpress-oidc-migration** (this repo) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |
