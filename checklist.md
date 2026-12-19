# Task 3 checklist: security log investigation

## Normalise

- [x] Times converted to UTC for all three sources (and checked on the three example times)
- [x] Accounts lower case without spaces or the email domain
- [x] IP addresses without ports, brackets or the proxy
- [x] Actions, outcomes and reasons mapped to one vocabulary
- [x] Exact duplicate rows removed and counted

## Detect

- [x] A baseline: logins per hour and the normal failure rate
- [x] Rules for brute force, spraying, success after failures and unusual access
- [x] Every rule has a threshold, a window and expected false positives
- [x] Hits checked one by one; false positives explained (change calendar, exam rush)

## Explain

- [x] A timeline in UTC with IST beside it
- [x] Every line marked evidence, assumption or unknown
- [x] Affected accounts listed by ID with the action each needs
- [x] Helpdesk tickets matched to log events

## Report

- [x] Incident report PDF from the template
- [x] Containment actions ranked, including what a password reset does not fix
- [x] Logging improvements
- [x] No names, emails or real data; IDs and documentation addresses only
- [x] One public or view-only link with the notebook or spreadsheet and the PDF (`https://github.com/Manthan131106/SS2`)
