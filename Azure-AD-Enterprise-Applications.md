# Enterprise Applications

## Enterprise applications User settings

[Click here to open Enterprise App User Settings blade](https://portal.azure.com/#blade/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/UserSettings/menuId/)

### Enterprise applications

* Users can add gallery apps to My Apps: No Recommendation

### Admin consent requests

* Users can request admin consent to apps they are unable to consent to: Yes (No for Secure environments)
* Who can review admin consent requests​:
  * Users
  * Groups <-- Recommended
  * Roles

_App Admin, Cloud App Admin, Global Admin are required for consent. More than likely you will want to create a group of users allowed to consent._

* Selected users will receive email notifications for requests: Yes
* Selected users will receive request expiration reminders​: Yes
* Consent request expires after (days)​: 15

### Office 365 Settings

* Users can only see Office 365 apps in the Office 365 portal: No Recommendation

## Consent and permissions User consent settings

[Click here to open the User consent settings blade](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ConsentPoliciesMenuBlade/UserSettings)
### User consent for applications
* Recommended: Do not allow user consent An administrator will be required for all apps.
* At Minimum: Allow user consent for apps from verified publishers, for selected permissions (Recommended)

### Group owner consent for apps accessing data
* Recommended: Do not allow group owner consent

## Consent and permissions Permission classifications
### Classify permissions
* Low

Graph Permission Reference: [Click Here](https://docs.microsoft.com/en-us/graph/permissions-reference)

How to grant consent for a Single User instead of the entire org:
[Grant consent on behalf of a single user by using PowerShell](https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/grant-consent-single-user)
