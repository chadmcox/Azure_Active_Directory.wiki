# Conditional Access Policies Backup and Restore Procedure
## Backup
### Using PowerShell

* This will require the Microsoft.Graph.Authentication modules
```
#check to see if module installed
get-module Microsoft.Graph.Authentication -listavailable

#if not installed, then install it
install-module Microsoft.Graph.Authentication

#or install all the microsoft.graph modules
install-module Microsoft.Graph
```

* Sign-in to the tenant with an account with Global Admins, Conditional Access Admins, or Security Admins
* Will also need to provide the permissions and consent
```
Connect-MgGraph -Scopes "Policy.Read.All", "Policy.ReadWrite.ConditionalAccess", "Directory.ReadWrite.All", "Directory.AccessAsUser.All"
```

* Create a folder to store the backups and change directory to that location
```
# Create folder
new-item c:\backup -type directory
# Change current folder
cd c:\backup
```

* Backup the policies
```
# Export Conditional Access policies from graph to variable named caps
Invoke-MgGraphRequest -Method GET -uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies" -OutputType PSObject | select -ExpandProperty value -OutVariable caps



```