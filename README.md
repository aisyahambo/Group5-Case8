# DeepDetect AI — Secure Programming (Case Study 8)

**TTTN3133 Secure Programming · Group 5 · Semester I 2026/2027**
Faculty of Information Science and Technology, Universiti Kebangsaan Malaysia

A security audit of the **DeepDetect AI** deepfake-forensics platform. We identify
six exploitable flaws, demonstrate each with a live exploit, and deliver a secure
(remediated) version of the code.

## The six flaws
| # | Vulnerability | OWASP |
|---|---|---|
| 1 | Unsafe Upload & Pickle Deserialization (RCE) | A08 |
| 2 | Broken Object Level Authorization (IDOR) | A01 |
| 3 | SQL Injection | A03 |
| 4 | Command Injection & SSRF | A03 / A10 |
| 5 | Broken JWT & Hardcoded Secret | A02 / A07 |
| 6 | Cross-Site Request Forgery (CSRF) | A01 |

Each flaw has a **vulnerable** and a **secure** version, so the fix can be tested
by running the same attack against both.

## Group members
| Matric | Name | Role | Flaws |
|---|---|---|---|
| A211766 | Engku Adlyn Sarah binti Wan Ahmad Shukri | Security Architect | 2 |
| A211023 | Nurul Adriana binti Muzafar | Web & DB Auditor | 3, 6 |
| A211067 | Soxsai a/l Sang | Systems & Ops Engineer | 1, 4 |
| A211588 | Aisyah binti Ambo | API & Crypto Specialist | 5 |

## Deliverables
- **Report** — DFD, STRIDE, per-flaw analysis, SAST audit
- **e-Portfolio** — this site, linking each flaw's demo video and source code
- **GitHub** — vulnerable and secure code per flaw (individual repos)
- **SAST evidence** — Bandit & Semgrep scans + custom rules
- **Video demos** — before/after exploit for each flaw (YouTube, unlisted)

## Tools
Python, Flask, SQLite, PyJWT · Java, Spring Security · Bandit & Semgrep (SAST)

> ⚠️ The vulnerable code is for teaching only. Run it on `127.0.0.1` (localhost). Never deploy it publicly.
