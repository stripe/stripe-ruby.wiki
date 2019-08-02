Version 5 of the `stripe` Ruby gem contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v5.

#### Table of Contents  
- [Breaking changes](#breaking-changes)  
  - [Removed methods](#removed-methods)
  - [Faraday removal](#faraday-removal)

## Breaking changes

### Removed methods

| Removed method | Replacement method | Notes |
|---|---|---|
| `Charge#close_dispute` | [`Dispute.close`](https://stripe.com/docs/api/disputes/close?lang=ruby) | - |
| `Charge#mark_as_fraudulent` | [`Charge.update`](https://stripe.com/docs/api/charges/update?lang=ruby) | Parameters: `fraud_details: { user_report: "fraudulent" }` |
| `Charge#mark_as_safe` | [`Charge.update`](https://stripe.com/docs/api/charges/update?lang=ruby) | Parameters: `fraud_details: { user_report: "safe" })` |
| `Charge#refund` | [`Refund.create`](https://stripe.com/docs/api/refunds/create?lang=ruby) | - |
| `Charge#update_dispute` | [`Dispute.update`](https://stripe.com/docs/api/disputes/update?lang=ruby) | - |
| `Customer#add_invoice_item` | [`InvoiceItem.create`](https://stripe.com/docs/api/invoiceitems/create?lang=ruby) | - |
| `Customer#invoices` | `Invoice.list` | - |
| `Customer#invoice_items` | `InvoiceItem.list` | - |
| `Customer#upcoming_invoice` | `Invoice.upcoming` | - |
| `Customer#charges` | `Charge.list` | - |
| `Customer#create_upcoming_invoice` | `Invoice.create` | - |
| `Customer#cancel_subscription` | `Subscription.cancel` | - |
| `Customer#update_subscription` | `Subscription.update` | - |
| `Customer#create_subscription` | `Subscription.create` | - |

TODO:
- [ ] complete
- [ ] add links to API reference for replacement methods

### Faraday removal

TODO
