# Lightspeed POAS bidding in Microsoft Ads (Bing): UET Conversions API with profit

Source: https://www.productmetrics.io/docs/bidding/poas/lightspeed-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/bidding/poas/lightspeed-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send profit from Lightspeed orders to Microsoft Ads (Bing) through the UET Conversions API and bid on it (POAS) with a Custom event conversion goal.

Every paid Lightspeed order goes to your **Microsoft Ads (Bing)** UET tag through Microsoft's **UET Conversions API**, server-side, with its profit in the custom event [`pm_order_profit`](https://www.productmetrics.io/docs/channels/microsoft-ads#what-microsoft-ads-receives). Count it with a **Custom event conversion goal**, choose that goal for your campaign, and Microsoft Ads bids on profit (POAS), like Google Ads and Meta.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your Lightspeed eCom (C-Series) shop connected**: a back-office administrator login (an API key can't sign in), the shop's cluster, hostname and numeric Shop ID, and an enabled API key with its secret that has Read on Content, Products, Customers and Orders, and Read and Write on Settings and Tracking. The shop can't already be connected to another workspace, and it reads **Active** with **Configuration is current** before you link your property. See [Lightspeed](https://www.productmetrics.io/docs/platforms/lightspeed).
- **Your shop domain on Cloudflare**, with its DNS record proxied (the orange cloud), and a workspace admin who signs in to Cloudflare once.
- **A Microsoft Advertising login** that can edit UET tags and conversion goals, to copy the UET tag ID and its Conversions API token. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

## In the app

### 1. Connect your Lightspeed shop and Microsoft Ads

**Store:** add a Lightspeed API key in Product Metrics and sign in to Cloudflare for the gateway, then link the shop to your property. See [Lightspeed](https://www.productmetrics.io/docs/platforms/lightspeed).

**Microsoft Ads:** in Microsoft Advertising, open your UET tag (or create one), choose **Use Conversions API** and copy the token ([Microsoft's steps](https://learn.microsoft.com/en-us/advertising/guides/uet-conversion-api-integration)). Then add the **UET tag ID** and **Conversions API token** under **Tracking → Microsoft Advertising Conversions API → Connect Microsoft Advertising**. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

On Lightspeed, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). Microsoft Ads gets an event only with marketing consent (ad user data); the `pm_` events also need analytics, and the Microsoft click ID needs ad storage. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

**You should see:** **Connection status**, **Credential status** and **Installation status** read **Active**, **Configured** and **Active**, publication reads **Configuration is current**, and the gateway says **Gateway setup complete**; the app says **Microsoft Advertising destination saved**, and **Send test event** says Microsoft Advertising accepted the UET tag ID and token.

### 2. Activate your additional costs

Product costs come from the cost price on each Lightspeed order line. Lightspeed doesn't report payment fees, so those always come from **External payment fixed cost** and **External payment (%)**. Everything else comes from your **additional costs**.

Then, under **Tracking → Add your additional costs**, check the defaults for your country, set **Product cost fallback (%)** and select **Activate additional costs**: [Costs](https://www.productmetrics.io/docs/using/costs).

**You should see:** the **Profit tracking** section says your additional costs are active.

### 3. Create a conversion goal for pm_order_profit

This step happens in Microsoft Advertising ([how to create a conversion goal](https://help.ads.microsoft.com/apex/index/3/en/56689)). Microsoft counts an event only once a conversion goal matches it.

1. From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**, then select **Create**.
2. Select **Business website**, then **Next**.
3. Choose the category **Purchase** and the type **Custom event**, and give the goal a name you recognise.
4. Set **Action** equal to `pm_order_profit`.
5. Under **Revenue**, choose **Conversion action value may vary**, so each event counts its own value.
6. Select the UET tag you added to Product Metrics and finish the goal.

For revenue, create a goal the same way with **Action** equal to `purchase`.

**You should see:** the goal under **Conversion goals**, recording conversions after your next paid orders.

### 4. Bid on profit in Microsoft Ads

Choosing the goal a campaign bids on is your step, in Microsoft Advertising ([campaign conversion goals](https://help.ads.microsoft.com/apex/index/3/en/60138)):

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaigns**, then select your campaign's name and **Settings**.
2. At the bottom of the page, under **Conversions**, select **Choose conversion goals for this campaign**.
3. Add your `pm_order_profit` goal and select **Save**.
4. Bid with **Max conversion value**, with a **Target ROAS** if you set one: on profit, 100% is break-even, €1 of profit per €1 of ad spend.

For revenue (ROAS), choose the `purchase` goal instead; your margin decides break-even, for example 286% at a 35% margin.

Campaigns left on the account-level setting count every goal with **Include in "Conversions"** ticked, so choosing goals per campaign keeps an order from counting twice, once as `purchase` and once as a `pm_` event.

**You should see:** your `pm_order_profit` goal under the campaign's **Conversions** settings, and its conversions in the campaign's **Conversions** column.

### 5. Check it works

Open **Tracking → Microsoft Advertising Conversions API**: [Check tracking works](https://www.productmetrics.io/docs/using/check-tracking#5-microsoft-ads).

**You should see:** **Conversions API token** reads **Accepted by Microsoft Advertising**, **Sending** reads **On**, and delivery counts show under **Delivery**; recent orders arrive with a known profit.

## How it works on Lightspeed

| | On Lightspeed | Sent as |
| --- | --- | --- |
| **Revenue** | The order's revenue | `purchase` (and `pm_order_revenue`) |
| **Product costs** | The cost price on each Lightspeed order line | Taken off profit |
| **Payment fees** | Your additional costs (Lightspeed reports no payment fees) | Taken off profit |
| **Shipping, handling, returns** | Your additional costs | Taken off profit |
| **Profit** | Revenue ex tax − all costs | `pm_order_profit`; 0 for a loss |
| **Refunds** | Your shop reports them | Not sent: Microsoft Advertising events aren't revised |

Product Metrics sends events up to 7 days old, so past orders are not imported.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Orders arrive with revenue only** | A cost of the order is still unknown. Complete your costs under **Profit tracking → Edit costs**: an order is sent with profit only once every cost is known ([profit rules](https://www.productmetrics.io/docs/concepts/profit#rules)). |
| **Events are delivered, but no conversions show in Microsoft Advertising** | Microsoft counts an event only once a conversion goal matches it. Check that the goal is a **Custom event** goal on the same UET tag, with **Action** equal to `pm_order_profit`. |

## FAQ

### Can I bid on profit in Microsoft Ads?

Yes, like in Google Ads and Meta. Product Metrics sends each paid order's profit as `pm_order_profit`: create a Custom event conversion goal on it and choose it as your campaign's conversion goal. Profit is sent once the order has a complete contribution margin.

### Where does pm_order_profit get its Lightspeed product costs?

From the cost price on each Lightspeed order line. For a product without one, Product Metrics uses the cost of goods in your linked Merchant Center for the same SKU, then your **Product cost fallback (%)**.

### Which bid strategy do I use for POAS in Microsoft Ads?

**Max conversion value**, with a **Target ROAS** if you set one. On profit, a target ROAS of 100% is break-even and 150% is a POAS of 1.5.

### How do I bid on new customers in Microsoft Ads (Bing)?

Product Metrics also sends `pm_new_customer` and `pm_new_customer_profit`. Create a Custom event goal on one and choose it for your campaign. See [New customer bidding on Lightspeed in Microsoft Ads](https://www.productmetrics.io/docs/bidding/new-customers/lightspeed-microsoft-ads).

### Do I need to remove the UET tag from my shop?

No. Microsoft counts an event once when the UET tag and Product Metrics send the same event action and event ID, and `purchase` uses the order transaction ID.
