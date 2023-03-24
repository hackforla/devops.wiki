**A “break glass” account** is a user account that should be used in case of an emergency situation or production incident. This account should be **_highly privileged_** and **_be used only when emergency situations occur_**. The account information has to be stored by the owner of the organization in a safe. 

The break glass account should be used only in situations when there is no access to the accounts under normal security controls.
 
**_Example:_** for better security practices, all user accounts have MFA configured. However, due to the MFA breakdown, no users are able to log in to their accounts. In this scenario, you are able to use your break glass account to log in to the system because it’s bypassing MFA control.

Before configuring the break glass account, please consider the following: 

* It is a user account with full access permissions.
* Break glass account has to be excluded from security restrictions that are placed on every other AWS user.
* Account information has to be stored by the owner of the organization.
* Break glass account should be used only if there is no other way to get into other accounts.

To create a break glass account, please proceed to the steps below: 
1. Sign in to the AWS console. On your IAM console select “Users” on the left tab. Click the “Add users” button on the right. 

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227640885-2652012e-284c-49e4-991d-b20aced757b4.png">


2. Write a name for your emergency account in the form (e.g. “breakglass”) and click “Next”. 

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227641444-d62b4f10-e27c-4404-b86c-8dc6d2c48eff.png">

3. To set permissions, select “Attach policies directly”.

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227641688-02dc6063-af48-4d95-a24c-3012b026651d.png">

4. 






