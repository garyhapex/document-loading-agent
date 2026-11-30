# Microsoft Entra ID Single Sign-On — Setup Guide

Document Loading Agent (DLA), APEX application 300. Written by Claude for Gary D. Hall, 11/29/2026.

People sign in to the application with their **Microsoft work account** instead of an APEX user name and password. Microsoft checks who they are; APEX trusts Microsoft's answer. This is the same single sign-on (SSO) companies use with Office 365.

This guide walks through the whole setup, in the order it was done: first on **DEV**, then carried to **PRD** through the CI/CD pipeline.

> [!NOTE]
> Personal details in the screenshots (e-mail address, directory name, database addresses and Azure IDs) are blurred. Where the text needs a value, it shows a made-up example of the same shape.

---

## Contents

1. [At a glance](#1-at-a-glance)
2. [How sign-in works](#2-how-sign-in-works)
3. [Before you start: the values worksheet](#3-before-you-start-the-values-worksheet)
4. [Part A: Microsoft side (Azure portal)](#part-a-microsoft-side-azure-portal)
5. [Part B: APEX side (App Builder)](#part-b-apex-side-app-builder)
6. [Part C: Test the sign-in](#part-c-test-the-sign-in)
7. [Part D: Another environment (PRD)](#part-d-another-environment-prd)
8. [What SSO changes, and what it does not](#8-what-sso-changes-and-what-it-does-not)
9. [Troubleshooting](#9-troubleshooting)
10. [Keeping it running](#10-keeping-it-running)
11. [Explaining it in an interview](#11-explaining-it-in-an-interview)

---

## 1. At a glance

| | |
|---|---|
| **Identity provider** | Microsoft Entra ID (formerly Azure Active Directory), the free tier |
| **Protocol** | OpenID Connect (OIDC), the sign-in layer built on OAuth 2.0 |
| **APEX feature** | Authentication scheme of type **Social Sign-In**, provider **OpenID Connect Provider** |
| **Cost** | None. Microsoft Entra ID Free has no charge, and nothing in this guide creates a billable resource |
| **Time** | About an hour for the first environment; 15 minutes for each one after it |
| **Result** | DEV and PRD both sign in through Microsoft; release **v1.1.0** carried it to PRD |

**The six pieces**, and where each one lives:

| # | Piece | Where | One per |
|---|---|---|---|
| 1 | Entra ID directory (the "tenant") | Azure portal | Company |
| 2 | Work user, for example `gary.hall` | Azure portal → Users | Person |
| 3 | App registration | Azure portal → App registrations | **Environment** (DEV, PRD) |
| 4 | Client secret | Inside the app registration | **Environment** |
| 5 | Web credential, static ID `entra-id-dla` | APEX → Workspace Utilities | **Workspace** |
| 6 | Authentication scheme "Microsoft Entra ID" | APEX → application 300 → Shared Components | Application (travels with the export) |

> [!IMPORTANT]
> Pieces 3, 4 and 5 are created **by hand in every environment**. Piece 6 is the only one that moves through the pipeline, inside `apex/f300.sql`. That is why the web credential must already exist in PRD **before** the release.

---

## 2. How sign-in works

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as APEX application 300
    participant M as Microsoft Entra ID
    U->>A: Opens the application
    A->>M: Redirects to Microsoft sign-in<br/>(tenant, client ID, redirect address)
    U->>M: Picks an account, signs in
    M->>A: Sends the user back to<br/>/ords/apex_authentication.callback with a one-time code
    A->>M: Trades the code for tokens,<br/>proving itself with client ID + client secret
    M->>A: ID token: who the user is (preferred_username)
    A->>U: APEX session starts, Home page opens
```

- The **redirect address** (step 4) must match the app registration exactly, or Microsoft refuses.
- The **client secret** (step 5) never leaves the server. The browser never sees it.
- The **user name** APEX uses is the token's `preferred_username`, for example `gary.hall@yourdirectory.onmicrosoft.com`.

---

## 3. Before you start: the values worksheet

Open Notepad and keep these values in it as you go. You will paste each one into a later screen. **Delete the file when you are done**: it holds a secret.

| Value | Example shape (made up) | Where it comes from | Used in |
|---|---|---|---|
| Tenant ID | `11111111-2222-3333-4444-555555555555` | Entra ID Overview (A2) | Discovery URL (B2) |
| Application (client) ID | `aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee` | App registration Overview (A3) | Web credential (B1) |
| Client secret **Value** | 40 characters, shown once | Certificates & secrets (A4) | Web credential (B1) |
| Redirect URI | `https://abc1234567890ab-mydatabase.adb.us-chicago-1.oraclecloudapps.com/ords/apex_authentication.callback` | Your database's APEX address + `/ords/apex_authentication.callback` | App registration (A3) |
| Discovery URL | `https://login.microsoftonline.com/11111111-2222-3333-4444-555555555555/v2.0/.well-known/openid-configuration` | `https://login.microsoftonline.com/` + tenant ID + `/v2.0/.well-known/openid-configuration` | Authentication scheme (B2) |

> [!TIP]
> To find the redirect address for a database: open any APEX page on it and copy the address up to and including `oraclecloudapps.com`. Add `/ords/apex_authentication.callback` to the end.

---

## Part A: Microsoft side (Azure portal)

### A1. Get a Microsoft Entra ID directory

A personal Microsoft account has no directory of its own. Creating an Azure account creates one.

1. Go to the Azure sign-up page and choose **Pay as you go**. Sign in with your Microsoft account.
2. On **Set up your account**, choose **For personal use**, fill in the job title, and click **Next**. Microsoft asks for a card to verify identity.
3. When **Your Azure account is ready!** appears, click **Get started**.

![Azure pay-as-you-go sign-up](images/sso-guide/01-azure-pay-as-you-go.jpg)

![Azure account ready](images/sso-guide/02-azure-account-ready.jpg)

> [!NOTE]
> **Why pay-as-you-go and not the free trial:** the free trial's subscription is disabled after 30 days. Pay-as-you-go keeps working, and Entra ID Free costs nothing on it. The Microsoft 365 Developer Program sandbox was not an option: it now requires a paid Visual Studio subscription.

### A2. Open Microsoft Entra ID

1. In the search box at the top of the Azure portal, type `Microsoft Entra ID` and click it under **Services**.
2. The **Overview** shows the directory. Copy the **Tenant ID** into the worksheet. License should read **Microsoft Entra ID Free**.

![Search for Microsoft Entra ID](images/sso-guide/03-search-entra-id.jpg)

![Entra ID overview with Manage menu open](images/sso-guide/04-entra-overview.jpg)

Everything else on the Microsoft side starts from the **Manage** menu on the left: **Users** and **App registrations**.

### A3. Register the application

The app registration is how Microsoft knows the APEX application: its name, who may use it, and where to send people back after they sign in.

1. **Manage** → **App registrations** → **+ New registration**.
2. **Name:** `Document Loading Agent DEV` (one registration per environment; the name says which).
3. **Supported account types:** **Single tenant only** (only accounts in your directory).
4. **Redirect URI:** platform **Web**, address = the redirect URI from your worksheet.
5. Click **Register**.

![Register an application](images/sso-guide/05-register-application.jpg)

6. The **Overview** opens. Copy the **Application (client) ID** into the worksheet. **Redirect URIs** should read `1 web, 0 spa, 0 public client`.

![App registration overview](images/sso-guide/06-app-overview.jpg)

> [!WARNING]
> Put the address in the box **to the right of Web**. The form also has a **Service management reference** box further down; an address pasted there is ignored and sign-in fails later with a redirect error.

### A4. Create the client secret

The client secret is the application's password with Microsoft. APEX uses it behind the scenes; no person ever types it at a sign-in.

1. On the app registration: **Manage** → **Certificates & secrets** → **Client secrets** → **+ New client secret**.
2. **Description:** `APEX DEV sign-in`. **Expires:** leave **Recommended: 180 days (6 months)**.
3. Click **Add**.
4. **Right away**, copy the **Value** column (not the Secret ID) into the worksheet.

![Add a client secret](images/sso-guide/07-add-client-secret.jpg)

![Client secret saved, value hidden](images/sso-guide/08-client-secret-saved.jpg)

> [!CAUTION]
> Azure shows the full **Value** only until you leave or reload the page. After that it shows only the first three characters followed by stars (blurred in the picture above). If it was not copied, delete the secret and create a new one.

### A5. Create a work user

Sign in to the application as a normal work user, the way an employee would, not as the administrator who owns the directory.

1. **Microsoft Entra ID** → **Manage** → **Users** → **+ New user** → **Create new user**.
2. **User principal name:** `gary.hall`, with the directory's domain in the box beside it (first.last, the way a company names accounts).
3. **Display name:** `Gary Hall`. Leave **Auto-generate password** ticked and **copy the password** (the user must change it at first sign-in). **Account enabled** stays ticked.
4. Click **Review + create**, check the summary, then **Create**.

![Create new user](images/sso-guide/09-create-user.jpg)

![Review and create the user](images/sso-guide/10-create-user-review.jpg)

> [!TIP]
> Two different accounts are now in play, and it helps to keep them apart:
> - **The administrator** (the personal account that created the directory) manages the **Azure portal**.
> - **The work user** (`gary.hall@...onmicrosoft.com`) signs in to **the application** only.

---

## Part B: APEX side (App Builder)

### B1. Create the web credential

The web credential is where APEX keeps the client ID and client secret, encrypted. It belongs to the **workspace**, not the application, and is never exported with the client ID or secret in it.

1. **App Builder** → **Workspace Utilities** → **Web Credentials** → **Create**.

![Workspace Utilities](images/sso-guide/11-workspace-utilities.jpg)

2. Fill in the form:

| Field | Value |
|---|---|
| Name | `Entra ID DLA DEV` (says which environment) |
| Static ID | `entra-id-dla` (**the same in every workspace**; see the note below) |
| Authentication Type | **Basic Authentication** |
| Client ID or Username | the Application (client) ID |
| Client Secret or Password | the client secret Value |
| Verify Client Secret or Password | the client secret Value again |
| Valid for URLs | `https://login.microsoftonline.com/` |
| Prompt On Install | On (APEX turns it on by itself when a client ID is filled in; leave it) |

3. Click **Create**.

![Web credential filled in](images/sso-guide/12-web-credential.jpg)

![Web credential created](images/sso-guide/13-web-credentials-list.jpg)

> [!IMPORTANT]
> **Why the static ID must be environment-neutral.** The exported application refers to its web credential **by static ID**. When the pipeline imports `f300.sql` into PRD, APEX looks for a credential with that static ID in the PRD workspace and uses it. If DEV's static ID were `entra-id-dla-dev` and PRD's `entra-id-dla-prd`, PRD would not find its own credential. APEX fills the static ID in from the name; replace it with `entra-id-dla` before clicking Create.

### B2. Create the authentication scheme

1. **App Builder** → application **300** → **Shared Components** → **Security** → **Authentication Schemes**.

![Shared Components](images/sso-guide/14-shared-components.jpg)

![Authentication Schemes list](images/sso-guide/15-authentication-schemes.jpg)

2. Click **Create**. Choose **Based on a pre-configured scheme from the gallery**, then **Next**.

![Create from the gallery](images/sso-guide/16-create-scheme-gallery.jpg)

3. **Name:** `Microsoft Entra ID`. **Scheme Type:** **Social Sign-In**.

![Name and scheme type](images/sso-guide/17-scheme-name-type.jpg)

4. Fill in **Settings**:

| Field | Value |
|---|---|
| Credential Store | the web credential from B1 (`Entra ID DLA DEV`) |
| Authentication Provider | **OpenID Connect Provider** |
| Discovery URL | the discovery URL from your worksheet |
| Token Authentication Method | leave **- Select -** |
| Scope | `profile email` |
| Authentication URI Parameters | leave empty (see Troubleshooting for `prompt=select_account`) |
| Username | `#preferred_username#` |
| Convert Username To Upper Case | **No** |
| Verify Attributes | **Yes** |

5. Click **Create Authentication Scheme**.

![Authentication scheme settings](images/sso-guide/18-scheme-settings.jpg)

### B3. Make it the current scheme

> [!WARNING]
> Creating the scheme does **not** switch the application to it. The list still shows **Is Current: No**, and the application keeps signing people in the old way until you make it current.

![Scheme created, not current yet](images/sso-guide/19-scheme-created.jpg)

1. Click **Microsoft Entra ID** in the list to open it.
2. Click **Make Current Scheme** (top right, beside **Apply Changes**).

![Make Current Scheme button](images/sso-guide/20-make-current-scheme.jpg)

3. The list now shows **Microsoft Entra ID: Is Current Yes** and **Oracle APEX Accounts: No**.

![Microsoft Entra ID is current](images/sso-guide/21-scheme-current.jpg)

The old **Oracle APEX Accounts** scheme stays in the list as a fallback. To go back, open it and click **Make Current Scheme**.

---

## Part C: Test the sign-in

Open the application (run it from App Builder, or open its address). APEX sends you to Microsoft.

**1. Pick an account.** Choose the **work user**, not the administrator. If it is not listed, click **Use another account** and type it.

![Pick an account](images/sso-guide/22-pick-an-account.jpg)

**2. Sign in** with the work user and the temporary password.

![Sign in with the work account](images/sso-guide/23-sign-in-work-account.jpg)

**3. Update your password.** A new user must set their own password at first sign-in. Keep it in a password manager.

![Update your password](images/sso-guide/24-update-password.jpg)

**4. Permissions requested.** The first time a user signs in to this app registration, Microsoft asks them to allow it to read their basic profile. Click **Accept**. (A company removes this screen for everyone with admin consent; see section 10.)

![Permissions requested](images/sso-guide/25-permissions-requested.jpg)

**5. You are in.** The Home page opens, and the user name at the top right is the work account.

![Signed in on DEV](images/sso-guide/26-signed-in-dev.jpg)

**6. Sign out and sign in again.** This proves the session ends and a new one starts cleanly through Microsoft.

---

## Part D: Another environment (PRD)

Most of the setup is shared. Only three things are made again for each environment.

| Shared by every environment | Made again for each environment |
|---|---|
| The directory, tenant ID and discovery URL | An app registration with **that database's** redirect URI |
| The work users | Its own client secret |
| The authentication scheme (it travels in `f300.sql`) | A web credential in **that workspace**, static ID `entra-id-dla` |

### The order matters

```mermaid
flowchart LR
    A["1. App registration<br/>Document Loading Agent PRD<br/>(PRD redirect URI)"] --> B["2. Client secret<br/>APEX PRD sign-in"]
    B --> C["3. Web credential in PRD_WORKSPACE<br/>Entra ID DLA PRD<br/>static ID entra-id-dla"]
    C --> D["4. Export app 300<br/>commit, push"]
    D --> E["5. Publish release<br/>approve PRD deploy"]
    E --> F["6. Test sign-in<br/>on PRD"]
```

**Steps 1 to 3** repeat A3, A4 and B1 with PRD values:

| | DEV | PRD |
|---|---|---|
| App registration name | Document Loading Agent DEV | Document Loading Agent PRD |
| Redirect URI | DEV database address + `/ords/apex_authentication.callback` | PRD database address + `/ords/apex_authentication.callback` |
| Client secret description | APEX DEV sign-in | APEX PRD sign-in |
| Web credential name | Entra ID DLA DEV | Entra ID DLA PRD |
| Web credential static ID | `entra-id-dla` | `entra-id-dla` |
| Client ID and secret in the credential | DEV's | **PRD's** |

> [!CAUTION]
> Create the PRD web credential **before** the release. If the pipeline imports the application first, PRD has no credential with that static ID, and sign-in on PRD breaks until one is created.

**Step 4: export.** In App Builder on DEV: application **300** → **Export / Import** → **Export**. Save the file over `apex\f300.sql` in the repository, then commit and push. The push runs the check job only. Details: `DLA_CICD_PIPELINE_DEVELOPER_GUIDE.md`.

![Application 300, Export / Import](images/sso-guide/27-export-application.jpg)

> [!TIP]
> Before committing, check the **Changes** list in GitHub Desktop: only `apex/f300.sql` and `CHANGELOG.md` should be ticked. Screenshots and notes are added in their own commit, after anything personal is blurred.

**Step 5: release.** GitHub → **Releases** → **Draft a new release** → tag `v1.1.0` → title and notes → **Publish release**. The run waits for approval: **Review deployments** → tick **PRD** → **Approve and deploy**.

![Release run waiting for approval](images/sso-guide/28-release-waiting-review.jpg)

![Release deployed to PRD](images/sso-guide/29-release-deployed.jpg)

**Step 6: test on PRD.** Open the PRD application. It goes to Microsoft (the address bar shows the **PRD** client ID, proof the PRD credential was picked up). Pick the work user. Home opens on PRD signed in as the work account.

![Signed in on PRD](images/sso-guide/30-signed-in-prd.jpg)

---

## 8. What SSO changes, and what it does not

| Changes | Stays the same |
|---|---|
| **Who checks the password:** Microsoft, not APEX | Authorization schemes, roles and access control in the application |
| **The user name** APEX sees: the Microsoft account, for example `gary.hall@yourdirectory.onmicrosoft.com` | Pages, processes, data and the pipeline |
| **Where users and passwords are managed:** Entra ID (add, disable, reset) | The Oracle APEX Accounts scheme, kept as a fallback |

> [!NOTE]
> If an application keeps its own user or role table keyed on APEX user names, the rows must use the new Microsoft user names, or a post-authentication procedure must map one to the other. SSO replaces only the sign-in; the application still decides what each person may do.

---

## 9. Troubleshooting

| What you see | Why | Fix |
|---|---|---|
| The application signs in as the **administrator** (personal account), not the work user | The browser is already signed in to Microsoft from the Azure portal, and Microsoft reuses that session | Sign out of the Azure portal, reload the application, and choose the work user on **Pick an account**. To always show the picker, put `prompt=select_account` in the scheme's **Authentication URI Parameters** |
| The **Azure portal** asks the work user to set up the Authenticator app ("Let's keep your account secure") | The portal remembered the work user from the app test; Azure requires multifactor sign-in for portal access | Click **Use a different account** and sign in as the administrator. The work user is for the application only |
| **Prompt On Install** will not stay off on the web credential | APEX forces it on when a client ID is filled in (the field's own help says so) | Leave it on. With a credential of the same static ID already in the target workspace, the import uses it |
| Sign-in still shows the APEX login page | The new scheme was created but not made current | Open the scheme and click **Make Current Scheme** (B3) |
| Microsoft error **AADSTS50011**: redirect URI does not match | The redirect URI in the app registration is not exactly this database's address + `/ords/apex_authentication.callback` | App registration → **Authentication** → fix the Web redirect URI. Check that it is not in the Service management reference box |
| Sign-in fails right after a release | The target workspace has no web credential with static ID `entra-id-dla`, or it holds another environment's client ID or secret | Create or correct the credential in that workspace (B1 with that environment's values). No new release is needed |
| Sign-in fails with an invalid client secret error | The secret expired, or a Secret ID was pasted instead of the Value | Create a new secret (A4) and paste its **Value** into the web credential (section 10) |

---

## 10. Keeping it running

**Secret expiry.** Both client secrets were created on 11/29/2026 with the 180-day default, so they expire on **5/28/2027**. Before then, for each environment:

1. Azure portal → the app registration → **Certificates & secrets** → **+ New client secret** → copy the **Value**.
2. APEX → **Workspace Utilities** → **Web Credentials** → open the credential → paste the new Value into **Client Secret or Password** and **Verify** → **Apply Changes**.
3. Sign in once to confirm, then delete the old secret in Azure.

Nothing goes through the pipeline: the secret lives only in the workspace.

**Admin consent (company step).** To stop every new user seeing **Permissions requested**: Azure portal → the app registration → **API permissions** → **Grant admin consent for** the directory → **Yes**.

**Removing a person's access.** Disable or delete their user in Entra ID. Their next sign-in to any application that uses this directory is refused; nothing changes in APEX.

---

## 11. Explaining it in an interview

- "I set up **single sign-on with Microsoft Entra ID** for an Oracle APEX application, using **OpenID Connect** through APEX's **Social Sign-In** authentication scheme."
- "On the Microsoft side: a **single-tenant app registration per environment**, each with its own **redirect URI** and **client secret**, and work users in the directory."
- "On the APEX side: the client ID and secret live in an encrypted **workspace web credential**, and the scheme reads the user from the token's **preferred_username** claim."
- "I gave the web credential the **same static ID in every workspace**, so the exported application finds the right environment's credential on import. That let me deploy SSO to production through my **GitHub Actions CI/CD pipeline** as a normal release, v1.1.0, with an approval gate."
- "SSO replaces only authentication. **Authorization** stays in the application, and the old APEX Accounts scheme is kept as a fallback."
