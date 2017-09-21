# How to setup MSSQL Server + SSRS Share Disk Cluster without Scale out deployment feature

## System environment
* Windows Server 2016 Standard  
* EXPRESSCLUSTER X 3.3.4 fron Windows  
* MSSQL Server 2016 Standard  

## System setup
1. ## Basic cluster setup
1. On Primary and Secondary servers  
	1. 1. Install ECX  
	1. 2. Register licenses  
2. On Primary server  
	2. 3. Create a cluster and a failover group  
		- Group: group  
		- Resource: fip, sd  
	2. 4. Start group on Primary server  
2. ## MSSQL Server and SSRS installation
1. On Primary server>  
	1. 1. Install MSSQL Server  
		- Feature Rules: Select "Database Engine Services" and "Reporting service-Native "  
		- Server Configuraiton: Set "Manual" for service startup tyeps which will be clustered. (e.g. SQL Server Database Engine and SQL Server Agent)  
		- Database Engine Configuration: Add accounts which will be used from both Primary and Secondary server  
                                        (e.g. domain user for Windows authentication or sa account for SQL authentication)  
                                        Set <folder path which is on sd resource Data Partition> for Data Root Directory  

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
