# Identity Protection
* This does require Azure AD Premium 2
* Navigate to the  [Identity Protection Pane](https://portal.azure.com/#blade/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/Overview)

## Notes
Clear all old user risk prior to enabling any user risk based policy:  [Scripts to help with this](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Identity%20Protection)
* Old alerts could lead to unexpected behavior when users signs-in.  Ideally all low and medium risk will be cleaned up via script and all high should be reviewed and manually remediated.

Make sure all trusted networks have been identified and created in a trusted name location
* Use the workbook: [Workbook: Impact analysis of risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/workbook-risk-based-policy-impact) to identify none trusted networks that are used by multiple users.  Work with network team to make sure they should be trusted.
* if using Zscaler or some other proxy solution with shared IP egresses, refer to [Entra ID Protection stop false positive risk caused by Zscaler](https://github.com/chadmcox/Azure_Active_Directory/wiki/Entra-ID-Protection-stop-false-positive-risk-caused-by-Zscaler).

## Legacy Identity Protection Policies
* User risk policy - should be turned off
* Sign-in risk policy - should be turned off

[Migrate risk policies to Conditional Access](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies#migrate-risk-policies-to-conditional-access)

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

# Recommended Risk Based Conditional Access Policies
This is my current set of recommended risk based conditional access policies
