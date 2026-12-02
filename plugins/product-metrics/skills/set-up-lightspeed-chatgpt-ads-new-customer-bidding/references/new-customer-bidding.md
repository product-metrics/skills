# Lightspeed new customer bidding in ChatGPT Ads

Source: https://www.productmetrics.io/docs/bidding/new-customers/lightspeed-openai (the same page as Markdown: https://www.productmetrics.io/docs/bidding/new-customers/lightspeed-openai.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send first orders from Lightspeed to ChatGPT Ads as pm_new_customer through the OpenAI Conversions API, and bid on new customers.

For a customer's first paid Lightspeed order, Product Metrics sends the custom events **`pm_new_customer`** (the order's revenue) and **`pm_new_customer_profit`** (its profit) to your ChatGPT Ads pixel through the **OpenAI Conversions API**, **once per customer**. Select a conversion on one of them as your campaign's conversion and ChatGPT Ads bids on new customers.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your Lightspeed eCom (C-Series) shop connected**: a back-office administrator login (an API key can't sign in), the shop's cluster, hostname and numeric Shop ID, and an enabled API key with its secret that has Read on Content, Products, Customers and Orders, and Read and Write on Settings and Tracking. The shop can't already be connected to another workspace, and it reads **Active** with **Configuration is current** before you link your property. See [Lightspeed](https://www.productmetrics.io/docs/platforms/lightspeed).
- **Your shop domain on Cloudflare**, with its DNS record proxied (the orange cloud), and a workspace admin who signs in to Cloudflare once.
- **Your additional costs active**, for the profit event: [Costs](https://www.productmetrics.io/docs/using/costs).
- **Access to ChatGPT Ads Manager → Conversions**, to copy your Pixel ID and create a Conversions API key.

## In the app

### 1. Connect your Lightspeed shop and ChatGPT Ads

Connect your store with [Lightspeed](https://www.productmetrics.io/docs/platforms/lightspeed). Then, under **Tracking → OpenAI Conversions API → Connect OpenAI**, add your **Pixel ID** and a Conversions API key from Ads Manager → **Conversions**: [ChatGPT Ads](https://www.productmetrics.io/docs/channels/openai).

Connect your store, step by step:

Then add the ChatGPT Ads destination:

On Lightspeed, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). `pm_new_customer` and `pm_new_customer_profit` also need analytics consent. Without ad personalisation consent, the event is sent marked as opted out. See [Consent](https://www.productmetrics.io/docs/using/consent).

**You should see:** **Connection status**, **Credential status** and **Installation status** read **Active**, **Configured** and **Active**, publication reads **Configuration is current**, and the gateway says **Gateway setup complete**; the app says **OpenAI accepted the test event**.

### 2. Check how Lightspeed decides new customers

Product Metrics uses **Lightspeed's new-customer flag** and the customer's order history in Lightspeed. When Lightspeed flags the order as a new customer's and it is the customer's only order, the customer is **new** straight away. Otherwise Product Metrics reads the customer's orders from Lightspeed: an earlier order makes them **returning**.

- **Matched by the Lightspeed customer.** An order without a Lightspeed customer to match is sent as `order_created`, `pm_order_revenue` and `pm_order_profit` only.
- **Paid only.** An order is sent once Lightspeed marks it paid, so a pay-on-pickup order is sent when it is paid.
- **History is read in the background.** When Lightspeed's flag doesn't settle it, the order shows as unknown until the customer's orders are read.

Check a few recent orders before you bid on them. Ask your assistant: "Were my last 20 Lightspeed orders from new or returning customers?"

**You should see:** each order counted as new, returning or unknown.

### 3. Add a conversion for pm_new_customer

This step happens in ChatGPT Ads. Place a test order first, with an email address that has never ordered from your shop and with consent accepted, so ChatGPT Ads has received `pm_new_customer`.

1. In ChatGPT Ads Manager, open **Conversions**.
2. Create a conversion with the custom event name `pm_new_customer`, or `pm_new_customer_profit` to bid on profit.

**You should see:** the conversion shows in Ads Manager.

### 4. Bid on new customers in ChatGPT Ads

In your ChatGPT Ads campaign, choose your new customer conversion as the conversion to optimise for, and optimise for its value. ChatGPT Ads then gives buyers who look like first-time customers higher priority.

| Bid on | Conversion |
| --- | --- |
| New customer revenue | `pm_new_customer` |
| New customer profit | `pm_new_customer_profit` |

**You should see:** the campaign's conversion is `pm_new_customer` or `pm_new_customer_profit`.

### 5. Check it works

Open **Tracking → OpenAI Conversions API**: [Check tracking works](https://www.productmetrics.io/docs/using/check-tracking#4-meta-and-chatgpt-ads).

**You should see:** **Sending: On** and the delivery counts. The order check from step 2 shows your test order as new.

## How it works on Lightspeed

| | On Lightspeed |
| --- | --- |
| **Where the history comes from** | Lightspeed's new-customer flag, then the customer's orders |
| **Sent for** | The first paid order per customer |
| **ChatGPT Ads event** | `pm_new_customer`, `pm_new_customer_profit` |
| **Value** | The order's revenue, or its profit; a loss is sent as 0 |
| **Refunds** | Not sent: ChatGPT Ads events aren't revised |
| **Past orders** | Not imported; ChatGPT Ads accepts events up to 7 days old |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **`pm_new_customer` doesn't arrive in Ads Manager** | It is sent only for a first paid order, with marketing and analytics consent. Place a test order with an email address that has never ordered from your shop. |
| **Orders count as neither new nor returning** | Product Metrics could not tell from the order history (step 2). Those orders still go to ChatGPT Ads as `order_created`, revenue and profit, just not as new or returning. |

## FAQ

### How do I bid on new customers in ChatGPT Ads?

Create a conversion on `pm_new_customer` (or `pm_new_customer_profit` for profit) in **Ads Manager → Conversions** and select it as the campaign's conversion: ChatGPT Ads bids on the conversion you select.

### How does Lightspeed tell Product Metrics a customer is new?

With Lightspeed's new-customer flag. When the order is flagged and it is the customer's only order, `pm_new_customer` is sent; otherwise Product Metrics first reads the customer's orders from Lightspeed.

### When is a pay-on-pickup order sent to ChatGPT Ads?

When Lightspeed marks it paid, not when it is placed.

### Are past Lightspeed orders sent to ChatGPT Ads?

No. ChatGPT Ads accepts events up to 7 days old, so Product Metrics sends orders from the moment tracking is live.

### Does a refund remove the pm_new_customer event?

No. Later refunds don't revise ChatGPT Ads events.

### Is pm_new_customer sent without ad personalisation consent?

Yes, marked as opted out. It does need marketing (ad user data) and analytics consent.

### Can I bid on returning customers in ChatGPT Ads?

Yes. Product Metrics also sends `pm_returning_customer` and `pm_returning_customer_profit`: create a conversion on one in **Ads Manager → Conversions** and select it as the campaign's conversion. See [Returning customer bidding on Lightspeed in ChatGPT Ads](https://www.productmetrics.io/docs/bidding/returning-customers/lightspeed-openai).
