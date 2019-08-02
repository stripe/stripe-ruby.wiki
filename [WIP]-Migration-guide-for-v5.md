Version 5 of the `stripe` Ruby gem contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v5.

#### Table of Contents  
- [Breaking changes](#breaking-changes)  
  - [Removed methods](#removed-methods)
  - [Faraday removal](#faraday-removal)

## Breaking changes

### Removed methods

| Removed method | Replacement method |
|---|---|
| `Charge#close_dispute` | `Dispute.close` |
| `Charge#mark_as_fraudulent` | `Charge.update('ch_123', fraud_details: { user_report: "fraudulent" })` |
| `Charge#mark_as_safe` | `Charge.update('ch_123', fraud_details: { user_report: "safe" })` |
| `Charge#refund` | `Refund.create(charge: 'ch_123')` |
| `Charge#update_dispute` | `Dispute.update` |

TODO:
- [ ] complete
- [ ] add links to API reference for replacement methods

### Faraday removal

TODO
