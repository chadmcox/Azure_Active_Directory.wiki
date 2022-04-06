# Conditional Access Backup and Restore Procedure

## Objective:
* Backup and restore Conditional Access Policies in Azure AD
* Backup and restore Conditional Access Named Location in Azure AD
## Notes: 
These two cmdlets are junk "New-MgIdentityConditionalAccessPolicy" and "New-MgIdentityConditionalAccessPolicy"
## Backup Policies
### Using PowerShell

* This will require the Microsoft.Graph.Authentication modules
```
#check to see if module installed
PS C:\> get-module Microsoft.Graph.Authentication -listavailable

#if not installed, then install it
PS C:\> install-module Microsoft.Graph.Authentication

#or install all the microsoft.graph modules
PS C:\> install-module Microsoft.Graph
```

* Sign-in to the tenant with an account with Global Admins, Conditional Access Admins, or Security Admins
* Will also need to provide the permissions and consent
```
PS C:\> Connect-MgGraph -Scopes "Policy.Read.All", "Policy.ReadWrite.ConditionalAccess", "Directory.ReadWrite.All", "Directory.AccessAsUser.All"
```

* Create a folder to store the backups and change directory to that location
```
# Create folder
PS C:\> new-item c:\backup -type directory

# Change current folder
PS C:\> cd c:\backup
```

* Backup the policies
```
# Export Conditional Access policies from graph to variable named caps
PS C:\backup> Invoke-MgGraphRequest -Method GET -uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies" -OutputType PSObject | select -ExpandProperty value -OutVariable caps

# Write the conditional access policies to files
PS C:\backup> $caps | foreach {$cap = $_;$cap | convertto-json -Depth 99 | out-file ".\$(Get-Date -Format "yyyy_MM_dd") $($cap.displayname -replace("/"," ")).json"}

```

* Should look something like this in the folder
```
PS C:\backup> dir | select name

Name                                                                                                            
----                                                                                                            
2022_04_06 All Users - Block Legacy Authentication.json                                                         
2022_04_06 All Users - Block Tor Exit Nodes.json                                                                
2022_04_06 All Users - Require Compliant Device for All Cloud Apps.json                                         
2022_04_06 All Users - Require MFA Device Join Registration.json                                                
2022_04_06 All Users - Require MFA for All Cloud Apps.json           
```

## Restore Policies
### Using PowerShell

* Sign-in to the tenant with an account with Global Admins, Conditional Access Admins, or Security Admins
* Will also need to provide the permissions and consent
```
PS C:\backup> Connect-MgGraph -Scopes "Policy.Read.All", "Policy.ReadWrite.ConditionalAccess", "Directory.ReadWrite.All", "Directory.AccessAsUser.All"
```

* Read the file and import the policy
```
# Read the json and store in a variable as an object
PS C:\backup> get-content '.\2022_04_06 All Users - Block Legacy Authentication.json' | convertfrom-json -OutVariable restorePolicy

# Using graph import the contents of the json
PS C:\backup> Invoke-MgGraphRequest -Method POST -uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies" `
        -ContentType "application/json" -Body ($restorePolicy | convertto-json -Depth 99)
```
## Backup Named Locations

## Restore Named Locations