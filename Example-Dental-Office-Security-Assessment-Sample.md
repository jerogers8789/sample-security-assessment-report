# FICTIONAL SAMPLE

> **FICTIONAL SAMPLE.** "Example Dental Office" is a made-up business. Every device, finding, and score below is **example data** created to show the report format. No real client data is included. Addresses use example private ranges only.

# Security Assessment Report: Example Dental Office

| | |
| --- | --- |
| **Prepared for** | Example Dental Office (fictional) |
| **Prepared by** | Oak Glen Tech Solutions |
| **Assessment date** | Example date |
| **Re-scan date** | Example date, after fixes |
| **Environment** | Example: small office with 1 router/firewall, 6 Windows workstations, 1 front-desk PC, guest Wi-Fi, Microsoft 365 email |
| **Assessment type** | Read-only checks plus a short manual review of the router and email DNS. No changes made during the assessment. |

---

## Executive summary

We checked Example Dental Office's accounts, email security, computers, network, and backups. The overall score was **62 / 100 (example data)**. The most important issues were a remote desktop service reachable from the internet, missing email authentication records, and accounts without multi-factor authentication (MFA).

Most fixes are configuration changes that don't need new hardware. After the first round of fixes, a re-scan showed clear improvement in the identity category (example data below).

**Overall score: 62 / 100 (example data)** · 41 passed · 12 warnings · 5 failed

> **How to read the score:** Each check is scored PASS (1 point), WARN (0.5), or FAIL (0), then averaged. Any FAIL caps the overall score at 69, and a critical FAIL caps it at 49, so a score of 70 or higher always means no failures are open. The score helps set priorities. It is not a guarantee of security.

---

## Scope

| In scope | Out of scope |
| --- | --- |
| User accounts, password policy, admin rights, MFA coverage | Penetration testing or exploit attempts |
| Business email DNS (MX, SPF, DKIM, DMARC) | Review of clinical or patient application data |
| Workstations and the front-desk PC | Physical security walkthrough |
| Router/firewall, Wi-Fi, guest network, remote access | Changes to systems (handled separately, with approval) |
| Backup status and restore testing | |

---

## Method (high level)

1. Ran read-only checks on each in-scope computer and on the local network.
2. Reviewed the router/firewall settings and Wi-Fi setup by hand.
3. Looked up the business domain's public email DNS records.
4. Asked the office manager about backups and whether a restore had ever been tested.
5. Scored each check, grouped results by category, and ranked fixes by risk and effort.
6. Produced a redacted copy of the report with identifying details replaced by stable labels, so findings can be reviewed safely.

---

## Category scores (example data)

| Category | Score | Passed | Warnings | Failed |
| --- | --- | --- | --- | --- |
| Identity | 69 / 100 | 6 | 2 | 2 |
| Email and DNS | 55 / 100 | 2 | 1 | 2 |
| Endpoints | 74 / 100 | 18 | 5 | 0 |
| Network | 58 / 100 | 10 | 3 | 1 |
| Backups | 50 / 100 | 5 | 1 | 0 |
| **Overall** | **62 / 100** | **41** | **12** | **5** |

---

## Findings (example data)

| # | Severity | Category | Finding | Why it matters |
| --- | --- | --- | --- | --- |
| 1 | Critical | Network | Remote Desktop (RDP) forwarded from the internet to the front-desk PC | Attackers scan for exposed RDP and try passwords against it |
| 2 | High | Email and DNS | No DMARC record, and SPF ends in a soft fail | Makes it easier for someone to send fake email that looks like it came from the practice |
| 3 | High | Email and DNS | DKIM signing not enabled | Receiving mail servers can't confirm the practice's email is genuine |
| 4 | High | Identity | MFA not enabled for 4 of 7 Microsoft 365 accounts, including one admin | A stolen password alone could open the account |
| 5 | High | Identity | Shared front-desk login used by three staff | Can't tell who did what, and the password spreads easily |
| 6 | Medium | Identity | Two former staff accounts still enabled | Old accounts are an easy way back in |
| 7 | Medium | Endpoints | Two workstations missing recent security updates | Known vulnerabilities stay open |
| 8 | Medium | Endpoints | Disk encryption off on the laptop used for off-site visits | A lost laptop could expose files |
| 9 | Medium | Network | Guest Wi-Fi on the same network as office computers | A guest device could reach office systems |
| 10 | Medium | Backups | Backups run, but a restore has never been tested | A backup that won't restore isn't a backup |
| 11 | Low | Network | Router admin page available over plain HTTP | Admin logins could be read on the local network |
| 12 | Low | Endpoints | Screen lock timeout set to 30 minutes | Unattended computers stay open too long |

Device names in the working report are replaced with labels such as `HOST-1` in the redacted copy.

---

## Prioritized fixes (example data)

| Priority | Fix | Finding | Effort | Owner |
| --- | --- | --- | --- | --- |
| 1 | Remove the RDP port forward; use a VPN if remote access is needed | 1 | Low | Oak Glen Tech, with office approval |
| 2 | Turn on MFA for all Microsoft 365 accounts, admins first | 4 | Low | Office manager |
| 3 | Add DMARC (start with monitoring), tighten SPF, and enable DKIM | 2, 3 | Low | Oak Glen Tech |
| 4 | Disable former staff accounts | 6 | Low | Office manager |
| 5 | Give each front-desk staff member their own login | 5 | Low | Office manager |
| 6 | Install missing updates and restart | 7 | Low | Oak Glen Tech |
| 7 | Turn on disk encryption on the laptop | 8 | Low | Oak Glen Tech |
| 8 | Move guest Wi-Fi to a separate network | 9 | Medium | Oak Glen Tech |
| 9 | Run and document a restore test | 10 | Medium | Oak Glen Tech |
| 10 | Turn off HTTP admin on the router; set screen lock to 5–10 minutes | 11, 12 | Low | Oak Glen Tech |

---

## Re-scan after fixes (example data)

After the office approved the first round of fixes, we re-ran the same checks.

| Category | Before | After |
| --- | --- | --- |
| Identity | 69 / 100 | 94 / 100 |
| Email and DNS | 55 / 100 | 80 / 100 |
| Endpoints | 74 / 100 | 82 / 100 |
| Network | 58 / 100 | 85 / 100 |
| Backups | 50 / 100 | 50 / 100 |
| **Overall** | **62 / 100** | **69 / 100** |

**What changed (example):**

- Closed the exposed RDP port forward.
- Turned on MFA for all accounts.
- Disabled the two former staff accounts.
- Added DMARC in monitoring mode and enabled DKIM.
- Installed missing updates.

**Still open (example):**

- Backups have not yet had a restore test, so the overall score stays capped while that item is open.
- Guest Wi-Fi separation is scheduled for the next visit.

---

## Scope and limits

- This assessment is a point-in-time review. New issues can appear after the assessment date.
- Read-only checks can't find every weakness. This is not a penetration test.
- Scores are a prioritization aid, not a certification or a guarantee.
- Fixes that change systems are made only with the customer's approval.

---

*FICTIONAL SAMPLE. Example data only. Prepared as a sample deliverable by Oak Glen Tech Solutions.*
