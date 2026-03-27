# Azure Governance Solution — Overview for Customer

## 1. Purpose

This solution establishes a **structured governance framework** for managing third-party vendors who deploy solutions into your Azure environment. It addresses five key challenges:

| # | Challenge | Solution |
|---|---|---|
| 1 | Vendors don't know what's expected | **Security Guidance Document** — clear rules for identity, networking, data, monitoring |
| 2 | Rules aren't enforced | **Azure Policy** — automated enforcement and auditing at the subscription level |
| 3 | No structured way to capture what vendors deploy | **Standardized YAML Template** — vendors declare exactly what they build and how |
| 4 | Documentation scattered across Word/Excel/email | **Azure DevOps Git Repositories** — single source of truth, version-controlled |
| 5 | No way to verify vendor claims | **AI-Powered Compliance Checks** — compare declarations vs. actual Azure configuration |

---

## 2. Azure DevOps — How It Works

### 2.1 What is Azure DevOps?

Azure DevOps is a Microsoft platform for software development collaboration. For this solution, we use specifically:

- **Azure Repos** — Git-based version control (think of it as a managed, secure file storage with full change history)
- **Branch Policies** — rules that prevent unauthorized changes
- **Pull Requests (PRs)** — a review/approval workflow before any change is accepted

> **Key benefit**: Azure DevOps uses the same **Microsoft Entra ID** (Azure AD) as your M365 tenant. No separate accounts needed — vendors are invited as Entra B2B guests.

### 2.2 What is a Git Repository?

A Git repository ("repo") is a version-controlled folder. Every change is tracked:

- **Who** made the change
- **When** it was made
- **What** exactly changed (line-by-line comparison)
- **Why** (commit message / PR description)

Unlike SharePoint or shared drives, changes cannot be made silently — every modification goes through a controlled process.

### 2.3 Project & Repository Structure

We created a single Azure DevOps project called **`Azure-Governance`** with three repositories:

```
Azure DevOps Organization: dev.azure.com/cdx25
│
└── Project: Azure-Governance
    │
    ├── Repo: governance-shared          ← YOUR guidance & templates
    │   ├── README.md                    ← Project overview
    │   ├── guidance/
    │   │   └── security-guidance.md     ← Security rules for vendors
    │   └── templates/
    │       └── solution-template.yaml   ← Blank template vendors must fill
    │
    ├── Repo: vendor-contoso             ← VENDOR-SPECIFIC (one per vendor)
    │   ├── README.md                    ← Instructions for this vendor
    │   └── solutions/
    │       └── contoso-erp-api.yaml     ← Filled template (sample)
    │
    └── Repo: compliance-reports         ← AI-GENERATED reports
        └── README.md                    ← Overview
```

### 2.4 Role of Each Repository

#### `governance-shared` — The Rulebook
- Contains your **security guidance** and the **blank template**
- **All vendors** get read access — they can see the rules and download the template
- **Only your team** can modify it (protected by branch policies)
- Any changes require a Pull Request with at least 1 reviewer approval

#### `vendor-contoso` (one repo per vendor) — Vendor Declarations
- Each vendor gets **their own isolated repo**
- They fill in the template declaring exactly what they deploy and how
- **Other vendors cannot see this repo** — complete isolation
- Changes to `main` branch require **your team's approval** via Pull Request

#### `compliance-reports` — Audit Results
- Contains AI-generated compliance check reports
- Shows gaps between what vendors declared vs. actual Azure configuration
- **Only your team** has access

---

## 3. The Vendor Workflow

### Step-by-step process:

```
┌─────────────────────────────────────────────────────────────────┐
│                    VENDOR ONBOARDING WORKFLOW                    │
└─────────────────────────────────────────────────────────────────┘

Step 1: INVITE
   Customer invites vendor contact as Entra B2B guest
   Customer grants access to governance-shared (read) + vendor repo (contribute)
                              │
                              ▼
Step 2: READ GUIDANCE
   Vendor reads security-guidance.md
   Vendor downloads solution-template.yaml
                              │
                              ▼
Step 3: FILL TEMPLATE
   Vendor fills in the YAML template for their solution
   Vendor creates a new branch in their repo
   Vendor commits the filled template
   Vendor creates a Pull Request
                              │
                              ▼
Step 4: REVIEW & APPROVE
   Customer team receives PR notification
   Customer reviews the declaration:
     - Are all required fields filled?
     - Does the architecture meet security guidance?
     - Are there any red flags?
   Customer approves or requests changes
                              │
                              ▼
Step 5: MERGE (LOCK)
   Once approved, PR is merged to main
   The declaration is now the "contract"
   Any future changes require a new PR + approval
                              │
                              ▼
Step 6: COMPLIANCE CHECK
   AI reads the vendor's YAML declaration
   AI queries actual Azure configuration via Resource Graph
   AI produces a compliance report highlighting mismatches
   Report is stored in compliance-reports repo
                              │
                              ▼
Step 7: ONGOING MONITORING
   Periodic re-checks detect configuration drift
   Vendor must submit new PR if architecture changes
```

### What the vendor sees:

1. **governance-shared** repo (read-only) — the rules and blank template
2. **Their own vendor repo** (contribute via PR) — where they submit their declarations
3. Nothing else — no other vendor repos, no compliance reports

### What your team sees:

1. **Everything** — all repos, all vendor submissions
2. **PR notifications** when vendors submit or update declarations
3. **Compliance reports** showing actual vs. declared configuration

---

## 4. Branch Policies — How Changes Are Protected

Branch policies are configured on the `main` branch of every repo:

| Policy | Setting | Effect |
|---|---|---|
| Minimum reviewers | 1 reviewer required | No one can push directly to main — a Pull Request is mandatory |
| Reset on push | Enabled | If vendor updates their PR, previous approval is invalidated — reviewer must re-approve |

### What this means in practice:

- ❌ Vendor **cannot** directly modify files on `main`
- ❌ Vendor **cannot** delete or overwrite approved declarations
- ✅ Vendor **can** create a branch and propose changes via PR
- ✅ Customer **must approve** before any change takes effect
- ✅ Full audit trail — every change, every approval, every comment is recorded permanently

---

## 5. Vendor Isolation — Security Model

| | governance-shared | vendor-contoso | vendor-fabrikam | compliance-reports |
|---|---|---|---|---|
| **Customer team** | Read + Write | Read + Write | Read + Write | Read + Write |
| **Contoso (vendor)** | Read only | Contribute (via PR) | ❌ No access | ❌ No access |
| **Fabrikam (vendor)** | Read only | ❌ No access | Contribute (via PR) | ❌ No access |

Isolation is enforced at the **repository level** using Azure DevOps security groups.

---

## 6. Azure DevOps Licensing

### What You Need

Azure DevOps licensing is based on **user access levels**:

| Access Level | Cost | Who Needs This | Capabilities |
|---|---|---|---|
| **Stakeholder** | **Free** (unlimited users) | Vendor contacts who only need to view docs and comment on PRs | View repos (read-only), view work items, participate in PR discussions |
| **Basic** | **~$6/user/month** (or included with Visual Studio subscription) | Vendor users who need to create branches and submit PRs | Full Git repo access, create PRs, push code |
| **Basic + Test Plans** | ~$52/user/month | Not needed for this scenario | — |

### Practical Cost Breakdown

| Role | Access Level | Count | Cost |
|---|---|---|---|
| Customer governance team | Basic | 2–5 users | Likely **$0** if they have Visual Studio subscriptions (Basic is included) |
| Vendor technical contacts | Basic | 1–3 per vendor | **~$6/user/month** |
| Vendor managers (view-only) | Stakeholder | Unlimited | **Free** |

### Key Licensing Facts

1. **First 5 Basic users are FREE** in every Azure DevOps organization
2. **Stakeholder access is free and unlimited** — great for vendor managers who just need to view/comment
3. **Visual Studio subscribers** (Professional or Enterprise) get Basic access included at no extra cost
4. Azure DevOps is included in your **M365/Azure** tenant — no separate platform subscription
5. For **Entra B2B guests** (external vendors), the same access level model applies — they need at least Stakeholder (free) to view repos

### Recommendation

For a typical setup with 3 vendors:
- Customer team (3 people): **Free** (first 5 Basic users)
- Vendor contacts (2 per vendor = 6 people): **~$36/month total**
- Vendor stakeholders: **Free**

**Total estimated cost: ~$36/month** (or less if vendors have Visual Studio subscriptions)

> **Note**: Azure DevOps Services (cloud version) pricing is per-user/per-month with no upfront commitment. You can add/remove users at any time.

---

## 7. What Comes Next

### Already Implemented (POC)
- [x] Azure DevOps project `Azure-Governance` created
- [x] Three repos with content (guidance, template, sample)
- [x] Branch policies protecting `main` branches
- [x] Security guidance document (7 sections)
- [x] Standardized YAML vendor template
- [x] Sample filled template (Contoso ERP)

### To Be Implemented
- [ ] **Per-vendor security groups** — repo-level access isolation
- [ ] **Azure Policy definitions** — automated enforcement in Azure subscriptions
- [ ] **AI compliance checking script** — compare vendor declarations vs. actual Azure config
- [ ] **Notification rules** — email alerts when vendors submit PRs
- [ ] **Dashboard** — overview of vendor compliance status

---

## 8. Solution Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         AZURE DEVOPS                                │
│  ┌───────────────────┐  ┌──────────────────┐  ┌──────────────────┐ │
│  │ governance-shared  │  │ vendor-contoso   │  │ compliance-      │ │
│  │                   │  │                  │  │ reports          │ │
│  │ • Security Guide  │  │ • Filled YAML    │  │ • AI-generated   │ │
│  │ • Blank Template  │  │   template       │  │   compliance     │ │
│  │                   │  │ • Architecture   │  │   reports        │ │
│  │ READ: All vendors │  │   diagrams       │  │                  │ │
│  │ WRITE: Customer   │  │                  │  │ READ: Customer   │ │
│  │                   │  │ READ+PR: Contoso │  │ WRITE: AI/Script │ │
│  │                   │  │ NO ACCESS: Others│  │                  │ │
│  └───────────────────┘  └──────┬───────────┘  └────────▲─────────┘ │
│                                │                       │           │
└────────────────────────────────┼───────────────────────┼───────────┘
                                 │                       │
                    Vendor declares                AI checks
                    what they deploy              declarations
                                 │                vs. reality
                                 ▼                       │
┌────────────────────────────────────────────────────────┐│
│                    AZURE SUBSCRIPTION                  ││
│                                                        ││
│  ┌────────────┐  ┌────────────┐  ┌────────────┐      ││
│  │ Resource   │  │ Resource   │  │ Azure      │──────┘│
│  │ Group:     │  │ Group:     │  │ Resource   │       │
│  │ Contoso    │  │ Fabrikam   │  │ Graph API  │       │
│  │            │  │            │  │            │       │
│  └────────────┘  └────────────┘  └────────────┘       │
│                                                        │
│  ┌─────────────────────────────────────────────┐      │
│  │ Azure Policy (Audit + Deny)                 │      │
│  │ • Enforce managed identity                  │      │
│  │ • Require private endpoints                 │      │
│  │ • Mandate required tags                     │      │
│  └─────────────────────────────────────────────┘      │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

*Document version: 1.0 — March 2026*
*Prepared as part of Azure Governance POC*
