# Task 5: Multi-Factor Sign-In Policy and Rollout

## Step 1 – Sign-in Policy Flowchart

### Purpose
To protect Ghatpath Coach Lines accounts using a second sign-in step.

### Decision Flow

**START**

↓ 

**Rule 1: Emergency Admin**

Is the account emergency-admin?
- Yes → ALLOW and raise an alert.
- No → Continue.

↓

**Rule 2: Service Accounts**

Is it a service account?
- Correct address and modern protocol → ALLOW.
- Valid written exception for old protocol → ALLOW.
- Otherwise → BLOCK.

↓

**Rule 3: Old Mail Protocol**

Is the old mail protocol being used?
- Valid written exception → Continue.
- No valid exception → BLOCK.

↓

**Rule 4: Country Check**

Is the sign-in country outside India?
- Yes, valid matching travel record → Continue.
- Yes, no matching travel record → BLOCK.
- India → Continue.

↓

**Rule 5: Failed Attempts**

Were there 10 or more failed attempts in the last 10 minutes, excluding this attempt, from an unmanaged device?
- Yes → BLOCK.
- No → Continue.

↓

**Rule 6: High-Risk Applications**

Is the application Finance System, Admin Portal or VPN?
- Password + app or passkey on managed device → ALLOW.
- Password + app or passkey on unmanaged device → ASK.
- Weaker method → BLOCK.

↓

**Rule 7: Normal Applications**

- Passkey or password + app → ALLOW.
- Password + SMS on managed device → ALLOW.
- Password + SMS on unmanaged device → ASK.
- Password only → ASK.

↓

**END**

### Important Policy Notes

1. Rules are checked from top to bottom.
2. The first matching rule decides the result.
3. The policy applies to successful and failed sign-ins.
4. Written exceptions must be checked before allowing old protocols.
5. Emergency-admin sign-ins must always generate an alert.

### Unclear Points to Confirm

- How should expired or incomplete travel records be handled?
- How should a managed device be identified?
- How should a written exception be verified?
- What is the exact end date for each exception?