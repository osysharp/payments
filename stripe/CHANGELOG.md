# Osysharp.Payments.Stripe — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `CheckoutLineItem` → `StripeClient.CheckoutLineItem` (a class)
  - `CheckoutSessionRequest` → `StripeClient.CheckoutSessionRequest` (a class)
  - `PaymentIntentRequest` → `StripeClient.PaymentIntentRequest` (a class)
  - `StripeBalanceSource` → `StripeClient.BalanceSource` (a class)
  - `StripeBalanceTransaction` → `StripeClient.BalanceTransaction` (a class)
  - `StripeBalanceTransactionList` → `StripeClient.BalanceTransactionList` (a class)
  - `StripeCard` → `StripeClient.CardDetails` (a class)
  - `StripeCheckoutSession` → `StripeClient.CheckoutSession` (a class)
  - `StripeCoupon` → `StripeClient.Coupon` (a class)
  - `StripeCustomer` → `StripeClient.Customer` (a class)
  - `StripeError` → `StripeClient.ApiError` (a class)
  - `StripeErrorEnvelope` → `StripeClient.ApiErrorEnvelope` (a class)
  - `StripeEventData` → `StripeWebhook.EventData` (a class)
  - `StripeEventEnvelope` → `StripeWebhook.EventEnvelope` (a class)
  - `StripeEventObject` → `StripeWebhook.EventObject` (a class)
  - `StripePaymentIntent` → `StripeClient.PaymentIntent` (a class)
  - `StripePaymentMethod` → `StripeClient.PaymentMethod` (a class)
  - `StripePayout` → `StripeClient.BankPayout` (a class)
  - `StripePayoutList` → `StripeClient.BankPayoutList` (a class)
  - `StripeReader` → `StripeClient.Reader` (a class)
  - `StripeReaderAction` → `StripeClient.ReaderAction` (a class)
  - `StripeReaderPaymentAction` → `StripeClient.ReaderPaymentAction` (a class)
  - `StripeRefund` → `StripeClient.Refund` (a class)
  - `StripeVerifiedEvent` → `StripeWebhook.VerifiedEvent` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Payments.Stripe@1;`, then the calls above.
