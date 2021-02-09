Version 5 of the `stripe` Ruby gem contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v5.

#### Table of Contents  
- [Breaking changes](#breaking-changes)
  - [Old Ruby versions](#old-ruby-versions)
  - [Removed classes](#removed-classes)
  - [Removed methods](#removed-methods)
  - [Faraday removal](#faraday-removal)
  - [`Stripe::Customer#delete_discount`](Stripe::Customer#delete_discount`)

## Breaking changes

### Old Ruby versions

The `stripe` gem no longer supports Ruby 2.1 and 2.2. The minimum required version is now Ruby 2.3.

### Removed classes

| Removed class | Replacement class | Notes |
|---|---|---|
| `FileUpload` | [`File`](https://stripe.com/docs/api/files/create?lang=ruby) | There is a [`File`](https://ruby-doc.org/core-2.6/File.html) class in Ruby's stdlib. You can use `Stripe::File` to remove ambiguity. |
| `IssuerFraudRecord` | [`Radar::EarlyFraudWarning`](https://stripe.com/docs/api/early_fraud_warnings/retrieve?lang=ruby) | - | 

### Removed methods

| Removed method | Replacement method | Notes |
|---|---|---|
| `*.all` | `*.list` | - | 
| `Account#bank_account=` | [`Account#external_account=`](https://stripe.com/docs/api/accounts/update?lang=ruby#update_account-external_account) | - |
| `ApplicationFee#refund` | [`ApplicationFee.create_refund`](https://stripe.com/docs/api/fee_refunds/create?lang=ruby) | - |
| `Charge#close_dispute` | [`Dispute.close`](https://stripe.com/docs/api/disputes/close?lang=ruby) | ID:  [`charge.dispute`](https://stripe.com/docs/api/charges/object?lang=ruby#charge_object-dispute) |
| `Charge#mark_as_fraudulent` | [`Charge.update`](https://stripe.com/docs/api/charges/update?lang=ruby) | Parameters: `fraud_details: { user_report: "fraudulent" }` |
| `Charge#mark_as_safe` | [`Charge.update`](https://stripe.com/docs/api/charges/update?lang=ruby) | Parameters: `fraud_details: { user_report: "safe" })` |
| `Charge#refund` | [`Refund.create`](https://stripe.com/docs/api/refunds/create?lang=ruby) | - |
| `Charge#update_dispute` | [`Dispute.update`](https://stripe.com/docs/api/disputes/update?lang=ruby) | ID:  [`charge.dispute`](https://stripe.com/docs/api/charges/object?lang=ruby#charge_object-dispute) |
| `Customer#add_invoice_item` | [`InvoiceItem.create`](https://stripe.com/docs/api/invoiceitems/create?lang=ruby) | Parameters: `{customer: customer.id, ...}` |
| `Customer#cancel_subscription` | [`Subscription.delete`](https://stripe.com/docs/api/subscriptions/cancel?lang=ruby) | ID: [`customer.subscriptions.data[0].id`](https://stripe.com/docs/api/customers/object?lang=ruby#customer_object-subscriptions-data) |
| `Customer#charges` | [`Charge.list`](https://stripe.com/docs/api/charges/list?lang=ruby) | Parameters: `{customer: customer.id, ...}` |
| `Customer#create_subscription` | [`Subscription.create`](https://stripe.com/docs/api/subscriptions/create?lang=ruby) | Parameters: `{customer: customer.id, ...}` |
| `Customer#create_upcoming_invoice` | [`Invoice.create`](https://stripe.com/docs/api/invoices/create?lang=ruby) | Parameters: `{customer: customer.id, ...}` |
| `Customer#invoice_items` | [`InvoiceItem.list`](https://stripe.com/docs/api/invoiceitems/list?lang=ruby) | Parameters: `{customer: customer.id, ...}` |
| `Customer#invoices` | [`Invoice.list`](https://stripe.com/docs/api/invoices/list?lang=ruby) | Parameters: `{customer: customer.id, ...}` |
| `Customer#upcoming_invoice` | [`Invoice.upcoming`](https://stripe.com/docs/api/invoices/upcoming?lang=ruby) | Parameters: `{customer: customer.id, ...}` |
| `Customer#update_subscription` | [`Subscription.update`](https://stripe.com/docs/api/subscriptions/update?lang=ruby) | ID: [`customer.subscriptions.data[0].id`](https://stripe.com/docs/api/customers/object?lang=ruby#customer_object-subscriptions-data) |
| `Recipient#transfers` | [`Transfer.list`](https://stripe.com/docs/api/transfers/list?lang=ruby) | Parameters: `{recipient: recipient.id, ...}` |
| `Source#delete` | [`Customer.detach_source`](https://stripe.com/docs/api/sources/detach?lang=ruby) | - |
| `UsageRecord.create` | [`SubscriptionItem.create_usage_record`](https://stripe.com/docs/api/usage_records/create?lang=ruby) | - |

### Faraday removal

Faraday has been replaced by Ruby's built-in `Net::HTTP` module. The library will still behave the same, but some of the old properties on `StripeClient` have been removed or changed type, and you may need to update your integration if you were using them.

Specifically:

* Connections should only be configured by using top-level configuration like `Stripe.api_base`, `Stripe.ca_store`, `Stripe.proxy`, and `Stripe.verify_ssl_certs`. Behavior of all these properties remains unchanged.
* `StripeClient.conn` and `StripeClient.default_conn` have been removed. There's no longer a way to create a customized connection, so use the properties above instead of creating a connection to set your own.
* Likewise, thread-local store for these values has also been removed like `Thread.current[:stripe_client_default_conn]`.
* `StripeClient`'s constructor now takes a connection manager instead of a connection. You shouldn't ever need to manually instantiate a `StripeClient`.
* Connections are now persistent by default, so there's no need to configure a specific adapter as you may have done with Faraday.
* If you were overriding connections to use Faraday's Rack adapter, consider using [webmock](https://github.com/bblimke/webmock) instead.
* There is no direct replacement for Faraday middleware. If you were using it for something that's difficult to reimplement under the new system, [open an issue](https://github.com/stripe/stripe-ruby/issues/new) and we'll take a closer look to see if we can come up with an alternative.

### `Stripe::Customer#delete_discount`

The `Stripe::Customer#delete_discount` method used to return the customer object for which the discount has been deleted. It now returns the discount which was deleted instead. The underlying customer object must also be refreshed manually (by using `#refresh` for example) to reflect the deleted discount.