# Task 5: Multi-Factor Sign-In Policy and Rollout

## Step 2 – Sign-in Analysis

The sign_ins.csv file contains 10,362 sign-in records.

### Sign-ins by Method

| Method | Count |
|---|---:|
| Password | 5546 |
| Password + SMS | 3198 |
| Password + App | 1296 |
| Passkey | 322 |

### Sign-ins by Application

| Application | Count |
|---|---:|
| Mail | 4141 |
| Roster | 2178 |
| Booking Console | 1623 |
| Bus Tracking | 1202 |
| VPN | 825 |
| Finance System | 221 |
| Admin Portal | 172 |

### Sign-ins by Country

| Country | Count |
|---|---:|
| India | 9696 |
| Other | 651 |
| Nepal | 8 |
| Singapore | 7 |

### Observations

1. Password-only sign-ins are the most common method.
2. Mail has the highest number of sign-ins.
3. India accounts for most sign-ins.
4. Password + App and passkey are used less frequently.
5. The company should improve second-step protection, especially for sensitive applications.

### Conclusion

The analysis shows that password-only sign-ins are widely used. Multi-factor authentication can improve account security and reduce unauthorised access.
## 3. Foreign sign-ins and travel verification

Compared foreign sign-ins with the approved travel records using account, date and country.

| Country | Account | Sign-ins | Travel status |
|---|---|---:|---|
| Nepal | GCL172 | 8 | Matched |
| Singapore | GCL166 | 7 | Matched |
| Other | 40 accounts | 651 | No matching travel |

### Findings

- GCL172 had 8 Nepal sign-ins between 16 and 20 November 2026, matching the approved travel record.
- GCL166 had 7 Singapore sign-ins between 23 and 27 November 2026, matching the approved travel record.
- 651 sign-ins from the country label `Other` had no matching travel record. These occurred on 24 November 2026.
- Of these 651 sign-ins, 650 failed and 1 succeeded. The successful sign-in was for GCL183.

### Policy conclusion

Under Rule 4, sign-ins from countries other than India must be blocked unless the account, date and country match an approved travel record. Therefore, the 651 `Other` sign-ins should be blocked. The 15 travel-matched sign-ins pass the travel check but remain subject to the other policy rules.
## 4. Analysis of sign-ins on 24 November 2026

The account with the highest number of sign-in attempts was **GCL140**, with 339 attempts.

- Failed attempts: 336
- Successful attempts: 3

The three successful sign-ins were:

| Time | Application | Managed device |
|---|---|---|
| 06:37:02 | Roster | No |
| 09:22:35 | Bus Tracking | Yes |
| 09:24:06 | Roster | Yes |

All three successful sign-ins used password-only authentication.

**Finding:** GCL140 had unusually high sign-in activity. The first successful sign-in was from an unmanaged device. This activity should be investigated. Under the proposed policy, password-only sign-ins to normal applications require a second step, and repeated failed attempts from an unmanaged device may be blocked when the Rule 5 threshold is reached.
## 5. Second-step choices for three staff groups

Based on the staff information and available second-step options, the following choices are recommended.

| Staff group | Recommended second step | Reason |
|---|---|---|
| Call centre | Code app | Most staff have smartphones. It is free and works on shared computers. Printed one-time codes can be provided as a backup for staff without smartphones. |
| Depots | Printed one-time codes | Some depot staff do not have smartphones and many use shared computers. This option does not require a smartphone. |
| Finance and IT | Security key | Provides stronger protection because it cannot be tricked out of a person. It is suitable for sensitive accounts and shared-computer environments. |

**Security considerations:**

- SMS codes and code-app codes can be tricked out of a person, so they should not be the primary choice for Finance and IT.
- Printed one-time codes must be stored securely and should not be shared.
- Security keys have an upfront cost of ₹1,900 per person.
- Staff should receive training and a safe recovery process before enforcement begins.

## 6. Sign-in policy rules and 20 test decisions

### Five policy rules

1. Emergency-admin sign-ins are allowed and generate an alert.
2. Service accounts are allowed only from their registered address using a modern protocol, unless a written exception is still valid.
3. Sign-ins from countries other than India are blocked unless there is a matching travel approval. Old mail protocols are blocked unless a valid written exception exists.
4. High-security applications (Finance System, Admin Portal and VPN) require password+app or passkey. On managed devices these are allowed; on unmanaged devices they require a second step. Weaker methods are blocked.
5. For normal applications, passkey and password+app are allowed. Password+SMS is allowed on managed devices and requires a second step on unmanaged devices. Password-only requires a second step. Ten or more previous failed attempts within ten minutes from an unmanaged device cause a block.

### Manual decisions for 20 sign-ins

| No. | Account | Application | Method | Managed device | Decision |
|---:|---|---|---|---|---|
| 1 | GCL080 | Mail | password | Yes | ASK |
| 2 | GCL104 | Roster | password+sms | No | ASK |
| 3 | GCL111 | Mail | password+sms | No | ASK |
| 4 | GCL130 | Mail | password | No | ASK |
| 5 | GCL088 | Roster | password+sms | Yes | ALLOW |
| 6 | GCL141 | Bus Tracking | password+sms | Yes | ALLOW |
| 7 | GCL028 | Mail | password+sms | Yes | ALLOW |
| 8 | GCL051 | Booking Console | password+sms | Yes | ALLOW |
| 9 | GCL142 | Mail | password+app | No | ALLOW |
| 10 | GCL048 | Mail | password | Yes | ASK |
| 11 | GCL092 | Roster | password | Yes | ASK |
| 12 | GCL092 | Roster | password | Yes | ASK |
| 13 | GCL024 | Booking Console | password+sms | Yes | ALLOW |
| 14 | GCL136 | Roster | password | No | ASK |
| 15 | GCL138 | Mail | password | No | ASK |
| 16 | GCL093 | Roster | password | No | ASK |
| 17 | GCL088 | Mail | password+sms | Yes | ALLOW |
| 18 | GCL022 | Booking Console | password | Yes | ASK |
| 19 | GCL041 | Mail | password | No | ASK |
| 20 | GCL059 | Booking Console | password+sms | Yes | ALLOW |

