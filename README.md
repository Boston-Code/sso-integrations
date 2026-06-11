# SSO Integrations

Configuration templates and onboarding guides for enterprise application SSO.
All integrations use **Keycloak** as the enterprise IdP, federated with **Azure AD**.

## Supported Protocols
- SAML 2.0
- OpenID Connect (OIDC) / OAuth 2.0

## Directory

| App | Protocol | Status |
|---|---|---|
| Salesforce | SAML 2.0 | ✅ Production |
| ServiceNow | SAML 2.0 | ✅ Production |
| Workday | SAML 2.0 | ✅ Production |
| GitHub Enterprise | OIDC | ✅ Production |
| Saviynt EIC | SAML 2.0 | ✅ Production |
| NetSuite | SAML 2.0 | 🔄 In Progress |

## Onboarding a New App
1. Copy the appropriate template from `templates/`
2. Fill in SP metadata (Entity ID, ACS URL, cert)
3. Submit PR — SSO team reviews within 2 business days
4. Post-merge: update the app inventory in `inventory.csv`
