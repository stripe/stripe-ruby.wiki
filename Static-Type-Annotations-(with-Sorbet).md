In stripe-ruby v14.0.0, we added explicit field attributes on resources and
request parameters for methods. We also added static inline RBI annotations,
available in the `rbi/` directory. These annotations describe the shape of the
Stripe API much more precisely than previously available in the Ruby SDK.

This is a non-breaking change for users who want to take advantage of these types.

### Features

* There are explicit field attributes for resources. Example from the CustomerSession resource:
  ```ruby
  # =========checkout_session.rb=========

  # The client secret of this Customer Session. Used on the client to set up secure access to the given `customer`.
  #
  # The client secret can be used to provide access to `customer` from your frontend. It should not be stored, logged, or exposed to anyone other than the relevant customer. Make sure that you have TLS enabled on any page that includes the client secret.
  attr_reader :client_secret
  # Configuration for the components supported by this Customer Session.
  attr_reader :components
  ```
  * The RBIs provide type annotations as well:
    ```ruby
    # =========checkout_session.rbi=========

    # The client secret of this Customer Session. Used on the client to set up secure access to the given `customer`.
    #
    # The client secret can be used to provide access to `customer` from your frontend. It should not be stored, logged, or exposed to anyone other than the relevant customer. Make sure that you have TLS enabled on any page that includes the client secret.
    sig { returns(String) }
    attr_reader :client_secret
    # Configuration for the components supported by this Customer Session.
    sig { returns(Components) }
    attr_reader :components
    ```
* There are now explicit param classes with attributes defined for each param, which provide information about types and whether they are required or optional, available both in resources and services. With the Sorbet annotation, example from CustomerSession::CreateParams:
  ```ruby
  class CreateParams < Stripe::RequestParams
    class Components < Stripe::RequestParams
    ...
    end

    # Configuration for buy button.
    sig { returns(T.nilable(::Stripe::CustomerSession::CreateParams::Components)) }
    attr_accessor :components
  end
  ```
* If you use an editor that has Sorbet support set up, you can see better type hints and errors when using stripe-ruby.
![image](https://github.com/user-attachments/assets/1b6cd994-d3ea-4f47-8487-f5c7b9ebf885)
  * The types will warn you if you attempt to send or access a field that does not exist in GA version of the API.
  * Autocomplete will allow you to explore what API methods are available, and what data appears on the responses.
  * When you upgrade Stripe, type errors will notify you if a field has been removed or deprecated in the latest version.
* Field and param-level docstrings have been added, so you can discover the meaning of your favorite API fields from the comfort of your IDE.


### Migration

* There aren't any required changes to take advantage of the attributes present in resources.
* Sorbet will not raise issues if you continue to use hashes as your params types. A migration from params hashes to classes *IS* required to take advantage of the Sorbet types. The migration can be done one call at a time, so does not require a huge lift to begin experimenting.
```ruby
client = StripeClient.new("sk_test_123")
# using params hashes
client.v1.customers.create(
  {name: "John Doe", email: "john@example.com"}
)

# using params class

# This will have per-param type checking
params = CustomerService::CreateParams.new(name: "John Doe", email: "john@example.com")

client.v1.customers.create(**params)
```

## Versioning Policy

We release type changes in minor releases. While stripe-ruby follows semantic versioning, our semantic
versions describe the runtime behavior of the library alone. Our type annotations are not reflected in the
semantic version. That is, upgrading to a new minor version of `stripe-ruby` might result in your type checker
producing a type error that it didn't before. You can use `~> x.x` or `x.x.x` constrain the version
of `stripe-ruby` in your Gemfile to a certain version or range of `stripe-ruby`.

This is similar to the versioning policy we established for our [Typescript types](https://github.com/stripe/stripe-node/blob/master/README.md#typescript-and-the-stripe-node-versioning-policy), and we are very open to feedback. Please open a [Github issue](https://github.com/stripe/stripe-ruby/issues/new?assignees=&labels=feature-request&projects=&template=feature_request.yml) if you have thoughts!

