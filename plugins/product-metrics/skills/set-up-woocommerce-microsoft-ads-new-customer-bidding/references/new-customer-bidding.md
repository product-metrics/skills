# WooCommerce new customer bidding in Microsoft Ads (Bing)

Source: https://www.productmetrics.io/docs/bidding/new-customers/woocommerce-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/bidding/new-customers/woocommerce-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send first orders from WooCommerce to Microsoft Ads (Bing) as pm_new_customer through the UET Conversions API, and bid on new customers with a Custom event conversion goal.

For a customer's first paid WooCommerce order, Product Metrics sends the custom events **`pm_new_customer`** (the order's revenue) and **`pm_new_customer_profit`** (its profit) to your **Microsoft Ads (Bing)** UET tag through the UET Conversions API, **once per customer**. Microsoft Ads counts them through a **Custom event conversion goal**, and bids on new customers once you choose that goal for your campaign.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your WooCommerce store connected**: a WordPress administrator login, WordPress 6.4+ and PHP 8.1+ with WP-Cron running, and the shop at the root of an HTTPS domain (no subfolder, no custom port). You install the Product Metrics plugin, connect it with a one-time setup token, choose your paid order statuses and link the store to your property. See [WooCommerce](https://www.productmetrics.io/docs/platforms/woocommerce).
- **Your additional costs active**, for the profit event: [Costs](https://www.productmetrics.io/docs/using/costs).
- **A Microsoft Advertising login** that can edit UET tags and conversion goals, to copy the UET tag ID and its Conversions API token. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

## In the app

### 1. Connect your WooCommerce store and Microsoft Ads

**Store:** install the **Product Metrics for WooCommerce** plugin, then paste your one-time setup token under **WooCommerce → Product Metrics** and select **Connect store**. Then link the store to your property. See [WooCommerce](https://www.productmetrics.io/docs/platforms/woocommerce).

**Microsoft Ads:** in Microsoft Advertising, open your UET tag (or create one), choose **Use Conversions API** and copy the token ([Microsoft's steps](https://learn.microsoft.com/en-us/advertising/guides/uet-conversion-api-integration)). Then add the **UET tag ID** and **Conversions API token** under **Tracking → Microsoft Advertising Conversions API → Connect Microsoft Advertising**. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

On WooCommerce, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). Left on **Not configured**, consent counts as not given. Microsoft Ads gets an event only with marketing consent (ad user data); the `pm_` events also need analytics, and the Microsoft click ID needs ad storage. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

**You should see:** the plugin says **Store connected successfully.** and **Webhooks: 2 of 2 active**; the app says **Microsoft Advertising destination saved**, and **Send test event** says Microsoft Advertising accepted the UET tag ID and token.

### 2. Check how WooCommerce decides new customers

Product Metrics looks for an earlier paid order from the same customer in **WooCommerce**: by customer account, or by **billing email** for guest orders. If it finds one, the customer is **returning**. If not, they are **new**.

- **Paid means the statuses you chose.** Only orders in the statuses selected under **Paid order statuses** (usually **Processing** and **Completed**) are sent, and only those count as earlier orders.
- **Guests are matched by billing email.** A guest who orders twice with the same billing email is returning on the second order.
- **Unpaid, failed and cancelled orders don't count**, as long as you left those statuses unselected.

Check a few recent orders before you bid on them. Ask your assistant: "Were my last 20 WooCommerce orders from new or returning customers?"

**You should see:** each order counted as new, returning or unknown.

### 3. Create the conversion goals

This step happens in Microsoft Advertising ([how to create a conversion goal](https://help.ads.microsoft.com/apex/index/3/en/56689)). Microsoft counts an event only once a conversion goal matches it.

1. From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**, then select **Create**.
2. Select **Business website**, then **Next**.
3. Choose the category **Purchase** and the type **Custom event**, and give the goal a name you recognise.
4. Set **Action** equal to `pm_new_customer`, or `pm_new_customer_profit` to bid on profit. Create one goal per event you want.
5. Under **Revenue**, choose **Conversion action value may vary**, so each event counts its own value.
6. Select the UET tag you added to Product Metrics and finish the goal.

Then check out with an email address that has never ordered from your store, with marketing and analytics consent accepted, and pay with your payment provider's test mode.

**You should see:** your goals under **Conversion goals**, recording a conversion after the test order.

### 4. Bid on new customers in Microsoft Ads

Choosing the goal a campaign bids on is your step, in Microsoft Advertising ([campaign conversion goals](https://help.ads.microsoft.com/apex/index/3/en/60138)):

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaigns**, then select your campaign's name and **Settings**.
2. At the bottom of the page, under **Conversions**, select **Choose conversion goals for this campaign**.
3. Add your new customer goal and select **Save**.
4. Bid with **Max conversion value**, with a **Target ROAS** if you set one. Microsoft Ads steers on the value you send, so the campaign values first orders and gives no value to repeat orders: for example 300% on revenue, or 100% on profit to break even on first orders.

| Bid on | Conversion goal on |
| --- | --- |
| New customer revenue (ROAS) | `pm_new_customer` |
| New customer profit (POAS) | `pm_new_customer_profit` |

Campaigns left on the account-level setting count every goal with **Include in "Conversions"** ticked, so choosing goals per campaign keeps an order from counting twice, once as `purchase` and once as a `pm_` event.

**You should see:** your new customer goal under the campaign's **Conversions** settings. Microsoft Ads then gives buyers who look like first-time customers higher priority.

### 5. Check it works

Open **Tracking → Microsoft Advertising Conversions API**: [Check tracking works](https://www.productmetrics.io/docs/using/check-tracking#5-microsoft-ads).

**You should see:** **Conversions API token** reads **Accepted by Microsoft Advertising**, **Sending** reads **On**, and delivery counts show under **Delivery**. The order check from step 2 shows your test order as new.

## How it works on WooCommerce

| | On WooCommerce |
| --- | --- |
| **Where the history comes from** | Account or guest billing email, paid statuses only |
| **Sent for** | The first paid order per customer |
| **Microsoft Ads event action** | `pm_new_customer`, `pm_new_customer_profit` |
| **Value** | The order's revenue, or its profit; a loss is sent as 0 |
| **Refunds** | Later refunds don't change the event |
| **Past orders** | Not imported; Product Metrics sends events up to 7 days old |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Events are delivered, but no conversions show in Microsoft Advertising** | Microsoft counts an event only once a conversion goal matches it. Check that the goal is a **Custom event** goal on the same UET tag, with **Action** equal to `pm_new_customer` or `pm_new_customer_profit`. |
| **Orders count as neither new nor returning** | Product Metrics could not tell from the order history (step 2). Those orders still go to Microsoft Ads as `purchase`, revenue and profit, just not as new or returning. |

## FAQ

### How do I bid on new customers in Microsoft Ads (Bing)?

Create a Custom event conversion goal on `pm_new_customer` (or `pm_new_customer_profit` for profit) on your UET tag, then add it under the campaign's **Settings → Conversions → Choose conversion goals for this campaign**. Microsoft Ads then gives buyers who look like first-time customers higher priority.

### Are WooCommerce guest orders sent as new customers?

Yes, a guest's first paid order is. Guests are matched by billing email, so a second order with the same billing email is returning.

### Which WooCommerce orders reach Microsoft Ads?

Only orders in the statuses you selected under **Paid order statuses**, usually **Processing** and **Completed**.

### Are past WooCommerce orders sent to Microsoft Ads?

No. Product Metrics sends events up to 7 days old, so orders are sent from the moment tracking is live.

### Does a refund remove the pm_new_customer event?

No. Later refunds and cancellations don't revise Microsoft Advertising events.

### Can I bid on returning customers in Microsoft Ads?

Yes. Product Metrics also sends `pm_returning_customer` and `pm_returning_customer_profit`: create a Custom event goal on one and choose it for the campaign. See [Returning customer bidding on WooCommerce in Microsoft Ads](https://www.productmetrics.io/docs/bidding/returning-customers/woocommerce-microsoft-ads).
