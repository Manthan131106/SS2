# Detection patterns for login attacks

A detection rule turns a question ("is someone guessing passwords?") into a filter you can run again. Each rule needs a
**pattern**, **fields**, a **threshold**, a **time window**, and a note on **what else could match** (false positives).
MITRE ATT&CK names in brackets are for further reading.

## Brute force (password guessing) [T1110.001]

Many failed logins for **one account**, usually from one address, close together.

- Signals: failures per account per address per 10 minutes; `account_lock` events; scripted user agents.
- Starter threshold: 10 or more failures for one account from one address within 10 minutes.
- Looks similar: a user who forgot a new password; a service account still using an old password after a change
  (check `change-calendar.csv`).

## Password spraying [T1110.003]

A few common passwords tried against **many accounts**, slowly, so no single account locks.

- Signals: one address (or a group of addresses of the same type) failing on many **different** accounts; a very low
  success rate; many attempts on accounts that do not exist.
- Starter threshold: one address with failures on 10 or more distinct accounts within 30 minutes **and** a failure rate
  above 90%.
- Looks similar: a shared address such as campus Wi-Fi during a busy login time. There the success rate is high and the
  failures are spread across real users. The failure-rate condition exists for exactly this case.
- Spraying often moves between addresses to stay under per-address limits. Group by network type (`ip-context.csv`) as
  well as by single address.

## Credential stuffing [T1110.004]

Username and password pairs leaked from other websites, tried one pair per account. In logs it can look like spraying,
but the success rate is usually higher because the passwords were real somewhere. Logs never contain passwords, so you
often cannot tell stuffing from spraying: say so as an assumption, not a fact.

## Success after failures

The most important rule: a **successful** login from an address (or address group) that was just failing on other
accounts. That success is likely a compromised account [T1078, valid accounts].

- Starter rule: a success from an address that had spraying or brute-force failures within the previous 2 hours.

## Unusual access and high-risk actions

- A login from a network **type** the account has never used before (hosting, VPN, another country).
- High-risk actions soon after an unusual login: profile changes (phone, email), API token creation, large exports
  [T1098, account manipulation].
- "Impossible travel": two logins far apart in a time too short to travel. With VPNs and mobile carriers this is weak
  evidence on its own: treat it as a question for the user, not a conclusion.
- Large exports: compare the row count with the account's normal work and with the change calendar.

## Writing a rule well

| Part | Example |
|---|---|
| Name | SP-1 Password spraying from one address |
| Logic in plain words | One source address fails on 10+ distinct accounts within 30 minutes with a failure rate above 90% |
| Fields | time_utc, ip, account, action, outcome |
| Threshold and window | 10 accounts, 30 minutes, 90% |
| Expected false positives | Campus Wi-Fi during exam logins (fails the 90% condition) |
| Result | hits, true positives, false positives, what you changed after looking |

Run each rule, look at every hit, and tune. A rule that fires on the exam rush every day will be ignored by the person
on duty.
