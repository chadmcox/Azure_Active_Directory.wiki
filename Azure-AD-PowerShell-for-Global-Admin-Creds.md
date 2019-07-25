## List consented Applications performed by Global Admins

`Get-AzureADDirectoryRole -PipelineVariable role | `
    where RoleTemplateId -eq '62e90394-69f5-4237-9190-012177145e10' | `
        Get-AzureADDirectoryRoleMember -PipelineVariable rolemem | foreach {
            $_ | Get-AzureADUserOAuth2PermissionGrant | select `
            @{N='UserDisplayname';E={$rolemem.displayname}}, `
            @{N='UserID';E={$rolemem.objectid}}, `
            @{N='AppDisplayname';E={(get-azureadservicePrincipal -objectid $_.ResourceId).displayname}}, `
            Scope
        }`