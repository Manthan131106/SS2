# Vidyanta portal log sources (read before you normalise)

The security team exported three days of login-related events, **16 to 18 November 2026 (IST)**, from three systems into
one file: `data/auth-events.csv`. Each system writes its own format. Nothing in the file has been cleaned.

All people, accounts and addresses are fictional. IP addresses come from the ranges reserved for documentation
(192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 and 2001:db8::/32), so they never point at a real network.

## Columns

| Column | Meaning |
|---|---|
| `event_time` | When it happened, in the source's own format (see below) |
| `source` | `web` (portal website and API), `mobile` (Vidyanta app API) or `sso` (single sign-on for the marks system) |
| `account` | The account the event is about, in the source's own style |
| `src_ip` | The client address, in the source's own style |
| `action` | What was attempted (source vocabulary) |
| `outcome` | How it ended (source vocabulary) |
| `reason` | Why it failed, if it failed (source vocabulary) |
| `user_agent` | Browser or app string sent by the client |
| `detail` | Extra facts for some actions (rows exported, field changed, token name) |

## Formats by source

| | web | mobile | sso |
|---|---|---|---|
| Time | ISO 8601 in UTC: `2026-11-16T03:30:12Z` | ISO 8601 with offset: `2026-11-16T09:00:12+05:30` | `16/11/2026 09:00:12`, day first, India time (IST, UTC+05:30) with no offset written |
| Account | `stu-1043` | upper case, sometimes with spaces: ` STU-1043 ` | `fac-227@vidyanta.example` |
| IP | `203.0.113.41`, or `client, proxy` when the request came through the college proxy | `198.51.100.23:51514` (with port), IPv6 `2001:db8:4f00:2c1::51`, or `[2001:db8:...]:443` | plain address |
| Outcome | `success`, `failure`, `blocked` | `OK`, `FAIL`, `BLOCKED` (some in lower case) | `1` success, `0` failure, `9` blocked |

The three time examples above are the same moment.

## Action names

| Meaning | web | mobile | sso |
|---|---|---|---|
| Password login | `login` | `LOGIN` | `AUTH` |
| Logout | `logout` | `LOGOUT` | `AUTH_END` |
| Session kept alive | `session_refresh` | `TOKEN_REFRESH` | |
| Account locked by the system | `account_lock` | `ACCOUNT_LOCKED` | `AUTH_LOCK` |
| Account unlocked by IT | `account_unlock` | | |
| Address blocked by the rate limit | `rate_limit` | | |
| Password reset asked / done | `password_reset_request` / `password_reset_complete` | `PWD_RESET_REQ` / `PWD_RESET_DONE` | |
| Profile changed | `profile_update` | `PROFILE_UPDATE` | |
| Report exported | `report_export` | | `EXPORT` |
| API token created / used | `api_token_create` / `api_call` | | |

## Failure reasons

| Meaning | web | mobile | sso |
|---|---|---|---|
| Wrong password | `bad_password` | `BAD_CREDENTIALS` | `E101` |
| Account does not exist | `unknown_account` | `BAD_CREDENTIALS` (the app does not tell the two apart) | `E102` |
| Account is locked | `locked` | `LOCKED` | `E105` |
| Address is rate limited | `rate_limited` | `RATE_LIMITED` | `E109` |

## Controls already in place

- **Account lock**: 5 failed logins for one account within 15 minutes lock it for 15 minutes (`account_lock`). Attempts
  during the lock are logged with outcome blocked, reason locked.
- **Rate limit (web only)**: 30 failed logins from one address within 10 minutes block that address for 10 minutes
  (`rate_limit`).
- **MFA**: only admins and a few faculty members have it (see `data/accounts.csv`).
- **API tokens**: faculty can create tokens for tools that read student lists. Tokens do not expire and are not
  revoked when the password changes.

## Known quirks

- The log shipper sometimes sends the same line twice. Exact duplicate rows are copies, not two events.
- The portal was restarted for patching on 18 Nov (change CHG-1151). Expect a short gap.
- The college reverse proxy (`192.0.2.30`) adds itself to `X-Forwarded-For`: the first address is the client.
- `account` can hold names that are not real accounts (people mistype, attackers guess).

## Other files

- `data/accounts.csv`: every account, its role, programme or department, and whether MFA is on. No names: IDs only.
- `data/ip-context.csv`: what each address range is (campus Wi-Fi, home broadband, mobile, hosting, VPN).
- `data/change-calendar.csv`: approved changes in the period.
- `data/helpdesk-tickets.csv`: what users reported.
- `data/warm-up-sample.csv`: 12 clean rows to practise on first.
