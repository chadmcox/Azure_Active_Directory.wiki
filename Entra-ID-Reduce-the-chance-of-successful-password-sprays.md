## 1. Deploy password protection for on premise accounts
This involves setting up password protection policies that prevent the use of weak or commonly used passwords, which are easily exploited during password spray attacks.
[link](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-password-ban-bad-on-premises-deploy)

## 2. Deploy Identity Protection risk based conditional access policies
### Enable a sign-in risk based conditional access policy
This policy requires users to complete MFA when a sign-in attempt is deemed risky, such as sign-ins from new devices or locations.
[link](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies#sign-in-risk-policy-in-conditional-access) 

### Enable a user risk based conditional access policy
Similar to sign-in risk policies, user risk policies require users to perform actions like password changes or MFA if their account exhibits behaviors indicative of being compromised.
[link](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies#user-risk-policy-in-conditional-access) 

## 3. Common conditional access policy - require MFA for all users 
A baseline policy that mandates MFA for all users to reduce the likelihood of unauthorized access.
[link](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-policy-all-users-mfa)

## 4. Configure conditional access in Microsoft Defender for Endpoint
Conditional Access with Defender for Endpoint allows for the evaluation of device risk during the sign-in process, ensuring that only secure devices can access corporate resources.
[link](https://learn.microsoft.com/en-us/defender-endpoint/configure-conditional-access)

## 5. Create a device-based conditional access policy: 
This policy restricts access to corporate resources to devices that meet your organization’s compliance standards, such as having up-to-date antivirus software or being managed by your organization.
[link](https://learn.microsoft.com/en-us/mem/intune/protect/create-conditional-access-intune)

## 6. Block legacy authentication with Microsoft Entra conditional access
Legacy authentication protocols do not support MFA, making them vulnerable to password spray attacks. Blocking these protocols enhances security.
[link](https://learn.microsoft.com/en-us/entra/identity/conditional-access/block-legacy-authentication)

## 7. Restrict access to known password spray PowerShell endpoints
Identifying and restricting access to PowerShell endpoints that are commonly targeted in password spray attacks can further protect against unauthorized access attempts.
[link](https://learn.microsoft.com/en-us/schooldatasync/blocking-powershell-for-edu)

## Useful resources:
* [Password spray investigation](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-password-spray)
* [Azure AD and ADFS best practices: Defending against password spray attacks](https://www.microsoft.com/en-us/microsoft-365/blog/2018/03/05/azure-ad-and-adfs-best-practices-defending-against-password-spray-attacks/)
* [Detect password spray in Azure Identity Protection](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-password-spray#detect-password-spray-in-azure-identity-protection)
* [Alert classification for password spray attacks](https://learn.microsoft.com/en-us/defender-xdr/alert-classification-password-spray-attack)
* [Protect your business from password sprays with Microsoft DART recommendations](https://www.microsoft.com/en-us/security/blog/2021/10/26/protect-your-business-from-password-sprays-with-microsoft-dart-recommendations/?msockid=148b5dff5a546f7522e349df5b186ed8)
* [Hunting for Low and Slow Password Sprays Using Machine Learning](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/hunting-for-low-and-slow-password-sprays-using-machine-learning/ba-p/3592052)
* [Your Pa$$word doesn't matter](https://techcommunity.microsoft.com/t5/microsoft-entra-blog/your-pa-word-doesn-t-matter/ba-p/731984?country=bg&culture=bg-bg)