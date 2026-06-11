# Keycloak → Saviynt EIC SAML Integration

## Prerequisites
- Keycloak 21.x or later
- Saviynt EIC 24.x
- Admin access to both systems

## Step 1: Create Keycloak Client
1. Navigate to **Clients → Create**
2. Set **Client ID** to `saviynt-eic`
3. Set **Client Protocol** to `saml`
4. Set **Root URL** to `https://your-tenant.saviyntcloud.com`

## Step 2: Configure SAML Settings
| Setting | Value |
|---|---|
| Sign Documents | ON |
| Sign Assertions | ON |
| Name ID Format | email |
| Valid Redirect URIs | `https://your-tenant.saviyntcloud.com/*` |

## Step 3: Export IdP Metadata
Download from: `https://your-keycloak/realms/enterprise/protocol/saml/descriptor`

## Step 4: Configure Saviynt
Upload the Keycloak metadata XML in **Admin → Security → SSO Configuration**.
