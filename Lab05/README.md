# Lab 05: Privileged Identity Management (Just-in-Time Admin) and Admin Access Reviews

**Platform:** Microsoft Entra ID P2 | **Concepts:** least privilege, just-in-time (JIT) access, privileged access management (PAM), separation of duties, access reviews, auditing | **Status:** Done

## Summary

In Lab 02, Eve Park was given **User Administrator** as a **permanent, active** role. That's standing admin access: the power is always on, so a stolen account gets it too.

In this lab I moved that role into **Privileged Identity Management (PIM)**:

| | Before (Lab 02) | After (Lab 05) |
|---|---|---|
| Eve's assignment | **Active, permanent** | **Eligible**, expires in 3 months |
| Admin power | Always on | Off until Eve requests it |
| To turn it on | Nothing | MFA + reason + ticket number + **Cara's approval** |
| How long it lasts | Forever | **2 hours max**, or until Eve deactivates |
| Who's told | No one | Admins emailed on every activation |
| Ongoing check | None | **Access review** by a second person |

I then ran a full test: Eve requested the role, Cara approved it, Eve reset a user's password, Eve deactivated the role, and Eve was **denied** on the next try. Finally, Cara ran an **access review** that removed Eve's eligibility completely. Every step is in the Entra audit logs.

## Business problem

| Risk | Control |
|---|---|
| Stolen admin account has full power immediately | Role is **eligible**, not active. Nothing to use until it's requested |
| Attacker activates the role with a stolen session | Activation needs MFA, a reason, a ticket number and a **second person's approval** |
| Admin access left on after the task is done | **2-hour limit**, plus admins deactivate when finished |
| Admin rights that nobody remembers granting | Eligibility **expires after 3 months**, and **access reviews** recheck who still needs it |
| No proof of who did what | Every request, approval, activation and removal is in the **audit log** |

## Key ideas

- **Eligible vs active:** eligible means you *can ask* for the role. Active means you *have* it right now.
- **Separation of duties:** the person who asks can't be the person who approves. Eve asks, Cara approves.
- **Least privilege over time:** not just "the smallest role," but "the smallest role, for the shortest time."

---

## Part A: PIM role settings for User Administrator

**Path:** ID Governance > Privileged Identity Management > Microsoft Entra roles > Settings > User Administrator > Edit

### Activation (what Eve must do to turn the role on)

| Setting | Value | Why |
|---|---|---|
| Activation maximum duration | **2 hours** | Enough time for a task, short enough to limit damage |
| On activation, require | **Azure MFA** | Proves the person activating is the real user |
| Require justification | **On** | Every activation has a written reason |
| Require ticket information | **On** | Ties admin access to a real ticket, like ConnectWise ticket numbers at work |
| Require approval | **On**, approver: **Cara Diaz** | Separation of duties |

<img width="1152" height="727" alt="Screenshot 2026-11-28 102935" src="https://github.com/user-attachments/assets/18805cb0-bdd0-4117-bd61-549c62f3485b" />

### Assignment (how long eligibility lasts)

| Setting | Value | Why |
|---|---|---|
| Allow permanent eligible assignment | **Off** | Forces a recheck instead of "forever" |
| Expire eligible assignments after | **3 months** | Someone must renew it on purpose |
| Allow permanent active assignment | **Off** | No standing User Admin for anyone |
| Expire active assignments after | **15 days** | If someone is ever assigned active directly, it doesn't last |
| Require MFA on active assignment | **On** | The admin granting access must prove who they are |
| Require justification on active assignment | **On** | The admin granting access must say why |

<img width="975" height="791" alt="Screenshot 2026-11-28 102957" src="https://github.com/user-attachments/assets/428d062c-2459-40d1-9728-1a42ccd993b2" />

### Notification

Added my admin account as an extra recipient on **"Send notifications when eligible members activate this role."** An activation nobody expected, like one at 3 AM, stands out right away.

<img width="1207" height="818" alt="Screenshot 2026-11-28 103150" src="https://github.com/user-attachments/assets/7ae32e03-47e9-4cca-8290-7157d736d768" />

**Note:** these settings don't change *what* User Administrator can do. Microsoft sets that. PIM settings control *how someone gets the role and uses it*.

---

## Part B: Moving Eve from active to eligible

1. Found Eve's **permanent, active** User Administrator assignment from Lab 02. Scope: the whole directory.
2. **Removed it first**, then added the eligible assignment. Doing it in that order means Eve never had more access than she should.
3. Added Eve as **Eligible** for User Administrator, directory scope, ending in 3 months.

<img width="1167" height="61" alt="Screenshot 2026-11-28 103313" src="https://github.com/user-attachments/assets/a5e04517-0dbd-41ab-af45-be4b8d93a5a8" />

<img width="1143" height="697" alt="Screenshot 2026-11-28 103512" src="https://github.com/user-attachments/assets/43df7ecb-111b-45f0-acf1-f9f80a820659" />

<img width="445" height="878" alt="Screenshot 2026-11-28 103709" src="https://github.com/user-attachments/assets/c74fadf2-4887-400b-9ef6-f309f6b19ac6" />

<img width="1182" height="338" alt="Screenshot 2026-11-28 103747" src="https://github.com/user-attachments/assets/f95f64b5-059f-4d32-91b5-a367974f286b" />

**Proof the settings work:** the **"Permanently eligible"** option didn't appear when I created the assignment, because permanent eligibility was turned off in Part A.

---

## Part C: Testing just-in-time access

### Eve requests the role

Signed in as Eve and went to **PIM > My roles > Eligible assignments > Activate**.

| Field | Value |
|---|---|
| Duration | 2 hours |
| Reason | Reset password for locked-out user per ticket |
| Ticket number | `TKT-1042` |
| Ticket system | ConnectWise |

The request went to **Pending approval**.

<img width="1145" height="638" alt="Screenshot 2026-11-28 104433" src="https://github.com/user-attachments/assets/45bba8e9-41f0-4c9c-a880-172359273dc6" />

<img width="1192" height="787" alt="Screenshot 2026-11-28 104549" src="https://github.com/user-attachments/assets/24ef3c73-3b76-4531-ac56-12af5c1a6831" />

<img width="1171" height="755" alt="Screenshot 2026-11-28 104901" src="https://github.com/user-attachments/assets/b42242e4-c225-47a5-a750-373c1a82f73e" />

### Cara approves it

Signed in as Cara and went to **PIM > Approve requests**. Before approving, checked what a real approver should check: the ticket number, whether the reason matches it, and that the duration is 2 hours or less. Approved with the comment *"Verified TKT-1042 in ConnectWise. Approved."*

Cara's approval is shown in the audit trail in Part D ("Request approved," by Cara).
### Eve uses the role

The role showed as **Active** with an end time about 2 hours out.

| Test as Eve (role active) | Result | Why |
|---|---|---|
| Reset a regular user's password | ✅ **Worked** | User Administrator can reset non-admin users |
| Reset the Global Admin's password | ❌ **Denied** | Lower admins can't reset higher admins |

<img width="1185" height="653" alt="Screenshot 2026-11-28 110456" src="https://github.com/user-attachments/assets/e3384756-d351-4ac2-9dd3-40019b3e0176" />

<img width="1177" height="545" alt="Screenshot 2026-11-28 111910" src="https://github.com/user-attachments/assets/a7736e7b-aa87-473b-8dba-0ac68dc9c876" />

<img width="1172" height="357" alt="Screenshot 2026-11-28 111957" src="https://github.com/user-attachments/assets/beb49429-f811-4a75-a3a0-aaa6108f5528" />

### Eve deactivates, and access is gone

Instead of waiting 2 hours, Eve **deactivated** the role herself. That's what good admins do when the task is finished. The 2-hour limit is the backup, not the plan.

After a fresh sign-in, Eve tried the same password reset and was **denied**.

<img width="1167" height="763" alt="Screenshot 2026-11-28 112214" src="https://github.com/user-attachments/assets/8778bf68-82a7-431a-942e-b5a2d61cb336" />

<img width="1186" height="372" alt="Screenshot 2026-11-28 112430" src="https://github.com/user-attachments/assets/844ac29c-724d-4108-afab-566f2804781f" />

---

## Part D: Audit trail

**Path:** Entra ID > Monitoring & health > Audit logs, filtered by **Service = PIM**, last 24 hours

| What happened | Who |
|---|---|
| Permanent User Admin removed | Lab admin |
| Eligible User Admin added | Lab admin |
| Activation requested (TKT-1042) | Eve |
| Request approved | Cara |
| Role activated | Eve |
| Role deactivated | Eve |

<img width="1166" height="430" alt="Screenshot 2026-11-28 110417" src="https://github.com/user-attachments/assets/74857ce7-17b6-4944-ac41-f747b630abf0" />

---

## Part E: Admin access review

PIM controls **how** someone uses a role. An access review asks a different question: **should they still have it at all?**

### Review settings

**Path:** PIM > Microsoft Entra roles > Access reviews > New

| Setting | Value | Why |
|---|---|---|
| Name | Admin Role Review – Lab 5 | |
| Frequency | One time, ending Dec 1, 2026 | In production this would be **quarterly** |
| Roles | Global Administrator, User Administrator | The two roles that matter here |
| Assignment type | All active and eligible | Eligible admins count too |
| Reviewer | Cara Diaz | Separation of duties |
| Auto apply results | **On** | Denials are removed without manual work |
| If reviewers don't respond | **No change** | Auto-removing admin roles could lock everyone out, including break-glass |

<img width="1193" height="733" alt="Screenshot 2026-11-28 114028" src="https://github.com/user-attachments/assets/47ae8057-e332-4804-a798-6e7ca2d491b7" />

<img width="1170" height="500" alt="Screenshot 2026-11-28 115605" src="https://github.com/user-attachments/assets/d76d4d20-af6e-4310-bd76-728a1f7f183f" />

### Cara's decisions

| Account | Decision | Reason |
|---|---|---|
| Lab admin | ✅ Approve | Primary tenant admin |
| Break-glass account | ✅ Approve | Emergency access account, required |
| Eve Park | ❌ **Deny** | No longer needs admin access |

<img width="1175" height="742" alt="Screenshot 2026-11-28 120219" src="https://github.com/user-attachments/assets/aa67c980-9180-4b3e-9c8a-24204f6ce809" />

**Microsoft recommended "Approve" for Eve,** because she had used the role that day. Recommendations are based on recent sign-in and activity data. Cara overrode it, and the override is recorded with her name and the date.

<img width="1158" height="663" alt="Screenshot 2026-11-28 120836" src="https://github.com/user-attachments/assets/6cb48269-d48a-45fb-9cd3-b893b45081ab" />

### Result applied

I stopped the review early, and the User Administrator review moved to **Applying**. A few minutes later, Eve was **gone from Eligible assignments**. The review didn't just record a decision. It removed the access.

<img width="1165" height="261" alt="Screenshot 2026-11-28 121312" src="https://github.com/user-attachments/assets/c43f0e92-5e68-405c-b4df-aed21fdc2905" />

<img width="1167" height="517" alt="Screenshot 2026-11-28 145201" src="https://github.com/user-attachments/assets/9236b32d-08bb-4cb9-8538-3c73acec20d0" />

---

## Problems I hit

| # | Symptom | Root cause | Fix | Lesson |
|---|---|---|---|---|
| 1 | Eve wasn't asked for MFA when activating | PIM's "Azure MFA" setting accepts MFA already done in the current session. Eve had done MFA at sign-in (Conditional Access from Lab 04) | Nothing to fix; working as designed | To force a **fresh** MFA prompt at activation, link the role to a Conditional Access **authentication context** with sign-in frequency "every time" |
| 2 | A second InPrivate window signed in as Eve instead of Cara | InPrivate windows in the same browser share one session | Used a **different browser** for Cara | Three test accounts need three separate sessions |
| 3 | Approved request disappeared from **Approve requests** | That page only lists requests still waiting | Found the approval in the audit log | A missing request after approving is a success, not an error |
| 4 | "Insufficient privileges" when testing the password reset | I was signed in as the wrong test account | Switched to Eve and retried | Check the account in the top right before every test step |
| 5 | PIM **Resource audit** showed no entries | Not confirmed (possible delay or filter) | Used **Entra audit logs** filtered by **Service = PIM** | Know more than one place to find audit evidence |
| 6 | **Duration** and **Number of times** were grayed out in the review | Those fields only apply to recurring reviews | Set an **end date** instead | One-time reviews use an end date |
| 7 | Review sat at **Not started**, then **Initializing**, for about 15 minutes | Microsoft builds the reviewer list before the review goes live | Waited and refreshed | Plan for setup time when scheduling real reviews |
| 8 | Review didn't show up for Cara in **myaccess.microsoft.com** | It took longer to reach the reviewer there | Found it in the Entra portal under **PIM > Review access** | PIM role reviews can be done in two places |
| 9 | Only User Administrator showed **Completed** | One review that covers two roles is split into **one review per role** | Stopped the Global Administrator review separately | Each role's review is tracked and completed on its own |
| 10 | Eve was still eligible after the review completed | **Apply result** was blank; results hadn't been applied yet | Waited for the status to go from **Applying** to done, then refreshed | "Completed" and "applied" are two different steps. Verify the access is actually gone |

---

## What I'd do differently in production

- Put **every** admin role in PIM, including Global Administrator. The only exception is the break-glass accounts.
- Use an **approver group** with at least two people, so requests don't stall when one approver is out.
- Run admin access reviews **quarterly**. That's a common SOX and audit requirement.
- Use a Conditional Access **authentication context** to force a fresh MFA prompt on activation.
- Send activation alerts to a **monitored mailbox or SIEM**, not one person's inbox.
- Have approvers **verify the ticket in the ticketing system** and call the requester when a request looks unusual, since a busy approver is the easiest target for social engineering.

## Security takeaways

- **Standing admin access is the risk.** PIM makes stolen admin accounts much less useful, because the power is off by default.
- **Approval is only as strong as the approver.** Separation of duties stops self-approval, but approvers still need to check the ticket.
- **Expiration plus reviews = recertification.** Eligibility runs out, and reviews catch access people no longer need before it does.
- **Verify, don't assume.** "Review completed" didn't mean "access removed" until the result was applied.
- **Everything is logged.** The audit trail shows who asked, who approved, when it turned on and when it turned off.****
