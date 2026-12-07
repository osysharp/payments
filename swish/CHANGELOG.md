# Osysharp.Payments.Swish — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `IsSwishId(…)` → `SwishClient.IsInstructionId(…)`
  - `SwishAmount(…)` → `SwishClient.Amount(…)`
  - `SwishCallback` → `SwishPayments.Callback` (a class)
  - `SwishCreated` → `SwishClient.Created` (a class)
  - `SwishError` → `SwishClient.Error` (a class)
  - `SwishInstructionId(…)` → `SwishClient.InstructionId(…)`
  - `SwishMessage(…)` → `SwishClient.Message(…)`
  - `SwishMinor(…)` → `SwishClient.MinorUnits(…)`
  - `SwishPatchOperation` → `SwishClient.PatchOperation` (a class)
  - `SwishPaymentRequest` → `SwishClient.HeldPaymentRequest` (a class)
  - `SwishPaymentRequestBody` → `SwishClient.PaymentRequestBody` (a class)
  - `SwishPhone(…)` → `SwishClient.PayerNumber(…)`
  - `SwishQrRequest` → `SwishClient.QrRequest` (a class)
  - `SwishReference(…)` → `SwishClient.Reference(…)`
  - `SwishRefund` → `SwishClient.Refund` (a class)
  - `SwishRefundBody` → `SwishClient.RefundBody` (a class)
- No longer public, so a project cannot name it: the class `SwishOpened`. It is `SwishPayments`'s own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Payments.Swish@1;`, then the calls above.
