# Stripe Notes

A beginner-friendly, hands-on course for building and operating payment integrations with Stripe. The chapters move from payment concepts and a first safe integration to webhooks, subscriptions, marketplaces, testing, security, and production operations. Each completed chapter includes clear explanations, working examples, practice questions with answers, and a solved challenge.

> **Course status:** 67 of 67 chapters complete. All chapters are ready.

## Who this course is for

These notes are for web developers, students, and product builders who want to understand how Stripe fits into an application. You do not need previous Stripe experience. Basic knowledge of JavaScript, HTTP, JSON, and server-side web applications is helpful; the early chapters explain the payment vocabulary before relying on it.

## How to use the course

1. Follow the chapters in order. Later lessons build on terms and safeguards from earlier ones.
2. Work in a Stripe test environment and use test credentials and test payment details only. Do not try sample payments with real customer information.
3. Type the code examples into a small application. Read the request and response fields, then change one thing at a time and predict the result.
4. Attempt exercises before reading their answers. Use the challenge solution to compare your design after trying it yourself.
5. Keep Stripe secret keys on the server. Never put secret credentials, card numbers, or security codes into source control, browser code, screenshots, or logs.
6. Treat a browser redirect or client-side message as user-interface feedback, not final proof that an order is paid. Build order fulfillment around verified server-side state and the appropriate Stripe events.
7. Before using a lesson in a real product, check the current official Stripe documentation for your account, country, payment method, API version, and integration type. APIs, regional availability, requirements, and dashboard settings can change.

## Example application conventions

Where a server example needs a language, the course uses JavaScript with Node.js and Express. The same concepts apply to Stripe's other server SDKs. Examples use environment variables for credentials and a local database abstraction for orders; they do not include real credentials or collect raw card data on your server. Install the current supported SDK release for your project and follow its matching Stripe documentation rather than copying an old version number from an example.

The course distinguishes **your application order** from **Stripe payment objects**. Your application owns the product, order, fulfillment, and customer-facing status. Stripe processes payment actions and reports payment state. Your backend connects the two using durable identifiers, safe retries, and verified events.

## Course map

| # | Chapter | Status |
|---:|---|---|
| 001 | [Stripe and the online payments ecosystem](notes/001-stripe-and-the-online-payments-ecosystem.md) | Complete |
| 002 | [How an online payment moves from checkout to payout](notes/002-how-an-online-payment-moves-from-checkout-to-payout.md) | Complete |
| 003 | [Stripe account, business details, and merchant readiness](notes/003-stripe-account-business-details-and-merchant-readiness.md) | Complete |
| 004 | [Explore the Stripe Dashboard and Workbench](notes/004-explore-the-stripe-dashboard-and-workbench.md) | Complete |
| 005 | [Test mode, live mode, and sandbox boundaries](notes/005-test-mode-live-mode-and-sandbox-boundaries.md) | Complete |
| 006 | [API keys, secrets, and environment configuration](notes/006-api-keys-secrets-and-environment-configuration.md) | Complete |
| 007 | [Stripe API, SDKs, requests, and API versioning](notes/007-stripe-api-sdks-requests-and-api-versioning.md) | Complete |
| 008 | [Understand Stripe objects, identifiers, and metadata](notes/008-understand-stripe-objects-identifiers-and-metadata.md) | Complete |
| 009 | [Model products, prices, and catalogs](notes/009-model-products-prices-and-catalogs.md) | Complete |
| 010 | [Create and manage customer records](notes/010-create-and-manage-customer-records.md) | Complete |
| 011 | [Understand payment methods and reuse](notes/011-understand-payment-methods-and-reuse.md) | Complete |
| 012 | [Process payments with PaymentIntents](notes/012-process-payments-with-paymentintents.md) | Complete |
| 013 | [Build hosted checkout with Checkout Sessions](notes/013-build-hosted-checkout-with-checkout-sessions.md) | Complete |
| 014 | [Use Stripe.js safely in the browser](notes/014-use-stripejs-securely-in-the-browser.md) | Complete |
| 015 | [Build custom checkout with the Payment Element](notes/015-build-custom-checkout-with-the-payment-element.md) | Complete |
| 016 | [Confirm payments and handle client-side states](notes/016-confirm-payments-and-handle-client-side-states.md) | Complete |
| 017 | [Save payment details with SetupIntents](notes/017-save-payment-details-with-setupintents.md) | Complete |
| 018 | [Create no-code checkouts with Payment Links](notes/018-create-no-code-checkouts-with-payment-links.md) | Complete |
| 019 | [Design a safe backend payment integration](notes/019-design-a-safe-backend-payment-integration.md) | Complete |
| 020 | [Connect Stripe payments to your own order database](notes/020-connect-stripe-payments-to-your-own-order-database.md) | Complete |
| 021 | [Use idempotency and safe retry patterns](notes/021-use-idempotency-and-safe-retry-patterns.md) | Complete |
| 022 | [Handle API errors, declines, and payment failures](notes/022-handle-api-errors-declines-and-payment-failures.md) | Complete |
| 023 | [Support 3DS and Strong Customer Authentication](notes/023-support-3ds-and-strong-customer-authentication.md) | Complete |
| 024 | [Choose and enable local payment methods](notes/024-choose-and-enable-local-payment-methods.md) | Complete |
| 025 | [Support digital wallets and express checkout](notes/025-support-digital-wallets-and-express-checkout.md) | Complete |
| 026 | [Understand webhooks and event-driven payment workflows](notes/026-understand-webhooks-and-event-driven-payment-workflows.md) | Complete |
| 027 | [Verify webhook signatures and secure endpoints](notes/027-verify-webhook-signatures-and-secure-endpoints.md) | Complete |
| 028 | [Process events idempotently and handle event order](notes/028-process-events-idempotently-and-handle-event-order.md) | Complete |
| 029 | [Recover from webhook retries and delivery failures](notes/029-recover-from-webhook-retries-and-delivery-failures.md) | Complete |
| 030 | [Use Stripe CLI for development and testing](notes/030-use-stripe-cli-for-development-and-testing.md) | Complete |
| 031 | [Issue full and partial refunds](notes/031-issue-full-and-partial-refunds.md) | Complete |
| 032 | [Manage disputes and chargebacks](notes/032-manage-disputes-and-chargebacks.md) | Complete |
| 033 | [Reduce fraud with Stripe Radar](notes/033-reduce-fraud-with-stripe-radar.md) | Complete |
| 034 | [Understand Stripe Billing and subscription models](notes/034-understand-stripe-billing-and-subscription-models.md) | Complete |
| 035 | [Create subscriptions and collect recurring payments](notes/035-create-subscriptions-and-collect-recurring-payments.md) | Complete |
| 036 | [Handle subscription status and lifecycle events](notes/036-handle-subscription-status-and-lifecycle-events.md) | Complete |
| 037 | [Manage trials, proration, upgrades, and cancellations](notes/037-manage-trials-proration-upgrades-and-cancellations.md) | Complete |
| 038 | [Create invoices and understand invoice states](notes/038-create-invoices-and-understand-invoice-states.md) | Complete |
| 039 | [Apply coupons, promotion codes, and discounts](notes/039-apply-coupons-promotion-codes-and-discounts.md) | Complete |
| 040 | [Enable self-service with the Customer Portal](notes/040-enable-self-service-with-the-customer-portal.md) | Complete |
| 041 | [Build usage-based and metered billing](notes/041-build-usage-based-and-metered-billing.md) | Complete |
| 042 | [Calculate and collect tax with Stripe Tax](notes/042-calculate-and-collect-tax-with-stripe-tax.md) | Complete |
| 043 | [Understand Stripe Connect for platforms and marketplaces](notes/043-understand-stripe-connect-for-platforms-and-marketplaces.md) | Complete |
| 044 | [Onboard and verify connected accounts](notes/044-onboard-and-verify-connected-accounts.md) | Complete |
| 045 | [Choose direct, destination, and separate charge flows](notes/045-choose-direct-destination-and-separate-charge-flows.md) | Complete |
| 046 | [Manage application fees, transfers, and payouts](notes/046-manage-application-fees-transfers-and-payouts.md) | Complete |
| 047 | [Handle Connect webhooks and account context](notes/047-handle-connect-webhooks-and-account-context.md) | Complete |
| 048 | [Design Connect platform risk and compliance controls](notes/048-design-connect-platform-risk-and-compliance-controls.md) | Complete |
| 049 | [Accept in-person payments with Stripe Terminal](notes/049-accept-in-person-payments-with-stripe-terminal.md) | Complete |
| 050 | [Reconcile balances, transactions, and payouts](notes/050-reconcile-balances-transactions-and-payouts.md) | Complete |
| 051 | [Use reports for financial operations](notes/051-use-reports-for-financial-operations.md) | Complete |
| 052 | [Test payment scenarios with test data and test cards](notes/052-test-payment-scenarios-with-test-data-and-test-cards.md) | Complete |
| 053 | [Write automated tests for Stripe integrations](notes/053-write-automated-tests-for-stripe-integrations.md) | Complete |
| 054 | [Understand PCI scope and protect cardholder data](notes/054-understand-pci-scope-and-protect-cardholder-data.md) | Complete |
| 055 | [Secure Dashboard access and API credentials](notes/055-secure-dashboard-access-and-api-credentials.md) | Complete |
| 056 | [Handle customer data privacy and retention](notes/056-handle-customer-data-privacy-and-retention.md) | Complete |
| 057 | [Prepare a Stripe integration for production](notes/057-prepare-a-stripe-integration-for-production.md) | Complete |
| 058 | [Monitor payments, events, and integration health](notes/058-monitor-payments-events-and-integration-health.md) | Complete |
| 059 | [Support customers and investigate payment issues](notes/059-support-customers-and-investigate-payment-issues.md) | Complete |
| 060 | [Support currencies, regions, and localized checkout](notes/060-support-currencies-regions-and-localized-checkout.md) | Complete |
| 061 | [Explore advanced Stripe products and integration boundaries](notes/061-explore-advanced-stripe-products-and-integration-boundaries.md) | Complete |
| 062 | [Capstone: Build an online store checkout](notes/062-capstone-build-an-online-store-checkout.md) | Complete |
| 063 | [Capstone: Build a recurring SaaS billing flow](notes/063-capstone-build-a-recurring-saas-billing-flow.md) | Complete |
| 064 | [Capstone: Design a marketplace with Connect](notes/064-capstone-design-a-marketplace-with-connect.md) | Complete |
| 065 | [Troubleshoot common Stripe integration problems](notes/065-troubleshoot-common-stripe-integration-problems.md) | Complete |
| 066 | [Manage API version upgrades and documentation changes](notes/066-manage-api-version-upgrades-and-documentation-changes.md) | Complete |
| 067 | [Glossary, final review, and practice challenges](notes/067-glossary-final-review-and-practice-challenges.md) | Complete |

## Learning projects

The course grows a small online store from a product catalog into a reliable payment integration. Later projects add recurring billing and marketplace payments. Each project uses test data first and keeps application order state separate from Stripe's payment state.

## Safety and scope

Payment rules, tax obligations, supported payment methods, account requirements, and legal duties depend on business, country, and product. These notes teach integration concepts; they are not legal, tax, or compliance advice. Confirm requirements with qualified advisers and the current Stripe documentation before launch. Never commit API secrets or use real payment credentials in learning exercises.

## Official references

- [Stripe Documentation](https://docs.stripe.com/)
- [Stripe API Reference](https://docs.stripe.com/api)
- [Stripe Testing](https://docs.stripe.com/testing)
- [Stripe Security Guide](https://docs.stripe.com/security/guide)

## License

These notes are released under the MIT License. See [LICENSE](LICENSE).
