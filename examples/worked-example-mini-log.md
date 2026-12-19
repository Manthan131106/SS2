# Worked example: a 16-line log from a different system

This example uses **TiffinQ**, a fictional canteen pre-order app, not the Vidyanta portal. It shows the method from raw
lines to findings in miniature. Your task needs the same steps on a much bigger, messier file.

## The raw lines

```text
time_utc,user,ip,event,result
2026-09-02T04:58:10Z,ravi.k,192.0.2.44,login,ok
2026-09-02T05:02:31Z,anita.m,198.51.100.210,login,fail
2026-09-02T05:02:33Z,deepak.s,198.51.100.210,login,fail
2026-09-02T05:02:36Z,leela.p,198.51.100.210,login,fail
2026-09-02T05:02:38Z,omar.f,198.51.100.210,login,fail
2026-09-02T05:02:41Z,priya.n,198.51.100.210,login,fail
2026-09-02T05:02:44Z,sunil.r,198.51.100.210,login,ok
2026-09-02T05:02:47Z,tara.v,198.51.100.210,login,fail
2026-09-02T05:03:55Z,sunil.r,198.51.100.210,change_upi_id,ok
2026-09-02T05:04:10Z,sunil.r,198.51.100.210,logout,ok
2026-09-02T05:30:02Z,meena.j,192.0.2.61,login,fail
2026-09-02T05:30:20Z,meena.j,192.0.2.61,login,fail
2026-09-02T05:30:41Z,meena.j,192.0.2.61,login,ok
2026-09-02T06:15:00Z,sunil.r,192.0.2.88,login,ok
2026-09-02T06:16:12Z,sunil.r,192.0.2.88,support_ticket,ok
2026-09-02T06:16:12Z,sunil.r,192.0.2.88,support_ticket,ok
```

## Step 1: normalise

Line numbers below count the header as line 1, like a spreadsheet. Times are already UTC here. The last two lines are
identical (a duplicate): 15 events, not 16. Results use `ok` and
`fail`; we map them to `success` and `failure`.

## Step 2: apply rules

- **Spraying rule** (one address, 5+ accounts, 30 minutes, failure rate above 80%): `198.51.100.210` failed on 6
  accounts in 16 seconds and succeeded once (86% failures). Hit.
- **Success after failures**: `sunil.r` logged in from that same address in the middle of the spray. Hit.
- **Brute-force rule** (5+ failures on one account): no hits. `meena.j` failed twice then succeeded from her usual
  address: a typo, not an attack.

## Step 3: timeline (IST = UTC + 5:30)

| Time (IST) | What happened | Evidence or assumption | Confidence |
|---|---|---|---|
| 10:32:31-10:32:47 | 7 login attempts on 7 accounts from 198.51.100.210, 6 failed | Evidence (lines 3-9) | High |
| 10:32:44 | Successful login to sunil.r from the same address | Evidence (line 8) | High |
| 10:32:44 | The password was guessed in the spray | Assumption: same address, inside the burst | Medium |
| 10:33:55 | UPI ID changed on sunil.r: refunds could go to the attacker | Evidence (line 10) | High |
| 11:45:00 | The real Sunil logs in from his usual address and opens a ticket | Evidence (lines 15-16) | High |
| | Whether any refund was paid to the new UPI ID | Unknown: needs the payments log | |

## Step 4: findings and actions

1. **Compromised account sunil.r** (High): reset the password, end all sessions, restore the UPI ID, check refunds.
2. **Spraying from 198.51.100.210** (Medium): block temporarily; add a per-address limit across accounts.
3. **Detection gap**: the UPI change raised no alert. Recommend an alert and a confirmation message for payment
   detail changes.
4. **Logging gap**: the log does not say which UPI ID was set; add old and new values, masked.
