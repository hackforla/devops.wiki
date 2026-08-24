**A “break glass” account** is a user account that should be used in case of an emergency situation or production incident. This account should be **_highly privileged_** and **_be used only when emergency situations occur_**. The user account information and key have to be stored by the owner of the user account in a secure location (e.g. safe, credential manager, etc). 

The break glass account should be used only in situations when there is no access to the accounts under normal security controls.
 
**_Example:_** For better security practices, all user accounts have MFA configured. However, due to the MFA breakdown, no users are able to log in to their accounts. In this scenario, you are able to use your break glass account to log in to the system because it’s bypassing MFA control that is used by other user accounts.

Before configuring the break glass account, please consider the following: 

* It is a user account with **_full access permissions_**.
* Break glass account has to be excluded from security restrictions that are placed on every other AWS user.
* Break glass account should have **_at least 24 character password_**. 
* For MFA use **_a hardware-based key_** (e.g. Yubikey).
* 1Password should be used to store the account credentials. It will be **_available only to 2 key persons_** who will have their own Yubikey.
* The user account information and key will be stored by the owner of the user account in a secure location (e.g. safe, credential manager, etc).
* Break glass account should be used only if there is no other way to get into other accounts.

To create a break glass account, please proceed to the steps below: 
1. Sign in to the AWS console. On your IAM console select “Users” on the left tab. Click the “Add users” button on the right. 

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227640885-2652012e-284c-49e4-991d-b20aced757b4.png">


2. Write a name for your emergency account in the form (e.g. “breakglass”) and click “Next”. 

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227641444-d62b4f10-e27c-4404-b86c-8dc6d2c48eff.png">

3. To set permissions, select “Attach policies directly”.

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227641688-02dc6063-af48-4d95-a24c-3012b026651d.png">

4. Scroll down to see the full list of permissions. Choose “AdministratorAccess” policy to grant full access.

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227644740-d7eab280-0851-426b-812a-2cf2f93e6a62.png">

5. Click “Next” at the bottom of the page.

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227644798-99be4e6a-6a81-4a25-bf2b-98385b75e570.png">

6. Add tags if needed and click "Create user".
<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227645954-cc148258-bcab-4963-9e08-6914001e486f.png">










