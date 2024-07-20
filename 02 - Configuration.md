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




