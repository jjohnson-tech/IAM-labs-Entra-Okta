# Lab 06: Single Sign-On in Entra ID with SAML and OIDC

**Platform:** Microsoft Entra ID | **Concepts:** single sign-on (SSO), SAML 2.0, OpenID Connect (OIDC), JWTs, claims, app assignment | **Status:** Done

## Summary

I connected apps to Entra ID for single sign-on using both main protocols, then **read the actual sign-in messages** to prove what was sent:

| | Part A: SAML | Part B: OIDC |
|---|---|---|
| App | Microsoft Entra SAML Toolkit, then a custom (non-gallery) SAML app | `oidc-test` app registration |
| Message format | Signed XML (SAML assertion) | Signed JSON token (JWT) |
| How I read it | SAML-tracer browser extension | jwt.ms |
| Key result | Ben's assertion carried his UPN and a custom `department = Finance` claim; Dan (not assigned) was blocked with **AADSTS50105** | Decoded Ben's ID token and identified every claim |

**Mid-lab problem:** Microsoft's toolkit test site was **down** ("This web app is stopped"). I used SAML-tracer to prove the failure was on the app side, then rebuilt the test as a **custom IdP-initiated SAML app** so Entra still sent a signed assertion I could inspect.

## Business problem

| Risk | Control |
|---|---|
| Every app has its own password, so users reuse weak ones | One Entra sign-in for all apps, with MFA and Conditional Access applied once |
| Anyone in the tenant can open any connected app | **Assignment required = Yes**, so only assigned groups get in |
| Fake or altered sign-in messages | Every assertion and token is **signed** by Entra and checked by the app |
| Stolen sign-in messages reused later | Short expiry (`NotOnOrAfter`, `exp`) and a one-time `nonce` |
| Apps need user details to set permissions | **Claims** like `department` pass that data in the signed message |

## Key ideas

- **Identity provider (IdP):** Entra. It checks who you are.
- **Service provider (SP):** the app. It trusts Entra instead of checking passwords itself.
- **The signature:** Entra signs with its **private key**. The app checks it with Entra's **certificate** (public key). A changed or fake message fails the check.
- **SP-initiated vs IdP-initiated:** the sign-in starts at the app's login page, or at Entra (the myapps portal).

---

## Part A: SAML SSO

### Step 1: Create the app and limit who can use it

1. **Enterprise apps > New application >** Microsoft Entra SAML Toolkit **> Create**.
2. **Users and groups:** assigned `SG-Lab-Finance`.
3. **Properties:** confirmed **Assignment required? = Yes**. With No, every user in the tenant could sign in and the assignment list would mean nothing.

<img width="1147" height="718" alt="Screenshot 2026-11-28 164222" src="https://github.com/user-attachments/assets/0e4b19b4-5f76-494f-b04d-3cc2a9a7fa5c" />

<img width="1150" height="727" alt="Screenshot 2026-11-28 164325" src="https://github.com/user-attachments/assets/e126cd6e-1016-4fcd-bcb1-b8c08752a19d" />

<img width="877" height="600" alt="Screenshot 2026-11-28 164358" src="https://github.com/user-attachments/assets/db4bc538-2e4f-4a3a-b92f-83df5679c97b" />

### Step 2: Basic SAML configuration

| Field | Value | What it means |
|---|---|---|
| Identifier (Entity ID) | `https://samltoolkit.azurewebsites.net` | The app's unique name. Becomes the **Audience** in the assertion |
| Reply URL (ACS) | `https://samltoolkit.azurewebsites.net/SAML/Consume` | Where Entra **sends** the signed assertion |
| Sign on URL | `https://samltoolkit.azurewebsites.net/` | The app's login page |

<img width="907" height="685" alt="Screenshot 2026-11-28 170528" src="https://github.com/user-attachments/assets/f3472b0b-8f33-4b19-9a95-64abb4a7068c" />

### Step 3: Trust in both directions

- Downloaded the **Certificate (Base64)** and copied the **Login URL**, **Microsoft Entra Identifier** and **Logout URL**.
- Pasted them into the toolkit's SAML configuration. Now the app knows which IdP to trust and has the certificate to check signatures.
- The toolkit generated a **unique Reply URL** (`.../SAML/Consume/23174`), which I copied back into Entra. A mismatched Reply URL causes error **AADSTS50011**.
- Found the signing certificate's **expiration date** and notification emails under **SAML Certificates > Edit**. An expired certificate breaks SSO for every user at once.

<img width="907" height="685" alt="Screenshot 2026-11-28 170528" src="https://github.com/user-attachments/assets/96b3d261-8603-4143-9b6f-955a7cfa6d94" />

<img width="1352" height="628" alt="Screenshot 2026-11-28 170930" src="https://github.com/user-attachments/assets/d49bf005-5504-456d-8fad-9f9c7e55e368" />

<img width="815" height="507" alt="Screenshot 2026-11-28 172452" src="https://github.com/user-attachments/assets/72efef82-e451-48ed-82fc-540106f191fe" />

### Step 4: Custom claim

Added `department` = `user.department` under **Attributes & Claims**. Ben's Department (filled in during Lab 00) is Finance, so his assertion should say `department = Finance`. Clean directory data matters: an empty field gives an empty claim.

<img width="1075" height="870" alt="Screenshot 2026-11-28 172749" src="https://github.com/user-attachments/assets/43abf017-03d5-42a6-92f7-683c4da7e4b1" />

### Step 5: The test app was down

Signing in as Ben ended on a **403 "This web app is stopped"** page on `samltoolkit.azurewebsites.net`. The address bar showed the error came from the **app**, not Entra, so it wasn't a configuration problem.

SAML-tracer showed **no SAML response** either. The gallery app requires a Sign on URL, so clicking the tile sent Ben **to the app first** (SP-initiated). The app was down, so it never asked Entra for an assertion.

<img width="1410" height="787" alt="Screenshot 2026-11-28 173846" src="https://github.com/user-attachments/assets/0f0ec0ff-1b06-4a03-a3e2-692ddd50e0cd" />

### Step 6: Workaround with a custom IdP-initiated app

Created **SAML-Test-Custom** (non-gallery), which allows a blank Sign on URL. Clicking the tile now makes Entra build the assertion and send it straight to the Reply URL (**IdP-initiated**).

| Field | Value |
|---|---|
| Identifier | `urn:jjlab:saml-test` (must be unique in the tenant) |
| Reply URL | The toolkit Reply URL from Step 3 |
| Sign on URL | **Blank** |
| Assigned | `SG-Lab-Finance`, Assignment required = Yes |
| Claim | `department` = `user.department` |

<img width="860" height="517" alt="Screenshot 2026-11-28 175247" src="https://github.com/user-attachments/assets/45c2882d-c321-4360-9e8c-cd12885becda" />

<img width="860" height="517" alt="Screenshot 2026-11-28 175247" src="https://github.com/user-attachments/assets/5a1498ec-7d8e-48da-9d19-da9efefcd2bd" />

### Step 7: Reading the SAML assertion

With SAML-tracer recording, Ben signed in to myapps and clicked the tile. The tracer captured the **SAML request** to Entra and the **SAML response** POSTed to `/SAML/Consume/23174`. The app still returned 403, but the assertion had already been delivered through Ben's browser.

<img width="1402" height="377" alt="Screenshot 2026-11-28 175544" src="https://github.com/user-attachments/assets/6c02b770-5048-444c-baa6-656cb1f319ce" />

| Element | Value | What it proves |
|---|---|---|
| `Issuer` | `https://sts.windows.net/<tenant ID>/` | **Who wrote it:** my tenant |
| `Audience` | `urn:jjlab:saml-test` | **Who it's for:** only this app should accept it |
| `NameID` | Ben's UPN | **Who it's about** |
| `department` | Finance | The custom claim works |
| `NotBefore` / `NotOnOrAfter` | A few-minute window | A stolen assertion is useless within minutes (stops replay) |
| `Signature` | Signed by Entra | It wasn't faked or changed |

<img width="552" height="31" alt="Screenshot 2026-11-28 180229" src="https://github.com/user-attachments/assets/34caaa8a-956e-4c9e-9ba0-7463c56fc1ae" />

<img width="341" height="66" alt="Screenshot 2026-11-28 180301" src="https://github.com/user-attachments/assets/922ca574-3f06-4d22-89f6-5c2db2908000" />

<img width="741" height="23" alt="Screenshot 2026-11-28 180350" src="https://github.com/user-attachments/assets/2736f210-a0f6-404c-9d4f-f0213fb7fe90" />

<img width="303" height="36" alt="Screenshot 2026-11-28 180405" src="https://github.com/user-attachments/assets/fc802b08-91e8-4ac6-8865-6cbeaa7a9ca0" />


<img width="1438" height="287" alt="Screenshot 2026-11-28 180454" src="https://github.com/user-attachments/assets/61e9a038-11f7-4e61-a7fc-421e509f2e89" />

### Step 8: Unassigned user blocked

Dan (HR, not in `SG-Lab-Finance`) opened the app's **User access URL**. The app tile doesn't appear for him in myapps, so the direct link was the real test. Entra stopped him with **AADSTS50105** (user not assigned) **before any assertion was created**. The app never heard about him.

<img width="1292" height="818" alt="Screenshot 2026-11-28 183851" src="https://github.com/user-attachments/assets/ab7dbad5-2348-4ead-928c-948df834d8ad" />

---

## Part B: OIDC with jwt.ms

1. **App registrations > New registration:** `oidc-test`, single tenant, Redirect URI (Web) `https://jwt.ms`.
2. **Authentication:** ticked **ID tokens** (implicit flow, for testing only).
3. Built an authorize URL with `response_type=id_token`, `scope=openid profile email` and `nonce=12345`, then signed in as Ben.
4. jwt.ms decoded the token.
5. **Unticked ID tokens** afterward. Real apps use the authorization code flow, not the implicit flow.

<img width="1143" height="467" alt="Screenshot 2026-11-28 184125" src="https://github.com/user-attachments/assets/0ee85c9c-d15f-42db-a841-a5f01aabf82f" />

<img width="1187" height="642" alt="Screenshot 2026-11-28 184233" src="https://github.com/user-attachments/assets/79d273ad-a04a-4a9b-b431-dbdc2c222d3f" />

### Reading the JWT

A JWT has three parts: **header . payload . signature**.

| Claim | Value | Meaning |
|---|---|---|
| `alg` / `kid` (header) | RS256 / key ID | Signed with Entra's private key; `kid` says which key to check with |
| `iss` | `login.microsoftonline.com/<tenant ID>/v2.0` | Who issued it |
| `aud` | oidc-test's client ID | Who it's for |
| `name` / `preferred_username` | Ben Cruz / Ben's UPN | Who the user is |
| `oid` | Ben's object ID | Unique ID that **never changes**, even if the UPN does |
| `tid` | Tenant ID | Which tenant |
| `nonce` | 12345 | Matches my request, so it answers *this* sign-in |
| `iat` / `nbf` / `exp` | Unix timestamps | Token lifetime was **65 minutes** (`exp − iat` = 3900 seconds) |

<img width="1238" height="691" alt="Screenshot 2026-11-28 184732" src="https://github.com/user-attachments/assets/f9faecf6-a43e-4697-8409-b6bbfcbed5e5" />

<img width="1337" height="696" alt="Screenshot 2026-11-28 195315" src="https://github.com/user-attachments/assets/fd19c9d0-c471-4fed-89f5-95f37a9c98fe" />

<img width="1182" height="717" alt="Screenshot 2026-11-28 195506" src="https://github.com/user-attachments/assets/f842de30-01e0-4506-8324-9b77b5f9f700" />


<img width="1151" height="716" alt="Screenshot 2026-11-28 185140" src="https://github.com/user-attachments/assets/46b2c0b5-64b6-40db-83b8-00065aa0e016" />

### SAML vs OIDC, side by side

| | SAML | OIDC |
|---|---|---|
| Format | XML assertion | JSON token (JWT) |
| Set up in Entra | Enterprise apps | App registrations |
| Where Entra sends it | Reply URL (ACS) | Redirect URI |
| Who it's for | `Audience` | `aud` |
| Who issued it | `Issuer` | `iss` |
| Who it's about | `NameID` | `oid` / `sub` / `preferred_username` |
| Expiry | `NotOnOrAfter` | `exp` |
| Custom claims | Attributes & Claims | Token configuration (optional claims) |

### Same ideas in Okta (from my Okta lab)

| Entra term | Okta term |
|---|---|
| Identifier (Entity ID) | Audience URI (SP Entity ID) |
| Reply URL (ACS) | Single sign-on URL |
| Attributes & Claims | Attribute Statements |
| Users and groups assignment | Assignments tab |

---

## Problems I hit

| # | Symptom | Root cause | Fix | Lesson |
|---|---|---|---|---|
| 1 | Entra wouldn't save the SAML setup | The guide left out the **Identifier**, which Entra requires | Added the Identifier | The Identifier becomes the Audience. It's required |
| 2 | 403 "This web app is stopped" after signing in | Microsoft's toolkit test site was down | Proved it was app-side (address bar and tracer), then built a workaround | Find **which side** failed before changing settings |
| 3 | SAML-tracer showed no SAML response | The gallery app forces a Sign on URL, so the tile went to the down app first (SP-initiated) and Entra was never asked | Built a custom app with a blank Sign on URL (IdP-initiated) | Know the difference between SP- and IdP-initiated flows |
| 4 | Couldn't leave the Sign on URL blank in the toolkit app | Some gallery templates require it | Used a non-gallery app | Custom apps are more flexible, and many real apps aren't in the gallery |
| 5 | The custom app needed a different Identifier | Identifiers must be unique in a tenant | Used `urn:jjlab:saml-test` | Each app needs its own Entity ID |
| 6 | SAML-tracer wasn't recording | It wasn't installed, and extensions are off in private windows by default | Installed it and allowed it in private windows | Check your tools before testing |
| 7 | Dan's "blocked" test reached the app | A private window reused another user's session, so it wasn't Dan | Closed all private windows and retested as Dan | Private windows share one session; verify the signed-in user before every test |
| 8 | No `email` claim in the JWT | Test users have no mailbox (no M365 license) | None needed | A claim is only as good as the directory data behind it |
| 9 | No `department` claim in the JWT | SAML claims and OIDC token claims are configured separately | Would add it under Token configuration > optional claims | Each protocol has its own claim settings |
| 10 | The guide named `SG-Dept-Finance` | The lab's Finance group is `SG-Lab-Finance` | Assigned `SG-Lab-Finance` | Double-check group names (same lesson as Lab 04) |

---

## What I'd do differently in production

- Put the **signing certificate's expiration** on a team calendar, with notification emails sent to a shared mailbox, not one person.
- Use the **object ID** as the Name ID for apps that support it, so a UPN change doesn't create a duplicate account.
- Use the **authorization code flow with PKCE** for OIDC apps. The implicit flow was for testing only.
- Assign apps to **groups**, never individual users, so access follows group membership through joiner, mover and leaver changes.
- Remove or disable test apps (the toolkit app and `SAML-Test-Custom`) when testing is done.

## Security takeaways

- **SSO moves trust to one place.** MFA and Conditional Access apply once, at Entra, for every connected app.
- **Assignment required = Yes** is what makes app access an authorization decision instead of "everyone gets in."
- **Signatures, audience and expiry** stop forged, misdirected and replayed sign-in messages.
- **SAML-tracer and jwt.ms turn SSO problems into evidence.** You can see exactly what was sent instead of guessing.
