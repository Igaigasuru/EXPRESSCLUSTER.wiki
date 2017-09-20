# How to setup MSSQL Server + SSRS Share Disk Cluster without Scale out deployment feature

## System environment
* Windows Server 2016 Standard  
* EXPRESSCLUSTER X 3.3.4 fron Windows  
* MSSQL Server 2016 Standard  

## System setup
1. Basic cluster setup
<On Primary and Secondary servers>  
    1. 1. Install ECX  
    1. 2. Register licenses  
<On Primary server>  
1. 3. Create a cluster and a failover group  
       - Group: group  
       - Resource: fip, sd  
1. 4. Start group on Primary server  
# 2. MSSQL Server and SSRS installation
<On Primary server>  
2. 1. Install MSSQL Server  
       - Feature Rules: Select "Database Engine Services" and "Reporting service-Native "  
       - Server Configuraiton: Set "Manual" for service startup tyeps which will be clustered.  
                               (e.g. SQL Server Database Engine and SQL Server Agent)  
       - Database Engine Configuration: Add accounts which will be used from both Primary and Secondary server  
                                        (e.g. domain user for Windows authentication or sa account for SQL authentication)  
                                        Set <folder path which is on sd resource Data Partition> for Data Root Directory  
2. 2. Move group to Secondary server  
<On Secondary server>  
2. 3. Install MSSQL Server  
       - Feature Rules: Select "Database Engine Services" and "Reporting service-Native "  
       - Instance Configuration: Set the same name and instance ID for the instance as Primary server  
       - Server Configuraiton: Set Manual startup for services which will be clustered.  
                               (e.g. SQL Server Database Engine and SQL Server Agent)  
       - Database Engine Configuration: Add accounts which will be used from both Primary and Secondary server  
                                        (e.g. domain user for Windows authentication or sa account for SQL authentication)  
                                        Set <folder path which is on sd resource Data Partition> for Data Root Directory  
2. 4. Move group back to Secondary server  
# 3. SSQS Setup
<On Primary server>  
3. 1. Start SQL Server service and Reporting Services service  
3. 2. Start Reporting Service Configuration Manager and connect to the MSSQL Server instance  
       - Service Account: Apply the default settings  
       - Web Service URL: Apply the default settings  
       - Database: Select "Create a new report server database", select local server as a Database Server  
                    and set Report Server Database Name.  
       - Web Portal URL: Apply the default settings  
       - Encryption Key: Backup key file and store it under <folder path which is on sd resource Data Partition>  
3. 3. Comfirm that you can connect to "http://<fip>/Reports" and "http://10.4.3.160/ReportServer" from a client  
3. 4. Stop SQL Server service and Reporting Services service  
3. 5. Move group to Secondary server  
<On Secondary server>  
3. 6. Start SQL Server service and Reporting Services service  
3. 7. Copy Reporting Service parameter in config file from Primary Server to Secondary server.  
       - Config file path: <MSSQL Server installation path>\MSRS13.MSSQLSERVER\Reporting Services\ReportServer  
       - Config file name: rsreportserver.config  
       - Target parameter: Installation ID  
3. 8. Start Reporting Service Configuration Manager and connect to the MSSQL Server instance  
       - Service Account: Apply the default settings  
       - Web Service URL: Apply the default settings  
       - Database: Select "Choose an existing report server database", select local server as a Database Server  
                    and select Report Server Database which was created in step 3.2.  
       - Web Portal URL: Apply the default settings  
       - Encryption Key: Restore backup key file which was created in step 3.2.  
3. 9. Comfirm that you can connect to "http://<fip>/Reports" and "http://10.4.3.160/ReportServer" from a client  
3. 10. Stop SQL Server service and Reporting Services service  
3. 11. Move group back to Primary server  
# 4. MSSQL cluster setup
<On Primary server>  
4. 1. Add resources to group  
       - service_sql:  
          - Target service: SQL Server  
          - Start/Stop: synchronous  
       - service_agent: MSSQL Server  
          - Target service: SQL Server Agent  
          - Start/Stop: synchronous  
       - service_report:   
          - Target service: SQL Server Reporting Services  
          - Start/Stop: synchronous  
       - script:  
          - start.bat   Execute "rskermgmt -a" command to restore key. Refer the appendix ample script.  
          - stop.bat    No need to set.  
          - Start/Stop: synchronous  
4. 2. Change resource dependency as the below:  
       0  fip  
       1  sd  
       2  service_sql  
       3  service_agent  
       4  service_report  
       5  script  
4. 3. Apply the configuration and confirm cluster behaviour.  

## Appendix
Sample script for start.bat:  
  
rem ***************************************  
rem *              start.bat              *  
rem *                                     *  
rem * title   : start script for SSRS     *  
rem ***************************************  
  
rskeymgmt -a -f <backup key file path> -p <password>  
  
if %ERRORLEVEL%=0 (  
 exit 0  
) else (  
 exit 1  
)  

EOP