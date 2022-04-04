# Self Service Password Reset

## Validate / Enable Combined Registration
[click here for user features](https://portal.azure.com/#blade/Microsoft_AAD_IAM/FeatureSettingsBlade)

### User Feature
Navigate Users / User Settings / User Features
* Users can use the combined security information registration experience: ALL

## Password reset
### Password Reset Properties
[click here for Password Reset Properties](https://portal.azure.com/#blade/Microsoft_AAD_IAM/PasswordResetMenuBlade/Properties)

### Password reset Authentication methods
* Number of methods required to reset: 2
* Methods available to users: Methods available to users
  * Recommend: Mobile app notification
  * Recommend: Mobile app code
  * Recommend: Mobile phone
  * Recommend: Security questions

### Password reset registration
* Require users to register when signing in: Yes
* Number of days before users are asked to re-confirm their authentication information: 180

### Password reset Notifications
* Notify users on password resets: Yes
* Notify all admins when other admins reset their password: Yes

### Password reset customization
* Customize helpdesk link: Yes
* Custom helpdesk email or URL: provide company url to helpdesk

### Password reset On-premises integration
* Write back passwords to your on-premises directory: Yes
* Allow users to unlock accounts without resetting their password: Yes

## Password reset Administrator Policy
* Is self-service password reset enabled: No

# EnforceCloudPasswordPolicyForPasswordSyncedUsers
[EnforceCloudPasswordPolicyForPasswordSyncedUsers](https://docs.microsoft.com/en-us/azure/active-directory/hybrid/how-to-connect-password-hash-synchronization#enforcecloudpasswordpolicyforpasswordsyncedusers)
* Make sure to run this to allow Azure AD Password policy to take place.  Will need to make sure the password policy matches the on premise policy.
* PS: Set-MsolDirSyncFeature -Feature EnforceCloudPasswordPolicyForPasswordSyncedUsers

_Once enabled, Azure AD does not go to each synchronized user to remove the DisablePasswordExpiration value from the PasswordPolicies attribute. Instead, the DisablePasswordExpiration value is removed from PasswordPolicies during the next password hash sync for each user, upon their next password change in on-premises AD._

# ForcePasswordChangeOnLogOn

# EnforceChangePasswordPolicy

# ForceChangePasswordNextLogin
