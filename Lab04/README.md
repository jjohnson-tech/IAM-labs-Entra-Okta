# Lab 04: Conditional Access, Device Compliance and Risk-Based Policies

**Platform:** Microsoft Entra ID P2 + Microsoft Intune | **Concepts:** authorization, Zero Trust, Conditional Access, device compliance, ID Protection | **Status:** Done

## Summary

I replaced Microsoft's one-size **security defaults** with a **Conditional Access (CA) baseline** of seven policies:

| Policy | Users | Condition | Control |
|---|---|---|---|
| **CA001-AllUsers-RequireMFA** | All users | Any sign-in | Require MFA |
| **CA002-AllUsers-BlockLegacyAuth** | All users | Exchange ActiveSync + other legacy clients | **Block** |
| **CA003-Admins-PhishResistantMFA** | Global, User, Helpdesk and Password Admins | Any sign-in | Authentication strength: **phishing-resistant MFA** (passkey) |
| **CA004-Finance-CompliantDevice** | `SG-Lab-Finance` | Office 365 on Windows | Require an **Intune-compliant device** |
| **CA005-Block-OutsideUS** | All users | Any location except `US-Only` | **Block** |
| **CA006-SignInRisk-RequireMFA** | All users | Sign-in risk Medium/High | Require MFA, sign-in frequency **every time** |
| **CA007-UserRisk-SecurePasswordChange** | All users | User risk High | Require MFA **and** password change, sign-in frequency **every time** |

Every policy **excludes the break-glass accounts**, was built in **Report-only**, and was checked with **What If** and real sign-in logs **before** going live. The rollout caught a policy that would have blocked every user in the tenant, with zero impact on users.

## Business problem

| Risk | Control |
|---|---|
| MFA only "when Microsoft decides" (15 password-only sign-ins found in Lab 03) | CA001 requires MFA on every sign-in |
| Stolen passwords used through old protocols that can't do MFA | CA002 blocks legacy auth outright |
| Phished admins (adversary-in-the-middle, MFA fatigue) | CA003 requires passkeys for every admin role |
| Company data on unmanaged personal PCs | CA004 requires an Intune-compliant device for Finance |
| Sign-ins from countries the company doesn't operate in | CA005 blocks non-US locations |
| Suspicious sign-ins and compromised accounts | CA006/CA007 respond to ID Protection risk signals |

## Golden rules I followed

1. **Exclude `SG-BreakGlass-Exclude` from every policy.**
2. **Report-only first.** Check What If and the report-only logs, then switch to **On**, one policy at a time.
3. **Naming standard:** `CA###-Scope-Control`.
4. **Keep a break-glass session open** in a separate window while switching policies on.
5. **No gap in protection:** security defaults were switched off only at go-live, immediately followed by CA001 and CA002.

---

## Part A: Preparation

1. **Tested a break-glass account** (sign-in with password + passkey). An untested emergency account is useless.
2. **Found three older report-only policies** that overlapped the new baseline. They did exclude break-glass, but I set them to **Off** and renamed them with an `OLD-` prefix to keep the logs clean. **Disable first, delete later.**
3. Created the **`US-Only`** country named location (determined by IP address).

<img width="1140" height="582" alt="Screenshot 2026-11-26 142512" src="https://github.com/user-attachments/assets/deec0393-1167-44e7-b9da-766e60b87d35" />

<img width="1131" height="740" alt="Screenshot 2026-11-26 142743" src="https://github.com/user-attachments/assets/f7b1ff3e-0ffb-4b97-af98-3580e544b3de" />

<img width="1113" height="768" alt="Screenshot 2026-11-26 143353" src="https://github.com/user-attachments/assets/b312b5fa-a49e-40cf-9c5f-a53c70f6982c" />

<img width="707" height="555" alt="Screenshot 2026-11-28 092646" src="https://github.com/user-attachments/assets/def43ea7-4cd7-4fe8-9cd1-67bd3562d4aa" />


## Part B: Building the baseline (all Report-only)

### CA001 and CA002: MFA for everyone, legacy auth blocked

<img width="1182" height="585" alt="Screenshot 2026-11-26 145712" src="https://github.com/user-attachments/assets/394279b4-d9ca-4b2a-911c-7dd6826706a2" />

<img width="1157" height="601" alt="Screenshot 2026-11-26 150225" src="https://github.com/user-attachments/assets/875bfc3b-c95e-40a5-a419-7be4da54ae8f" />

**Why CA002 if CA001 already requires MFA?** Legacy protocols (POP, IMAP, ActiveSync, older Outlook) can't show an MFA prompt. MFA policies tend to collect exceptions over time, and any exception would let a stolen password through these protocols. CA002 blocks them with no exceptions, and stops password-spray attacks that target legacy endpoints.

### CA003: Phishing-resistant MFA for admins

A phone push can be relayed by an **adversary-in-the-middle** page (number matching doesn't help, because the fake page shows the real number), and attackers can spam pushes until a tired user approves (**MFA fatigue**). A **passkey** checks the website's real address, so it never answers a fake page. One phished user exposes a mailbox; **one phished Global Admin exposes the whole tenant**.

I added **Password Administrator** to the guide's role list. Every admin role should be covered, including scoped ones.

**Lockout prevention:** before CA003 could go live, every admin needed a passkey. Authentication method policies can only target **groups**, so I created `SG-Lab-Admins` (assigned) for the Global Admin accounts and added it to the passkey policy alongside `SG-Lab-IT`.

<img width="1123" height="688" alt="Screenshot 2026-11-26 151627" src="https://github.com/user-attachments/assets/000655e0-4090-4bd1-a928-00bd9522e0c3" />

<img width="1182" height="626" alt="Screenshot 2026-11-26 152302" src="https://github.com/user-attachments/assets/458838aa-f2ac-4a18-a0bd-2d044b2737cc" />

### CA005: Block outside the US

Logic: **Include** any location, **Exclude** `US-Only`. That reads "block everywhere except the US."

<img width="1167" height="622" alt="Screenshot 2026-11-27 150748" src="https://github.com/user-attachments/assets/59ffcf58-f5f6-481e-a7d9-a22a50272203" />

---

## Part C: Device compliance with Intune (CA004)

CA can only check "is this device compliant?" if **Intune** has evaluated the device. Entra ID P2 covers Conditional Access but not device management, so I started an **Intune Plan 1 trial**.

### Intune setup

| Setting | Value | Why |
|---|---|---|
| Intune license | Ben and Cara | Users must be licensed to enroll |
| MDM user scope | `SG-Lab-Finance` | Only Finance devices enroll automatically |
| Devices with no compliance policy | **Not compliant** | Secure default: a device with no rules must not pass |
| Compliance policy `WIN-Compliance-Lab` | Firewall required, assigned to `SG-Lab-Finance` | One clear rule, easy to break on purpose for testing |

<img width="1138" height="722" alt="Screenshot 2026-11-28 093412" src="https://github.com/user-attachments/assets/997c678b-37b7-4dc2-b9dd-f9a91c1f13f3" />

<img width="1182" height="605" alt="Screenshot 2026-11-26 160417" src="https://github.com/user-attachments/assets/ae1bbb88-e578-414b-9ea1-1dae8cd928bd" />

<img width="1135" height="658" alt="Screenshot 2026-11-26 160908" src="https://github.com/user-attachments/assets/f6e65594-2031-44fa-b3ba-be26ce5b7d84" />

### Enrolling a device

1. Built a **Windows 11 Pro** VM in VMware Workstation, with a virtual TPM (VMware requires encryption of the TPM files) and **NAT** networking, so it could reach Microsoft's cloud.
2. Took a snapshot (`clean-pre-oobe`) at the first setup screen.
3. Chose **Set up for work or school** and signed in as Ben. The device **joined Entra and enrolled in Intune during setup**, the same experience as a new company laptop.
4. Windows prompted Ben to create a **Windows Hello for Business** PIN. The PIN unlocks a key stored in the TPM and never leaves the device, and it counts as phishing-resistant MFA.

<img width="1166" height="450" alt="Screenshot 2026-11-26 191903" src="https://github.com/user-attachments/assets/cced3976-3304-402b-9780-a752478db068" />

<img width="1180" height="533" alt="Screenshot 2026-11-26 193018" src="https://github.com/user-attachments/assets/dc7e63de-6b8f-4f5b-b956-24164ee66816" />

<img width="1200" height="717" alt="Screenshot 2026-11-27 131750" src="https://github.com/user-attachments/assets/ec1d680a-4168-4804-8170-440fe228ecda" />

### CA004 result

<img width="1168" height="680" alt="Screenshot 2026-11-27 132305" src="https://github.com/user-attachments/assets/c7103fce-ce25-4487-8e57-40d9ccb5bc4c" />

<img width="990" height="557" alt="Screenshot 2026-11-27 143353" src="https://github.com/user-attachments/assets/1516eec4-d0ae-4ae1-81b1-bc811708c45e" />

| Same user, same app | Device | Device info in log | CA004 |
|---|---|---|---|
| Ben on the host PC (private window) | Unmanaged | No device ID, Compliant: No | ❌ **Blocked** |
| Ben on the VM | Entra joined, Intune compliant | Device ID, Compliant: Yes, Managed: Yes | ✅ **Signed in silently**, no prompt |

<img width="840" height="647" alt="Screenshot 2026-11-27 144317" src="https://github.com/user-attachments/assets/fbba7f8d-d096-4a8f-bc4c-48fbe1e4e028" />

<img width="832" height="577" alt="Screenshot 2026-11-27 144246" src="https://github.com/user-attachments/assets/978e4d2f-b8c1-49d3-86b1-d25bddf8bce3" />

<img width="847" height="652" alt="Screenshot 2026-11-27 144253" src="https://github.com/user-attachments/assets/0c7feef7-356e-414f-b85d-8ac5f95f1575" />

On the VM, Ben was signed in with **no prompt at all**: Windows Hello satisfied MFA, the device's Primary Refresh Token (PRT) proved which device he was on, and the device was compliant. **Strict security can be easier for users on healthy, managed devices.** The friction only lands on risky situations.

**Key idea:** CA trusts a device only if the device can **prove who it is during sign-in** (PRT + a browser that passes it along). An InPrivate window or an unsigned browser profile breaks that chain.

---

## Part D: What If testing

What If simulates **one** sign-in to **one** app, so I used **Office 365 Exchange Online** for every test. Policies that target All resources apply to any app.

| # | User | App | Client app | Location | Expected | Result |
|---|---|---|---|---|---|---|
| 1 | Ben | Exchange Online | Browser | US, Windows | CA001 + CA004 | ✅ |
| 2 | Ben | Exchange Online | Browser | **Brazil** | CA001 + CA004 + **CA005 Block** | ✅ |
| 3 | Ava (Helpdesk Admin) | Exchange Online | Browser | US | CA001 + **CA003** | ✅ |
| 4 | Finn | Exchange Online | **Exchange ActiveSync** | US | CA001 + **CA002 Block** | ✅ |
| 5 | bg-admin1 | Exchange Online | Browser | **Brazil** | **Nothing applies** ("User excluded") | ✅ |

When several policies apply, **all** must be satisfied, and **Block wins**.

| Test | Inputs | Results |
|---|---|---|
| 1 | <img width="930" height="726" alt="Screenshot 2026-11-27 151540" src="https://github.com/user-attachments/assets/73c775c2-67e0-4fcf-99ed-752ae7e04a27" />|<img width="1110" height="631" alt="Screenshot 2026-11-27 151547" src="https://github.com/user-attachments/assets/4f05e634-4459-46b3-bba1-966c45891578" />|
| 2 | <img width="1002" height="638" alt="Screenshot 2026-11-27 151918" src="https://github.com/user-attachments/assets/2b600016-0f07-43cb-95a1-7b54e25d6090" /> | <img width="1160" height="492" alt="Screenshot 2026-11-27 151924" src="https://github.com/user-attachments/assets/ba13f904-ff56-400b-91d9-06877aa98bc2" /> |
| 3 | <img width="1053" height="738" alt="Screenshot 2026-11-27 155325" src="https://github.com/user-attachments/assets/0e9e8ac5-fc6c-405c-8e31-bc67ff822677" /> | <img width="1160" height="627" alt="Screenshot 2026-11-27 155333" src="https://github.com/user-attachments/assets/02d9b19f-994f-410f-b33d-a843cfa42b39" /> |
| 4 | <img width="1035" height="651" alt="Screenshot 2026-11-27 160020" src="https://github.com/user-attachments/assets/c30122ee-c5ef-4649-a182-729ba9f09e66" /> | <img width="1201" height="702" alt="Screenshot 2026-11-27 160027" src="https://github.com/user-attachments/assets/a093a711-f299-4b10-a124-b4158e3041dc" /> |
| 5 | <img width="1077" height="692" alt="Screenshot 2026-11-27 160245" src="https://github.com/user-attachments/assets/0cf2a277-4430-43cf-aa0f-29e9dfd72e0b" /> | <img width="1138" height="737" alt="Screenshot 2026-11-27 160309" src="https://github.com/user-attachments/assets/22ecd0a4-0fd5-441c-8914-a03fa926cb6f" /> |

---

## Part E: Go-live

1. Kept a **bg-admin1** session open as a safety net.
2. **Disabled security defaults**, then immediately switched **CA001** and **CA002** to **On**. Verified labadmin and Ben could sign in with MFA.
3. **CA003 On:** confirmed admins were required to use a passkey.
4. **CA005 On:** confirmed US sign-ins showed CA005 "Not applied."
5. **CA004 On:** confirmed the unmanaged host was blocked and the compliant VM was allowed.

<img width="448" height="867" alt="Screenshot 2026-11-27 160658" src="https://github.com/user-attachments/assets/57895beb-f42b-4d81-9570-03404ab088da" />

<img width="768" height="831" alt="Screenshot 2026-11-27 162649" src="https://github.com/user-attachments/assets/71d2fa47-4433-4d66-acb6-b758e1f9ebd3" />

<img width="777" height="815" alt="Screenshot 2026-11-27 163930" src="https://github.com/user-attachments/assets/1c8c52ad-1019-4cd5-9132-cf8bee8ab367" />

<img width="1217" height="715" alt="Screenshot 2026-11-27 195517" src="https://github.com/user-attachments/assets/f9f4dc0f-4b91-4c94-910a-5c304200c8fb" />

<img width="1022" height="691" alt="Screenshot 2026-11-27 195757" src="https://github.com/user-attachments/assets/88a2b8a1-cc3d-432a-b119-e3cdf091dfe2" />


---

## Part F: Risk-based policies with ID Protection (P2)

| | Sign-in risk (CA006) | User risk (CA007) |
|---|---|---|
| Question | Is **this sign-in** suspicious? | Is **this account** probably compromised? |
| Example | Tor / anonymous IP | Leaked password, confirmed compromise |
| Response | **MFA now** | **MFA + password change** |
| Session | Sign-in frequency every time (no reusing old sessions) | Sign-in frequency every time |

**Why the different responses:** a Tor sign-in is unusual, but many real users use privacy tools. MFA lets the real user pass in seconds while an attacker with only a password fails. If the **account** is compromised, the attacker **knows the password**, and MFA alone leaves them free to keep trying (for example, push spam). Changing the password makes the stolen one useless.

<img width="1043" height="755" alt="Screenshot 2026-11-27 201502" src="https://github.com/user-attachments/assets/a621a271-4ac2-4a7c-9367-5df893678ffc" />

<img width="1067" height="730" alt="Screenshot 2026-11-27 202037" src="https://github.com/user-attachments/assets/f122f750-e52e-493d-a6fe-9f6372b40a67" />

<img width="1116" height="707" alt="Screenshot 2026-11-27 202603" src="https://github.com/user-attachments/assets/2a6d6850-888f-40c0-9101-a624d127d040" />

<img width="1182" height="663" alt="Screenshot 2026-11-27 202608" src="https://github.com/user-attachments/assets/0dfcfef1-1024-4541-b14e-7b950a12b198" />

<img width="1117" height="676" alt="Screenshot 2026-11-27 202641" src="https://github.com/user-attachments/assets/e72906c8-6a0d-4f43-ad13-7373012675d5" />

### Test 1: Sign-in risk (Tor)

1. Temporarily set CA005 to **Report-only** (a documented change window). Most Tor exit nodes are outside the US, and CA005 would have blocked the sign-in before CA006 could challenge it.
2. Signed in as Finn through **Tor Browser**. ID Protection flagged an **Anonymous IP address** detection, and CA006 required MFA even though Finn had just completed MFA (sign-in frequency: every time).
3. Finn passed MFA, so the sign-in risk was **automatically remediated**.
4. Set CA005 back to **On**.

<img width="1345" height="751" alt="Screenshot 2026-11-27 204057" src="https://github.com/user-attachments/assets/342ade67-7ceb-431f-87ea-81f51969e88f" />

<img width="772" height="508" alt="Screenshot 2026-11-27 210125" src="https://github.com/user-attachments/assets/1746d97f-5c7a-4363-8dfe-579cb6336396" />

### Test 2: User risk (confirmed compromise)

1. Confirmed Finn as compromised [via the portal / via Graph PowerShell `Confirm-MgRiskyUserCompromised`], which raised his **user risk to High**.
2. With CA007 On, Finn signed in. CA007 showed **Failure** on that sign-in: it **interrupted** him and required MFA plus a **password change**.
3. After the change, Finn's risk state became **Remediated**, and his next sign-in showed CA007 "Not applied." **Once the risk is fixed, the policy steps aside.**

<img width="937" height="710" alt="Screenshot 2026-11-27 211413" src="https://github.com/user-attachments/assets/dcbcfa7e-de47-4550-97c1-6cecf1aa2aa7" />

<img width="1033" height="691" alt="Screenshot 2026-11-27 214914" src="https://github.com/user-attachments/assets/785ccc32-c75e-4cc0-90a5-d940818d0c8e" />

<img width="740" height="775" alt="Screenshot 2026-11-27 223655" src="https://github.com/user-attachments/assets/c6ef44e5-0bfb-4923-af0e-6c2f63ff82e0" />

### Final state

<img width="1153" height="787" alt="Screenshot 2026-11-27 224423" src="https://github.com/user-attachments/assets/4479ee7f-db21-433f-a88e-9c67aaf4d26c" />

---

## Problems I hit

| # | Symptom | Root cause | Fix | Lesson |
|---|---|---|---|---|
| 1 | Three existing report-only policies overlapped the new baseline | Earlier experiments left in the tenant | Turned them Off and renamed them `OLD-` (they did exclude break-glass) | Disable first, delete later; keep logs clean |
| 2 | Couldn't target individual admins in the passkey policy | Authentication method policies target groups only | Created `SG-Lab-Admins` | Assign to groups, not individuals |
| 3 | CA004 couldn't work with P2 alone | Device compliance needs Intune, a separate product | Started an Intune Plan 1 trial and licensed Finance users | Know which license powers which control |
| 4 | VMware never showed the TPM encryption step | The wizard only shows it when the guest OS is set to Windows 11 x64 | Selected Windows 11 x64 (TPM-only encryption) | — |
| 5 | Windows setup error: "can't connect to the URL for your organization's MDM terms of use" (`invalid_client`) | Common causes are a missing or new license, or wrong MDM URLs | Checked the Intune license, MDM URLs and scope, then retried | Read the error as a licensing/config problem, not a network one |
| 6 | New device showed "Not compliant": "Has a compliance policy assigned" failed | The policy hadn't reached the device yet on a brand-new Intune tenant; no policy = non-compliant by design | Confirmed the assignment, synced, waited; compliant the next day | Intune delivery runs on its own schedule; plan for it in rollouts |
| 7 | Couldn't install VMware Tools; Global Admin credentials rejected | No Entra roles or joining user were added to local Administrators at join time | Skipped the install; documented the gap | Plan device admin access (Device Local Admin role, LAPS) before rollout |
| 8 | Outlook and Office apps missing for test users | Test users have no Microsoft 365 app licenses | Used the office.com portal (OfficeHome, part of the Office 365 app group) | — |
| 9 | CA004 showed "Not applicable," with the user "Not matched" | The policy included the Project 1 Finance group instead of `SG-Lab-Finance` | Fixed the include group | Similar group names are a real risk; use a strict naming prefix |
| 10 | Compliant VM still failed CA004; Device ID blank in the log | The browser session didn't pass the device identity | Signed the Edge work profile in, enabled single sign-on, used a normal window, and checked the PRT with `dsregcmd /status` | CA can only trust a device that proves itself during sign-in |
| 11 | What If and report-only logs showed CA005 blocking a US user on a US IPv4 address | The location include/exclude wasn't set, so the policy blocked every location | Set Include = Any, Exclude = `US-Only` | **This is why report-only exists.** Going straight to On would have blocked every user in the tenant |
| 12 | What If required one app, a client app and an IP address | What If simulates a single real sign-in | Used Exchange Online, Browser and the real public IP | — |
| 13 | Finn's risky sign-in "disappeared" from ID Protection | Passing MFA remediated it; default filters only show "At risk" | Used Risk detections and widened the risk-state filters | Know the default filters on security reports |
| 14 | CA005 was missing from a later sign-in's Conditional access tab | It had been left in Report-only after the Tor test | Switched it back to On | Close every change window; the logs show what's actually enforced |

---

## Known limitations of the country block (CA005)

- **Real employees:** blocks legitimate travel, and IP geolocation can be wrong (for example, mobile carriers or ISPs routing through other regions). Companies handle travel with a documented exception process.
- **Attackers:** a VPN or cloud server with a **US** IP address gets around it. That's why CA005 is one layer among several, not a control on its own. MFA, passkeys, device compliance and risk detection still apply.

## Security takeaways

- **Report-only + What If + real logs** caught a policy that would have blocked the whole tenant, before any user was affected.
- **Break-glass accounts** skip every policy, so they're protected by phishing-resistant credentials, kept unused and monitored instead.
- **Block legacy auth explicitly.** Don't rely on MFA policies that collect exceptions.
- **Admins need phishing-resistant MFA.** A push can be relayed; a passkey can't.
- **Device compliance turns the device into a security signal.** The same user, on the same app, gets different access depending on device health.
- **Risk-based policies** respond in proportion: MFA for a suspicious sign-in, a password change for a compromised account.
