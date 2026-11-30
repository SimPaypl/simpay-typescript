---
"@simpay/typescript": patch
---

fix DirectBilling IPN verification: accept `service_id` (number or string) as sent by SimPay, numeric `number_from`, and notifications without `number_from` or `provider`
