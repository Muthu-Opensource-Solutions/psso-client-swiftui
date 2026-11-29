# Platform Single Sign-On (PSSO) Client for macOS

1. Prominent Identity Providers like Okta, Microsoft EntraID, Ping Identity Provides Support for Apple's Platform SSO Framework which supports Methods to Sync the Password to macOS Local Account or Unlock the macOS Using OIDC Workflow.

2. **`psso-client-swiftui`** is a native macOS client application and Platform SSO Extension implemented Authentication Types (**Password**, **OpenID**). These types provide **Local Account Password Synchronization** with any OIDC Providers that support the Resource Owner Password Grant `grant_type`, or allow users to log in to their macOS using **OIDC Authentication** that supports the `authorization_code` Grant Workflow.

3. This Project can be utilized with Identity Providers that have not supported PSSO still and have no other tools for syncing passwords to macOS local accounts or logging in to macOS local accounts with OIDC (e.g., Google, Auth0, OneLogin, AWS Cognito, etc.).

This repository works in conjunction with the companion proxy server:  
👉 **[psso-idp-proxy-server-java](https://github.com/Muthu-Opensource-Solutions/psso-idp-proxy-server-java)**

---

## Setup Guidelines

Please select the setup guide corresponding to your Identity Provider's capabilities and your organization's deployment requirements:

- 🔑 **[Setup Guidelines PSSO‐IdP‐Proxy Tool ( Password Synchronization Workflow )](https://github.com/Muthu-Opensource-Solutions/psso-client-swiftui/wiki/Setup-Guidelines-PSSO%E2%80%90IdP%E2%80%90Proxy-Tool-(-Password-Synchronization-Workflow-))**  
  *Use this guide if your Identity Provider supports the **Resource Owner Password Credentials Grant** (`grant_type: password` / ROPG). This workflow enables local account password synchronization, keychain unlocking with the same password, on-demand local account creation (`EnableCreateUserAtLogin`), and zero-touch Setup Assistant enrollment during Automated Device Enrollment (ADE).*

- 🌐 **[Setup Guidelines PSSO‐IdP‐Proxy Tool ( OpenID Connect ‐ OIDC Workflow )](https://github.com/Muthu-Opensource-Solutions/psso-client-swiftui/wiki/Setup-Guidelines-PSSO%E2%80%90IdP%E2%80%90Proxy-Tool-(-OpenID-Connect-%E2%80%90-OIDC--Workflow-))**  
  *Use this guide if your Identity Provider does **not** support ROPG (such as Google Workspace, Microsoft Entra ID, Okta, etc.) or if you want users to log in to macOS using interactive OIDC web authentication (supporting MFA, Passkeys/FIDO2, and Conditional Access) with Platform SSO 2.0 key service unlock.*

---

## Repositories & References

- **Companion Server**: [Muthu-Opensource-Solutions/psso-idp-proxy-server-java](https://github.com/Muthu-Opensource-Solutions/psso-idp-proxy-server-java)
- **Client Releases**: [psso-client-swiftui Releases](https://github.com/Muthu-Opensource-Solutions/psso-client-swiftui/releases)
- **Apple Documentation**: [Platform Single Sign-On (SSO)](https://developer.apple.com/documentation/authenticationservices/platform-single-sign-on-sso)

---

## Commercials & Consultation

For any commercial inquiries, custom deployments, or professional consultation, please reach out at:  
📧 **[muthurajwork@zohomail.in](mailto:muthurajwork@zohomail.in)**
