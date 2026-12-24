## Resources Utilized:

1) Azure SQL Database basics
2) Create Azure SQL Database
3) Serverless compute and auto-pause
4) Azure SQL firewall rules
Azure SQL Database Explained in Hindi | Complete Beginner Guide + Practical (All 4 in One Video)[https://youtu.be/_GfapboDy5M?si=XwfLNAHEG97hACp5]
5) Microsoft Entra ID authentication: How to Enable Entra ID Authentication in an Existing Azure SQL Server (with SQL auth) | Entra Login[https://youtu.be/_td8JMGmLxQ?si=xrN8UrnN3YdB9DtS]
6) Managed identity with Azure SQL: Azure Managed Identity Explained |  Demo - Access Storage from VM Without Passwords[https://youtu.be/6dwLtc9m3Q4?si=Efa504Qd5wPRoUOd]
7) Key Vault Secret User: Azure Key Vault RBAC and Policy Deep Dive[https://youtu.be/oYzFWOrZMKc?si=sDy2md2QXD-GNn9H]

---
	
## Knowledge Checking Section:
	
1. What happens when someone queries a paused serverless database?

    As someone queries a paused serverless database, the database gets auto-resume and initially take time to restart because of under processing … as soon as it resumed, it works perfectly. In initial attempts, user may get error due to buffering and restarting.
		
3. Why must the GDS() API key live in Key Vault and not in the notebook?

   Notebook can be publicly access and adding GDS API key there leads to breach of secret and can be utilized by hackers but if we store key in the key vault that gives the secure environment that is free from cyberattacks. Using Key Vault, the keys or secrets are organized and well managed by administrators using Key Vault RBAC Roles

5. What does a system-assigned managed identity give the SQL server?

    The System-assigned Managed gives the Azure SQL logical server its own identity in Microsoft Entra ID.
		This allows the SQL server to authenticate securely to supported Azure services without storing usernames, passwords, or client secrets. Basically, It gives a Microsoft Entra identity for password less authentication to supported Azure services to SQL Server.
