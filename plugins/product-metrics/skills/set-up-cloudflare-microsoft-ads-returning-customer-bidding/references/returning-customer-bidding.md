# Returning customer bidding in Microsoft Ads (Bing) on any website with Cloudflare

Source: https://www.productmetrics.io/docs/bidding/returning-customers/cloudflare-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/bidding/returning-customers/cloudflare-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send repeat orders from your website to Microsoft Ads (Bing) as pm_returning_customer through the UET Conversions API, and bid on returning customers with a Custom event conversion goal.

Each purchase on your website reaches Product Metrics, which checks the customer's history and, for **every repeat order** (not once per customer), sends the custom events **`pm_returning_customer`** (the order's revenue) and **`pm_returning_customer_profit`** (its profit) to your **Microsoft Ads (Bing)** UET tag through the UET Conversions API. Microsoft Ads counts them through a **Custom event conversion goal**, and bids on returning customers once you choose that goal for your campaign.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your website on Cloudflare Tracking**: its domain on Cloudflare DNS with the record proxied (the orange cloud), a workspace admin who signs in to Cloudflare and approves Product Metrics (that is the whole setup), and the website linked to your property. See [Any website (Cloudflare)](https://www.productmetrics.io/docs/platforms/cloudflare).
- **Your additional costs active**, for the profit event, with **Product cost fallback (%)** set: a website sends no product costs. See [Costs](https://www.productmetrics.io/docs/using/costs).
- **A Microsoft Advertising login** that can edit UET tags and conversion goals, to copy the UET tag ID and its Conversions API token. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

## In the app

### 1. Connect your website and Microsoft Ads

**Website:** add your website in Product Metrics, then sign in to Cloudflare and link the website to your property. See [Any website (Cloudflare)](https://www.productmetrics.io/docs/platforms/cloudflare).

**Microsoft Ads:** in Microsoft Advertising, open your UET tag (or create one), choose **Use Conversions API** and copy the token ([Microsoft's steps](https://learn.microsoft.com/en-us/advertising/guides/uet-conversion-api-integration)). Then add the **UET tag ID** and **Conversions API token** under **Tracking → Microsoft Advertising Conversions API → Connect Microsoft Advertising**. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

On Cloudflare Tracking, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). Microsoft Ads gets an event only with marketing consent (ad user data); the `pm_` events also need analytics, and the Microsoft click ID needs ad storage. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

**You should see:** the gateway card says **Gateway setup complete**; the app says **Microsoft Advertising destination saved**, and **Send test event** says Microsoft Advertising accepted the UET tag ID and token.

### 2. Check how your website decides returning customers

Cloudflare Tracking reads each purchase from your **order confirmation page**, not from a shop system, so it has no order history to look up. A buyer is **returning** when they are identified and Product Metrics has already seen them pay on your website. Product Metrics can't confirm that anyone is new.

- **No new customers.** Website orders are never sent as `pm_new_customer`.
- **Returning from what Product Metrics has seen.** History starts when tracking went live: a customer who bought before that is not recognised as returning.
  
- **Everything else is unknown.** An order that isn't returning is sent as `purchase`, `pm_order_revenue` and `pm_order_profit` only.
- **Want order history?** **Custom Store / Webhook Integration** lets a developer send every order from your backend, including the customer's order history. The website still needs Cloudflare Tracking to link visits to orders.

Check a few recent orders before you bid on them. Ask your assistant: "Were my last 20 website orders from new or returning customers?"

**You should see:** whether the order counts as returning or unknown.

### 3. Create the conversion goals

This step happens in Microsoft Advertising ([how to create a conversion goal](https://help.ads.microsoft.com/apex/index/3/en/56689)). Microsoft counts an event only once a conversion goal matches it.

1. From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**, then select **Create**.
2. Select **Business website**, then **Next**.
3. Choose the category **Purchase** and the type **Custom event**, and give the goal a name you recognise.
4. Set **Action** equal to `pm_returning_customer`, or `pm_returning_customer_profit` to bid on profit. Create one goal per event you want.
5. Under **Revenue**, choose **Conversion action value may vary**, so each event counts its own value.
6. Select the UET tag you added to Product Metrics and finish the goal.

Then test it: place two test orders on your website as the same identified customer, finishing each through to the order confirmation page, with marketing and analytics consent accepted in OneTrust, Cookiebot, Usercentrics or Osano.

**You should see:** your goals under **Conversion goals**, recording a conversion after the test order.

### 4. Bid on returning customers in Microsoft Ads

Choosing the goal a campaign bids on is your step, in Microsoft Advertising ([campaign conversion goals](https://help.ads.microsoft.com/apex/index/3/en/60138)):

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaigns**, then select your campaign's name and **Settings**.
2. At the bottom of the page, under **Conversions**, select **Choose conversion goals for this campaign**.
3. Add your returning customer goal and select **Save**.
4. Bid with **Max conversion value**, with a **Target ROAS** if you set one. Microsoft Ads steers on the value you send, so the campaign values repeat orders and gives no value to first orders: for example 500% on revenue, or 100% on profit to break even on repeat orders.

| Bid on | Conversion goal on |
| --- | --- |
| Returning customer revenue (ROAS) | `pm_returning_customer` |
| Returning customer profit (POAS) | `pm_returning_customer_profit` |

Campaigns left on the account-level setting count every goal with **Include in "Conversions"** ticked, so choosing goals per campaign keeps an order from counting twice, once as `purchase` and once as a `pm_` event.

**You should see:** your returning customer goal under the campaign's **Conversions** settings. Microsoft Ads then gives buyers who look like your repeat customers higher priority.

### 5. Check it works

Open **Tracking → Microsoft Advertising Conversions API**: [Check tracking works](https://www.productmetrics.io/docs/using/check-tracking#5-microsoft-ads).

**You should see:** **Conversions API token** reads **Accepted by Microsoft Advertising**, **Sending** reads **On**, and delivery counts show under **Delivery**. The order check from step 2 shows your test order as returning. A test order shows up under **Check your purchases** within two minutes.

## How it works on a website

| | On a website |
| --- | --- |
| **Where the history comes from** | Purchases Product Metrics has seen on your website |
| **Sent for** | Every paid order after the first |
| **Microsoft Ads event action** | `pm_returning_customer`, `pm_returning_customer_profit` |
| **Value** | The order's revenue, or its profit; a loss is sent as 0 |
| **Refunds** | Later refunds don't change the event |
| **Past orders** | Not imported; Product Metrics sends events up to 7 days old |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Events are delivered, but no conversions show in Microsoft Advertising** | Microsoft counts an event only once a conversion goal matches it. Check that the goal is a **Custom event** goal on the same UET tag, with **Action** equal to `pm_returning_customer` or `pm_returning_customer_profit`. |
| **Orders count as neither new nor returning** | Product Metrics could not tell from the order history (step 2). Those orders still go to Microsoft Ads as `purchase`, revenue and profit, just not as new or returning. |

## FAQ

### How do I bid on returning customers in Microsoft Ads (Bing)?

Create a Custom event conversion goal on `pm_returning_customer` (or `pm_returning_customer_profit` for profit) on your UET tag, then add it under the campaign's **Settings → Conversions → Choose conversion goals for this campaign**. Microsoft Ads then gives buyers who look like your repeat customers higher priority.

### Is pm_returning_customer sent for every repeat order?

Yes, for every paid order after the first, not once per customer.

### How does Product Metrics know a website buyer is returning?

The buyer is identified and Product Metrics has already seen them pay on your website. Every other order is sent as revenue and profit only.

### Does a customer who bought before tracking went live count?

No. History starts when tracking went live, so earlier purchases on your website aren't known.

### Does pm_returning_customer_profit work without product costs?

Yes. Profit uses your **Product cost fallback (%)** plus your additional costs.

### Does a refund remove the pm_returning_customer event?

No. Later refunds and cancellations don't revise Microsoft Advertising events.

### Can I bid on new customers in Microsoft Ads from my website?

Not with Cloudflare Tracking alone: website orders are never sent as `pm_new_customer`. See [New customer bidding on any website (Cloudflare) in Microsoft Ads](https://www.productmetrics.io/docs/bidding/new-customers/cloudflare-microsoft-ads).
