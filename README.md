 

<h1 align="center">Secure Web App</h1>

<h4 align ="center">Tasks: Deploy App Service + SQL DB + Key Vault, enable Managed Identity and HTTPS  

Document architecture diagram, settings, security considerations</h4>

 

 

## Objective 

 

- Design and implement a highly available, secure and scalable web application in Microsoft Azure that collects  user input and stores  in backend database while ensuring all sensitive configuration data is securely managed using Azure Key Vault without hard coding credentials in the application 

 

## Problem Statement 

 

- A business needs to deploy a publicly accessible web application in Microsoft Azure where users can  

	- Access a menu 

	- Submit registration details 
 

- The present challenge is to design a solution that 

	- Handles increasing user traffic efficiently 

	- Ensures secure storage of user data 

	- Prevents exposure of sensitive credentials in application code 

 	- Implements centralized secret management using Azure Key Vault 


## Architecture Overview 

 

- Web Application is hosted on Azure App Service (PaaS, scalable, highly available) 

- Database credentials and other secrets will be stored in Key Vault  

- App Service retrieves secrets from Key Vault using Managed Identity 

- User data will be stored in Azure SQL DB  

- User will access the Web App via a browser.  

 

### Flow: 

- User opens the web application  

- App Service retrieves database secrets from Key Vault  

- App Service reads/writes user data in database 

- Secrets are never exposed in application code

- ![Screenshot](Screenshot/secure-web-app.png)


## Components Used 

- Azure App Service (Web APP) 

- Azure Key Vault  

- Azure SQL Database 


## Design Decisions 


### Azure APP Service 

- Provides high availability through built-in load balancing and SLA-backed uptime 

- Provides automatic scaling (both horizontal and vertical) based on demand 

- Ensures secure access via HTTPS with built in SSL/TLS support

- Fully managed PaaS solution reduces infrastructure overhead 

### Azure Key Vault 

- Eliminates hard coded secrets in application code 

- Provided RBAC and Managed Identity access to secrets 

- Provides centralized and secure storage of keys, secrets and certificates  

- Enables secure secret retrieval at runtime 
	


### Azure SQL DB 

- Offers high availability with built in replication and failover 

- Provides automatic scaling options and performance tiers 

- Ensures data security with encryption at rest and in transit 

- Includes automated backups and PITR 


## Implementation Steps 

 

### Step 1:  

- Create App Service (Web App)  

	- Runtime: .NET (for Windows) 

	- East US 

	- Skip rest of the settings to default  

	- Review and create 

- Enable Managed Identity 

	- Go to Azure App Service  

	- In the left menu ->Click Identity 

		- Set Status - > ON 

		- Click Save 

	- Confirm Object Principal is generated 

	- Azure Role is not required at this state 

	- Click on Browse or copy paste URL to confirm web app is running 

### Step 2: Grant App Service access to Key Vault using RBAC 

- Go to your Key Vault in the Azure portal. 

- In the left menu → Access control (IAM) → + Add → Add role assignment. 

- Configure: 

- Role: Key Vault Secrets User (allows Get/List secrets) 

- Assign access to: Managed identity 

- Select members: Search for your App Service name → Select 

- Click Review + Assign → Assign 

- Now your App Service’s Managed Identity can retrieve secrets from Key Vault using RBAC.    

### Step 3:  

- Choose subscription & resource group  

- Database name: db-mini-project2  

- Server name: sqlsvr-mini-project2, Location: West US 2 (East US unavailable)  

- Workload environment: Development  

- Rest of the settings: default  

- ##### Note: App Service in East US can still connect to DB in West US 2; may have slight latency. 

### Step 4:  

- Go to Key Vault  

- Access Control  

- Assign role of Key Vault Administrator  

- Owner role doesn't have permission to create secrets) 

- Go to secrets section 

- Generate /Import  

- dbusername: <add sql server user name> 

- dbpassword: <add sql server password>  

- Enabled yes                               

### Step 5:  

- Use the Secrets stored in Key Vault in App Service  

- Go to Settings-> Evironmental Variables 

- App Settings -> Leave the Application Insights connection strings as is 

- Add  

- Enter name : dbusername 

- Value: @Microsoft.KeyVault(SecretUri=https://kv-mini-project2.vault.azure.net/secrets/dbusername)  

- Apply  

- Again Add 

- Enter name: dbpassword 

- Value: @Microsoft.KeyVault(SecretUri=https://kv-mini-project2.vault.azure.net/secrets/dbpassword) 
 
- Apply 

- Apply again  

- Ensure green tick Key Vault under source 

- Web app is now using the DB keys stored in Key Vault and no hard coding of secrets was done.  

#### Optional Improvements 

- Enable Application Insights monitoring (already partially enabled)  

- Configure Auto-scaling in App Service  

- Use Private Endpoint for SQL DB (remove public access)  

- Store full connection string in Key Vault (advanced pattern)  

- Enable SQL firewall restrictions (limit access further) 

### Step 6:  

- Application Insights is enabled to provide monitoring, diagnostics capabilities. It will be used to analyze application performance, detect failures and monitor dependencies such as Azure SQL Database and Azure Key Vault once the application logic is implemented.  

- Auto scaling is configured on the App Services to automatically adjust the number of instances based on CPU utilization. The application scales out when the CPU usage is above 70% and scales in when it drops below 30% minimizing costs 

- Azure SQL Database access is restricted to using firewall rules. Access is limited to selected IP and "Allow Azure Services" is disabled to reduce the attack surface 

- A private endpoint is configured for Azure SQL Server so database access is restricted and can only be access from Virtual Network. The App Service is integrated with same VNet so all communication between the app service and database is over a secure private network  

- Same done with Key Vault – Private endpoint assigned 


## Security Considerations 
 

- HTTPS is enforced to ensure secure communication between users and web app.  

- Managed identity is enabled for App Service to avoid hard coding the credentials in the application code 

- Public access to SQL Database is disabled. A private endpoint is created inside a Vnet for secure internal access to the SQL Database from Web App.  

- Public access to the key vault is also disabled and a private endpoint is assigned for the Key Vault inside the same Vnet for secure internal access.  


## Cost Considerations 


- App Service Web App (SKU price) 

- Azure Key Vault price 

- Azure SQL Database price and SKU 

- Private Endpoints  

- Cost has been minimized where it was necessary and applicable 



 



 



 



 



