# Migration guide for v22

This version of the SDK uses API version `2026-12-16.endive`. If the format of this API version looks new to you, see our new [API release process](https://stripe.com/blog/introducing-stripes-new-api-release-process).

Please review our API changelog for [`2026-12-16.endive`](https://docs.stripe.com/changelog#2026-12-16.endive) to understand all the breaking changes to the Stripe API, the reasons behind them and potential alternatives.

The Ruby SDK specific [changelog for v22](https://github.com/stripe/stripe-ruby/blob/master/CHANGELOG.md#22-0-0) has the corresponding changes in the SDKs as well as SDK specific breaking changes.

## `Webhook::Signature.verify_header` now rejects old webhooks by default

This affects integrations that call `Stripe::Webhook::Signature.verify_header` directly on stored webhooks, for example, to re-verify an event from a log or a queue.

Before v22, `verify_header` had a default `tolerance` of `nil`, so it skipped the timestamp check. Starting in v22, it uses a 5-minute tolerance (`Stripe::Webhook::DEFAULT_TOLERANCE`, 300 seconds), the same default as `Stripe::Webhook.construct_event` and `StripeClient#parse_event_notification`. A webhook whose signed timestamp is older than the tolerance raises `Stripe::SignatureVerificationError` with a message that starts with `Timestamp outside the tolerance zone`.

- If you call `verify_header` as each webhook arrives, or you already pass a `tolerance`, you don't need to change anything.
- If you call `verify_header` on webhooks more than 5 minutes after they were signed, including webhooks you read back from a queue or a log, pass `tolerance: nil` to skip the timestamp check. This also disables replay protection, so use it only for payloads that you verified when you first received them:

```ruby
# Before
Stripe::Webhook::Signature.verify_header(payload, header, secret)

# After
Stripe::Webhook::Signature.verify_header(payload, header, secret, tolerance: nil)
```
