---
title: Update generated code
pr_url: https://github.com/stripe/stripe-java/pull/2317
semver_level: major
is_stripe_api_change: true
---

* ⚠️ Remove support for `healthcare` on `issuing.AuthorizationCaptureParams.purchase_details`, `issuing.TransactionCreateForceCaptureParams.purchase_details`, and `issuing.TransactionCreateUnlinkedRefundParams.purchase_details`
* Add support for `accountTaxIds`, `customFields`, `description`, and `footer` on `PaymentLink.subscription_data.invoice_settings`
* Add support for `bw`, `ci`, `gh`, and `mu` on `tax.Registration.country_options`
* Add support for `accountTakeoverConfirmation`, `accountTakeoverReport`, `credentialChange`, `mfaAddition`, and `mfaRemoval` on `v2.signals.AccountActivityCreateParams`, `v2.signals.AccountActivity`, and `v2.signals.AccountEvaluationCreateParams.account_activity_details.data`
* Add support for `accountTakeover` on `v2.signals.AccountEvaluation.evaluated_signals` and `v2.signals.AccountSignal`
* Add support for `customerRisk` on `v2.signals.AccountSignal`
* Add support for new values `account_takeover` and `customer_risk` on enum `v2.signals.AccountSignalListParams.type`
* Add support for new values `account_takeover_confirmation`, `account_takeover_mitigation`, `account_takeover_report`, `credential_change`, `mfa_addition`, and `mfa_removal` on enums `v2.signals.AccountActivityCreateParams.type` and `v2.signals.AccountEvaluationCreateParams.account_activity_details.data.type`
* Add support for new value `account_takeover` on enum `v2.signals.AccountEvaluationCreateParams.requestedSignals`
* Add support for new value `account_takeover` on enum `v2.core.AccountEvaluationCreateParams.signals`
* Add support for event notification `V2SignalsAccountSignalCustomerRiskReadyEvent` with related object `v2.signals.AccountSignal`
