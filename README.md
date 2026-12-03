# Microsoft Entra ID & Identity and Access Management (IAM) Lab Portfolio

## Project overview
This repository documents a 12-week, hands-on learning program aligned to the Microsoft SC-300: Microsoft Identity and Access Administrator exam skills measured.

The project uses a fictional healthcare organization, **Harbor Health Services**, to explore identity administration, authentication, workload identities, identity governance, and monitoring.

> **Learning-in-progress:** Activities are marked as planned, in progress, or completed. A task is not represented as configured or tested until it has actually been performed and evidence recorded.

## Learning objectives
- Administer users, groups, roles, and external identities in Microsoft Entra ID.
- Apply least privilege and understand delegated administration.
- Explore authentication methods, MFA, SSPR, and Conditional Access.
- Understand application registrations, service principals, API permissions, and managed identities.
- Explore access reviews, entitlement management, and Privileged Identity Management (PIM).
- Review identity lifecycle events, logs, and automation options.

## Portfolio projects

| Project | SC-300 domain | Planned evidence |
|---|---|---|
| [Lab 1: Identity Administration & Least Privilege](./lab1-identity-rbac/README.md) | Implement and manage user identities | User/group inventory, role matrix, delegated administration and hybrid identity notes |
| [Lab 2: Authentication & Conditional Access](./lab2-conditional-access/README.md) | Implement authentication and access management | Authentication methods comparison, policy design, test plan and sign-in evidence |
| [Lab 3: Identity Governance](./lab3-governance/README.md) | Plan and automate identity governance | Access review, access package and PIM scenarios |
| [Lab 4: Identity Lifecycle & Monitoring](./lab4-lifecycle-logging/README.md) | Identity administration and governance | Joiner/mover/leaver runbook, log review, KQL and PowerShell exercises |
| [Workload Identity Mini-Project](./workload-identity-mini-project/README.md) | Plan and implement workload identities | App registration/service principal comparison and API permission review |

## Study approach
For each topic: **Learn → Explain → Apply → Validate → Document.** Use Microsoft Learn and the official SC-300 study guide, apply the concept in a test environment when possible, validate the result, and record evidence and limitations.

## Environment and safety
- Use fictional identities and test data only.
- Never commit passwords, access tokens, client secrets, private keys, or sensitive tenant information.
- Redact tenant IDs, usernames, domains, and identifying details in screenshots.
- Some capabilities require specific Microsoft Entra ID or Azure licenses. If unavailable, document the limitation and complete a clearly labeled conceptual/design exercise instead.
- Do not claim a configuration was deployed or tested unless it was actually completed.

## Progress
See [log.md](./log.md) for the dated learning journal.

## Primary references
- [Microsoft SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
- [SC-300 certification page](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-300/)
- [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/)
- [Microsoft Graph PowerShell documentation](https://learn.microsoft.com/en-us/powershell/microsoftgraph/)

## Disclaimer
Independent educational portfolio using a fictional organization. Not affiliated with or endorsed by Microsoft. Product interfaces, exam objectives, and licensing requirements may change; consult current Microsoft documentation.
