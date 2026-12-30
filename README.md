# Incident Response Playbooks
Practical, analyst-ready playbooks for common SOC incidents: triage, containment, eradication, recovery, and lessons learned.

> Portfolio/lab project using synthetic examples only. No employer, customer, or production data.

## Playbooks
- [Phishing](playbooks/phishing.md)
- [Malware on endpoint](playbooks/malware-endpoint.md)
- [Impossible travel / account compromise](playbooks/account-compromise.md)
- [Ransomware — first hour](playbooks/ransomware-first-hour.md)

## Principles
Preserve evidence first, contain before eradicating, communicate early, and document decisions with timestamps.

## Plain-English explanation
A playbook is a **step-by-step checklist** an analyst follows during an incident, so response is fast and consistent even at 3 a.m. and even for a junior analyst.

The order matters: **preserve evidence → contain → eradicate → recover → learn.**

## File-by-file guide
- `playbooks/phishing.md` — Check the email headers/links, find everyone else who got it, block and purge it, reset passwords for anyone who clicked, then hunt for inbox rules attackers create to hide replies.
- `playbooks/malware-endpoint.md` — Isolate the computer in the EDR (so it can't spread), keep the evidence, check if the same malware hash appeared elsewhere, clean it, and watch for reinfection.
- `playbooks/account-compromise.md` — For impossible-travel type alerts: verify with the user through a separate channel, revoke sessions (kicks the attacker out), reset password/MFA, and check mailbox rules and app permissions.
- `playbooks/ransomware-first-hour.md` — The first hour is about stopping spread and protecting backups, not immediately rebuilding. Isolate, preserve the ransom note and logs, involve leadership/legal, and only restore from clean backups after the entry point is closed.

## 30-second interview explanation
> “I documented playbooks for phishing, malware, account compromise and ransomware. Each one follows preserve, contain, eradicate, recover, and close-out with a timeline and root cause. For example, in phishing, resetting one user's password is not enough — you search for all recipients, purge the message, revoke sessions, and hunt for malicious inbox rules.”

## Likely questions — simple answers
- **Contain or eradicate first?** Contain first — stop the bleeding — while preserving evidence.
- **Why revoke sessions, not just reset password?** Attackers often hold a stolen session token; a password reset alone may not kick them out.
- **Why not power off a ransomware host immediately?** You can lose evidence in memory; isolate it from the network first unless instructed otherwise.
