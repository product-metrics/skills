# Lifetime value (LTV) bidding in Microsoft Ads (Bing) on any website with Cloudflare

Source: https://www.productmetrics.io/docs/bidding/ltv/cloudflare-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/bidding/ltv/cloudflare-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send each customer's lifetime revenue and profit from website purchases to Microsoft Ads (Bing) through the UET Conversions API and bid on it.

With every paid website purchase from a recognised customer, Product Metrics sends `pm_revenue_ltv` and `pm_profit_ltv` to your **Microsoft Ads (Bing)** UET tag through the **UET Conversions API**. Each carries **what this order adds** to the customer's lifetime value: observed value from paid orders, not a prediction ([LTV bidding](https://www.productmetrics.io/docs/features/ltv-bidding)).

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your website on Cloudflare Tracking**: its domain on Cloudflare DNS with the record proxied (the orange cloud), a workspace admin who signs in to Cloudflare and approves Product Metrics (that is the whole setup), and the website linked to your property. See [Any website (Cloudflare)](https://www.productmetrics.io/docs/platforms/cloudflare).
- **A Microsoft Advertising login** that can edit UET tags and conversion goals, to copy the UET tag ID and its Conversions API token. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

## In the app

### 1. Connect your website and Microsoft Ads

**Website:** add your website in Product Metrics, then sign in to Cloudflare and link the website to your property. See [Any website (Cloudflare)](https://www.productmetrics.io/docs/platforms/cloudflare).

**Microsoft Ads:** in Microsoft Advertising, open your UET tag (or create one), choose **Use Conversions API** and copy the token ([Microsoft's steps](https://learn.microsoft.com/en-us/advertising/guides/uet-conversion-api-integration)). Then add the **UET tag ID** and **Conversions API token** under **Tracking → Microsoft Advertising Conversions API → Connect Microsoft Advertising**. See [Microsoft Ads](https://www.productmetrics.io/docs/channels/microsoft-ads).

On Cloudflare Tracking, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). Microsoft Ads gets an event only with marketing consent (ad user data); the `pm_` events also need analytics, and the Microsoft click ID needs ad storage. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

**You should see:** the gateway card says **Gateway setup complete**; the app says **Microsoft Advertising destination saved**, and **Send test event** says Microsoft Advertising accepted the UET tag ID and token.

### 2. Activate your additional costs

Skip this step if you only want Revenue LTV. A website sends no product costs, so profit uses your **Product cost fallback (%)** of each line's revenue. Set it to what your products cost you as a share of their price; profit is only as accurate as this number. Everything else comes from your [additional costs](https://www.productmetrics.io/docs/using/costs): activate them under **Tracking → Add your additional costs**.

> **Note:** Profit LTV is only sent when every cost of the order is known. Revenue LTV doesn't need costs. A loss-making order adds 0.

**You should see:** the **Profit tracking** section says your additional costs are active.

### 3. Create conversion goals for the LTV events

This step happens in Microsoft Advertising ([how to create a conversion goal](https://help.ads.microsoft.com/apex/index/3/en/56689)). Microsoft counts an event only once a conversion goal matches it.

1. From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**, then select **Create**.
2. Select **Business website**, then **Next**.
3. Choose the category **Purchase** and the type **Custom event**, and give the goal a name you recognise.
4. Set **Action** equal to `pm_revenue_ltv`. Then create a second goal the same way with `pm_profit_ltv`.
5. Under **Revenue**, choose **Conversion action value may vary**, so each event counts its own value.
6. Select the UET tag you added to Product Metrics and finish the goal.

**You should see:** both goals under **Conversion goals**. `pm_profit_ltv` only records conversions once your costs are active.

### 4. Bid on lifetime value in Microsoft Ads

Choosing the goal a campaign bids on is your step, in Microsoft Advertising ([campaign conversion goals](https://help.ads.microsoft.com/apex/index/3/en/60138)):

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaigns**, then select your campaign's name and **Settings**.
2. At the bottom of the page, under **Conversions**, select **Choose conversion goals for this campaign**.
3. Add your LTV goal and select **Save**.
4. Bid with **Max conversion value**, with a **Target ROAS** if you set one. Microsoft Ads then bids on each customer's lifetime value.

| You optimise on | Conversion goal on |
| --- | --- |
| Lifetime revenue | `pm_revenue_ltv` |
| Lifetime profit | `pm_profit_ltv` |

Campaigns left on the account-level setting count every goal with **Include in "Conversions"** ticked, so choosing goals per campaign keeps an order from counting twice, once as `purchase` and once as a `pm_` event.

**You should see:** your LTV goal under the campaign's **Conversions** settings.

### 5. Check it works

Open **Tracking → Microsoft Advertising Conversions API**, then ask your assistant about your test order: "I just placed a test order. Did Product Metrics get it?" See [Check tracking](https://www.productmetrics.io/docs/using/check-tracking#5-microsoft-ads).

**You should see:** **Sending** reads **On** with the delivery counts, and your test order with its revenue, profit and customer.

## How it works on a website

| | On a website | Sent as |
| --- | --- | --- |
| **Customer recognised by** | Only the email address your site passes to Product Metrics  | No customer, no LTV event |
| **Revenue LTV** | Products and shipping this order adds | `pm_revenue_ltv` |
| **Profit LTV** | Profit this order adds, once costs are known | `pm_profit_ltv`; 0 for a loss |
| **Earlier orders** | Only orders Product Metrics has seen count | Not imported |
| **Refunds** | Counted in lifetime value by Product Metrics | Not sent: Microsoft Advertising events aren't revised |

Product Metrics sends events up to 7 days old.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Orders are missing in Microsoft Ads** | Check that **Tracking → Configure consent** names the banner your website actually shows: Product Metrics sends an order only with the consent this page lists. See [Consent](https://www.productmetrics.io/docs/concepts/consent). |
| **Events are delivered, but no conversions show in Microsoft Advertising** | Microsoft counts an event only once a conversion goal matches it. Check that the goal is a **Custom event** goal on the same UET tag, with **Action** equal to `pm_revenue_ltv` or `pm_profit_ltv`. |

## FAQ

### Can I bid on lifetime value (LTV) in Microsoft Ads?

Yes, like in Google Ads and Meta. Create a Custom event conversion goal on `pm_revenue_ltv` or `pm_profit_ltv` and choose it as your campaign's conversion goal.

### What does Microsoft Ads receive for each order?

The custom events `pm_revenue_ltv` and `pm_profit_ltv`, sent server-side through the UET Conversions API. Each carries what this order adds, so the sum over a customer's orders is their lifetime value.

### Are past website orders sent to Microsoft Ads?

No. Product Metrics sends events up to 7 days old, and your website reports no order history, so lifetime value starts from the first purchase Product Metrics receives. For full history, a developer can send every order from your backend with **Custom Store / Webhook Integration**.

### Which consent do Microsoft Ads LTV events need?

Marketing consent (ad user data) plus analytics consent, read from the banner you chose: OneTrust, Cookiebot, Usercentrics or Osano.

### Can Microsoft Ads bid on profit per order instead of LTV?

Yes. Create a goal on `pm_order_profit` and choose it instead of the LTV one. See [POAS bidding on any website (Cloudflare) in Microsoft Ads](https://www.productmetrics.io/docs/bidding/poas/cloudflare-microsoft-ads).
