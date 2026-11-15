# Build log

| Date | What I did | What broke | How I fixed it |
| --- | --- | --- | --- |
| 2026-10-28 | Created Okta OIDC app for Stage, configured the WordPress plugin | 400 "requested feature is not enabled" | Switched from `/oauth2/default/v1` to the org server `/oauth2/v1` |
| 2026-10-28 | Successful SSO test, mapped `preferred_username` and `email` | | |
| 2026-11-02 | Rolled out to Prod and other environments | "No such app found configured… app_name" | Matched the app name exactly |
| 2026-11-05 | Configured OIDC on another staging site | SAML plugin license had expired Oct 15 | Replaced it with OIDC |
