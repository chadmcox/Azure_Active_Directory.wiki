# Conditional Access Policies Backup and Restore Procedure
## Backup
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