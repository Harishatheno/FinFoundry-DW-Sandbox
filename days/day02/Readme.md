## What I understood today...
 1) If someone is Contributor on a resource group, can they grant access to others? Why or why not?

	As per the Azure Role Based Access Control (RBAC), the contributor on a resource group cannot grant access to other, Only Owner have such feature access. It is based on least privilege principal basically that help to manage access and reduce unnecessary operational risk.
 2) Why does the project prefer groups over individual role assignments?
	
	It is solely for security purpose and it ensures proper access management and admin can give access to groups and can alter it easily when needed.
 3) Where would you look to see what your sandbox has cost so far?
	
	We can check cost of sandbox through following steps: Azure Portal → Cost Management + Billing → Cost Management → Cost analysis 

#### Que.: Why we never give business users workspace access?
Ans.: There are 4-5 reasons for not granting workspace access to business user
		a. If we give them direct access then they will get unnecessary permissions and also increases security risk.
		b. As we know that production workspaces contains business-critical data so to reduce the risk of accidental changes, we do that.
		c. For separation of responsibilities across three environment – Dev, QA and Prod [Helps to maintain accountability and operational stability].
		d. For stronger security and governance.
		e. For simplified access management 
		[Business user → Entra ID security group → Power BI App audience → Approved reports ]
		f. For Reducing Operational Risk such as Unauthorized report changes, Accidental content deletion, Excessive data permissions, Inconsistent access across environments and Difficult access audits.

### Notes:
	1) Azure Hierarchy: Microsoft Organize resources into hierarchy for simplified Management, Access Control, Governance and billings.
	   Tenant -> Management Groups (Resource Group) -> Subscription -> Resource group -> Resource
		a. Tenant: It represents an organization in the Microsoft Entra id and manages users, groups, identity and authentication.
		b. Management Group: 
			i. Organizes multiple Azure subscriptions
			ii. Governance and access control across subscription
			iii. Supports nested management groups.
		c. Subscription:
			i. Billings & resource management boundary
			ii. Tracking Azure resources
			iii. Contains Multiple Resource Groups
		d. Resource Group:
			i. Logical Container for related Azure Resources
			ii. Resources Management across collection of resources
			iii. Resources  within a resource group can exist in different azure regions
		e. Resources:
			i. An individual Azure Service Instant
			ii. For example: Azure Virtual Machine, Azure Storage Account and Azure SQL Server
	2) Regions: It is geographical area containing one or more datacenters
	3) Azure Role-Based Access Control (Azure RBAC): Controls who can access Azure resources, what actions they can perform and where those permissions apply.
		- Role: Permission Granted to user, group or identity… Owner, Contributor and Reader
		- Scope: Where Permission apply (Azure Hierarchy and rule of inheritance)
		- Role Assignment: Who gets access… Security Principal + Role + Scope
	4) Microsoft Entra Security Groups: Used to organize  users and manage their access to Azure  resources. Instead of separate permission assignment to each individual, administrators assign Azure RBAC roles to security groups.
		- Consistent Permission
		- Easier Auditing
		- Easier Access Management
		- Resource Management
	5) Project Design Rule (11.1): Always Assign Azure RBAC roles to microsoft entra security groups, never directly to individual user.
	
### Resources Used by me today to shape my understanding are ...
- Azure Hierarchy - Azure Hierarchy | Tenant vs Management Group vs Subscription vs Resource Group (Beginner Guide) [https://youtu.be/4KMzh3AEjck?si=lCZYLE-JhXqKD_EQ]
- Role Based Access Control - Role Based Access Control - AZ-900 Episode 28 | Azure Role-based Access Control (RBAC) [https://youtu.be/4v7ffXxOnwU?si=gHhAHoa4nGPNIA2o]
- Resources, Resource Groups & Resource Manager - AZ-900 Episode 8 | Resources, Resource Groups & Resource Manager | Azure Fundamentals Course [https://youtu.be/gIhf-S7BCdo?si=CPtlafryNzV1Vf_6]


