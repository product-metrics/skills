# Lightspeed Microsoft Ads server-side conversion tracking (UET Conversions API)

Source: https://www.productmetrics.io/docs/tracking/server-side/lightspeed-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/tracking/server-side/lightspeed-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send every paid Lightspeed order to your Microsoft Ads UET tag from the server, through the UET Conversions API, with profit, new customer and LTV as custom events.

Every paid Lightspeed order is confirmed from your shop's own order data and sent [from Product Metrics' server](https://www.productmetrics.io/docs/concepts/server-side-tracking) to your **Microsoft Ads UET tag** as `purchase`, through Microsoft's **UET Conversions API**. Revenue, profit, new and returning customer and lifetime value go with it as `pm_` custom events. This is [server-side, adblocker-proof conversion tracking](https://www.productmetrics.io/docs/features/ad-blocker-proof-tracking).

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your Lightspeed eCom (C-Series) shop connected**: a back-office administrator login (an API key can't sign in), the shop's cluster, hostname and numeric Shop ID, and an enabled API key with its secret that has Read on Content, Products, Customers and Orders, and Read and Write on Settings and Tracking. The shop can't already be connected to another workspace, and it reads **Active** with **Configuration is current** before you link your property. See [Lightspeed](https://www.productmetrics.io/docs/platforms/lightspeed).
- **Your shop domain on Cloudflare**, with its DNS record proxied (the orange cloud), and a workspace admin who signs in to Cloudflare once.
- **A Microsoft Advertising login** that can edit UET tags and conversion goals, to copy the UET tag ID and its Conversions API token. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

## In the app

### 1. Connect your Lightspeed shop and Microsoft Ads

**Store:** add a Lightspeed API key in Product Metrics and sign in to Cloudflare for the gateway, then link the shop to your property. See [Lightspeed](https://www.productmetrics.io/docs/platforms/lightspeed).

**Microsoft Ads:** in Microsoft Advertising, open your UET tag (or create one), choose **Use Conversions API** and copy the token ([Microsoft's steps](https://learn.microsoft.com/en-us/advertising/guides/uet-conversion-api-integration)). Then add the **UET tag ID** and **Conversions API token** under **Tracking → Microsoft Advertising Conversions API → Connect Microsoft Advertising**. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

**You should see:** **Connection status**, **Credential status** and **Installation status** read **Active**, **Configured** and **Active**, publication reads **Configuration is current**, and the gateway says **Gateway setup complete**; the app says **Microsoft Advertising destination saved**, and **Send test event** says Microsoft Advertising accepted the UET tag ID and token.

### 2. Set your consent banner

On Lightspeed, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). Microsoft Ads gets an event only with marketing consent (ad user data); the `pm_` events also need analytics, and the Microsoft click ID needs ad storage. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

**You should see:** **Tracking → Configure consent** names the banner your shop shows.

### 3. Check it works

In **Tracking**, open the **Tracking SDK** link under the Cloudflare gateway's **Live endpoints**: it returns JavaScript (the collector only accepts POST requests). Then **place and pay for a test order** with marketing cookies accepted.

**You should see:** **Live endpoints** lists the **Tracking SDK** and **Event collector** on your shop domain, and the order appears for the linked property. More checks: [Check tracking works](https://www.productmetrics.io/docs/using/check-tracking).

### 4. Create conversion goals in Microsoft Advertising

This step happens in Microsoft Advertising ([how to create a conversion goal](https://help.ads.microsoft.com/apex/index/3/en/56689)). Microsoft counts an event only once a conversion goal matches it. Create a **Custom event** goal on the same UET tag with **Action** equal to `purchase`, and one for each `pm_` value you want to measure, for example `pm_order_profit` ([every event action](https://www.productmetrics.io/docs/channels/microsoft-ads#what-microsoft-ads-receives)). Choose that the value may vary. Which goal a campaign bids on is your choice.

**You should see:** your test order recorded under the `purchase` goal.

## Events sent

| On Lightspeed | Sent to Microsoft Ads as | Carries |
| --- | --- | --- |
| Paid order | `purchase` | Revenue, products, the transaction ID |
| Paid order | `pm_order_revenue`, `pm_order_profit`, `pm_new_customer` or `pm_returning_customer` (with their profit variants), `pm_revenue_ltv`, `pm_profit_ltv` | Each its own value; profit needs a complete contribution margin |
| Add to cart | `add_to_cart` | Products, and the value when your storefront reports one |
| Checkout started | `begin_checkout` | Products, and the value when your storefront reports one |
| Ad click from Microsoft | `msclkid` (from the `_uetmsclkid` cookie) | Needs ad storage consent |
| Customer and browser | Hashed email, phone and customer ID, the UET visitor ID, IP address, user agent | The visitor ID needs ad storage consent |

Product Metrics sends events up to 7 days old, so past orders are not imported, and later refunds don't revise sent events.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Orders are missing in Microsoft Ads** | Check that **Tracking → Configure consent** names the banner your store actually shows: Product Metrics sends an order only with the consent this page lists. See [Consent](https://www.productmetrics.io/docs/concepts/consent). |

## FAQ

### When is a pay-on-pickup order sent to Microsoft Ads?

When Lightspeed marks it paid. Product Metrics sends events up to 7 days old, so an order paid more than a week after checkout isn't sent.

### Can I keep the UET tag on my shop?

Yes. Microsoft counts an event once when the UET tag and Product Metrics send the same event action and event ID. `purchase` uses the order transaction ID; for `add_to_cart` and `begin_checkout`, your developer passes Product Metrics' event ID to the UET tag.

### Can I bid on profit in Microsoft Ads?

Yes. Create a Custom event conversion goal on `pm_order_profit` in Microsoft Advertising and choose it as the goal your campaign bids on. Profit is sent once the order has a complete contribution margin.

### Does Microsoft Ads get new and returning customers?

Yes. `pm_new_customer`, `pm_new_customer_profit`, `pm_returning_customer` and `pm_returning_customer_profit` go with each paid order. You create a Custom event goal on the one you want and choose which goal a campaign bids on.
