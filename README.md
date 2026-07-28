# Requesting-for-Enterprise-Application-vs-App-Registrations-in-Azure

# Enterprise Applications, App Registrations, and Service Principals
### A Customer Guide to Requesting the Right Entra ID Object

Includes guidance on when Microsoft Graph API permissions are needed.

---

## Table of Contents

- [1. Purpose of This Guide](#1-purpose-of-this-guide)
- [2. Core Definitions](#2-core-definitions)
  - [2.1 Application Object (App Registration)](#21-application-object-app-registration)
  - [2.2 Service Principal](#22-service-principal)
  - [2.3 Enterprise Application](#23-enterprise-application)
  - [2.4 How the Three Relate](#24-how-the-three-relate)
- [3. Decision Guide — What Should the Customer Actually Request?](#3-decision-guide--what-should-the-customer-actually-request)
  - [3.1 Quick Decision Table](#31-quick-decision-table)
  - [3.2 Simple Rule of Thumb](#32-simple-rule-of-thumb)
- [4. When Microsoft Graph API Permissions Are Needed](#4-when-microsoft-graph-api-permissions-are-needed)
  - [4.1 Delegated vs. Application Permissions](#41-delegated-vs-application-permissions)
  - [4.2 Where the Permission Request Lives vs. Where Consent Is Granted](#42-where-the-permission-request-lives-vs-where-consent-is-granted)
  - [4.3 When to Flag a Graph API Permission Request as Higher Risk](#43-when-to-flag-a-graph-api-permission-request-as-higher-risk)
- [5. Suggested Intake Questions for Customer Requests](#5-suggested-intake-questions-for-customer-requests)
- [6. One-Page Quick Reference](#6-one-page-quick-reference)

---

## 1. Purpose of This Guide

Requests for "access" in Entra ID often arrive phrased as one specific object — an Enterprise Application, an App Registration, or a Service Principal — without clarity on what the requester actually needs. This guide gives customers a straightforward way to identify the right object to request, understand how the three relate to one another, and know when Microsoft Graph API permissions come into play.

> **Key takeaway**
> Every application identity in Entra ID has two linked pieces: an application object (created once, globally, via an App Registration) and a service principal (a local, per-tenant instance of that application). An Enterprise Application is simply the portal view of that service principal. You rarely choose only one of these in isolation — the request type just determines which piece you interact with directly.

---

## 2. Core Definitions

### 2.1 Application Object (App Registration)

An App Registration creates an application object in Entra ID. This is the global definition of the app — its unique Application (client) ID, redirect URIs, certificates and client secrets, required API permissions, and supported account types. The application object lives in the home tenant where it was registered and acts as the template.

- Created when a developer needs to register a new custom application, script, or API integration.
- Defines authentication settings: redirect URIs, platform type (Web, SPA, mobile/desktop).
- Defines the Graph API (or other API) permissions the app will request.
- Can hold client secrets or certificates used for authentication (for confidential clients).
- Only one application object exists per app, even if the app is used across many tenants.

IMPORTANT: When you register an app under “App registrations” you create an application object (the app’s global definition). The portal will also create the corresponding service principal in the same (home) tenant; that service principal is what you manage from the “Enterprise applications” blade. For multi‑tenant apps, a service principal is created in a customer tenant only after that tenant consents or the app is used there. If you create the app object programmatically you may need to create the service principal explicitly.

### 2.2 Service Principal

A service principal is the local, tenant-specific instance of an application — it is what actually gets referenced during sign-in and authorization checks, and what security roles, permissions, and consent are assigned to. Every application object has exactly one service principal in its home tenant, created automatically at registration. If the same app is used in another tenant, a separate service principal is created there.

- This is the object RBAC role assignments actually point to.
- This is the object that holds granted admin consent for Graph API permissions.
- Three service principal types exist: Application (your own or third-party apps), Managed Identity, and Legacy.

### 2.3 Enterprise Application

"Enterprise Application" is not a separate underlying object — it is the name of the blade in the Entra admin center that lists and manages service principals. When a customer says "I need an Enterprise Application," in practice they are asking to work with a service principal: assigning users/groups, configuring SSO, reviewing sign-in logs, setting up provisioning, or granting admin consent for an app someone else already registered (a SaaS app from the gallery, a multi-tenant app from a partner, etc.).

- This is where you find pre-built SaaS apps from the Entra gallery (e.g., Salesforce, ServiceNow, Workday).
- This is where you assign users or groups to an app and configure SAML/OIDC single sign-on.
- This is where an admin grants tenant-wide admin consent for API permissions.
- This is where you enable or review automatic user provisioning to a SaaS app.

### 2.4 How the Three Relate

| Concept | What it is | Where it lives | What customers use it for |
|---|---|---|---|
| **App Registration** | The application object — the app's global definition | Home tenant only (one per app) | Building/registering a new custom app, API, or script; configuring redirect URIs, secrets, certs, and declared permissions |
| **Service Principal** | The local security identity for an application in a given tenant | Every tenant that uses the app (home + any tenant it's used in) | The underlying object behind role assignments and consent — usually not requested directly by name |
| **Enterprise Application** | The admin-center view/management surface for a service principal | Same as service principal | Assigning access, configuring SSO/provisioning for gallery or third-party SaaS apps, granting admin consent |

> **Key takeaway**
> When you register an Azure App Registration in Entra ID, the portal creates an application object and a corresponding service principal in the same (home) tenant. The service principal is what appears in the Enterprise applications blade and is the object used for sign‑ins, role assignments, and admin consent.
---

## 3. Decision Guide — What Should the Customer Actually Request?

Use the questions below, in order, to route the request.

### 3.1 Quick Decision Table

| If the customer says… | What they actually need | Why |
|---|---|---|
| "We bought a SaaS product (Salesforce, ServiceNow, Zoom, etc.) and need to connect it to Entra ID for SSO / user assignment." | **Enterprise Application** | The vendor already owns the App Registration (often in their own tenant, or published to the gallery). The customer only needs the service principal side — SSO config, user/group assignment, provisioning. |
| "Our developers built an internal app / API / script and need it to authenticate against Entra ID." | **App Registration** | A brand-new custom application needs an application object created first: client ID, redirect URIs, secrets/certs, and declared permissions. |
| "We need an identity for automation — a pipeline, a scheduled script, an Azure Automation runbook, or a background job — that isn't tied to a user." | **Managed Identity** (preferred) or App Registration if Managed Identity isn't supported | Managed Identities remove the need to manage secrets/certs entirely and are the more secure default. Use an App Registration + client secret/certificate only when the target Azure service doesn't support Managed Identity, or the workload runs outside Azure. |
| "We need to grant/revoke access, add MFA exceptions, or set up Conditional Access for an app that's already connected." | **Enterprise Application** (service principal) | Access management, sign-in logs, Conditional Access assignment, and provisioning all happen on the service principal / Enterprise Application object, not the App Registration. |
| "We need to add a new redirect URI, rotate a secret, or add a new API permission for our internal app." | **App Registration** | Redirect URIs, credentials, and the declared (requested) permission list are properties of the application object. |
| "We need admin consent granted for permissions our app is requesting." | **Enterprise Application** (admin consent action), referencing permissions declared on the App Registration | The permissions are declared on the App Registration, but consent is granted to — and stored against — the service principal/Enterprise Application object. |

### 3.2 Simple Rule of Thumb

- **Building something new?** → App Registration.
- **Connecting/managing something that already exists** (a vendor SaaS app, or an app someone else registered)? → Enterprise Application.
- **Need a non-human identity for Azure resource-to-resource authentication?** → Managed Identity first; App Registration only if Managed Identity won't work.

---

## The One-Line Rule
 
- **Creating a new App Registration** = you are building/defining a brand-new application identity.
- **Registering an Enterprise Application** = you are connecting/enabling an application that already exists (built elsewhere, by a vendor, or in another tenant) so it can be used and managed in this tenant.
  
## What that actually means in practice:
 
- **App Registration = ownership.** You're creating the app's identity from scratch: issuing its Application (Client) ID for the first time, setting redirect URIs, generating a secret/certificate, and declaring the permissions it will ask for. You control every property of the object, and you're responsible for its lifecycle (secret rotation, permission changes, decommissioning).
- **Enterprise Application = consumption.** You're not creating anything new — you're plugging an already-built application into this tenant. Someone else (a vendor, a partner, or your own team via App Registration) already defined what the app is and what it asks for. Your job here is limited to *tenant-side* controls: who can sign in, whether SSO is configured, whether consent is granted, and whether an Azure RBAC role is assigned to it.
- **The automatic link between them:** every App Registration creates its Enterprise Application (service principal) automatically in the home tenant at the same moment — you never do this as a separate step for your own apps. The only time you take a standalone "register the Enterprise Application" action is when the app's App Registration lives in *someone else's* tenant (a vendor or partner) and you're provisioning its presence in yours for the first time.
- **A useful test:** if you can answer "what secret/certificate does this app use, and what permissions does it request," you're the owner and it's an App Registration situation. If you'd have to ask the vendor that question, it's an Enterprise Application situation.
---
 

## 4. When Microsoft Graph API Permissions Are Needed

Graph API permissions come up whenever an application needs to read or write data in Microsoft 365 / Entra ID on behalf of a user or as itself (users, groups, mail, calendars, sign-in logs, directory objects, etc.). Whether the customer needs to touch the App Registration, the Enterprise Application, or both depends on the permission type requested.

### 4.1 Delegated vs. Application Permissions

| Permission type | Runs as | Consent needed | Typical use case |
|---|---|---|---|
| **Delegated permissions** | The signed-in user — the app can only do what that user is already allowed to do | Can be user consent (if allowed by tenant policy) or admin consent for higher-privilege scopes | A web or desktop app where a user logs in interactively, e.g. reading the signed-in user's own calendar |
| **Application permissions** | The app itself, with no signed-in user — the app has whatever access the permission grants tenant-wide | Always requires admin consent — never available via user consent | A background service, daemon, or script that reads/writes data with no user present, e.g. a reporting job that reads all users' mailbox metadata |

### 4.2 Where the Permission Request Lives vs. Where Consent Is Granted

> **This is the part customers most often mix up**
> The permissions themselves (which Graph scopes the app is asking for) are configured on the App Registration, under "API permissions." The actual grant of consent — the decision that turns "requested" into "allowed" — is recorded against the Service Principal, and is what you'll see and manage from the Enterprise Application blade ("Permissions" tab, or via the admin consent URL).

| Step | Object involved | Who does it |
|---|---|---|
| 1. Declare which Graph scopes the app needs (e.g. `User.Read.All`, `Mail.Send`) | App Registration → API permissions | The app owner / developer |
| 2. Grant admin consent so the declared permissions become active | Enterprise Application → Permissions (or the service principal object) | A Global Administrator, Privileged Role Administrator, or Cloud Application Administrator (application permissions and high-privilege delegated scopes require this) |
| 3. Assign which users/groups can use the app (if access is restricted) | Enterprise Application → Users and groups | App owner or access-management team, once "assignment required" is enabled |

### 4.3 When to Flag a Graph API Permission Request as Higher Risk

- Any **Application permission** (not Delegated) — these are always tenant-wide and always need admin consent; there is no per-user scoping.
- Any permission with **`.All`** in the name (e.g. `Directory.Read.All`, `Mail.ReadWrite.All`, `User.Read.All`) — these typically grant access across every object of that type in the tenant, not just the requester's own data.
- Permissions that touch **RBAC/role management** (`RoleManagement.ReadWrite.Directory`) or **Conditional Access** (`Policy.ReadWrite.ConditionalAccess`) — these can grant a path to privilege escalation if over-assigned.
- Requests for a **client secret with no expiration**, or a **certificate with a multi-year lifetime** — flag for a shorter rotation window.

> **Least privilege reminder**
> Whenever possible, steer the requester toward Delegated permissions scoped to what a signed-in user needs, rather than broad Application permissions. If Application permissions are unavoidable (no user present, background job), scope to the narrowest Graph permission that satisfies the use case, and document the business justification for admin consent approval.

---

## 5. Suggested Intake Questions for Customer Requests

When a customer submits a request, capture these details up front to route it correctly on the first pass:

- Is this a brand-new custom application/script your team built, or a third-party/vendor product? (New → App Registration; vendor/existing → Enterprise Application)
- Will a human user sign in interactively, or does it run unattended (service/daemon/pipeline)? (Interactive → Delegated permissions; unattended → Application permissions or Managed Identity)
- If it runs in Azure, can it use a Managed Identity instead of a client secret/certificate?
- What specific Graph API data does it need to read or write, and for which users (just the signed-in user, a subset, or the whole tenant)?
- Does the requester have a business justification ready for admin consent approval, if Application permissions or high-privilege Delegated scopes are involved?
- Who is the application owner of record, and what is the secret/certificate rotation plan?

---

## 6. One-Page Quick Reference

| Scenario | Request this | Graph permission type (if applicable) |
|---|---|---|
| New internal app/API built by our developers | App Registration | Delegated (user sign-in) or Application (background) |
| Vendor SaaS product needing SSO/user assignment | Enterprise Application | Usually none required from the customer — vendor's app handles its own Graph calls, if any |
| Automation/script/pipeline running in Azure | Managed Identity (preferred) or App Registration | Application, scoped narrowly, admin-consent required |
| Adding/removing users or groups on an existing app | Enterprise Application | N/A — access assignment, not a permission change |
| Rotating a secret or certificate | App Registration | N/A |
| Approving a new Graph scope an app is requesting | Enterprise Application (grant consent) referencing the App Registration (where it was declared) | Delegated or Application, per the request |

---

## Frequently Asked Questions (FAQ)

Q: If I register an Enterprise Application instead of an App Registration is it the same thing?

A: No — they are related but not the same:

- App Registration creates an application object in Entra ID. The application object is the global definition of the software (Application/client ID, redirect URIs, exposed scopes, client secrets/certificates, etc.). This is where you change the app’s definition and declare what API scopes the app will request.
- Enterprise Application is the portal blade that shows and manages service principals (the tenant-local instances of an application). The service principal is the object used for tenant-scoped operations: assigning users/groups, configuring SSO/provisioning, and granting admin consent.

When you create an App Registration, Azure automatically creates the corresponding service principal in that same (home) tenant. Creating or configuring an entry under Enterprise Applications normally affects the tenant-local service principal only — it does not change the global application object. If you need to update redirect URIs, rotate client secrets, or change what Graph scopes the app requests, do that in App registrations. If you need to assign users, configure single sign-on, or grant tenant consent, do that in Enterprise Applications.

Q: What are the multiple ways to create an Enterprise Application (service principal)?

A: Common ways a service principal is created or appears in a tenant:

1. App Registration in the same tenant
   - Creating an App Registration automatically creates the service principal in the same tenant.

2. Consent / sign-in to a multi-tenant App Registration
   - A multi-tenant app will provision a service principal in a consumer tenant when a user or admin signs in or grants consent.

3. Add from the Azure AD gallery
   - Adding a pre-integrated SaaS app (Salesforce, ServiceNow, etc.) via Enterprise Applications provisions a tenant-specific service principal.

4. Direct creation via APIs/CLI/PowerShell
   - Examples:
     - Azure CLI: az ad sp create --id <application-id>
     - Microsoft Graph: POST /servicePrincipals
     - (Older) Azure AD PowerShell: New-AzureADServicePrincipal

5. Provisioning / SCIM flows
   - Automated provisioning from an identity provider or HR system can create or update enterprise app instances.

6. “Create your own application” in the Enterprise Applications blade
   - Portal flow to create a tenant-local app entry for SSO/provisioning without a gallery template.

Q: Is the Enterprise Applications blade a section to view all of the service principals?

A: Yes — the Enterprise Applications blade is the tenant-scoped management surface for service principals. It shows:

- Gallery apps you've added to the tenant.
- Service principals created from App Registrations (including multi-tenant apps that have been provisioned into your tenant).
- Manually or programmatically created service principals (CLI/API).

Important notes:
- The view is tenant-scoped: you only see service principals for the current tenant.
- The global application objects (App registrations) are shown in the App registrations blade; you can link between them by using the Application (client) ID or the “Managed application in local directory” link on an App Registration.

Extra quick tips:
- If you see an entry in App registrations but not in Enterprise Applications, check whether a service principal was created in this tenant or another tenant.
- Use the Application (client) ID to correlate an App Registration with its service principal.

---

## Common scenarios & side-by-side differences

This quick comparison and checklist helps request reviewers and requesters pick the right object and avoid common mistakes.

- Who normally creates it?
  - App Registration: app developer or product owner (developer portal, automation).
  - Enterprise Application (service principal): created automatically from App registrations, via admin/user consent, by adding a gallery app, or by admins using CLI/API.

- Where to make the change you need:
  - App definition (redirect URIs, secrets, exposed scopes): App registrations.
  - Tenant-specific access, user assignment, SSO configuration, admin consent: Enterprise Applications (service principal).

- Visibility and scope:
  - App Registration (application object) belongs to the home tenant and appears under App registrations.
  - Service principals are tenant-local; Enterprise Applications lists only the service principals in the current tenant.

- Common requester mistakes:
  - Requesting an “Enterprise Application” when they actually need an App Registration to update secrets or redirect URIs.
  - Expecting tenant-level changes in Enterprise Applications to alter the app’s global definition — they do not.
  - Requesting broad Application permissions when a more limited Delegated permission would suffice.

- Fast triage checklist:
  1. Need a new client ID, redirect URIs, or secrets? → App Registration.
  2. Need to assign users, enable SSO, or grant admin consent in the tenant? → Enterprise Application.
  3. Is the workload running in Azure and able to use a Managed Identity? → Prefer Managed Identity.
  4. Are Application (tenant-wide) permissions requested? → Flag for admin consent and security review.

- Examples:
  - Internal web app (employees only): create App Registration; a service principal will exist in home tenant for assignment.
  - SaaS (Salesforce) SSO: add from the gallery as an Enterprise Application and configure provisioning / user assignment.
  - Third-party multi-tenant vendor app: vendor registers in their tenant; your tenant gets a service principal when consented or a user signs in.
