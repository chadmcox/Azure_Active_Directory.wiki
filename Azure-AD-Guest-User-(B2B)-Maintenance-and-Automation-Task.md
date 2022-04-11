# Azure AD Guest User (B2B) Maintenance and Automation Task

## Notes:

## How to create a guest user report
### Using PowerShell
* Link to the PowerShell script that will create a report:  [(Click Here)](https://github.com/chadmcox/Azure_Active_Directory/blob/master/Guest/create-aadmgguestreport.ps1)

## Remove Guest Users not logged in after XX days

### Using PowerShell
* Copy the script locally [(click here for script)](https://github.com/chadmcox/Azure_Active_Directory/blob/master/Guest/remove-aadstaleguest.ps1)
* Run the script and provide the parameters notsignedonindays and removalthreshold

```
PS C:\> remove-aadstaleguest.ps1 -notsignedonindays 120 -removalthreshold 1000
```

### Create a reoccuring job using a Azure Automation Account
* If you haven't already created a Azure Automation Account follow these instructions to set up (can use previous created account): [Click Here](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Maintenance%20Task#create-automation-account)
* Create a runbook following these instructions: [Click Here](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Maintenance%20Task#create-a-powershell-runbooks)
* [Use this runbook (runbook-removeAADStaleGuest.ps1)](https://github.com/chadmcox/Azure_Active_Directory/blob/master/Maintenance%20Task/runbook-removeAADStaleGuest.ps1)
* Update the following values in the script:
  * notsignedonindays is the number of days since a guest has logged in, anything older than that value will be removed
```
#this is the number of days a guest account has to sign in before, they are considered to be deleted.
$notsignedonindays = 120
```
   * removalthreshold is used to limit the number of guest deleted on a particular day
```
#this is a standard theshold, only the number provided below will be returned and deleted.
$removalthreshold = 250
```
* Have this runbook run at minimum weekly

## Remove Guest Users that have not accepted invite and is currently pending after XX days
### Using PowerShell

### Create a reoccuring job using a Azure Automation Account
* If you haven't already created a Azure Automation Account follow these instructions to set up (can use previous created account): [Click Here](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Maintenance%20Task#create-automation-account)
* Create a runbook following these instructions: [Click Here](https://github.com/chadmcox/Azure_Active_Directory/tree/master/Maintenance%20Task#create-a-powershell-runbooks)
* [Use this runbook (runbook-removeAADUnacceptedGuest.ps1)](https://github.com/chadmcox/Azure_Active_Directory/blob/master/Maintenance%20Task/runbook-removeAADUnacceptedGuest.ps1)
* Update the following values in the script:
  * notacceptedindays is the number of days since a was invited and not accepted, anything older than that value will be removed
```
#this is the number of days a guest account has to accept before, they are considered to be deleted.
$notacceptedindays = 30
```
   * removalthreshold is used to limit the number of guest deleted on a particular day
```
#this is a standard theshold, only the number provided below will be returned and deleted.
$removalthreshold = 100
```
* Have this runbook run at minimum weekly

## Identify and remove guest users using personal email addresses
### Using PowerShell

### Create a reoccuring job using a Azure Automation Account
