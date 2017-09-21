# How to setup MSSQL Server + SSRS Share Disk Cluster without Scale out deployment feature

## System environment
* Windows Server 2016 Standard  
* EXPRESSCLUSTER X 3.3.4 fron Windows  
* MSSQL Server 2016 Standard  

## System setup
1. Basic cluster setup
	1. On Primary and Secondary servers  
		1. Install ECX  
		1. Register licenses  
	1. On Primary server  
		1. Create a cluster and a failover group  
			- Group:
				- group  
			- Resource:
				- fip
				- sd  
		1. Start group on Primary server  
1. MSSQL Server and SSRS installation
	1. On Primary server  
		1. Install MSSQL Server  
			- Feature Rules:
				- Select "Database Engine Services" and "Reporting service-Native "  
			- Server Configuraiton:
				- Set "Manual" for service startup tyeps which will be clustered.  (e.g. SQL Server Database Engine and SQL Server Agent)  
			- Database Engine Configuration:
				- Add accounts which will be used from both Primary and Secondary server  
                                        (e.g. domain user for Windows authentication or sa account for SQL authentication)  
				- Set [folder path which is on sd resource Data Partition] for Data Root Directory  
  
		1. Move group to Secondary server  
	1. On Secondary server  
		1. Install MSSQL Server  
			- Feature Rules:
				- Select "Database Engine Services" and "Reporting service-Native "  
			- Instance Configuration:
				- Set the same name and instance ID for the instance as Primary server  
			- Server Configuraiton:
				- Set Manual startup for services which will be clustered.  (e.g. SQL Server Database Engine and SQL Server Agent)  
			- Database Engine Configuration:
				- Add accounts which will be used from both Primary and Secondary server  (e.g. domain user for Windows authentication or sa account for SQL authentication)  
				- Set [folder path which is on sd resource Data Partition] for Data Root Directory  
		1. Move group back to Secondary server  
1. SSRS Setup
	1. On Primary server>  
		1. Start SQL Server service and Reporting Services service  
		1. Start Reporting Service Configuration Manager and connect to the MSSQL Server instance  
			- Service Account:
				- Apply the default settings  
			- Web Service URL:
				- Apply the default settings  
			- Database:
				- Select "Create a new report server database"
				- Select local server as a Database Server
				- Set Report Server Database Name.
			- Web Portal URL:
				- Apply the default settings
			- Encryption Key:
				- Backup key file and store it under [folder path which is on sd resource Data Partition]
		1. Comfirm that you can connect to Report Server from a client
			- "http://<fip>/Reports"
			- "http://10.4.3.160/ReportServer"
## Appendix
Sample script for start.bat:  
***
rskeymgmt -a -f <backup key file path> -p <password>  
  
if %ERRORLEVEL%=0 (  
 exit 0  
) else (  
 exit 1  
)  
***
