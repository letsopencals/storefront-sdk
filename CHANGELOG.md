# Changelog

## 0.5.0 (2026-12-27)

### Breaking

- **Line prices: the SDK now sends `X-Api-Version: 2`.** `originalUnitPrice` is now the catalog price; the price
  after pricing rules is the new `adjustedUnitPrice`; `catalogUnitPrice` is gone. Sites that total lines from
  `originalUnitPrice` must switch to `adjustedUnitPrice` (or `discountedUnitPrice` after discounts). This covers
  every cart, checkout, order and appointment line and its add-on lines (`CartItem`, `CartAddOnItem`,
  `CheckoutStartCartItem`, `CheckoutOrderLineItem`, `OrderDetailLineItem`, `OrderListLineItem`,
  `AppointmentDetailOrderItem`, `NestedOrderLineItem`, ... and their `*AddOn*` variants). On a line no pricing rule
  changed, the numbers are the same as before. Totals and subtotals (`originalSubtotal`, `discountedSubtotal`,
  `discountedTotal`, ...) are unchanged.

  ```ts
  // Before (0.4.x, API version 1): originalUnitPrice was the price after pricing rules
  const lineTotal = item.originalUnitPrice * item.quantity;

  // After (0.5.0, API version 2)
  const lineTotal = item.adjustedUnitPrice * item.quantity;
  const wasPrice = item.adjustedUnitPrice !== item.originalUnitPrice ? item.originalUnitPrice : null; // "was £150"
  ```

  To keep the old prices while you migrate, send version 1 yourself, for the client or for one call:
  `client.setConfig({ headers: { 'X-Api-Version': '1' } })` (the client `setupOpencals` returns) or
  `headers: { 'X-Api-Version': '1' }` on a call. The types and `z*` schemas describe version 2 only.

### Added

- **Slot prices.** `includePrice: true` on `ProductService.getCurrentAvailabilities` and `getNearestAvailability`
  adds a `price` (`SlotPrice`: `amount`, `maxAmount`, `baseAmount`, `currency`, `labels`) to each slot: what one
  attendee pays for that slot after the store's pricing rules.
- **`ProductService.getPriceSchedule`**: a product's base price and the stretches of time where pricing rules change
  it (`PriceSchedule`, `PriceScheduleSegment`, up to 31 days), for price legends and calendars.
- **`adjustedUnitPrice`** and **`priceAdjustments`** (`PriceAdjustment`: each rule's customer `label` and its
  `amount`, the rule's share of the whole line) on cart, checkout, order and appointment lines.
  `adjustedUnitPrice` is also on add-on lines, where it equals `originalUnitPrice`.
- `AppointmentRescheduleErrors`. A reschedule to a time the store prices differently re-prices the order line; the
  difference shows on the order as `dueToPay` or `dueToRefund`.

## 0.4.0 (2026-12-19)

### Added

- **Fields the API already sent, now typed.** All optional, no request changes:
  - `defaultAddress` (`NestedCustomerAddress`) on the customer of appointments, orders, carts and checkout.
  - `order` (`NestedOrder`) on appointments, cart and checkout item appointments, and order line items.
  - The order totals by item: `appointments`, `refundableTransactions`, `services`, `staffMembers`, `locations`
    and `appliedDiscounts` on `OrderListItemResponse`, `OrderDetailResponse`, `CheckoutOrder` and
    `AppointmentDetailOrder`.
  - `integratedAppointmentLocation` (the online meeting, with `data.address` as the join link) and
    `integratedCalendarAppointments` on `AppointmentDetailResponse`.
  - New `Nested*` types (`NestedOrder`, `NestedAppointment`, `NestedProduct`, `NestedLocation`,
    `NestedStaffMember`, ...) describe these nested objects.

### Removed

- `refreshToken` from the customer types (`SelfServiceProfileResponse`, `AppointmentDetailCustomer`,
  `OrderDetailCustomer`, `CartCustomer`, ...). The API never sent it there. The auth responses
  (`TokensResponse`, `CheckoutAuthTokens`, `ResolveLinkResponse`) keep theirs.
- The `*Writable` type variants (`CartResponseWritable`, `SelfServiceProfileResponseWritable`, ...). They only
  existed because of that write-only field; use the plain types.

### Changed

- The `integration` inside an appointment's meeting and calendar fields now carries only `id`, `type`, `name` and
  the timestamps. The merchant's settings (`internalName`, `config`, `status`, `enabled`, `storeId`) are no longer
  sent.

## 0.3.21 (2026-11-25)

### Added

- **Add-ons on the customer's lists.** `AppointmentService.list` items now carry **`addOns`**
  (`AppointmentListItemAddOn`, each with its `addOn`), the same shape as the appointment detail, and
  `orderLineItem.addOnSubtotal` is the real sum (it read 0 before). `OrderService.list` add-on lines now include
  their **`addOn`** (`OrderListAddOn`), which is `null` when the add-on was since deleted from the catalog.
- **`AuthOauthErrors`**: `AuthService.oauth` documents its 401s (Google only; the access token must belong to the
  account id and the verified email).

- **Checkout answers in the customer's language.** `CheckoutQuestionAnswer` takes an optional **`language`** (the
  language the questions were shown in); the API then stores the question title in that language with the answer.
  `question` is now optional and deprecated: still accepted, and used when `language` is not sent.
- **Two discount code errors** in `DiscountCodeErrorResponse.code`: `MINIMUM_DURATION_NOT_MET` and
  `MAXIMUM_DURATION_EXCEEDED` (a code's booked-time limits now count the whole order). A `Record` keyed by the
  code type needs the two new keys.
- Typed `orderBy` on the product (`title`, `price`, `duration`, `status`, `createdAt`, `updatedAt`) and customer
  (`firstName`, `lastName`, `createdAt`, `updatedAt`) list queries.
- Error types for `CartService.addItem`, `CartService.extendExpiration` and the availability methods
  (`ProductGetNearestAvailabilityErrors`, `ProductGetCurrentAvailabilitiesErrors`,
  `ProductGetCurrentAvailabilitiesMergedErrors`).

### Changed

- `AppointmentService.reschedule` and `cancel` document 403 `CUSTOMER_RESCHEDULE_DISABLED` /
  `CUSTOMER_CANCEL_DISABLED` for services that don't let customers change bookings.

### Removed

- `password` on the customer types (`SelfServiceProfileResponse`, `CartCustomer`, `OrderListCustomer` and the other
  customer shapes). The API never returns it; only the type changes.

## 0.3.20 (2026-11-01)

### Added

- **Booking confirmation.** A booking may now wait before it is confirmed: for the customer to pay, or for the
  merchant to approve it. A booking that is waiting stays `status: 'pending'` and now says why in
  **`pendingReason`**: `'awaiting_payment'` (pay by `order.paymentDueAt`) or `'awaiting_approval'` (the merchant
  decides by `order.approvalDueAt`, or by the start time when that is null). New type
  `StorefrontAppointmentPendingReason`. Confirmed bookings have no reason. A paid booking can still be
  `awaiting_approval`. Cancelled ones may carry **`cancelReason`** (`unpaid`, `not_approved`, `declined`,
  `order_cancelled`). A pending appointment that is only in a cart is a hold, not a booking; holds expire
  (15 minutes by default).
- **Orders** gain `paymentDueAt`, `approvalDueAt`, `cancelledAt` and `cancelReason` (`OrderCancelReason`), and
  `paymentStatus` can be `'voided'`: the order was cancelled before anything was paid, so nothing is due.
- **`stripe_invoice` payment provider** ("Pay by invoice"): a manual provider like `bank_transfer`. Checkout creates
  the order without taking money and issues a Stripe-hosted invoice, due at the order's payment deadline (`paymentDueAt`).
- **`CheckoutResponse.paymentInstructions`** for manual providers: `{ provider, hostedInvoiceUrl?, dueAt?,
  bankDetails? }`. Show the hosted invoice link or the bank details and the due time on your thank-you page.
- Checkout conflicts answer **409** with an error `code`: `CART_ALREADY_CHECKED_OUT` (`start`, with the `orderId`),
  `CART_EXPIRED` (a held slot is gone; start a new cart) and **`CHECKOUT_IN_PROGRESS`** (another `start` or `submit`
  of the same cart is still running; keep the cart and retry shortly).
- Checkout `start` and `submit` revive an expired (abandoned) cart: they re-hold every slot that is still free and
  carry on, so `CART_EXPIRED` now only means a slot was taken meanwhile. Adding an item to an expired cart re-opens
  it with a fresh hold window.
- Customer objects (`NewOrderCustomer`, `ExistingOrderCustomer`) now declare their `kind` discriminator (`'new'` /
  `'existing'`), so no cast is needed.
- **Typed checkout errors.** `CheckoutErrorResponse` with `code: CheckoutErrorCode` (`CART_ALREADY_CHECKED_OUT`,
  `CART_EXPIRED`, `CHECKOUT_IN_PROGRESS`, `PAYMENT_NOT_AUTHORIZED`, `PAYMENT_PROVIDER_UNAVAILABLE`,
  `PAYMENT_REFERENCE_MISMATCH`), optional `orderId` and `paymentStatus`. `CheckoutService.start` / `submit` errors are
  typed as `CheckoutStartErrors` / `CheckoutSubmitErrors`. A 400 can also be a plain validation error without `code`.
- **Typed magic-link errors.** `AuthService.resolveLink` 400s carry `code: MagicLinkErrorCode` (`TOKEN_INVALID`,
  `TOKEN_USED`, `TOKEN_EXPIRED`); typed as `MagicLinkErrorResponse` / `AuthResolveLinkErrors`. The messages are unchanged.
- **`PaymentProviderName`**: one named union for every payment provider field (`PaymentInstructions.provider`,
  `StartCheckout.provider`, transactions, invoices, `CustomerProviderCatalogItem.name`).
  `PaymentInstructions.provider` was `string`.
- Appointment customer objects (`NewAppointmentCustomer`, `ExistingAppointmentCustomer`) declare `kind` too, and
  `NewAppointmentCustomer` declares `phone`.
- **Field-level validation errors.** A 400 lists each failing field under its full path in `errors[].property`
  (`customer.phone`, `customer.billingAddress.postalCode`, `answers.0.answer`), with customer-facing messages.
- **Phones are validated everywhere in international format** (`+` and country code, e.g. `+44 7911 123456`):
  customer objects (with or without `kind`), appointment customers, billing/delivery addresses and the profile.
  An empty string clears a phone; `UpdateCustomerProfile.phone` accepts `null`.
- **`OpencalsApiError.body`**: the parsed JSON error body, for the extra fields some errors carry (`orderId` with
  `CART_ALREADY_CHECKED_OUT`, `paymentStatus` with `PAYMENT_NOT_AUTHORIZED`).
- `pendingReason` and `cancelReason` are typed as the enum **or `null`** (`StorefrontAppointmentPendingReason | null`,
  `OrderCancelReason | null`), and their Zod schemas accept `null`, matching what the API returns.
- `submit` answers **402** with `code: 'PAYMENT_NOT_AUTHORIZED'` (and the provider's `paymentStatus`) when the card
  payment isn't authorised, e.g. declined or 3-D Secure not completed. No order is placed and the cart is untouched,
  so the customer can retry the payment and submit again.
- Every store has a hold window (15 minutes by default). `CartService.extendExpiration` and checkout `start` only
  push `expiresAt` later, never shorten it.

### Breaking

- **Orders no longer carry `logs`.** Order logs are merchant-only, and the storefront API no longer returns them
  from any endpoint (order list and detail, checkout `submit`, appointment detail). The `logs` property is gone from
  every order type, and the `OrderDetailLog`, `CheckoutOrderLog` and `OrderLogLevel` types are removed, so code
  that reads `order.logs` or imports those types no longer compiles. At runtime the field is simply absent.
- **Storefront invoices drop internal fields.** `GET /storefront/orders/{id}/invoices` no longer returns `storeId`,
  `snapshot`, `externalId`, `paymentIntentId`, `pdfStorageKey` or `error`; they are gone from the invoice type. Use
  `number`, `status`, `externalUrl`, `dueAt` and the amounts.
- Checkout `start` answers **400 `PAYMENT_PROVIDER_UNAVAILABLE`** for a provider the store hasn't enabled, and
  `submit` answers **400 `PAYMENT_REFERENCE_MISMATCH`** when `stripePaymentIntentId` isn't the PaymentIntent `start`
  created for this cart. Send the provider from the providers list and the PaymentIntent from `start`'s `clientSecret`.
  Migration: drop any read of `order.logs` and any import of those types.
- `appointmentsSettings.markAsScheduled` on checkout submit is still accepted but no longer decides confirmation;
  the store does. Read `pendingReason` on the returned appointments instead.

## 0.3.19 (2026-10-24)

### Added

- **`buyerIp` option on `setupOpencals`** (server-side). A function that returns the IP of the buyer a request is
  made for; the SDK sends it as `X-Opencals-Buyer-Ip`. With a private storefront key (`spk_`) the API then counts
  rate limits and sign-up, login and email protection per buyer instead of per server. Ignored with a public key
  (`sfk_`). The resolver gets `{ method, url }`; return nothing to skip a request (e.g. GETs that render cached
  pages). A header passed per call wins, and a resolver that throws never fails the request.
- **`OpencalsApiError.code`**: the API's machine-readable reason when it sends one, e.g. `CODE_EXPIRED` or
  `CODE_NOT_FOUND` for a rejected discount code (previously only in the raw response body).
- **`@opencals/storefront-sdk/next`** entry point with **`nextBuyerIp`**, a ready-made resolver for Next.js
  (`x-real-ip`, else the first `x-forwarded-for` entry; mutations only, so cached pages stay static):
  `setupOpencals({ buyerIp: nextBuyerIp })`. `next` is an optional peer dependency.
- `BUYER_IP_HEADER`, `createBuyerIpInterceptor`, `BuyerIpResolver`, `BuyerIpRequest` exports.
- A console warning when a private key (`spk_`, `sk_`) is passed to `setupOpencals` in a browser. The API rejects
  private keys sent from browsers.

No breaking changes. `OPENCALS_API_KEY` stays the only key setting: use a public storefront key in browser code and
a private storefront key on a server.

## 0.3.18 (2026-10-18)

### Breaking

- **Appointments no longer carry `internalNote`.** It is a merchant-only field and the storefront
  API stopped returning it, so it is gone from every appointment response type. Runtime values were
  already absent. Migration: drop any read of `appointment.internalNote`.
- **Customer identity is only returned to that customer.** When a request is not signed in as the
  customer and the checkout/booking did not create them (e.g. an anonymous caller whose email
  matched an existing customer), the booking is still attached to that customer but the API no
  longer exposes them:
  - `saveCustomer` response: `customerId` is now optional.
  - `AppointmentCreatedResponse.customer` is now optional (and `customerId` is null).
  - Cart `customer` / `customerId` are null in that case.
  - Checkout `submit` returns `auth` (and `customer`) only in the trusted case.
  Migration: treat these as optional; after submit without `auth`, ask the customer to sign in by
  code to see the booking in their account.

### Changed

- **`CustomerAddress.customerId` is now `string | null`.** Billing and delivery addresses entered
  for an untrusted booking are kept on that booking only (the order and invoice use them) and are
  never added to the customer's saved addresses, so their `customerId` is null.
- **`externalId` is optional** on `NewOrderCustomer` and `NewAppointmentCustomer` (it always was
  at runtime).
- Required billing fields are checked against the billing already captured on the cart, so
  clients don't need to re-send billing at `start` or `submit`.

## 0.3.17 (2026-10-09)

### Breaking

- **Staff members no longer carry `email`, `userId` or `refreshToken`.** The storefront API stopped
  returning staff login identity and contact details, so the fields are gone from every
  `*StaffMember` type and from `StaffMemberListItemResponse`. `StaffMemberDetailResponse` also
  loses `user`, and the `StaffMemberDetailUser` type is removed. Runtime values were already
  absent from API responses. Migration: drop any read of `staffMember.email` (for avatar initials,
  use `firstName` / `lastName`).

### Deprecated

- **Appointment `externalOrderId` / `externalOrderName`.** Read the platform order from
  `appointment.order` instead (`order.externalId`, `order.externalName`). Both fields stay in
  responses, filled from the linked order.
- **`AppointmentService.findByExternalOrderName()`.** It now only returns appointments from the
  store making the request, and returns 404 instead of 400 when nothing matches.

## 0.3.15 (2026-09-13)

### Breaking

- **`CustomerAddress.companyVatNumber` renamed to `taxRegistrationId`.** The field is now
  `taxRegistrationId` on the `CustomerAddress` response type and the `BillingAddress` input type,
  matching the backend's generic tax-ID terminology (VAT / GST / ABN / EIN / …).
  Migration: rename any read/write of `companyVatNumber` to `taxRegistrationId`.
- **`AppointmentAddress` type removed.** The `address` field on `CreateAppointment` and
  `RescheduleAppointment` is now typed as the new `Address` type (which adds `firstName`,
  `lastName`, `companyName`, `email`, `phone` alongside the street fields). Existing payloads
  remain valid — the street fields are unchanged — but TypeScript imports of `AppointmentAddress`
  will fail.

### Added

- **Marketing consent at checkout.** `NewOrderCustomer` and `ExistingOrderCustomer` accept an
  optional `marketingConsent` (`MarketingConsentInput`: `{ email?, sms?, whatsapp? }`) for
  per-channel opt-in captured during checkout.
- **Delivery address at checkout.** `NewOrderCustomer` and `ExistingOrderCustomer` accept an
  optional `deliveryAddress` (`Address`) for DELIVERY-type services.
- **Self-service marketing consent endpoints.** `SelfService.getMarketingConsent()` and
  `SelfService.updateMarketingConsent()` let authenticated customers read and update their
  per-channel consent state.
- New types: `Address`, `MarketingConsentInput`, `MarketingConsentResponse`,
  `MarketingConsentState`, `MarketingOptInDisplay`.
- **Marketing opt-in display settings** on `CheckoutSetting`: `emailMarketingOptIn`,
  `smsMarketingOptIn`, `whatsappMarketingOptIn` (`MarketingOptInDisplay`).
- `CustomerAddress` gained `email` and `phone` fields (contact info on the address).
- Regenerated client types and zod schemas from the updated OpenAPI spec.

## 0.3.14 (2026-09-07)

### Breaking

Per-line money fields were replaced with a single, exact naming scheme. Update any code that reads
per-line totals — the removed fields are no longer returned:

- **Removed** cart item `lineSubtotal` / `lineTax`.
- **Removed** order line item and add-on line item `subtotal` / `total`.
- **Migration:** use the new fields below — order/cart line `subtotal` → `discountedSubtotal`, order/cart
  line `total` → `discountedTotal`, `lineSubtotal` → `discountedSubtotal` (+ `addOnSubtotal`), `lineTax`
  → `totalTax` (+ `addOnTotalTax`).
- Order- and cart-level aggregate `subtotal` / `total` / `totalTax` are unchanged.

### Fixed

- **Fixed-amount and credit discounts on multi-quantity lines.** A fixed-amount discount (including a
  credit-balance code) applied to a line with `quantity > 1` was applied per unit, over-discounting the
  line (a £100 credit zeroed a 3 × £75 = £225 line) while under-draining the credit balance. Discounts
  now apply against the whole line, so a £100 credit covers exactly £100 of £225.

### Added

Exact, whole-line money fields on every line item and add-on line item (cart and order):

- `originalSubtotal` — original subtotal across all quantities, before discount.
- `totalDiscount` — exact total discount applied to the line.
- `discountedSubtotal` — exact net subtotal (originalSubtotal − totalDiscount), before tax.
- `discountedTotal` — discounted total, including tax when not already in the price.
- `totalTax` on cart items; `addOnSubtotal` / `addOnTotalTax` on cart/order line items.

### Changed

- `discountedUnitPrice` and `unitTaxAmount` are documented as **approximate** per-unit display values
  (they may not divide the exact line total evenly). Use the whole-line fields above for exact amounts.
- Regenerated client types and zod schemas from the updated OpenAPI spec.

## 0.3.13 (2026-08-29)

### Added

- **Credit discount fields on cart discount responses:** `creditCovered`, `creditRemaining` and
  `creditValueType`, plus the `time` discount value type.
- **`no_payment_required` payment provider + `none` checkout mode.** The payment-provider catalog is
  now amount-aware: a fully-discounted or sub-minimum cart returns a single `no_payment_required`
  provider (`checkoutMode: 'none'`), which the storefront renders as a "Confirm booking" step with no
  card entry. `PaymentProviderName` and the checkout-start `provider` field gain this value.

- Regenerated client types and zod schemas from the updated OpenAPI spec.

## 0.3.12 (2026-08-08)

### Breaking

- **Company name / VAT moved off the customer into a billing address.** `companyName` and
  `companyVatNumber` are no longer top-level fields on the writable customer DTOs
  (`NewOrderCustomer`, `ExistingOrderCustomer`, `UpdateCustomerProfile`, etc.) nor on the `Customer`
  response. They now live on a new optional `billingAddress` object (Shopify-style: the billing
  address owns business identity):
  - `billingAddress`: `{ firstName?, lastName?, companyName?, companyVatNumber?, addressLine1?,
    addressLine2?, city?, state?, postalCode?, country? }` — all optional; accepted on the writable
    customer DTOs and persisted to the customer's address book.
  - Migration: send company/VAT under `customer.billingAddress` instead of at the customer level.

### Added

- **Optional billing address at checkout.** The submitted billing address is snapshotted onto the
  cart and order (`billing*` fields on cart/order responses) and saved to the customer's reusable
  address book.
- **New checkout setting `customerBillingAddressRequirement`** (`CheckoutFieldRequirement`:
  `'hidden' | 'optional' | 'required'`) on `StorePublicSettings.checkoutSettings`, governing the
  billing-address street fields. When `required`, address line 1, city, postal code and country are
  mandatory. The existing `customerCompanyNameRequirement` / `customerCompanyVatNumberRequirement`
  now govern the company / VAT sub-fields of the billing address.

- Regenerated client from updated OpenAPI spec

## 0.3.11 (2026-08-01)

- Custom attributes on appointments:
  - `CreateAppointment` accepts an optional `customAttributes` — a flat map of string keys to string
    values (`Record<string, string>`) for attaching arbitrary data (booking source, party size,
    external reference, small JSON strings, etc.) at creation time. Max 250 entries; keys up to 255
    chars, values up to 5000 chars.
  - Appointment responses now echo `customAttributes`.
- Regenerated client from updated OpenAPI spec

## 0.3.10 (2026-07-26)

- Configurable required customer fields + contact snapshot at checkout:
  - New `StorePublicSettings.checkoutSettings` (`CheckoutSetting`) exposes which customer fields are
    required at checkout: `customerFirstNameRequired` (boolean) plus `customerPhoneRequirement`,
    `customerCompanyNameRequirement`, and `customerCompanyVatNumberRequirement`, each a
    `CheckoutFieldRequirement` (`'hidden' | 'optional' | 'required'`). Last name and email are always
    required. Enforced by the storefront for returning/new customers.
  - New types: `CheckoutSetting`, `CheckoutFieldRequirement`
  - Customer now carries `companyName` / `companyVatNumber`: added to customer responses (checkout,
    order, appointment, self-service profile) and accepted on the writable customer/profile DTOs
    (`NewOrderCustomer`, `ExistingOrderCustomer`, `NewAppointmentCustomer`, `ExistingAppointmentCustomer`,
    `UpdateCustomerProfile`, etc.). Checkout now persists `phone` (previously dropped) alongside the
    company fields.
  - Order/cart responses snapshot the customer contact captured when the order was placed:
    `customerFirstName`, `customerLastName`, `customerEmail`, `customerPhone`, `customerCompanyName`,
    `customerCompanyVatNumber`.
- Regenerated client from updated OpenAPI spec

## 0.3.9 (2026-07-22)

- `ProductService.getCurrentAvailabilitiesMerged()` (availability ranges) accepts an optional
  `duration` query param (booking duration in seconds; defaults to the product base duration).
  Ranges too short to fit the requested duration are omitted — mirrors `getCurrentAvailabilities()`.
- Regenerated client from updated OpenAPI spec

## 0.3.8 (2026-07-18)

- `CheckoutStartResponse` gained `publishableKey`: the Stripe platform publishable key matching the
  connected account's mode (test/live), so the storefront loads Stripe.js with the correct-mode key
- Google Ads click ID (`gclid`) tracking:
  - `SubmitCheckout` accepts optional `trackingData` (new `CheckoutTrackingData` type) to capture the
    `gclid` at checkout
  - Order responses now expose `gclid`: `OrderDetailResponse`, `OrderListItemResponse`, `CheckoutOrder`,
    `AppointmentDetailOrder`
- `ProductService.getCurrentAvailabilities()` accepts an optional `duration` query param (booking
  duration in seconds; defaults to the product base duration)
- Regenerated client from updated OpenAPI spec

## 0.3.7 (2026-07-06)

- Added customer file uploads for file-upload checkout/feedback questions:
  - `CustomerUploadService.presign()` — returns a presigned S3 PUT URL + file id so the browser can
    upload a customer's file directly to S3 (bytes never transit the API)
  - New types: `GenerateUploadUrl`, `GenerateUploadUrlResponse`, `CustomerUploadPresignData`,
    `CustomerUploadPresignResponses`, `CustomerUploadPresignResponse`
  - `CheckoutQuestionAnswer` now accepts an optional `fileIds` array to link uploaded files to the answer
  - Checkout/feedback question `type` unions gained `file-upload`; question responses expose `fileConfig`
    (allowed categories, max size, max files)
- Regenerated client from updated OpenAPI spec

## 0.3.5 (2026-07-05)

- Added `throwOnError` option to `setupOpencals()`: when set, failed requests re-throw as
  `OpencalsApiError` instead of resolving to `{ data: undefined, error }`. Defaults to the client
  default (false), so existing consumers are unaffected.

## 0.3.3 (2026-06-28)

- Added appointment guests support:
  - `AppointmentService.addGuest()` and `AppointmentService.removeGuest()`
  - New types: `AddGuest`, `AppointmentGuest`, `AppointmentGuestDto`
- Added `InvoiceService` with `InvoiceService.list()` for listing invoices on customer orders
  - New types: `Invoice`, `InvoiceListData`, `InvoiceListResponse`, `InvoiceListResponses`
- Regenerated client from updated OpenAPI spec

## 0.3.2 (2026-06-21)

- Added discount/promo code support:
  - `CartService.applyCode()` and `CartService.removeCode()`
  - New types: `AppliedDiscount`, `ApplyCode`, `CartItemAppliedDiscount`, `OrderLineItemDiscount`, `OrderLineItemDiscountWritable`
- Added passwordless / magic link authentication:
  - `AuthService.requestLoginCode()`, `AuthService.verifyLoginCode()`, `AuthService.resolveLink()`
  - New types: `RequestLoginCode`, `VerifyLoginCode`, `ResolveLinkResponse`
- Regenerated client from updated OpenAPI spec

## 0.3.1 (2026-06-14)

- Fixed `AppointmentAddOn` type which was missing fields due to a backend OpenAPI schema name collision with a DTO (DTO renamed to `CreateAppointmentAddOnDto` on the backend)
- Regenerated client from updated OpenAPI spec

## 0.3.0 (2026-06-14)

- Added add-ons support: `AddonService`, with `CartAddOnItem`, `AppointmentAddOn`, and `OrderAddOnLineItem` types
- Added `StoreService.getStorePublicSettings()` for storefront currency and public store settings
- Regenerated client from updated OpenAPI spec

## 0.2.0 (2026-06-05)

- Grouped SDK methods into `*Service` classes by tag (e.g. `ProductService`, `AuthService`, `CartService`) via `containerName`
- Stripped controller prefix from operation IDs via `methodName` (e.g. `ProductService.list()` instead of `productList()`)
- Fixed `Auth` operations missing from spec (tag collision with admin controller)
- Rewrote README with updated examples and service table
- Regenerated client with updated operationIds (underscore separator)

## 0.1.2 (2026-06-01)

- Renamed `client_secret` to `clientSecret` on `CheckoutStartResponse` and `CheckoutStartResponseWritable`
- Regenerated client from updated OpenAPI spec

## 0.1.1 (2026-06-01)

- Renamed `external_domain` to `externalDomain` on `StorePublicSettings` and `StorePublicSettingsWritable`
- Regenerated client from updated OpenAPI spec

## 0.1.0 (2025-05-30)

Initial release.

- Auto-generated TypeScript client from Opencals Storefront OpenAPI spec
- Runtime Zod validation schemas for all API responses
- `setupOpencals()` for one-line SDK initialization with interceptors
- API key, error handler, and logging interceptors
- Helper utilities: `formatPrice`, `formatDuration`, timezone conversion, time interval merging
- Full support for: products, cart, checkout, customer auth, appointments, orders, feedback
