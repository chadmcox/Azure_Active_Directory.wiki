## Legacy Authentication

Legacy authentication protocols like POP, IMAP, SMTP, and older Office clients don't support modern security features such as multi-factor authentication (MFA), conditional access, or risk-based policies in Microsoft Entra. These outdated protocols create significant security gaps, making it easier for attackers to exploit credentials through brute-force or phishing attacks. Since they bypass Entra ID Protection signals, legacy authentication is a major vector for compromised sign-ins. Disabling it is a key step in reducing risk and enforcing modern, secure access controls.

* Run this in log analytics where the Entra signinlogs and non interactive logs are stored.

```
union SigninLogs, AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(14d) and ResultType == 0
| extend ClientAppUsed = iff(isempty(ClientAppUsed) == true, "Unknown", ClientAppUsed)  
| extend isLegacyAuth = case(ClientAppUsed contains "Browser", "No", ClientAppUsed contains "Mobile Apps and Desktop clients", "No", ClientAppUsed contains "Exchange ActiveSync", "Yes", ClientAppUsed contains "Exchange Online PowerShell","Yes", ClientAppUsed contains "Authenticated SMTP","Yes", ClientAppUsed contains "Unknown", "Unknown", "Yes") 
| where isLegacyAuth == "Yes"
| distinct Category,UserDisplayName, UserPrincipalName=tolower(UserPrincipalName), AppDisplayName, ClientAppUsed, isLegacyAuth, UserAgent
| project  Category,UserDisplayName, UserPrincipalName=tolower(UserPrincipalName), AppDisplayName, ClientAppUsed, isLegacyAuth, UserAgent
```


## ROPC

* Run this in log analytics where the Entra signinlogs and non interactive logs are stored.

```
union SigninLogs, AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(14d) and AuthenticationProtocol == 'ropc' and HomeTenantId == ResourceTenantId and ResultType == 0
| distinct AppDisplayName,UPN = tolower(UserPrincipalName),ConditionalAccessStatus,AuthenticationRequirement, ClientAppUsed
| summarize apps=make_list(AppDisplayName) by UPN,ConditionalAccessStatus,AuthenticationRequirement, ClientAppUsed
```

## Device Code

* Run this in log analytics where the Entra signinlogs and non interactive logs are stored.

```
let excludeapps = pack_array("Windows Sign In","Microsoft Authenticator App","Microsoft Authentication Broker","Microsoft Account Controls V2","Microsoft Intune Company Portal","Microsoft Mobile Application Management");
union SigninLogs, AADNonInteractiveUserSignInLogs
| where TimeGenerated >= ago(14d) and AppDisplayName !in (excludeapps) and HomeTenantId == ResourceTenantId and ResultType == 0
| where AuthenticationProtocol=="deviceCode"
| project TimeGenerated, UserPrincipalName,ResultType, ResultDescription,UserAgent, IPAddress, Location,AppDisplayName,ResourceDisplayName, AuthenticationProtocol, AuthenticationRequirement 
```