# Identity Protection
* This does require Azure AD Premium 2
[Navigate to the Identity Protection Pane](https://portal.azure.com/#blade/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/Overview)

## Notes
* Clear all old alerts prior to leveraging:  [Scripts to help with this](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Identity%20Protection)
* Old alerts could lead to unexpected behavior when users signs-in

## Legacy Identity Protection Policies
* User risk policy - should be turned off
* Sign-in risk policy - should be turned off

## Identity Protection MFA registration policy
* Assignments
  * Include: All Users
  * Exclude: Breakglass, Exclusion Group
* Controls
  * Require Azure AD MFA registration
* Enforce policy: On

## Identity Protection Users at risk detected alerts
* Add users that need to be notified
* Alert on user risk level at or above: Recommended High

## Identity Protection Weekly digest
* Add users that need to be notified
* Alert on user risk level at or above: Yes

## Identity Protection Settings
This is something you should use if you have password hash sync enable, included for federated authentication.
* Allow on-premises password change to reset user risk, select enable
