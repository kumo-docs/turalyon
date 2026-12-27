---
title: Overview
description: Sync users from an LDAP server into Turalyon and authenticate them against LDAP.
keywords: [LDAP, sync, authentication]
authors: [WindSpiritSR]
---

Turalyon can sync users from an LDAP server into Turalyon and use the LDAP server to authenticate them. Sync can also run on a schedule (e.g. via cron).

## How Turalyon works with LDAP

1. **Sync:** Turalyon connects to the LDAP server and reads user attributes (e.g. `uidNumber`, `uid`, `cn`, `gidNumber`, `mail`, `email`, `telephoneNumber`, `mobile`, `registeredAddress`, `postalAddress`). It creates corresponding Turalyon accounts and stores them in the database.

2. **Authentication:** Turalyon does not store or sync LDAP passwords. When a synced user signs in, Turalyon checks the password against the LDAP server. Application-level settings (e.g. failed sign-in limit, captcha) still apply to LDAP sign-ins.

3. **Identity:** Turalyon uses `uid` as the unique user identifier. Ensure every LDAP user has a unique `uid`.

After sync, Turalyon user records are independent: changes in Turalyon do not update LDAP, and changes in LDAP (except password) do not automatically update the Turalyon user. Password checks always go to LDAP.
