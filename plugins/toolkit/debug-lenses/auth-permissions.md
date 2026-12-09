---
id: auth-permissions
name: Auth or permissions
summary: The user, session or role is not what the code assumes at that moment.
suspect_when: It affects some roles or accounts, appears after being idle, shows as 401/403/404, data from the wrong account appears, or a device permission (camera, microphone, location, notifications) is refused without the user ever being asked.
---

## What this lens suspects
Expired or refreshed tokens, sessions that differ between tabs or devices,
role checks in one layer but not another, row-level security policies, cookie
scope (domain, `SameSite`, `Secure`), middleware ordering, and requests made
before auth has loaded.

For a device permission, the host that hosts the app (a browser, an Electron or
mobile shell, a launcher, the OS) decides, usually from what the app declares:
a manifest field, an entitlement, an `Info.plist` key, a feature or permissions
policy. A field left out falls back to a default, and that default can quietly
mean "never ask". Then nothing reaches the app's own error path but a refusal,
and fixing the app's wording or retry changes nothing.

## Where to look
- Which identity the failing request carries, compared with the one that works
- Every permission check on the path (UI, API, database policy), and whether they agree
- Token refresh and session expiry handling
- Code that runs before the session has loaded (initial render, SSR)
- For a device permission: the host's own permission handler, and every input
  it reads, traced back to the app's declared metadata, including how a missing
  field defaults

## Probes
- Repeat the failing step as an admin or owner. If this is the cause, it works.
- Clear cookies, or let the token expire, just before the step.
- Log the resolved user and role at each layer for the failing request (redact tokens).
- For a device permission: run the host's own decision function on the app's
  real declared metadata (often a pure function with tests beside it). If this
  is the cause, it says no, and says yes once the missing field is set.

## Signs it isn't this
It fails the same way for every role, including the most privileged.

**Security note:** if this lens finds that a user can see or change data they
shouldn't, treat it as a security issue. Flag it to the user straight away, not
just in the ranking.
