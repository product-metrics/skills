# Shopware Microsoft Ads server-side conversion tracking (UET Conversions API)

Source: https://www.productmetrics.io/docs/tracking/server-side/shopware-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/tracking/server-side/shopware-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send every paid Shopware order to your Microsoft Ads UET tag from the server, through the UET Conversions API, with profit, new customer and LTV as custom events.

Every paid Shopware order is confirmed from your store's own order data and sent [from Product Metrics' server](https://www.productmetrics.io/docs/concepts/server-side-tracking) to your **Microsoft Ads UET tag** as `purchase`, through Microsoft's **UET Conversions API**. Revenue, profit, new and returning customer and lifetime value go with it as `pm_` custom events. This is [server-side, adblocker-proof conversion tracking](https://www.productmetrics.io/docs/features/ad-blocker-proof-tracking).

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your Shopware sales channel connected**: Shopware 6.7 (this plugin build supports 6.7.14.0) with PHP 8.2+, an administrator who can upload extensions, Shopware's scheduled tasks and message workers running, and the channel's public HTTPS address under **Sales Channels → your channel → Domains**. You pair one sales channel with a one-time token; it reads **Active** before you link your property. See [Shopware](https://www.productmetrics.io/docs/platforms/shopware).
- **A Microsoft Advertising login** that can edit UET tags and conversion goals, to copy the UET tag ID and its Conversions API token. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

## In the app

### 1. Connect your Shopware store and Microsoft Ads

**Store:** install the Product Metrics plugin and pair your sales channel with a one-time token and link it to your property. See [Shopware](https://www.productmetrics.io/docs/platforms/shopware).

**Microsoft Ads:** in Microsoft Advertising, open your UET tag (or create one), choose **Use Conversions API** and copy the token ([Microsoft's steps](https://learn.microsoft.com/en-us/advertising/guides/uet-conversion-api-integration)). Then add the **UET tag ID** and **Conversions API token** under **Tracking → Microsoft Advertising Conversions API → Connect Microsoft Advertising**. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

**You should see:** in Product Metrics, the store reads **Active** after **Verify connection**; the app says **Microsoft Advertising destination saved**, and **Send test event** says Microsoft Advertising accepted the UET tag ID and token.

### 2. Set your consent banner

On Shopware, leave **Tracking → Configure consent** on **Not configured** to use Shopware's own cookie manager, unless your shop shows OneTrust, Cookiebot, Usercentrics or Osano. Microsoft Ads gets an event only with marketing consent (ad user data); the `pm_` events also need analytics, and the Microsoft click ID needs ad storage. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

**You should see:** **Tracking → Configure consent** names the banner your store shows.

### 3. Check it works

**Place a paid test order** with marketing cookies accepted through the paired sales channel with your payment provider's test mode, and give Shopware a few minutes to sync it.

**You should see:** your cookie banner lists **Product Metrics measurement** (with Shopware's own cookie manager). More checks: [Check tracking works](https://www.productmetrics.io/docs/using/check-tracking).

### 4. Create conversion goals in Microsoft Advertising

This step happens in Microsoft Advertising ([how to create a conversion goal](https://help.ads.microsoft.com/apex/index/3/en/56689)). Microsoft counts an event only once a conversion goal matches it. Create a **Custom event** goal on the same UET tag with **Action** equal to `purchase`, and one for each `pm_` value you want to measure, for example `pm_order_profit` ([every event action](https://www.productmetrics.io/docs/channels/microsoft-ads#what-microsoft-ads-receives)). Choose that the value may vary. Which goal a campaign bids on is your choice.

**You should see:** your test order recorded under the `purchase` goal.

## Events sent

| On Shopware | Sent to Microsoft Ads as | Carries |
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
| **Nothing reaches Microsoft Ads** | Check that **Tracking → Configure consent** names the banner your store shows, or reads **Not configured** if it uses Shopware's own cookie manager. |

## FAQ

### Which Shopware sales channel is sent to Microsoft Ads?

Only the one paired with the extension: one installation tracks one sales channel, and its paid orders go to Microsoft Ads as `purchase`.

### Can I keep the UET tag on my store?

Yes. Microsoft counts an event once when the UET tag and Product Metrics send the same event action and event ID. `purchase` uses the order transaction ID; for `add_to_cart` and `begin_checkout`, your developer passes Product Metrics' event ID to the UET tag.

### Can I bid on profit in Microsoft Ads?

Yes. Create a Custom event conversion goal on `pm_order_profit` in Microsoft Advertising and choose it as the goal your campaign bids on. Profit is sent once the order has a complete contribution margin.

### Does Microsoft Ads get new and returning customers?

Yes. `pm_new_customer`, `pm_new_customer_profit`, `pm_returning_customer` and `pm_returning_customer_profit` go with each paid order. You create a Custom event goal on the one you want and choose which goal a campaign bids on.
