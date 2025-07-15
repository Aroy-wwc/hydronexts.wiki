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

