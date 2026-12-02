# Lightspeed lifetime value (LTV) bidding in Microsoft Ads (Bing)

Source: https://www.productmetrics.io/docs/bidding/ltv/lightspeed-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/bidding/ltv/lightspeed-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send each customer's lifetime revenue and profit from Lightspeed orders to Microsoft Ads (Bing) through the UET Conversions API and bid on it.

With every paid Lightspeed order from a recognised customer, Product Metrics sends `pm_revenue_ltv` and `pm_profit_ltv` to your **Microsoft Ads (Bing)** UET tag through the **UET Conversions API**. Each carries **what this order adds** to the customer's lifetime value: observed value from paid orders, not a prediction ([LTV bidding](https://www.productmetrics.io/docs/features/ltv-bidding)).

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

Skip this step if you only want Revenue LTV. Product costs come from the cost price on each Lightspeed order line. Lightspeed doesn't report payment fees, so those always come from **External payment fixed cost** and **External payment (%)**. Everything else comes from your [additional costs](https://www.productmetrics.io/docs/using/costs): activate them under **Tracking → Add your additional costs**.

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

## How it works on Lightspeed

| | On Lightspeed | Sent as |
| --- | --- | --- |
| **Customer recognised by** | The email address on the Lightspeed order, else the Lightspeed customer ID, else the phone number | No customer, no LTV event |
| **Revenue LTV** | Products and shipping this order adds | `pm_revenue_ltv` |
| **Profit LTV** | Profit this order adds, once costs are known | `pm_profit_ltv`; 0 for a loss |
| **Earlier orders** | Only orders Product Metrics has seen count | Not imported |
| **Refunds** | Your shop reports them | Not sent: Microsoft Advertising events aren't revised |

Product Metrics sends events up to 7 days old.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Orders are missing in Microsoft Ads** | Check that **Tracking → Configure consent** names the banner your shop actually shows: Product Metrics sends an order only with the consent this page lists. See [Consent](https://www.productmetrics.io/docs/concepts/consent). |
| **Events are delivered, but no conversions show in Microsoft Advertising** | Microsoft counts an event only once a conversion goal matches it. Check that the goal is a **Custom event** goal on the same UET tag, with **Action** equal to `pm_revenue_ltv` or `pm_profit_ltv`. |

## FAQ

### Can I bid on lifetime value (LTV) in Microsoft Ads?

Yes, like in Google Ads and Meta. Create a Custom event conversion goal on `pm_revenue_ltv` or `pm_profit_ltv` and choose it as your campaign's conversion goal.

### What does Microsoft Ads receive for each order?

The custom events `pm_revenue_ltv` and `pm_profit_ltv`, sent server-side through the UET Conversions API. Each carries what this order adds, so the sum over a customer's orders is their lifetime value.

### Which Lightspeed orders get an LTV event?

Orders from a recognised customer: the email address on the Lightspeed order, else the Lightspeed customer ID, else the phone number. An order without a customer gets no LTV event.

### Are orders from before I connected sent to Microsoft Ads?

No. Product Metrics sends events up to 7 days old, so earlier orders aren't sent. Lifetime value is added up from the paid orders Product Metrics has seen from the customer.

### Can Microsoft Ads bid on new customers instead of LTV?

Yes. Create a goal on `pm_new_customer` or `pm_new_customer_profit` and choose it instead of the LTV one. See [New customer bidding on Lightspeed in Microsoft Ads](https://www.productmetrics.io/docs/bidding/new-customers/lightspeed-microsoft-ads).
