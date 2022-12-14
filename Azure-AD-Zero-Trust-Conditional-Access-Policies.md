# Zero Trust Conditional Access Policies

## Require MFA when sign-in risk is medium or high
Protection Level: Starting
### Log Analytics Query
```
SigninLogs
| where TimeGenerated > ago(14d) and ResultType == 0
| where RiskLevelDuringSignIn in ("high","medium")
| project AppDisplayName, UserPrincipalName, RiskLevelAggregated, RiskLevelDuringSignIn, RiskState, RiskDetail, RiskEventTypes_V2, ConditionalAccessStatus, AuthenticationRequirement, Category
```
### Conditional Access Policy Settings
* Start Here
## Always require MFA from untrusted networks
Protection Level: Starting
### Log Analytics Query
```
AADNonInteractiveUserSignInLogs
| union SigninLogs
| where TimeGenerated > ago(14d)
| where NetworkLocationDetails !contains "trustedNamedLocation" and UserType <> "Guest"
| where ResultType == 0 and AuthenticationRequirement == "singleFactorAuthentication"
| where AppDisplayName  <> "Windows Sign In" and AppDisplayName <> "Microsoft Authentication Broker" and AppDisplayName <> 'Microsoft Account Controls V2'
| extend TrustedLocation = tostring(iff(NetworkLocationDetails contains 'trustedNamedLocation', 'trustedNamedLocation',''))
| distinct AppDisplayName,UserPrincipalName,ConditionalAccessStatus,AuthenticationRequirement, TrustedLocation, Category
| summarize apps=make_list(AppDisplayName) by UserPrincipalName,ConditionalAccessStatus,AuthenticationRequirement, TrustedLocation, Category
```
### Conditional Access Policy Settings
* Start Here
## Block clients that do not support modern authentication
Protection Level: Starting
### Log Analytics Query
```
AADNonInteractiveUserSignInLogs
| union SigninLogs
| where TimeGenerated > ago(14d) and ResultType == 0
| extend ClientAppUsed = iff(isempty(ClientAppUsed) == true, "Unknown", ClientAppUsed)  
| extend isLegacyAuth = case(ClientAppUsed contains "Browser", "No", ClientAppUsed contains "Mobile Apps and Desktop clients", "No", ClientAppUsed contains "Exchange ActiveSync", "Yes", ClientAppUsed contains "Exchange Online PowerShell","Yes", ClientAppUsed contains "Unknown", "Unknown", "Yes") 
| where isLegacyAuth == "Yes"
| distinct   UserDisplayName, UserPrincipalName, AppDisplayName, ClientAppUsed, isLegacyAuth, UserAgent, Category
```
### Conditional Access Policy Settings
* Start Here
## High risk users must change password
Protection Level: Starting
### Log Analytics Query
```
SigninLogs
| where TimeGenerated > ago(14d)
| where RiskState == "atRisk" and RiskLevelAggregated == "high"
| project AppDisplayName, UserPrincipalName, RiskLevelAggregated, RiskLevelDuringSignIn, RiskState, RiskDetail,IsRisky, RiskEventTypes_V2,MfaDetail,ConditionalAccessStatus,AuthenticationRequirement,ResultType
```
### Conditional Access Policy Settings
* Start Here
## Require approved apps on mobile devices
## Require app protection on mobile devices
## Require MFA when sign-in risk is low, medium, or high
Protection Level: Enterprise
### Log Analytics Query
```
SigninLogs
| where TimeGenerated > ago(14d) and ResultType == 0
| where RiskLevelDuringSignIn in ("high","medium","low")
| project AppDisplayName, UserPrincipalName, RiskLevelAggregated, RiskLevelDuringSignIn, RiskState, RiskDetail, RiskEventTypes_V2, ConditionalAccessStatus, AuthenticationRequirement, Category
```
### Conditional Access Policy Settings
* Start Here
## Require compliant PCs and mobile devices for Office 365
Protection Level: Enterprise
### Log Analytics Query
```
let office = (externaldata(defaultappid:string)[@"https://raw.githubusercontent.com/chadmcox/Azure_Active_Directory/master/Applications/o365list.txt"]
with(format="txt"));
AADNonInteractiveUserSignInLogs
| union SigninLogs
| where TimeGenerated > ago(14d) and ResultType == 0 and AppId in (office) and UserType <> "Guest"
| extend trustType = tostring(DeviceDetail_dynamic.trustType)
| extend isCompliant = tostring(DeviceDetail_dynamic.isCompliant)
| extend deviceName = tostring(DeviceDetail_dynamic.displayName)
| extend os = tostring(DeviceDetail_dynamic.operatingSystem)
| extend TrustedLocation = tostring(iff(NetworkLocationDetails contains 'trustedNamedLocation', 'trustedNamedLocation',''))
| where isCompliant <> 'true' and trustType <> "Hybrid Azure AD joined"
| distinct UserPrincipalName, os, deviceName, trustType, isCompliant, ConditionalAccessStatus, TrustedLocation, AppDisplayName
```
### Conditional Access Policy Settings
* Start Here
## No Persistent Browser and 1 Hour Session for Unmanaged Devices
Protection Level: Enterprise
### Log Analytics Query
```
SigninLogs
| where TimeGenerated > ago(14d) and ResultType == 0 and UserType <> "Guest"
| extend trustType = tostring(DeviceDetail.trustType)
| extend isCompliant = tostring(DeviceDetail.isCompliant)
| extend deviceName = tostring(DeviceDetail.displayName)
| extend os = tostring(DeviceDetail.operatingSystem)
| extend TrustedLocation = tostring(iff(NetworkLocationDetails contains 'trustedNamedLocation', 'trustedNamedLocation',''))
| where isCompliant <> 'true' and trustType <> "Hybrid Azure AD joined" and ClientAppUsed == "Browser"
| distinct UserPrincipalName, os, deviceName, trustType, isCompliant, TrustedLocation
```
### Conditional Access Policy Settings
* Start Here
## Always require MFA
## Block when sign-in risk is high
## Block when user risk is high
## Require privileged user to MFA
Protection Level: Starting
### Log Analytics Query
```
//This query requires Azure AD Privileged Identity Management is being used to elevate users into roles
let privroles = pack_array("Application Administrator","Authentication Administrator","Cloud Application Administrator","Conditional Access Administrator","Exchange Administrator","Global Administrator","Helpdesk Administrator","Hybrid Identity Administrator","Password Administrator","Privileged Authentication Administrator","Privileged Role Administrator","Security Administrator","SharePoint Administrator","User Administrator"
);
let privusers = AuditLogs
| where TimeGenerated > ago(60d) and ActivityDisplayName == 'Add member to role completed (PIM activation)' and Category == "RoleManagement" | extend Caller = tostring(InitiatedBy.user.userPrincipalName) | extend Role = tostring(TargetResources[0].displayName) | where Role in (privroles) | distinct Caller;
SigninLogs | where TimeGenerated > ago(14d) and UserPrincipalName in~ (privusers) and ResultType == 0 and AuthenticationRequirement == "singleFactorAuthentication" | where AppDisplayName  <> "Windows Sign In" and AppDisplayName <> "Microsoft Authentication Broker" and AppDisplayName <> 'Microsoft Account Controls V2' | distinct AppDisplayName,UserPrincipalName,ConditionalAccessStatus,AuthenticationRequirement, Category

//This query requires Microsoft Sentinel UEBA and the IdentityInfo table to be populated

```
### Conditional Access Policy Settings
* Start Here
## Block privileged user if sign-in risk is low, medium or high
Protection Level: Starting
### Log Analytics Query
```
//This query requires Azure AD Privileged Identity Management is being used to elevate users into roles
let privroles = pack_array("Application Administrator","Authentication Administrator","Cloud Application Administrator","Conditional Access Administrator","Exchange Administrator","Global Administrator","Helpdesk Administrator","Hybrid Identity Administrator","Password Administrator","Privileged Authentication Administrator","Privileged Role Administrator","Security Administrator","SharePoint Administrator","User Administrator");
let privusers = AuditLogs | where TimeGenerated > ago(60d) and ActivityDisplayName == 'Add member to role completed (PIM activation)' and Category == "RoleManagement" | extend Caller = tostring(InitiatedBy.user.userPrincipalName) | extend Role = tostring(TargetResources[0].displayName) | where Role in (privroles) | distinct Caller;
SigninLogs | where TimeGenerated > ago(14d) and UserPrincipalName in~ (privusers) and RiskLevelDuringSignIn in ("high","medium","low") | project AppDisplayName, UserPrincipalName, RiskLevelAggregated, RiskLevelDuringSignIn, RiskState, RiskDetail, RiskEventTypes_V2, ConditionalAccessStatus, AuthenticationRequirement, Category

//This query requires Microsoft Sentinel UEBA and the IdentityInfo table to be populated

```
### Conditional Access Policy Settings
* Start Here
## Block Directory Sync Role Accounts from signing in from non trusted networks
Protection Level: Starting
### Log Analytics Query
```
AADNonInteractiveUserSignInLogs
| union SigninLogs
| where TimeGenerated > ago(14d) 
| where UserPrincipalName startswith "Sync_"
| extend TrustedLocation = tostring(iff(NetworkLocationDetails contains 'trustedNamedLocation', 'trustedNamedLocation','')) 
| distinct IPAddress, TrustedLocation, UserPrincipalName
```
### Conditional Access Policy Settings
* Start Here
## Require guest to MFA for High and Medium Sign-in Risk
Protection Level: Starting
### Log Analytics Query
```
SigninLogs
| where TimeGenerated > ago(14d) and UserType == "Guest" and ResultType == 0
| where RiskLevelDuringSignIn in ("high","medium")
| distinct AppDisplayName,UserPrincipalName,ConditionalAccessStatus,AuthenticationRequirement,Category,RiskLevelDuringSignIn,RiskDetail
| summarize apps=make_list(AppDisplayName) by UserPrincipalName,ConditionalAccessStatus,AuthenticationRequirement, RiskLevelDuringSignIn,RiskDetail
```
### Conditional Access Policy Settings
* Start Here
## Require guest to MFA
Protection Level: Starting
### Log Analytics Query
```
SigninLogs
| where TimeGenerated > ago(14d) and UserType == "Guest"
| where ResultType == 0 and AuthenticationRequirement == "singleFactorAuthentication"
| distinct AppDisplayName,UserPrincipalName,ConditionalAccessStatus,AuthenticationRequirement,Category
| summarize apps=make_list(AppDisplayName) by UserPrincipalName,ConditionalAccessStatus,AuthenticationRequirement, Category
```
### Conditional Access Policy Settings
* Start Here
## Block access to SharePoint Online from apps on unmanaged devices
Protection Level: Starting
### Log Analytics Query
```
SigninLogs
| where TimeGenerated > ago(14d) and ResultType == 0 and UserType <> "Guest" and AppDisplayName == "Office 365 SharePoint Online"
| extend trustType = tostring(DeviceDetail.trustType)
| extend isCompliant = tostring(DeviceDetail.isCompliant)
| extend deviceName = tostring(DeviceDetail.displayName)
| extend os = tostring(DeviceDetail.operatingSystem)
| extend TrustedLocation = tostring(iff(NetworkLocationDetails contains 'trustedNamedLocation', 'trustedNamedLocation',''))
| where isCompliant <> 'true' and trustType <> "Hybrid Azure AD joined" and ClientAppUsed <> "Browser"
| distinct UserPrincipalName, os, deviceName, trustType, isCompliant, TrustedLocation, AppDisplayName
```
### Conditional Access Policy Settings
* Start Here
## Use app-enforced Restrictions for browser access to Sharepoint Online
## Block Exchange Active Sync
Protection Level: Starting
### Log Analytics Query
```
AADNonInteractiveUserSignInLogs
| union SigninLogs
| where TimeGenerated > ago(14d)
| where ClientAppUsed contains "Exchange ActiveSync"
| distinct   UserDisplayName, UserPrincipalName, AppDisplayName, ClientAppUsed, UserAgent, Category
```
### Conditional Access Policy Settings
* Start Here
## Monitor traffic from Unmanaged Devices using monitor only app control
## Block download of files labeled with sensitive or classified from unmanaged devices using block downloads app control
## Block download of files labeled classified from all devices
