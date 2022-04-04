# Identity Protection
* This does require Azure AD Premium 2
[Navigate to the Identity Protection Pane](https://portal.azure.com/#blade/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/Overview)

## Notes
* Clear all old alerts prior to leveraging:  [Scripts to help with this](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Identity%20Protection)
* Old alerts could lead to unexpected behavior when users log in


## Identity Protection User risk policy
* Conditional Access Policy is created, Leave this OFF
* [Reference Azure AD Conditional Access Link](https://github.com/chadmcox/Azure_Active_Directory/wiki/Azure-AD-Conditional-Access-Policies)

## Identity Protection Sign-in risk policy
* Conditional Access Policy is created, Leave this OFF
* [Reference Azure AD Conditional Access Link](https://github.com/chadmcox/Azure_Active_Directory/wiki/Azure-AD-Conditional-Access-Policies)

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
