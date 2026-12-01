---
title: Subscription Plans, Add-ons, and Billing
---

:::note
Subscriptions and upgrades are coming soon. The steps below describe these upcoming workflows.
:::

AuditHub subscriptions apply to an [organization](/saas/guide/concepts/organizations). Your plan determines its monthly credit allowance, included seats, and project limit. Add-ons let you purchase extra credits or seats without changing your plan. For background on these resources, see [Credits](/saas/guide/concepts/credits) and [Seats](/saas/guide/concepts/seats).

## Where to manage your subscription

First, make sure the correct organization is active. You can [switch organizations](/saas/guide/pages/organizations) before making changes.

Open **Subscriptions and Credits** from any of these locations:

- [Organization Settings](/saas/guide/pages/organization_settings/subscriptions_and_credits).
- [Account Settings](/saas/guide/pages/account_settings/subscriptions_and_credits).
- The project's [Subscriptions and Credits tab](/saas/guide/pages/projects#subscription-and-credits).

The current plan card shows the actions available for your organization. These can include **Subscribe**, **Upgrade**, **Buy extra credits**, **Manage seats**, and **Manage billing**.

![Free plan with subscription and add-on controls](../../screenshots/billing_free_plan_actions.png)

## Choosing a plan

Choose a plan based on your organization's expected usage, team size, and number of projects.

| Plan       | Monthly price (USD) | Monthly credits           | Included seats            | Project limit             |
| ---------- | ------------------- | ------------------------- | ------------------------- | ------------------------- |
| Free       | $0                  | No recurring allowance    | 1                         | 1                         |
| Individual | $79                 | 8,000                     | 1                         | 5                         |
| Team       | $279                | 30,000                    | 3                         | 25                        |
| Business   | $899                | 110,000                   | 5                         | 100                       |
| Enterprise | Custom              | Defined by your agreement | Defined by your agreement | Defined by your agreement |

- **Free**: Explore AuditHub without commitments. New users receive a one-time onboarding bonus of 20,000 credits, valid for one year, through the [free demo](/saas/guide/on_boarding#free-demo-of-audithub).
- **Individual**: Light monthly use for solo security work.
- **Team**: Regular security checks by a small team.
- **Business**: Substantial monthly usage by a dedicated security team.
- **Enterprise**: A tailored subscription for larger or specialized requirements. Select **Contact us** to discuss your needs. Enterprise subscriptions are arranged directly with us and managed separately from Stripe.

Prices in the table are in USD. Review the final currency, taxes, and amount shown at checkout before confirming a purchase.

## Starting a subscription

If your organization uses the **Free** plan:

1. Open [Subscriptions and Credits](#where-to-manage-your-subscription) and select **Subscribe**.
2. Choose **Individual**, **Team**, or **Business** in the **Choose a plan** dialog.
3. Select **Continue to checkout**.

![Monthly subscription plan selection](../../screenshots/billing_choose_subscription_plan.png)

4. In Stripe Checkout, enter your contact, payment, and billing information. Review the recurring charge and confirm the subscription.

![Stripe Checkout for an Individual subscription](../../screenshots/billing_subscription_checkout.png)

After payment, AuditHub displays a confirmation page. Return to your original AuditHub tab, or select **Return to AuditHub**. It may take a moment for the subscription and credits to appear.

![Payment confirmation and return to AuditHub](../../screenshots/billing_payment_confirmation.png)

The plan name in the page header updates after activation.

![Active Individual plan in the organization header](../../screenshots/billing_active_plan_header.png)

The **Subscriptions and Credits** table then shows the paid plan alongside any remaining onboarding bonus credits. Paid monthly subscriptions renew automatically, with a new credit allowance for each billing period. **Unused monthly credits do not roll over to the next period**.

![Active subscription and onboarding bonus](../../screenshots/billing_active_subscription.png)

### Upgrading your plan

1. Open [Subscriptions and Credits](#where-to-manage-your-subscription) and select **Upgrade**.
2. Choose an available higher-capacity plan.
3. Select **Upgrade** in the dialog and follow the payment prompts.

Upgrades take effect immediately after payment is confirmed. Stripe calculates the prorated charge for the remainder of the current billing period, and the credit allowance is adjusted proportionally. For an Enterprise agreement, select **Contact us** instead.

![Upgrade subscription plan selection](../../screenshots/billing_upgrade_subscription.png)

### Cancelling your subscription

Open [Manage billing](#managing-billing), select **Cancel subscription** in Stripe, and follow the confirmation steps.

Cancellation takes effect at the end of the current billing period. Your subscription remains active until then. You can reverse a scheduled cancellation through the Stripe billing portal before it takes effect.

## Add-ons

### Extra credits

Organizations on the **Free**, **Individual**, **Team**, or **Business** plan can purchase extra credits through Stripe.

| Extra credits | One-time price (USD) | Validity  |
| ------------- | -------------------- | --------- |
| 5,000         | $50                  | 12 months |
| 10,000        | $100                 | 12 months |
| 20,000        | $200                 | 12 months |
| 40,000        | $400                 | 12 months |

To purchase credits:

1. Open [Subscriptions and Credits](#where-to-manage-your-subscription) and select **Buy extra credits**.
2. Choose a package in the **Buy extra credits** dialog.
3. Select **Continue to checkout** and complete payment through Stripe.
4. After the confirmation page appears, return to AuditHub to review the purchase.

![Extra credit packages and their validity](../../screenshots/billing_buy_extra_credits.png)

Purchased credits are valid for one year from the purchase date, independently of your monthly credit allowance. Purchasing extra credits does not change your plan's seat or project limits. For Enterprise credit requirements, contact us.

### Extra seats

Organizations on the **Individual**, **Team**, or **Business** plan can purchase extra seats for **$9 per seat per month**. Extra seats increase the user limit without changing the credit allowance or project limit.

Open **Manage seats** from [Subscriptions and Credits](#where-to-manage-your-subscription) or [Organization Settings > User Management](/saas/guide/pages/organization_settings/user_management).

![User Management with the Manage seats button and seat usage](../../screenshots/billing_user_management_seats.png)

The **Manage organization seats** dialog shows total seats, seats in use, available seats, and a breakdown of **Plan seats**, **Extra seats**, and any **Manual allowance** granted to the organization. Members and pending invitations reserve seats.

To add seats:

1. Use the **+** and **−** controls under **Adjust extra seats** to choose the desired total number of extra seats.
2. Review the displayed monthly cost.
3. Select **Buy … seats** to request the increase through Stripe.
4. Wait for confirmation and check the updated allowance before inviting more users.

![Selecting three extra seats and reviewing the monthly cost](../../screenshots/billing_add_extra_seats.png)

To reduce extra seats, lower the extra-seat total with the **−** control and select **Remove … seats**. Only unused extra seats can be removed; enough seats must remain for members and pending invitations.

![Seat allowance after purchase and removal of unused extra seats](../../screenshots/billing_remove_extra_seats.png)

Removing a user and reducing purchased seats are separate actions. Contact us to [remove a user or cancel an invitation](/saas/guide/pages/organization_settings/user_management).

:::note
Extra seat purchases are not available on the **Free** or **Enterprise** plan. Upgrade from Free to a paid monthly plan to purchase extra seats. For Enterprise seat changes, contact us.
:::

## Managing billing

Select **Manage billing** in [Subscriptions and Credits](#where-to-manage-your-subscription) to open the Stripe billing portal.

![Paid plan with the Manage billing action](../../screenshots/billing_manage_billing_access.png)

In the portal, you can:

- Review the current subscription and next billing date.
- Add or update a payment method.
- Update billing information.
- Review invoice history and open invoices to download invoices or receipts.
- Cancel a subscription or reverse a scheduled cancellation.

![Stripe billing portal with subscription, payment details, and invoice history](../../screenshots/billing_stripe_portal.png)

## Reviewing your balance and usage

Open [Organization Settings > Consumption](/saas/guide/pages/organization_settings/consumption) to review the available balance and usage by credit source. Active subscription credits and bonus or purchased credits appear separately, with their own validity periods. Expand **Previous and exhausted sources** to review older entries.

![Current and previous organization credit sources](../../screenshots/billing_credit_sources.png)

For usage by a single project, open its [Consumption tab](/saas/guide/pages/projects#consumption).
