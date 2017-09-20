# How to setup MSSQL Server + SSRS Share Disk Cluster without Scale out deployment feature

## System environment
* Windows Server 2016 Standard  
* EXPRESSCLUSTER X 3.3.4 fron Windows  
* MSSQL Server 2016 Standard  

## System setup
### Basic cluster setup
1. Basic cluster setup
	<On Primary and Secondary servers>  
	1. 1. Install ECX  
	1. 2. Register licenses  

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
