### What I have understood on Day-01 …

1) Microsoft Fabric needs Organization Account so using personal Gmail or Outlook account leads to error … instead we can create Azure Account using personal gmail or outlook address then in the Entra id, we can create organizational tenants and organization's primary domain as
"companyname.onmicrosoft.com" and then using it we can proceed with fabric login and credentials.
2) Azure Subscription account vs Fabric Trial capacity account – Azure Subscription is managed by Gmail or outlook accounts and for cost controlling budgeting feature is used. However For Fabric, Entra Id is necessary and fabric trails are managed through admin of an organization and tenants.
3) If Fabric trail ends then data will be retained for 7 days and trail capacity will be disabled and need to move workspaces to paid account during retention period.

### Notes - 
	i. Microsoft Entra Id – It is identity directory, basically manages user and groups creation, logins, identity and access to applications. [It tells – Who are you and what can you access]
	ii. Azure Subscriptions – it is Account-level container that allows users to use, manage and pay for Microsoft Azure Cloud Services. [A way to organize and pay for cloud services]
	iii. Budgets – It is spending limit defined to help monitor and control cloud costs. It enables tracking and alert when spending reaches a specified amount. [Under Cost Management Section]
		a. Actual Cost Alert [Threshold Based alert]
		b. Forecast Cost Alert [Future Threshold based Alert]
	iv. Tenants – It is an organization or customer that uses services provided by a cloud platform [Organization's dedicated environment]
	v. Secret Scanning – It is GitHub feature that detect sensitive information and raise security alert
	vi. Push Protection – It is also GitHub feature that helps to prevent pushing supported secreta into a repo
	vii. Pull Request – It is requesting permission to merge code changes into main branch or other branch.
		a. For New Branch: git checkout – b branch name
		b. For Pushing changes (Committing): git push –u origin main or branch name
