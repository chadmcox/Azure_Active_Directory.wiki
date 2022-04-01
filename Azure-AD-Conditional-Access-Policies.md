# Notes
* There is no way to Block Exchange Online or Sharepoint Online without blocking Teams
* There is no way of Blocking Office 365, but allowing Teams.  It reliese on other services.
* When Blocking Access to All Cloud Apps Always Exclude BeakGlass Accounts
* When requiring MFA for All Users, All Cloud Apps (including using locations) remember
* * To exclude Breakglass
* * It will probably break logic apps, avm, windows 365, linux/windows virtual maching auth, sql integrated auth
* All Cloud App blocks can do things like blocking intune or license registration

# Recommended Policies
## Guest
### Guest - Block Microsoft Azure Management
### Guest - Limit Session to 2 hours

## Directory Roles
### Privileged Role Members - Always require MFA
### Privileged Role Members - Sign-in Risk Block All Cloud Apps
### Privileged Role Members - User Risk Block All Cloud Apps
### Privileged Role Members - Sign-in Risk Block Security Information Registration
### Privileged Role Members - Sign-in Risk Require MFA Device Join/Registration

## All Users
### All Users - Sign-in Risk Require MFA Device Join/Registration
### All Users - Sign-in Risk Require MFA Device Join/Registration