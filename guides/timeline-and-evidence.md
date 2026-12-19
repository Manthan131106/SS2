# Building a timeline and separating evidence from assumptions

## The timeline

1. Pick the events that matter: the attack, what the attacker did after getting in, what the real users and IT did, and
   the controls that fired.
2. Use **one time zone** for the whole timeline (UTC is safest) and add IST in a second column for the readers here.
3. Give every line its source: the CSV row number(s) or a query that finds them.
4. Keep it short: 15 to 30 lines. Put bulk events in one line.

The examples below use the TiffinQ log from `examples/worked-example-mini-log.md`, not your data:

| Time (UTC) | Time (IST) | What happened | Evidence | Evidence or assumption | Confidence |
|---|---|---|---|---|---|
| 2026-09-02 05:02:31-05:02:47 | 02 Sep 10:32:31-10:32:47 | 7 login attempts on 7 accounts from 198.51.100.210, 6 failed | lines 3-9 | Evidence | High |
| 2026-09-02 05:02:44 | 02 Sep 10:32:44 | sunil.r logs in from the same address during the burst | line 8 | Evidence | High |
| 2026-09-02 05:03:55 | 02 Sep 10:33:55 | sunil.r's UPI ID is changed from that address | line 10 | Evidence | High |

## Evidence, assumption or unknown

| Type | Meaning | Example wording |
|---|---|---|
| **Evidence** | The log shows it directly | "The log shows a successful login to sunil.r from 198.51.100.210 at 05:02:44 UTC." |
| **Assumption** | A reasonable reading the log does not prove | "We assume the password was guessed in the spray, because the login came from the spraying address in the same minute." |
| **Unknown** | The log cannot answer it | "The log does not show the new UPI ID or whether any payment went to it." |

Good reports say which is which, every time. Write "the log shows", "we assume ... because ...", and "we do not know".

## Confidence

- **High**: several independent records agree (login, then export, then a helpdesk ticket).
- **Medium**: one clear record, or a strong pattern without a second source.
- **Low**: a weak pattern that has innocent explanations (for example a VPN login).

## Questions that turn assumptions into evidence

- Ask the user (by phone or in person, not by email to a possibly compromised account): "Were you travelling? Did you use
  a VPN?"
- Check other systems: email logs for the "export complete" message, file storage for the export, the API token list.
- Check the change calendar and helpdesk tickets before calling anything malicious.
