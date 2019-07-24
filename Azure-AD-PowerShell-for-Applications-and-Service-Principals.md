# Here are some of my quick and easy PowerShell cmdlets for Azure AD Service Principals

_All cmdlets will require azureadpreview module at least version 2.0.2.27_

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

## Check to see if a service principal is a member of a group and see if the owner match or find possible owner.
`Get-AzureADServicePrincipal -all $true -PipelineVariable aadsp | get-AzureADServicePrincipalMembership -PipelineVariable spgm | where ObjectType -ne "Role" | foreach{
    $spgm | foreach{
    $aadsp | select objectid, DisplayName, `
    @{Name="SPOwner";Expression={[string]$((get-azureadserviceprincipalowner -ObjectId $($_.objectid)).userprincipalname)}}, `
    @{Name="GroupObjectID";Expression={$spgm.objectid}}, `
    @{Name="GroupDisplayname";Expression={$spgm.displayname}}, `
    @{Name="Groupowner";Expression={[string]$((get-azureadgroupowner -ObjectId $($spgm.objectid)).userprincipalname)}}
    }
}`
