Version 5 of the `stripe` Ruby gem contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v5.

#### Table of Contents  
- [Breaking changes](#breaking-changes)
  - [Old Ruby versions](#old-ruby-versions)
  - [Removed methods](#removed-methods)
  - [Faraday removal](#faraday-removal)

## Breaking changes

### Old Ruby versions

The `stripe` gem no longer supports Ruby 2.1 and 2.2. The minimum required version is now Ruby 2.3.

### Removed methods

| Removed method | Replacement method | Notes |
|---|---|---|
| `Charge#close_dispute` | [`Dispute.close`](https://stripe.com/docs/api/disputes/close?lang=ruby) | ID:  [`charge.dispute`](https://stripe.com/docs/api/charges/object?lang=ruby#charge_object-dispute) |
| `Charge#mark_as_fraudulent` | [`Charge.update`](https://stripe.com/docs/api/charges/update?lang=ruby) | Parameters: `fraud_details: { user_report: "fraudulent" }` |
| `Charge#mark_as_safe` | [`Charge.update`](https://stripe.com/docs/api/charges/update?lang=ruby) | Parameters: `fraud_details: { user_report: "safe" })` |
| `Charge#refund` | [`Refund.create`](https://stripe.com/docs/api/refunds/create?lang=ruby) | - |
| `Charge#update_dispute` | [`Dispute.update`](https://stripe.com/docs/api/disputes/update?lang=ruby) | ID:  [`charge.dispute`](https://stripe.com/docs/api/charges/object?lang=ruby#charge_object-dispute) |
| `Customer#add_invoice_item` | [`InvoiceItem.create`](https://stripe.com/docs/api/invoiceitems/create?lang=ruby) | - |
| `Customer#invoices` | [`Invoice.list`](https://stripe.com/docs/api/invoices/list?lang=ruby) | - |
| `Customer#invoice_items` | [`InvoiceItem.list`](https://stripe.com/docs/api/invoiceitems/list?lang=ruby) | - |
| `Customer#upcoming_invoice` | [`Invoice.upcoming`](https://stripe.com/docs/api/invoices/upcoming?lang=ruby) | - |
| `Customer#charges` | [`Charge.list`](https://stripe.com/docs/api/charges/list?lang=ruby) | - |
| `Customer#create_upcoming_invoice` | [`Invoice.create`](https://stripe.com/docs/api/invoices/create?lang=ruby) | - |
| `Customer#cancel_subscription` | [`Subscription.delete`](https://stripe.com/docs/api/subscriptions/cancel?lang=ruby) | - |
| `Customer#update_subscription` | [`Subscription.update`](https://stripe.com/docs/api/subscriptions/update?lang=ruby) | - |
| `Customer#create_subscription` | [`Subscription.create`](https://stripe.com/docs/api/subscriptions/create?lang=ruby) | - |

TODO:
- [ ] complete
- [ ] add links to API reference for replacement methods

### Faraday removal

TODO
