# Identity Protection
* This does require Azure AD Premium 2
* Navigate to the  [Identity Protection Pane](https://portal.azure.com/#blade/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/Overview)

## Notes
Clear all old user risk prior to enabling any user risk based policy:  [Scripts to help with this](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Identity%20Protection)
* Old alerts could lead to unexpected behavior when users signs-in.  Ideally all low and medium risk will be cleaned up via script and all high should be reviewed and manually remediated.

Make sure all trusted networks have been identified and created in a trusted name location
* Use the workbook: [Workbook: Impact analysis of risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/workbook-risk-based-policy-impact) to identify non trusted networks that are used by multiple users.  Work with network team to make sure they should be trusted.
* If using Zscaler or some other proxy solution with shared IP egresses, refer to [Entra ID Protection stop false positive risk caused by Zscaler](https://github.com/chadmcox/Azure_Active_Directory/wiki/Entra-ID-Protection-stop-false-positive-risk-caused-by-Zscaler).

## Legacy identity protection policies
* User risk policy - should be turned off
* Sign-in risk policy - should be turned off

[Migrate risk policies to Conditional Access](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies#migrate-risk-policies-to-conditional-access)

## Identity protection MFA registration policy
* Assignments
  * Include: All Users
  * Exclude: Breakglass, Exclusion Group
* Controls
  * Require Azure AD MFA registration
* Enforce policy: On

## Identity protection users at risk detected alerts
* Add users that need to be notified
* Alert on user risk level at or above: Recommended High

## Identity protection weekly digest
* Add users that need to be notified
* Alert on user risk level at or above: Yes

## Identity protection settings
This is something you should use if you have password hash sync enable, included for federated authentication.
* Allow on-premises password change to reset user risk, select enable

# Recommended risk based conditional access policies
This is my current set of recommended risk based conditional access policies

### High user risk block all cloud apps
* Use when self service password reset and password write back is not enabled on Entra ID tenant.
* Use when wanting to provide most protection to the tenant.
* Requires for someone to research and respond to high users risk as they come in. (Usually Security Operations)
* Allow on-premises password change to reset user risk will help with user risk clean up.
* Recommended by CISA

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: All Users  <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | User Risk: high | Block | |  

---

### High user risk require password change
* Use when self service password reset and password write back is enabled on Entra ID tenant. Including in federation environments
* Should only be allowed from trusted or compliant devices.
* User must be registered and enabled for sspr or they are blocked.
* Recommended by CIS
* [Common Conditional Access policy: User risk-based password change](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-policy-risk-user)

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: All Users  <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | User Risk: high | Require password change | Sign-in frequency: Every time |  

---

### High user risk block all cloud apps when using untrusted or not compliant devices
* Should be used when leveraging the require password change policy. This policy will make sure users not on trusted or compliant devices will be blocked from changing their password.
* Requires for someone to research and respond to high users risk as they come in. (Usually Security Operations)
* Allow on-premises password change to reset user risk will help with user risk clean up.

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: All Users  <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | User Risk: high <br /> Device Filter: Include All Devices, <br /> Exclude isCompliant = True or <br /> TrustType = Microsoft Entra hybrid Joined | Block | |  

---

### High sign-in risk block all cloud apps
* Should be used when users are not registered for MFA while using cloud authentication.
* Use when wanting to provide most protection to the tenant.
* Recommended by CISA

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: All Users  <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | Sign-in Risk: high | Block | |  

---

### Medium and High sign-in require MFA all cloud apps
* Should be used when users are registered for MFA while using cloud authentication.
* Is supported when using a federated IDP like Ping, Okta, ADFS, or Duo when enforceMfaByFederatedIdp is set
* Recommended by CIS

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: All Users  <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | Sign-in Risk: high, Medium | Require Multifactor | Sign-in Frequency: Every time |  

---

### Low, Medium and High sign-in risk block register security information
* Use when wanting to provide most protection to the tenant.
* Should be set even with federated authentication to protect poorly managed in cloud accounts like shared mailboxes.
* Goal is to prevent a user from being able to register security information with any kind of sign-in risk.

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: All Users   <br /> Exclude: Guest, BreakGlass  | User actions: <br /> Register Security Information  | Sign-in Risk: low, <br /> medium, <br /> high | Block | |  

---

### Low, medium and high block Microsoft management endpoints
* Use when wanting to provide most protection to the tenant.
* If any chance there is a sign-in risk when a users is trying to manage a component of Microsoft 365 or Azure they should be blocked.
* Will need to work with a peer to clear the risk.
* [Here is the list of applications affected by this policy](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps#microsoft-admin-portals)

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: All users <br /> Exclude: BreakGlass  | Include: Microsoft Admin Portals, <br /> Windows Azure Service Management API | Sign-in Risk: low, <br /> medium, <br /> high | Block |  |  

---

### Low, medium and high sign-in risk block highly privileged role members
* Use when wanting to provide most protection to the tenant.
* **Privileged Role Members** = Directory Roles (Application Administrator,Authentication Administrator,Cloud Application Administrator,Conditional Access Administrator,Exchange Administrator,Global Administrator,Helpdesk Administrator,Hybrid Identity Administrator,Password Administrator,Privileged Authentication Administrator,Privileged Role Administrator,Security Administrator,SharePoint Administrator,User Administrator)
* Include the directory sync account - Directory Role (Directory Sync Account)
* Will need to work with a peer to clear the risk.

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: Role - privileged roles   <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | Sign-in Risk: low, medium, high | Block | Sign-in frequency: Every time |  
 
---

### Block privileged role members when user risk is low, medium and high

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: Role - privileged roles   <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | User Risk: low, medium, high | Block |  Sign-in frequency: Every time |  

 **Prereq:** Identity Protection Requires P2 License

 **Comment:** Microsoft incident response team says that it is common to see bad actors elevate into a role, usually from a IP/location that is flagged as risky and perform action that triggers user risk.  This conditional access policy will make sure to block the privileged role member if any user risk is detected.
 
 **Log Analytics Queries (KQL) against AAD Signin Logs**
 
---

### Block directory sync account when sign in risk is low, medium and high

| Users | Cloud Apps or Actions | Conditions | Grant | Session |
| --------------------- | --------------------- | --------------------- | --------------------- | --------------------- |
| Include: Role - Directory Sync Account   <br /> Exclude: BreakGlass  | Include: All Cloud Apps  | Sign-in Risk: low, <br /> medium, <br /> high | Block | |  

 **Prereq:** Identity Protection Requires P2 License

 **Comment:** The directory sync account is often used to compromise azure ad.  This conditional access policy makes sure the account cannot be used if any risk is detected during sign-in.
 
 **Log Analytics Queries (KQL) against AAD Signin Logs**
  * [Possible impact if directory sync account is blocked due to all sign-in risk](https://github.com/chadmcox/Azure_Active_Directory/blob/master/Log%20Analytics/Conditional%20Access%20Policy/Privileged%20Role%20Members/Possible%20impact%20if%20directory%20sync%20account%20is%20blocked%20due%20to%20all%20sign-in%20risk.kql)
 
---


