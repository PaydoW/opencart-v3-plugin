# PayDo Payment Gateway for OpenCart 3

Version **2.2.1**. PayDo payment extension for OpenCart 3.x, with English and Russian interface translations.

Customers select **Paydo** in the store's payment methods and click **Pay** on the confirmation step. The extension supports two redirect-based flows:

- **PayDo Hosted Page**: PayDo displays the methods available to the customer. No `paymentMethod` is sent when creating the invoice.
- **Specific payment method**: the customer selects an enabled method in the PayDo section of checkout, then opens that method's payment form on PayDo.

Card entry, CVV, expiry details and 3DS are handled on PayDo-hosted pages. The extension does not collect card details.

## Requirements

- An existing OpenCart 3.x installation and its required PHP/database environment.
- PHP cURL with outbound HTTPS access to `api.paydo.com` and valid CA certificates. TLS verification is enabled by the extension.
- A publicly reachable HTTPS storefront for customer redirects and PayDo IPN delivery.
- A PayDo merchant account with a project approved and configured for the payment methods, currencies and countries you intend to accept.
- An OpenCart administrator with permission to access and modify `extension/payment/paydo`, and store database permissions to create and alter the extension's invoice table.

## Install or update

1. Download `paydo_payment.ocmod.zip` from the appropriate [GitHub release](https://github.com/PaydoW/opencart-v3-plugin/releases). Use the installation asset, rather than GitHub's automatically generated source-code ZIP.
2. Back up the store files and database before installing or updating.
3. In OpenCart admin, open **Extensions → Installer** and upload `paydo_payment.ocmod.zip`. Wait for installation to finish.
4. Open **Extensions → Extensions**, select **Payments**, locate **Paydo**, and click **Install** for a new installation. For an update, leave the existing extension installed.
5. Click **Edit** beside **Paydo**. Opening this page upgrades the extension settings and invoice table in place. Existing keys and order-status mappings are retained; new method-selection settings default to the general Hosted Page flow.
6. If the store uses modifications, open **Extensions → Modifications** and click **Refresh**. Refresh the theme cache from the dashboard's developer settings if old templates remain visible.
7. Complete the PayDo project setup and store settings below, then click **Save**.

Do not uninstall the extension to update it: **Uninstall deletes its settings and local PayDo invoice records**. Keep the backup until you have verified the update. A rollback after a database migration may require restoring both the previous files and database.

The installation archive contains `upload/`, `install.xml`, `README.md`, `CHANGELOG.md` and `LICENSE`. There is no additional enclosing project directory inside the ZIP.

## Prepare the PayDo project

Use credentials from the same project throughout the configuration. Development and production projects may have different keys and available methods.

1. Sign in to your PayDo merchant account. Open **Projects → Projects List → Details** for the project used by this store.
2. Copy its public and secret keys into the module's **Public key** and **Secret key** fields. These are required for every payment mode.
3. For individual-method synchronization, copy the project's UUID into **Project ID** and obtain an authorized JWT Bearer token using PayDo's [authentication/token instructions](https://docs.paydo.com/merchant-account-new/authentication-token-creation). Enter the token alone in **JWT token**, without the `Bearer ` prefix; the module adds that prefix. If token issuance is not available for your account, ask PayDo support to confirm how to obtain an authorized token. The public key, secret key and project UUID are not substitutes for this token.
4. Confirm with PayDo that the required methods, currencies and countries are enabled for that project. Synchronizing the module does not activate a payment method in the PayDo account.

Public/secret keys, project UUID and JWT authorization are described in the [PayDo Invoice and Payment Method API documentation](https://docs.paydo.com/merchant-account-new/invoice-api). Keep secret keys and JWT tokens private; do not include them in screenshots, Git commits or support tickets.

### Configure Checkout IPN notifications

On the module settings page, copy the generated **IPN URL**. Its structure is:

```text
https://YOUR-STORE/index.php?route=extension/payment/paydo/callback
```

If OpenCart is installed in a subdirectory, use the generated URL including that subdirectory. Verify that it uses the public HTTPS address of the correct store.

In the same PayDo project, open its **IPN** settings, add a notification of type **Checkout**, paste the generated URL and save. See [PayDo IPN configuration](https://docs.paydo.com/merchant-account-new/payment-lifecycle/integration-flows). This callback must be reachable by PayDo without a store login, HTTP authentication or an interactive firewall challenge. Configure another store's notifications separately when sharing a project.

Do not use the success or failure redirect as the IPN destination. The module sends its customer return URLs when creating an invoice; customers returning to those pages do not by themselves prove that payment succeeded.

## Configure OpenCart

Open **Extensions → Extensions → Payments → Paydo → Edit**. The following labels are from the English interface.

| Field or control | Required and purpose |
| --- | --- |
| **Public key** | Required in every mode. From this PayDo project's details. |
| **Secret key** | Required in every mode. From the same project's details; used to sign invoice requests. |
| **Payment methods selection** | Choose **Disabled** for the general Hosted Page flow, or **Enabled** to show selected methods in the PayDo checkout section. |
| **PayDo Hosted Page** | Used when **Payment methods selection** is enabled. Choose whether to offer the general Hosted Page alongside individual methods. |
| **Project ID** | Required to synchronize individual methods. The PayDo project UUID. Not required for the general Hosted Page flow. |
| **JWT token** | Required to synchronize individual methods. Authorized Bearer token for the project; used only for synchronization. |
| **Sync payment methods** / **Sync from PayDo** | Fetches the currently enabled methods for the entered project using the current **Project ID** and **JWT token**. Saving those fields first is not required. |
| **Enabled PayDo methods** | Select the synchronized methods customers may use. At least one must be selected if selection mode is enabled and **PayDo Hosted Page** is disabled. |
| **Search method...** | Optional filter for the method list by title or ID. Does not change the selected methods. |
| **Status for order on waiting payment** | Set the store's pending/unpaid order status, for example **Pending**. |
| **Status for order on success payment** | Set the status used after the module verifies payment, for example **Processing** or **Complete**, according to your fulfilment workflow. |
| **Status for order on failed payment** | Set the status for a verified failure, for example **Failed**. |
| **Sort order** | Optional checkout ordering value; lower values appear earlier. |
| **Status** | Set **Enabled** to offer Paydo at checkout; **Disabled** hides the extension. |

Select suitable, distinct order-status mappings before enabling payments; do not map a waiting payment to a paid/fulfilled status. Click **Save** after changing the form.

### General Hosted Page only

1. Enter **Public key** and **Secret key**.
2. Set **Payment methods selection** to **Disabled**. No Project ID, JWT token or method synchronization is needed.
3. Set the three order-status mappings and **Status → Enabled**, then save.
4. Configure the Checkout IPN URL in PayDo.

With selection disabled, any browser-posted method is ignored. The invoice is created without a specific method, and PayDo determines which methods to display.

### Individual methods, with an optional Hosted Page choice

1. Enter the project's keys, **Project ID** and **JWT token**.
2. Set **Payment methods selection → Enabled**.
3. Set **PayDo Hosted Page → Enabled** to retain the general choice, or **Disabled** to offer only selected methods.
4. Click **Sync from PayDo**, wait for the loaded-methods message, then check the desired entries under **Enabled PayDo methods**. Use **Search method...** to find them.
5. Set the order-status mappings and **Status → Enabled**, then save. Configure the Checkout IPN URL in PayDo.

Newly synchronized methods are not selected automatically. Existing selections remain available only while the project still returns those methods. Method IDs, including card-acquiring IDs, come from the API and are not hardcoded. Availability to an actual payer can also depend on PayDo's project, currency and location rules.

A successful synchronization loads the list immediately, but you must save to persist your checkbox selections and credentials. Refresh synchronization after changes to the project's methods. The JWT is not sent during invoice creation or invoice verification.

## Verify the integration with a test payment

Use a staging store and a PayDo project/payment method configured for testing. Ask PayDo which test procedure and test credentials apply to your project; this module has no **Test mode** switch and supplies no test card numbers. If PayDo requires a live test, agree the amount and procedure first: completing that payment may charge real funds.

1. Create a low-value test product/order in a currency supported by the project. Open checkout as a customer and select **Paydo**.
2. For selection mode, choose one of the configured methods in the PayDo confirmation section. Click **Pay** and check that the correct PayDo payment page opens with the expected order, amount and currency.
3. Complete the approved test flow on PayDo, including 3DS when required. Return to the store and keep **Checking payment** open while it verifies the invoice.
4. Check the PayDo merchant account and the OpenCart order history. A verified successful payment should apply **Status for order on success payment**; an unpaid invoice must not be treated as paid.
5. In module settings, click **Invoices** and compare **Order ID**, **Invoice ID**, **Payment option**, **Transaction ID**, **Amount** and **Currency** with the test. Review **Invoice status**, **Transaction state**, **Retries** and **Last verification note** when confirmation is delayed.
6. Verify Checkout IPN delivery to this store in PayDo's notification tooling or with PayDo support. Also test a declined/cancelled flow and confirm that it does not mark the order paid. Cancellation may remain pending until PayDo confirms a terminal outcome.
7. If you offer both modes, repeat with **PayDo Hosted Page** and an individual method. Check that revisiting a confirmed payment does not create another paid transition.

Opening the payment form, creating an invoice or receiving HTTP 200 from an API is not evidence that funds were paid. Successful end-to-end testing includes the payment outcome and its verified order-status update.

## Confirmation, retries and manual review

The module reads the invoice from PayDo v3 before applying a new payment outcome. It validates the invoice ID, order ID, amount, currency and transaction IDs when available. It supports ordinary `invoice.txid` / `transaction.txid` and card `transaction.id` notifications. Callback states alone do not prove failure, and a delayed notification cannot downgrade a locally confirmed paid invoice.

An active invoice retains its original payment method. Selecting another method for that order produces an explanatory error instead of silently opening the wrong form. Failed invoices can be retried; do not repeatedly create replacement payments while an existing outcome is uncertain.

The customer result page makes a bounded series of verification requests. Server checks also enforce retry counts and increasing delays; these are request-driven, **not a background cron job**. Closing the page does not schedule an independent worker. IPN delivery is therefore essential when a customer does not return. Pending/API-error callbacks return HTTP 503 to request redelivery.

The **Invoices** page displays the latest 100 records for inspection. It does not provide a retry or reconciliation button. If verification reaches manual review, check the transaction in PayDo, compare the identifiers and order totals, and resolve the order through your normal administrative process or PayDo support. Do not mark an order paid based only on the customer's redirect or ask the customer to pay again before checking the existing transaction.

## Troubleshooting

| Symptom or message | What to check |
| --- | --- |
| Paydo is missing from checkout | Check installation under **Payments**, **Status → Enabled**, saved settings and checkout/theme compatibility. If selection mode is enabled, retain Hosted Page or select at least one synchronized method. |
| `Field required` | Fill **Public key** and **Secret key** from the same project and save. |
| `Enable PayDo Hosted Page or select at least one specific payment method.` | Enable Hosted Page or check a method and save. Synchronizing alone does not select methods. |
| `Enter Project ID and JWT token before syncing payment methods.` | Both fields are needed for synchronization; enter the project UUID and token without `Bearer `. |
| Synchronization HTTP 401/403 | Check the JWT's validity and authorization for the selected project; obtain a replacement through PayDo if expired. |
| Synchronization HTTP 404/422 | Check the Project ID and its format/permissions. Ensure it is a project UUID, not a public key or payment-method ID. |
| `PayDo did not return any enabled payment methods.` | Confirm methods are enabled for this project in PayDo. The module filters out disabled entries. |
| Connection error, HTTP 5xx or malformed API response | Check hosting outbound HTTPS access, cURL, DNS, CA certificates and PayDo availability. Retry later for a service outage. Do not disable TLS verification. |
| `PayDo could not create the payment invoice.` | Check the project's matching public/secret keys, supported order currency/amount and method availability. Check for an existing transaction before repeating payment. |
| Active-invoice payment-method error | Select the method used for the first attempt on that order. Investigate the existing invoice before starting a replacement payment. |
| Paid in PayDo but still waiting in OpenCart | Check the correct project's Checkout IPN URL, public reachability, notification delivery, server API access and saved order-status mappings. Inspect **Invoices** and compare invoice/order IDs, amount, currency and transaction. |
| `invoice_unavailable`, `transport_error`, `http_...` or `invoice_not_paid` in **Last verification note** | These record an unavailable API response or an invoice not yet confirmed paid. Check PayDo and the network; review exhausted retries manually. |
| Old template or missing method selector | Confirm the updated files were installed, refresh OpenCart modifications/theme cache and check custom checkout/theme overrides. |
| Admin permission error | Sign in again to refresh the session token and check the user group's access/modify permissions for `extension/payment/paydo`. |

Callback diagnostics are written with a `[PayDo]` prefix to OpenCart's configured error log, accessible through **System → Maintenance → Error Logs** on standard OpenCart 3 installations. The physical log is under the configured `DIR_LOGS` location, which may be outside the web root. No callback entry is proof of successful payment; rejected/mismatched notifications must be investigated.

When contacting support, provide the module/OpenCart/PHP versions, mode, timestamp, order ID, invoice ID, HTTP code and sanitized log messages. Exclude secret keys, JWT tokens and card details.

## API endpoints

- `POST https://api.paydo.com/v3/invoices/create`
- `GET https://api.paydo.com/v3/invoices/{invoiceId}`
- `GET https://api.paydo.com/v3/instrument-settings/payment-methods/available-for-application/{projectId}`
- Customer redirect: `https://checkout.paydo.com/{locale}/payment/invoice-preprocessing/{invoiceId}`

## Development checks and release packaging

Run from the repository root:

```sh
php tests/paydo_logic_test.php
php tests/paydo_admin_test.php
find upload -name '*.php' -print0 | xargs -0 -n1 php -l
git diff --check
```

Build the installation asset using the same inputs as `.github/workflows/release.yml`, starting without an old archive so removed files cannot remain in the ZIP:

```sh
zip -r paydo_payment.ocmod.zip upload/ install.xml README.md CHANGELOG.md LICENSE
unzip -t paydo_payment.ocmod.zip
unzip -l paydo_payment.ocmod.zip
unzip -p paydo_payment.ocmod.zip install.xml
```

The GitHub workflow builds and publishes this asset when a tag matching `v*` is pushed. For this release the intended tag is `v2.2.1`. Review the version in `install.xml` and the bundled documentation before tagging. Generated `*.ocmod.zip` files are ignored by Git; tests, local backups, credentials and `.git/` must not be packaged.

## Support

- [PayDo documentation](https://docs.paydo.com/)
- [Open an issue](https://github.com/PaydoW/opencart-v3-plugin/issues)
- [PayDo support](https://paydo.com/contacts-page-customer-support/)

## License

MIT. See [LICENSE](LICENSE).
