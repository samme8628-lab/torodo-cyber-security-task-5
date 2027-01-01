# New sign-in policy for Ghatpath Coach Lines (draft 3)

The policy looks at each sign-in and gives one answer: **allow**, **ask** (ask for a second step now) or **block**. Use the rules from top to bottom. The first rule that fits decides.

1. `emergency-admin`: **allow**, and raise an alert every time.
2. Service accounts: **allow** only from their own address (svc-backup 203.0.113.10, svc-sms 203.0.113.11, svc-scanner 203.0.113.12) and only with a modern protocol. With the old protocol, only until the end date of a written exception (the end date is the last allowed day). Otherwise **block**.
3. The old mail protocol cannot ask for a second step: **block**, unless a written exception has not ended.
4. A country other than India: **block**, unless the travel list has the account, the day and the country.
5. If an account had 10 or more failed tries in the last 10 minutes (not counting this one), and the device is not managed: **block**.
6. High apps (Finance System, Admin Portal, VPN): `password+app` or `passkey` on a managed device: **allow**. `password+app` or `passkey` on another device: **ask**. Anything weaker: **block**.
7. Normal apps: `passkey` or `password+app`: **allow**. `password+sms`: **allow** on a managed device, otherwise **ask**. `password` only: **ask**.

The policy runs for successful and failed sign-ins in the same way.

## What the security lead wants

- A test of this draft on four weeks of real sign-ins **before** it is switched on. Who would have been stopped at work?
- Nobody is locked out on the first morning. Depot staff share computers, and some have no smartphone.
- A second step that cannot be given away on the phone, at least for Finance and IT.
- A safe answer when someone calls and says: "I have a new phone, please reset my second step."
