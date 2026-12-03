# Lab 1 — Microsoft Entra Identity Administration & Least Privilege
**SC-300 domain:** Implement and manage user identities  
**Scenario:** Harbor Health Services, a fictional healthcare organization  
**Status:** Planned

## Purpose
Practice identity administration and access design. Demonstrate how users, groups, administrative roles, and delegated administration support least privilege.

## Planned exercises
1. Review tenant settings, domains, licensing, and identity objects.
2. Create a fictional user inventory and department security groups.
3. Manage user properties and group membership.
4. Build an administrative role matrix and justify least-privilege assignments.
5. Explore administrative units and delegated administration (where available).
6. Review guest/external identity controls and lifecycle.
7. Explore device identities and registration concepts.
8. Compare cloud-only and hybrid identity; document Entra Connect Sync and Cloud Sync.
9. Use PowerShell / Microsoft Graph for a safe test-user reporting or bulk operation where supported.
10. Connect identity data quality to duplicate detection using synthetic data and SQL.

## Planned evidence
- Fictional user and group inventory.
- Department-to-group mapping and role matrix.
- Administrative unit/delegation notes or licensing-limitation record.
- Cloud-only versus hybrid identity diagram.
- Tested PowerShell script and sanitized output, if executed.
- Validation results and lessons learned.

## Validation questions
- Why should everyday accounts not receive permanent privileged roles?
- When is a security group appropriate?
- How does delegated administration differ from assigning a tenant-wide administrator role?
- What changes when identities are synchronized from on-premises Active Directory?

Store diagrams and matrices in `documentation/`, tested scripts in `scripts/`, and sanitized screenshots in `screenshots/`. Use synthetic data only.
