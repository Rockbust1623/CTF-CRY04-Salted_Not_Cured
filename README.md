# CTF-CRY04-Salted_Not_Cured
Cryptography CTF challenge 


## 1. Basic information and participant instructions

| No. | Field | Value / status |
|---:|---|---|
| 1 | Challenge Name | CRY-04 — Salted, Not Cured |
| 2 | Challenge ID | CRY-04 |
| 3 | Category | Cryptography |
| 4 | Difficulty | Medium-Hard (as stated in the supplied player README; not independently validated) |
| 5 | Points | 400 |
| 6 | Challenge Description | A small encrypted vault was recovered from a maintenance bundle. It uses PBKDF2 and authenticated symmetric encryption. The operator left a derivation specification and a short audit log. Recover the plaintext and submit the flag. |
| 7 | Story / Scenario | The original operator left behind the vault derivation specification and operational audit events. Analysts must reconstruct the derivation inputs and recover the protected plaintext. |
| 8 | Objective | Recover the plaintext from `vault.bin` and submit the flag contained in it. |
| 9 | Skills Required | Python scripting, PBKDF2-HMAC-SHA256, timestamp parsing, binary-format parsing, password-space search, AES-GCM authenticated decryption. |
| 10 | Estimated Solving Time | TBD — no measured play-test time was supplied. |
| 11 | Author / Creator | TBD — not specified in supplied files. |
| 12 | Tags / Keywords | `cryptography`, `PBKDF2`, `AES-GCM`, `KDF`, `offline-password-recovery`, `vault-format`, `audit-log` |
| 13 | Clear Instructions | Extract the supplied archive, read the KDF specification, audit log, password constraints, and word list, then recover and authenticate the vault plaintext. |
| 14 | Flag Format | `CREST{...}` — required project flag convention. |
| 15 | Submission Format | Submit the exact recovered flag as one line, with no surrounding quotes or explanation. Confirm the event platform's whitespace behavior during platform QA. |
| 16 | Starting Files | The player ZIP contains `README.md`, `vault.bin`, `kdf_spec.py`, `vault_audit.log`, `password_constraints.txt`, `password_words.txt`, and `requirements.txt`. |
| 17 | Download / Resource Links | Attach `CRY-04_Salted_Not_Cured_PLAYER(3).zip` to the CTF platform. Platform URL/upload is Pending. |
| 18 | Connection Details | Not Applicable — static downloadable challenge; no network service is specified. |
| 19 | Tools / Software | Python 3 and the `cryptography` package. `requirements.txt` specifies `cryptography>=42,<47`. |
| 20 | Challenge-Specific Rules | Use the supplied derivation specification and password constraints as written. Do not alter the challenge artifacts or their logic. |

## 2. Hints

No hint text or penalty values were present in either supplied archive. Do not publish invented hints as if they were part of the original challenge.

| No. | Field | Value / status |
|---:|---|---|
| 21 | Hint 1 — Small Nudge | TBD — no hint text or hint configuration was included in the supplied archives. |
| 22 | Hint 2 — More Specific | TBD — no hint text or hint configuration was included in the supplied archives. |
| 23 | Hint 3 — Stronger Hint | TBD — no hint text or hint configuration was included in the supplied archives. |
| 24 | Hint Penalties | TBD — hint penalties are not supplied; do not invent them. |
| 25 | Hint Release Conditions | TBD — hint release policy and platform behavior have not been supplied. |

### Public description (faithful to the supplied README)

```text
A small encrypted vault was recovered from a maintenance bundle. The vault
uses PBKDF2 and symmetric authenticated encryption. The original operator
left behind the derivation specification and a short audit log.

Your goal is to recover the plaintext and submit the flag.
```

---
