# Here are some of my quick and easy PowerShell cmdlets for Azure AD Service Principals


## Get a list of Azure AD service principals or applications without owners
`Get-AzureADServicePrincipal -all $true -PipelineVariable aadsp | where -filterscript {!(get-azureadserviceprincipalowner -objectid $aadsp.objectid)} | `
    select objectid, DisplayName,ServicePrincipalType,AccountEnabled`

## Get a list of Azure AD Service Principals or applications credential expiration
`Get-AzureADServicePrincipal -all $true -PipelineVariable AADSP | `
    where {$_.keycredentials -like "*" -or $_.passwordcredentials -like "*" -and $_.ServicePrincipalType -ne "ManagedIdentity"} | select `
    DisplayName,ObjectId,ServicePrincipalType,AccountEnabled, `
    @{Name="keyCredentialsExpirationDate";Expression={$_.keycredentials.enddate | sort -Descending | select -First 1}}, `
    @{Name="PwdCredentialsExpirationDate";Expression={$_.passwordcredentials.enddate | sort -Descending | select -First 1}}, `
    @{Name="SPOwner";Expression={[string]$((get-azureadserviceprincipalowner -ObjectId $($_.objectid)).userprincipalname)}}`

## Get a list of recently added service principals / applications check to see if owner was defined.
`Get-AzureADAuditDirectoryLogs -Filter "activityDisplayName eq 'Add service principal'" `
-all $true | where result -eq "success" | select ActivityDateTime, `
    @{Name="InitiatedBy";Expression={$_.InitiatedBy.user.UserPrincipalName}}, ` 
    @{Name="Displayname";Expression={$_.TargetResources.DisplayName}}, `
    @{Name="ObjectID";Expression={$_.TargetResources.id}}, `
    @{Name="SPOwner";Expression={[string]$((get-azureadserviceprincipalowner -ObjectId $($_.TargetResources.id)).userprincipalname)}}, `
    @{Name="SPExist";Expression={if(get-azureadserviceprincipal -ObjectId $($_.TargetResources.id)){$true}}} | `
        where {$_.Displayname -ne "Workflow" -and $_.InitiatedBy -ne $null -and $_.SPOwner -eq $null -and $_.SPExist -eq $true} `