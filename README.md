# IAM Labs: Microsoft Entra ID + Okta

Hands-on IAM labs in Microsoft Entra ID and Okta: hybrid sync, RBAC, MFA and passkeys, Conditional Access, PIM, SAML/OIDC SSO, federation, access reviews, and joiner-mover-leaver automation with PowerShell, Microsoft Graph and the Okta API. Each lab is documented with steps, proof, and production notes.

**Author:** Javier "Jay" Johnson · [LinkedIn](https://linkedin.com/in/javier-johnson-it)

## Labs

| # | Lab | IAM concept | Platform | Status |
| --- | --- | --- | --- | --- |
| 00 | [Environment setup](Lab00/) | Foundations | Entra + Okta | Done |
| 01 | [Hybrid sync with Cloud Sync](Lab01/) | Directory services | Entra + AD | Done |
| 02 | [Groups and least-privilege roles](Lab02/) | RBAC | Entra + Azure | Done |
| 03 | [Auth methods, passkeys, SSPR](Lab03/) | Authentication, MFA | Entra | Done |
| 04 | [Conditional Access](Lab04/) | Authorization, Zero Trust | Entra | Done |
| 05 | [Privileged Identity Management](Lab05/) | Least privilege | Entra | Done |
| 06 | [SAML and OIDC SSO](Lab06/) | SSO | Entra | Done |
| 07 | [Access packages and access reviews](Lab07/) | Lifecycle, governance | Entra | Done |
| 08 | Universal Directory and group rules | Directory, RBAC | Okta | Done |
| 09 | MFA, network zones, auth policies | Authentication, MFA | Okta | Planned |
| 10 | Entra as identity provider for Okta | Federation | Entra + Okta | Planned |
| 11 | Lifecycle automation via API | JML automation | Okta + PowerShell | Planned |
| -- | Capstone: one employee, start to finish | End-to-end JML | All | Planned |

## Each lab folder contains

- `README.md`: goal, steps, proof, problems hit, production notes
- `screenshots/`: evidence, with secrets and tenant IDs redacted
- Scripts (where used), with no credentials stored in code
