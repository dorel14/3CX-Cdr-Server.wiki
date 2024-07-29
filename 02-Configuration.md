# Configuration

## 3cx Configuration

1. Configuration settings need to be applied on the 3CX server as indicated below:
[CDR Configuration](https://www.3cx.com/docs/cdr-call-data-records)

### Configuring CDRs in 3CX:

1. For TCP transfer: Ensure to indicate "3CX CDR service is client / Active Socket" for the 3CX server to connect to our TCP server.
   
2. For FTP/SFTP/SCP transfer: Ensure file generation. It's recommended to generate 1 file per call for seamless integration throughout the day. 
   1. Note that this mode requires setting up an FTP server where CDR files will be available and accessible by the application. 
   
3. The CDR configuration in 3CX should follow this order:
   + historyid
   + callid
   + duration
   + time_start
   + time_answered
   +  time_end
   +  reason_terminated
   + from_no
   + to_no
   + from_dn
   + to_dn
   + dial_no
   + reason_changed
   + final_number
   + final_dn
   + bill_code
   + bill_rate
   + bill_cost
   + bill_name
   + chain
   + from_type
   + to_type
   + final_type
   + from_dispname
   + to_dispname
   + final_dispname
   + missed_queue_calls


## .env configuration

1. Copy .env_template file and rename it to .env
2. Open the newly create file
3. Commplete the differents parameters :
   
TZ informations can be found [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)  
TZ=Europe/Paris


Locales informations to make app translate day of week  
LOCALE_LANGUAGE=fr_FR

Docker network subnet , if you need to set up somethong else standard subnet   
DOCKER_SUBNET=172.18.0.0/24  
DOCKER_GATEWAY=172.18.0.1

Db informations  
POSTGRES_USER=  
POSTGRES_PASSWORD=  
POSTGRES_SERVER=  
POSTGRES_PORT=  
POSTGRES_DB= 


PG Admin informations: this will be you default login and password for pgadmin  
PGADMIN_DEFAULT_EMAIL=  
PGADMIN_DEFAULT_PASSWORD=

Grafana informations same thing here , you can set up your new admin password , if not set up here , it wil be set to default grafana password available [here](https://grafana.com/docs/grafana/latest/setup-grafana/sign-in-to-grafana/)  

GF_SECURITY_ADMIN_PASSWORD=

These parameter let you choose your prefered server type (FTP - SFTP - TCP) 
SERVER_TYPE=SFTP  

If FTP or SFTP , you need to set these informations  
FTP_3CX_HOST=  
FTP_3CX_PORT=  
FTP_3CX_LOGIN=  
FTP_3CX_PASSWORD=    
FTP_3CX_SRVDIR=  



3CX_FILES_INTERVAL= 60  => Set the interval in which ftp client will look at the server for new files  
3CX_FILES _ARCHIVE_OR_DELETE=ARCHIVE  Set to ARCHIVE if you want the files on FTP SERVER to be renamed with à .old or set to DELETE if you want to delete files on FTP SERVER  

If you set a private key for SFTP client  
FTP_3CX_PRIVATE_KEY_PATH=  

If TCP , you need to set informations in #3cx TCP Server port  
If SCP , you need to set informations in #3cx SCP informations  

SCP_3CX_HOST=  
SCP_3CX_PORT=  
SCP_3CX_LOGIN=  
SCP_3CX_PASSWORD=  
SCP_3CX_SRVDIR='/test_docker'

If you set a private key for SFTP client  
SCP_3CX_PRIVATE_KEY_PATH=  
SCP_3CX_PRIVATE_KEY_PASSWORD=  

#Set the interval in which ftp client will look at the server for new files
SCP_3CX_INTERVAL=60

#Set to ARCHIVE if you want the files on FTP SERVER to be renamed with à .old
#Set to DELETE if you want to delete files on FTP SERVER
SCP_3CX_ARCHIVE_OR_DELETE=ARCHIVE 

#CDR folder on local server where to archives CDR files 
LOCAL_CDR_FOLDER_ARCHIVE=

#3CX CDR file extension
3CX_FILEEXT=*.csv

#CDR folder on local server where to archives CDR files 
LOCAL_CDR_FOLDER_ARCHIVE=




