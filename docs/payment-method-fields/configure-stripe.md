---
title: "Configure Stripe Payment Gateway"
category: "Payment Method Fields"
---
# Configure Stripe Payment Gateway

[Stripe](https://stripe.com/) is a globally recognized payment gateway that is completely free to integrate with [Paymattic](https://paymattic.com/). It supports 135+ currencies! You can accept payment from any debit card and credit card using Stripe. This article will guide you through **configuring** **Stripe** in your **WordPress** **Site** with the **Paymattic** plugin.

<iframe width="700" height="400" src="https://www.youtube.com/embed/GZyD9F2tk8M" title="How to Integrate Stripe on WordPress with Paymattic for FREE!" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Configuring Stripe Payment Method 

To learn how to configure the Stripe payment gateway through Paymattic, follow the steps with screenshots below –

First, go to **Payment Gateway** from the **Paymattic Navbar**, click the **Stripe** tab from the left sidebar, and the **Stripe Settings** page will open.

![Stripe Settings](/images/payment-method-fields/configure-stripe/Payment-Gateway-Stripe-1-scaled.webp)

Pick a mode with the **Test Mode** / **Live Mode** switch at the top right. **Test Mode** is for trial payments, so no real money moves. **Live Mode** charges real cards. A notice under the switch tells you which mode is on. If you change the mode, click **Save Settings** to apply it.

Each mode has its own Stripe connection. Under **Account connection**, choose how Paymattic connects to your Stripe account:

- **Stripe Connect** (Recommended): Sign in to Stripe and approve access. You don't copy any keys.
- **API keys**: Copy the keys from your Stripe dashboard and paste them into Paymattic.

### Connect with Stripe Connect

Stripe Connect is the quickest way to link your account. To connect, follow the steps below –

1. Choose **Test Mode** or **Live Mode** from the switch at the top right.
2. Under **Account connection**, select **Stripe Connect**.
3. Click the **Connect with Stripe** button. You are taken to Stripe.

![Stripe Connect](/images/payment-method-fields/configure-stripe/stripe-connect-1.webp)

On the Stripe page, enter your Stripe account's email address and click **Continue**. Then log in, choose the account you want to use, and approve the connection. If you don't have a Stripe account yet, you can create one here.

The page says **FluentCart, Inc. uses Stripe for secure payments**. FluentCart, Inc. is the platform that handles the connection for Paymattic, so this is expected. In **Test Mode**, you can also click **Use blank account** to connect a blank test account without filling in any details.

![Stripe Connect sign-in page](/images/payment-method-fields/configure-stripe/stripe-connect-2.webp)

Once you approve, Stripe sends you back to the **Stripe Settings** page, and a **Stripe account connected.** message appears. Your account name now shows with a **Connected** label, along with your role on that Stripe account.

![Stripe account connected](/images/payment-method-fields/configure-stripe/stripe-connect-3.webp)

Repeat these steps for the other mode. For example, connect **Test Mode** first to try a payment, then switch to **Live Mode** and connect again before you take real payments.

::: warning Saved API keys are replaced
Connecting a mode replaces the API keys you saved by hand for that mode. If you switch back to **API keys** later, you need to enter your keys again.
:::

::: tip Webhooks with Stripe Connect
When you connect, Paymattic also creates a webhook in your Stripe account. This webhook does not send every event Paymattic needs, so keep any webhook you added by hand. Make sure it sends all the events listed under **Webhook URL**. Read [Add Stripe Webhooks](#add-stripe-webhooks) to learn more.
:::

::: warning Active subscriptions
If you switch to Stripe Connect while you still have active Stripe subscriptions, Paymattic shows an **Active Stripe subscriptions found** message. Connect the same Stripe account you used to create those subscriptions. If you connect a different account, your existing subscriptions keep charging customers, but Paymattic can no longer track their renewals, cancel them, or issue refunds.
:::

To disconnect, click the **Disconnect** button on the connected account, as shown in the image above. Payments in that mode stop until you connect again or add API keys. The payment mode does not change on its own.

Disconnecting only removes the link from this site. To revoke access fully, remove the app under **Connected apps** in your Stripe Dashboard settings.

::: info Stripe keys in wp-config.php
If your site defines Stripe keys in the `wp-config.php` file (`WP_PAY_FORM_STRIPE_PUB_KEY` and `WP_PAY_FORM_STRIPE_SECRET_KEY`), the **Stripe Connect** option is turned off. Paymattic uses those keys instead.
:::

### Connect with API Keys

If you prefer to paste your keys, select **API keys** under **Account connection**. The **Test public key** and **Test Secret Key** fields appear. In **Live Mode**, they are called **Live public key** and **Live Secret Key**.

Then, you need to obtain the **Publishable key** and **Secret key** from your **Stripe Account**.

![Payment Mode Settings](/images/payment-method-fields/configure-stripe/Payment-Mode-Public-key-Secret-key.webp)

#### Get the Publishable Key and Secret Key from Stripe

To learn how to get **Publishable key** and **Secret Key** from your [Stripe](https://stripe.com/), follow the steps with screenshots below –

First, log in to your Stripe account from [here](https://dashboard.stripe.com/login). If you do not have an account, sign up from [here](https://dashboard.stripe.com/register).

Once you log in to the **Stripe Dashboard**, go to the **Developers** section from the **Navbar**, and click the **API keys** tab.

![Stripe Developer Settings](/images/payment-method-fields/configure-stripe/Developers-API-Key-scaled.webp)

Here, you will get both your **Publishable Key** and **Secret Key** for configuration. Copy them.

![Stripe API Keys](/images/payment-method-fields/configure-stripe/Publishable-key-Secret-key-from-Stripe-account.webp)

Go back to **Payment Gateway** from the **Paymattic Navbar**, click the **Stripe** tab, and select **API keys**. Paste the copied **Publishable key** and **Secret key** into the **Test public key** and **Test Secret Key** fields (or **Live public key** and **Live Secret Key** in **Live Mode**).

Finally, press the **Save Settings** button and your Stripe account will be integrated with Paymattic for your WordPress Site.

![Configure Stripe Keys](/images/payment-method-fields/configure-stripe/Paste-the-public-and-secret-keys-in-Paymattic-scaled.webp)

### Company Name and Stripe Meta Data

Once you configure Stripe, you can set up the company name, Stripe metadata and subscription proration if needed.

- **Company Name**: Enter the **Business Name** here that you want to be displayed in the payment form during checkout.
- **Stripe Meta Data**: Check this box if you want to send form input data to Stripe as metadata i.e., you can choose what you want to show after a successful payment or payment failures.
- **Subscription Proration**: Check **Disable prorated charges on subscription cancellation** to stop Stripe from charging a partial (prorated) amount when a fixed-term subscription, such as a 12-week plan, is canceled mid-billing cycle.

::: warning Remember
Always press the **Save Settings** button to save the changes you made in your Stripe Settings page.
:::

![Company Settings](/images/payment-method-fields/configure-stripe/Company-Name-and-Stripe-Meta-Data.webp)

### Add Stripe Webhooks

To learn how to configure the **Stripe Webhooks** to your WordPress Site, follow the steps with the screenshots below –

::: tip Important
To ensure your Stripe dashboard and Paymattic dashboard are in sync, you must configure the Stripe Webhooks.
:::

First, copy the **Webhook URL** and recommended **Webhook Events** for smooth transactions based on **Stripe** **Data** related to **Subscription/Recurring/Hold** payments.

You will need them later to configure Stripe Webhooks to your WordPress Site. You need this webhook even if you use **Stripe Connect**, since the webhook Stripe Connect creates does not send every event Paymattic needs.

![Webhook Settings](/images/payment-method-fields/configure-stripe/Copy-Webhook-URL-and-Events.webp)

Now, visit your [Stripe Dashboard](https://dashboard.stripe.com/test/dashboard), go to the **Developers** section from the **Navbar**, and click the **Webhooks** tab.

![Stripe Webhooks](/images/payment-method-fields/configure-stripe/Webhooks-from-Developers-section-scaled.webp)

Click the **+Create an endpoint** button.

![Create Webhook](/images/payment-method-fields/configure-stripe/Create-an-endpoint-button-scaled.webp)

Now, choose the events recommended by Paymattic for Stripe to send to your endpoint.

You can find your **desired events** by entering their **Name** or **Description** into the **Events** fields and can **select** **events** by clicking the **checkbox**.

::: info Webhook Events
The Events recommended by Paymattic are:

- **charge.succeeded**: Triggers when a charge is successfully processed, basically this event occurs when a payment is completed on Stripe.
- **charge.captured**: Triggers when a previously authorized charge is successfully captured. You must use this for **Hold payments**.
- **invoice.payment_succeeded**: Triggers when a payment for an invoice is successful. This is often used for **Subscription** **payments**.
- **invoice.payment_failed**: Triggers when a payment for a subscription renewal invoice fails. This is used to handle failed recurring payments, so Paymattic can update the subscription/payment status accordingly and notify you and your customer.
- **charge.refunded**: Triggers when a charge is refunded. This event helps track refund activity that happened on Stripe.
- **customer.subscription.deleted**: Triggers when a customer's subscription is canceled or ends. This could be due to customer action, automatic cancellation, or a failed payment after retries.
- **Checkout.session.completed**: Triggers when a checkout session is successfully completed. This event confirms that the customer successfully paid for the session.
- **checkout.session.async_payment_succeeded**: Triggers when a delayed payment, such as SEPA Direct Debit or another bank debit, clears. You need it if you accept bank debits.
- **checkout.session.async_payment_failed**: Triggers when the bank declines a delayed payment, such as SEPA Direct Debit. Paymattic then marks the payment as failed. You need it if you accept bank debits.
- **payment_intent.succeeded**: Triggers when a payment succeeds. This helps Paymattic confirm bank transfers and other payment methods.
- **charge.failed**: Triggers when a charge fails, so Paymattic can mark the payment as failed.
:::

::: info Delayed payments (SEPA Direct Debit and other bank debits)
With Stripe Hosted Checkout, your customers can pay with bank debits such as SEPA Direct Debit. These methods must be turned on in your Stripe account. A bank debit takes a few days to clear, so the payment stays pending at first. Then:

- If the payment clears, Paymattic marks it as paid through the **checkout.session.async_payment_succeeded** event.
- If the bank declines it, Paymattic marks it as failed through the **checkout.session.async_payment_failed** event. If it was the first payment of a subscription, Paymattic also cancels that subscription in Stripe, so the customer isn't charged again.

Your emails and integrations follow the real payment result, not the moment your customer clicked pay.

The **Stripe Settings** page shows a **Using SEPA Direct Debit? Update your Stripe webhook.** notice as a reminder. Once you add both events to your webhook, you can close the notice.
:::

Once you select all the suggested **Webhook Events**, Click the **Continue** button.

![Select Events](/images/payment-method-fields/configure-stripe/Select-events-to-send-scaled.webp)

Finally, paste the **Webhook URL** you copied from the **Stripe Settings** page into the **Endpoint URL** field and click the **Create destination** button.

And, the Stripe Webhooks will be configured with your WordPress Site!

![Configure Endpoint](/images/payment-method-fields/configure-stripe/Endpoint-webhook-URL-scaled.webp)

## Add Stripe in Forms

Once you finish setting up your **Stripe** payment gateway, you can easily add this payment method to any of your existing [Payment Form](/create-payment-form).

If you do not have any existing forms, read this [Create a Form from Scratch](/create-form-from-scratch) or [Create a Form using Templates](/simple-form-templates) documentation to create one.

To learn the detailed process of adding a payment method to an existing form, read this [Documentation](/use-payment-method-fields).

::: warning Important
Remember, the added **Stripe** payment method in your **Form** will not function unless you complete the configuration process properly.
:::

## Form Specific Stripe Settings

To learn how to customize the Settings of Stripe payment method for a specific form, refer to the article below:

[Form Specific Payment Settings](/customize-payment-settings)

::: tip Need Help?
If you have any questions, concerns, or suggestions, please contact our [support team](https://wpmanageninja.com/support-tickets/).
:::