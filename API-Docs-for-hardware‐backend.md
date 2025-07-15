### Hourly Report
Direction: Machine -> Backend 
Topic: machine/{machine_id}/report/hourly  
Payload(JSON):
```json
{
  "report_timestamp": "2025-07-15T10:00:00Z",
  "total_ro_dispensed": 5,
  "total_al_dispensed": 4,
  "total_mi_dispensed": 3,
  "total_qr_revenue": 200,
  "total_cash_revenue": 200,
  "num_cash_transaction": 10,
  "num_qr_transaction": 20,
  "total_s_btl_count": 5,
  "total_m_btl_count": 10,
  "total_l_btl_count": 10,
  "total_xl_btl_count": 5
}
```
### How to test
1. Clone this repo
2. create .env (using .env provided in back-front discord pinned)
3. npm install
4. node mqtt-listener.js
5. Publish a message to machines/c3e1d34a-5dca-481e-a43d-18b20ce6f206/report/hourly topic, QoS:1
6. Check Result
<img width="516" height="220" alt="image" src="https://github.com/user-attachments/assets/b632b0af-d081-4204-ad4b-05595f5f4167" />


