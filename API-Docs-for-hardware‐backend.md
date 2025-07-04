### Generate QR Code
Direction: Machine -> Backend  
Topic: machine/{machine_id}/qr/generate  
Payload(JSON):
```json
{
  "request_id": "unique_id_from_machine_for_this_request", // To match with backend's response
  "machine_id": "f8a7e6d5-c4b3-a2a1-1234-567890abcdef",
  "amount": 15, // in baht
} 
```

### Sending Decoded Qr
Direction: Machine -> Backend  
Topic: machine/{machine_id}/qr/pending  
Payload(JSON):
```json
{
  "request_id": "unique_id_from_machine_for_this_request", // To match with backend's response
  "machine_id": "f8a7e6d5-c4b3-a2a1-1234-567890abcdef",
  "decoded_qr": String,
} 
```

### QR code Status
Direction: Backend -> Machine  
Topic: machine/{machine_id}/qr/status  
Payload(JSON):
```json
{
  "request_id": "unique_id_from_machine_for_this_request", // To match with backend's response
  "machine_id": "f8a7e6d5-c4b3-a2a1-1234-567890abcdef",
  "status": Boolean // True = completed False = failed
} 
```
### Hourly Report
Direction: Machine -> Backend 
Topic: machine/{machine_id}/report/hourly  
Payload(JSON):
```json
{
  "machine_id": "f8a7e6d5-c4b3-a2a1-1234-567890abcdef",
  "report_timestamp": "2025-07-04T08:00:00Z", // End of the hour this report covers
  "total_ro_dispensed": int
  "total_al_dispensed": int
  "total_mi_dispensed": int
  "total_qr_revenue": 50, // baht
  "total_cash_revenue": 20, // baht
  "number_of_qr_transactions": 5,
  "number_of_cash_transactions": 3,
}
```

