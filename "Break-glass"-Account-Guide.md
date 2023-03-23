
***
**A “break glass” account** is the account that should be used in case of an emergency situation or production incident. For instance, when due to certain issues an IAM user doesn't have AWS access. An emergency account should be created as a member account. It is a shared account among those users, who have permission for troubleshooting. 

**In order to create an emergency account, please proceed to the following steps:**

1. Sign in to the AWS Organizations console (could be done as an IAM user or root user). Click on the “AWS accounts” tab on the left side: 

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227332756-715cef4b-0715-4dce-8acf-b57f80ac5165.png">


2. Click on the “Add an AWS account” button:


<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227333034-92a02bb9-876e-44b9-a7f8-95eaac8f9aed.png">



3. On the Add an AWS account page choose “Create an AWS account” and fill out the form.

* for the AWS account name write the name you would like to have for the account. For example, EmergencyAccount.

* for the email address input the email of the account owner. _Note:_ this email cannot be associated with another AWS account.

* for the IAM role name leave the default name - “OrganizationAccountAccessRole”

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227333330-11a2956f-dfa5-4c8c-927e-29a71e4bd177.png">

4. Choose "Create AWS account" at the bottom of the page:

<img width="852" alt="image" src="https://user-images.githubusercontent.com/49758536/227333501-9f1a1c58-7652-42d9-85e4-9b800abbb29b.png">

Please refer to the [AWS official documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html)     for additional information. 
