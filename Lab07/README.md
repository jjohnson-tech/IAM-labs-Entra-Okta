# Lab 07: Access Packages and Access Reviews (Identity Governance)

**Platform:** Microsoft Entra ID P2 (Entitlement management + Access reviews) | **Concepts:** joiner/mover/leaver, self-service access requests, approval workflows, time-limited access, access certification, audit evidence | **Status:** Done | **Time:** about 3 hours

## Summary

This lab answers the two governance questions that come after "who is this user?":

| Question | Tool | What I built |
|---|---|---|
| **How does someone ask for access?** | **Access package** | `Finance Reporting Access`: one request gives a Finance group and an app, with approval, justification and a **30-day expiry** |
| **Does this person still need it?** | **Access review** | A **monthly** review of the Finance group, where unreviewed users are removed automatically |

**The scenario:** Finn, a Sales contractor, requested Finance reporting access for a quarter-end project (ticket TKT-2001). Cara approved it, and Entra delivered the group and the app automatically. In the access review, Cara **kept Ben** (a long-term Finance user) and **denied Finn** ("Project ended"), and the result applied automatically.

**Key finding:** the group review removed Finn from the group, but **he kept the app**. The access package had assigned the app to him **directly**, outside the group, so a review of the group never touched it. Removing Finn's **access package assignment** removed everything. **If access is granted by a package, review the package.**

## Business problem

| Risk | Control |
|---|---|
| **Access creep**: people keep access long after a project ends | 30-day expiry on every package assignment |
| Access granted by email or ticket, with no record of who approved it | Requests require a **justification**, approvals require the **approver's reason**, and both are logged |
| IT techs deciding on business access they can't judge | The **data owner** (Cara) approves, not IT |
| Nobody checks whether access is still needed | **Monthly access review**, with unreviewed users removed by default |
| Auditors ask "who has access, and who approved it?" | **Review results CSV** as audit evidence |

---

## Prerequisites

To follow this lab in your own tenant, you need:

| Item | Details |
|---|---|
| License | **Microsoft Entra ID P2** (the free 30-day trial works). On-behalf-of requests, sponsors, custom extensions, Verified ID and Lifecycle Workflows need **Entra ID Governance** and aren't used here |
| Admin account | **Global Administrator** or **Identity Governance Administrator** |
| Test users | A long-term user (**Ben**, Finance), a requester (**Finn**, Sales contractor) and an approver (**Cara**, Finance Manager). See [Lab 00](../lab00/) |
| An app | Any enterprise app with SSO. I used **SAML-Test-Custom** from [Lab 06](../lab06/) |
| Browsers | Use **separate browsers** for the requester and approver. Private windows in the same browser share one session |

---

## Part A: Build the access package

### Step 1: Create the resource group

**Entra ID > Groups > New group**

| Setting | Value |
|---|---|
| Group type | Security |
| Name | `SG-Finance-Reports` |
| Membership type | **Assigned** |
| Members | Ben Cruz (models someone who already has legitimate access) |

**Why Assigned:** access packages add and remove members themselves. A **dynamic** group sets its own members by rule, so the two would conflict.

<img width="1131" height="617" alt="Screenshot 2026-11-29 104619" src="https://github.com/user-attachments/assets/bcfe003a-7071-4585-b436-a288820b588c" />

### Step 2: Create a catalog

**ID Governance > Entitlement management > Catalogs > New catalog**

| Setting | Value |
|---|---|
| Name | `Finance` |
| Description | Finance department resources |
| Enabled | Yes |
| Enabled for external users | **No** (Finance data is for employees only) |

A **catalog** is a shelf of resources for one department. Access packages are built from what's on the shelf, and a department owner can be given control of their own catalog without full admin rights.

<img width="1156" height="537" alt="Screenshot 2026-11-29 105033" src="https://github.com/user-attachments/assets/ef7778ce-fff8-4552-9c66-a867d13645cd" />

### Step 3: Add resources to the catalog

**Finance catalog > Resources > Add resources**

- **Groups and Teams:** `SG-Finance-Reports`
- **Applications:** `SAML-Test-Custom`

Adding a resource only makes it *available* to package. Nobody gets access yet.

<img width="1141" height="606" alt="Screenshot 2026-11-29 105145" src="https://github.com/user-attachments/assets/87cf510e-2bcc-4a1e-9c97-2cd1ca3fc533" />

### Step 4: Create the access package

**ID Governance > Entitlement management > Access packages > New access package**

**Basics**

| Setting | Value |
|---|---|
| Name | `Finance Reporting Access` |
| Description | Finance reports group and reporting app. Requires manager approval. Expires after 30 days. |
| Catalog | Finance |

**Resource roles**

| Resource | Role | Why |
|---|---|---|
| SG-Finance-Reports | **Member** | Use the reports, not manage the group (Owner could add other people) |
| SAML-Test-Custom | **User** / Default Access | Sign in to the app |

<img width="1147" height="666" alt="Screenshot 2026-11-29 105959" src="https://github.com/user-attachments/assets/6ee242ed-3d2d-4378-8f0a-4fb676fd375f" />

**Requests**

| Setting | Value | Why |
|---|---|---|
| Who can get access | **For users... in your directory** | Employees only |
| Scope | **All members (excluding guests)** | Anyone can *ask*; approval decides who *gets* it. A Sales contractor must be able to request Finance access |
| Who can request | **Self** | On-behalf-of requests need the Governance license |
| Require requestor justification | **Yes** | Every request has a reason |
| Require approval | **Yes**, 1 stage | |
| First approver | **Choose specific approvers > Cara Diaz** | See the note below |
| Decision must be made in | 14 days (maximum) | If nobody decides, the request **expires**, and the default is no access |
| Require approver justification | **Yes** | The approver's reason is recorded |
| Disable assignment emails | **No** | Users are told when access is granted and when it's about to expire |

**Note on "Manager as approver":** this is the default and often the best choice in production, but it depends on the **Manager** field in Entra. My test users have no manager set, so requests would have no approver. In production, set a **fallback approver** for users with a missing manager.

<img width="1110" height="512" alt="Screenshot 2026-11-29 110042" src="https://github.com/user-attachments/assets/b543125b-d5f3-48d5-8ed3-da0e743d74e6" />

<img width="1658" height="941" alt="Screenshot 2026-11-29 111105" src="https://github.com/user-attachments/assets/c2042c78-5d44-4e2e-805a-d72eafa7eac3" />

<img width="1515" height="943" alt="Screenshot 2026-11-29 111254" src="https://github.com/user-attachments/assets/78aef23c-e8df-47f3-97de-9733482f64cc" />

**Requestor information:** left empty.

**Lifecycle**

| Setting | Value | Why |
|---|---|---|
| Assignments expire | **Number of days: 30** | Temporary access ends on its own (an automatic leaver) |
| Users can request specific timeline | **No** | Everyone gets the same 30 days |
| Allow users to extend access | **No** | Needing more time means a new request with a new reason |
| Require access reviews | **On**, Quarterly, reviewer **Cara Diaz** | A recurring review of the **package** itself |

<img width="1180" height="811" alt="Screenshot 2026-11-29 111659" src="https://github.com/user-attachments/assets/bd53700e-419a-4259-86be-d88cf08ec37d" />

**Custom extensions:** skipped (Governance license).

**Review + create:** checked resources, requestors, approver, justification and expiry, then created the package and copied its **My Access portal link** from the Overview page.

<img width="1613" height="880" alt="Screenshot 2026-11-29 111809" src="https://github.com/user-attachments/assets/3dd5ea1c-361e-4592-b813-fba52079ced4" />

---

## Part B: Run the request flow

### Step 5: Finn requests access

1. Signed in as **Finn** in a fresh private window and opened the **My Access portal link**.
2. Selected **Finance Reporting Access > Request**.
3. Justification: `Quarter-end sales commission report, TKT-2001`
4. Submitted. **Request history** showed **Pending approval**.

<img width="1578" height="767" alt="Screenshot 2026-11-29 112057" src="https://github.com/user-attachments/assets/343a6172-938c-4be3-9189-dab5cff49e05" />

<img width="1556" height="692" alt="Screenshot 2026-11-29 112123" src="https://github.com/user-attachments/assets/4844111c-ef43-4e3f-85ee-55b529883d56" />

### Step 6: Cara approves

1. Signed in as **Cara** in a **different browser** at **myaccess.microsoft.com > Approvals**.
2. Opened the request and checked who (Finn, Sales contractor), what (Finance Reporting Access) and why (TKT-2001).
3. Approved with: `Verified TKT-2001. Approved for quarter-end reporting.`

<img width="1157" height="548" alt="Screenshot 2026-11-29 121431" src="https://github.com/user-attachments/assets/1e72e253-b0f3-4099-a76a-b0e73fb1be08" />

**What should make an approver say no:** a ticket that doesn't exist or doesn't match the reason, more access than the task needs, a contract that ends before the access does, or no business reason for that department to see the data. The package design limits the damage even when a risky request is approved: access ends in 30 days, and the review is a second check.

### Step 7: Verify automatic delivery

| Check | Where | Result |
|---|---|---|
| Assignment status | Access package > **Assignments** | **Delivered**, end date about 30 days out |
| Group | SG-Finance-Reports > **Members** | Ben **and** Finn |
| App | myapps.microsoft.com as Finn | **SAML-Test-Custom** tile appeared |

No one added Finn by hand.

<img width="1162" height="510" alt="Screenshot 2026-11-29 121501" src="https://github.com/user-attachments/assets/a53e82de-bde9-4e13-81c7-51145c931de4" />

<img width="1191" height="603" alt="Screenshot 2026-11-29 121524" src="https://github.com/user-attachments/assets/18b2660f-5712-4db9-99df-9a5e0bf61c4b" />

<img width="1422" height="567" alt="Screenshot 2026-11-29 121705" src="https://github.com/user-attachments/assets/a27870e5-1eaf-4190-8c4c-bd11b3ab39ab" />

---

## Part C: Run the access review

### Step 8: Create the review

**ID Governance > Access reviews > New access review > Resource review (Select)**

| Tab | Setting | Value |
|---|---|---|
| Review type | What to review | **Teams + Groups** |
| | Review scope | Select Teams + groups > `SG-Finance-Reports` |
| | Scope | All users |
| Reviews | Reviewers | Selected user(s): **Cara Diaz** |
| | Duration | 3 days |
| | Recurrence | **Monthly** (temporary and contractor access changes often) |
| | Start / End | Today / Never |
| Settings | Auto apply results to resource | **On** |
| | If reviewers don't respond | **Remove access** |
| | No sign-in within 30 days (recommendations) | On |
| | Justification required | On |
| | Email notifications / Reminders | On |
| Review + Create | Name | `Finance Reports – Monthly Review` |

**Resource review vs catalog review:** a resource review covers one group, app, package or role. A **catalog review** covers everything in a catalog at once, so a department owner could review all Finance access in one pass.

**Why "Remove access" here, when Lab 05 used "No change"?**

| | Lab 05: admin roles | Lab 07: Finance reports group |
|---|---|---|
| If access is removed by mistake | Whole tenant locked out | User requests it again |
| Safer default | **No change** | **Remove access** |

> If losing access is easy to fix, remove by default. If losing access could lock everyone out, don't.

<img width="1162" height="657" alt="Screenshot 2026-11-29 122205" src="https://github.com/user-attachments/assets/41a4e464-06e4-4e2d-bccf-1bf095a29bad" />

<img width="1180" height="816" alt="Screenshot 2026-11-29 122227" src="https://github.com/user-attachments/assets/287500d0-fefc-4421-acdb-a7a192f98fdc" />

<img width="1232" height="742" alt="Screenshot 2026-11-29 122456" src="https://github.com/user-attachments/assets/5e1759cf-5466-4854-bf9a-380e5a423ebe" />

The review took several minutes to move from **Not started** to **Active**.

### Step 9: Cara reviews

**myaccess.microsoft.com > Access reviews > Finance Reports – Monthly Review**

| User | Decision | Reason |
|---|---|---|
| Ben Cruz | ✅ Approve | Active Finance employee, needs reports for his role |
| Finn Ray | ❌ Deny | Project ended |

Finn had signed in that day, so the activity-based recommendation was likely **Approve**. Recommendations only measure activity, not whether access is still justified, so the reviewer makes the call.

<img width="1337" height="697" alt="Screenshot 2026-11-29 123518" src="https://github.com/user-attachments/assets/0c321c7a-1a41-4600-93fa-452afcb4c343" />

<img width="1400" height="560" alt="Screenshot 2026-11-29 123646" src="https://github.com/user-attachments/assets/97c1e021-d125-46ba-b949-9679f6d95189" />


### Step 10: Stop the review and collect evidence

1. As admin, opened the review and clicked **Stop**. Auto-apply then applied the results.
2. **Results** showed Ben Approved and Finn Denied, with Cara's reasons.
3. **Results > Download** exported the results as a CSV: [`lab07-access-review-results.csv`](lab07-access-review-results.csv). This is the file an auditor asks for.

<img width="1142" height="525" alt="Screenshot 2026-11-29 123924" src="https://github.com/user-attachments/assets/3d1c49e2-8b05-4d8e-bfec-c1f6c506e94d" />

---

## Part D: The gap I found, and the fix

### What happened

| Check after the review | Expected | Actual |
|---|---|---|
| SG-Finance-Reports members | Ben only | ✅ Ben only |
| Finn's myapps | No SAML-Test-Custom tile | ❌ **Tile still there** |

<img width="1148" height="502" alt="Screenshot 2026-11-29 124231" src="https://github.com/user-attachments/assets/df6dfd4a-5168-4be5-8a1b-54a07a2efe14" />

### Why

The access package gave Finn **two separate resources**:

| Resource | How the package granted it | Covered by the group review? |
|---|---|---|
| SG-Finance-Reports | Group membership | ✅ Yes, removed |
| SAML-Test-Custom | **Assigned directly to Finn** (not through the group) | ❌ No |

**Enterprise apps > SAML-Test-Custom > Users and groups** showed **Finn listed by name**, confirming a direct assignment.

<img width="1176" height="667" alt="Screenshot 2026-11-29 125245" src="https://github.com/user-attachments/assets/ef6a0d63-d087-402a-9983-51329b4f5821" />

### The fix

**Access package > Assignments >** selected Finn **> Remove access**. Removing the **package assignment** removes **every** resource the package granted. A few minutes later, the app tile was gone from Finn's myapps.

<img width="1137" height="645" alt="Screenshot 2026-11-29 125451" src="https://github.com/user-attachments/assets/ecc19e43-4b0f-4077-afee-f39873dbe5af" />

<img width="1135" height="715" alt="Screenshot 2026-11-29 125541" src="https://github.com/user-attachments/assets/13fc164c-faef-4cd3-8730-12a4e189c900" />

<img width="1410" height="627" alt="Screenshot 2026-11-29 133311" src="https://github.com/user-attachments/assets/e923a342-1483-4af4-a427-119afd60b2fe" />

**Lesson:** if access is handed out as a bundle, take it back as a bundle. In production, certify packaged access with an **access package review** (the quarterly review set in Step 4's Lifecycle tab), not a review of one resource inside it.

---

## Results

| What I proved | Evidence |
|---|---|
| Self-service request with a business reason | Finn's request with TKT-2001 |
| Data-owner approval with a recorded reason | Cara's approval |
| Automatic delivery of a bundle | Group + app delivered, status Delivered |
| Automatic leaver for temporary access | 30-day end date on the assignment |
| Certification with auto-apply | Ben kept, Finn removed from the group |
| Audit evidence | Downloaded review results CSV |
| Found and fixed a governance gap | Group review missed a directly assigned app; removing the package assignment fixed it |

---

## Problems I hit

| # | Symptom | Root cause | Fix | Lesson |
|---|---|---|---|---|
| 1 | The guide used the SAML Toolkit app | The toolkit test site was down (see Lab 06) | Used `SAML-Test-Custom` | Any SSO app works as a package resource |
| 2 | The guide said to "approve Ben," but Ben wasn't in the group | No step added him | Added Ben directly in Step 1 to model existing access | Make sure the review has both a keep and a remove case |
| 3 | First approver defaulted to **Manager as approver** | Test users have no Manager set | Chose a specific approver (Cara) | Manager-based approval depends on clean HR data; set a fallback |
| 4 | Several options were marked as Governance features (on-behalf-of requests, custom timelines, extensions, Verified ID, custom extensions) | They need Entra ID Governance, not P2 | Left them off | Know which license powers which feature |
| 5 | A template screen appeared that the guide didn't mention | Newer portal design | Chose **Resource review** | Portals change; know the concept so you can adapt |
| 6 | The review sat at Not started for several minutes | Microsoft builds the reviewer list first | Waited and refreshed | Plan for setup time |
| 7 | Finn kept the app after being denied in the group review | The package assigned the app directly, outside the group | Removed Finn's package assignment | **Review the access package, not one resource inside it** |

---

## Clean up

- Remove or keep `Finance Reporting Access`, the `Finance` catalog and `SG-Finance-Reports` as you like. They don't cost anything.
- Stop or delete the recurring **Finance Reports – Monthly Review** so it doesn't keep running.
- **P2 trial:** if you added a card, cancel the trial in the **Microsoft 365 admin center > Billing > Your products** before day 30.

## What I'd do differently in production

- Use **Manager as approver** with a **fallback approver**, and keep the Manager field accurate through HR-driven provisioning.
- Certify packaged access with an **access package review**, so a denial removes every resource at once.
- Add a **second approval stage** (for example, the data owner after the manager) for sensitive data like Finance.
- Let a **catalog owner** in Finance manage their own catalog instead of IT.
- Keep review results CSVs in a controlled location for the audit period your compliance framework requires.

## Security takeaways

- **Access packages control how access is granted. Access reviews control how long it stays.**
- **Deny by default:** unanswered requests expire, and unreviewed users are removed.
- **Approval belongs to the data owner,** with a written reason on both sides.
- **Review at the level access was granted.** A review of one resource can leave the rest of a bundle behind.
- **Recommendations are only activity data.** The reviewer still decides whether access is justified.
