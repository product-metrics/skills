# Shopware returning customer bidding in ChatGPT Ads

Source: https://www.productmetrics.io/docs/bidding/returning-customers/shopware-openai (the same page as Markdown: https://www.productmetrics.io/docs/bidding/returning-customers/shopware-openai.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send repeat orders from Shopware to ChatGPT Ads as pm_returning_customer through the OpenAI Conversions API, and bid on returning customers.

Each paid Shopware order reaches Product Metrics, which checks the customer's history and, for **every repeat order** (not once per customer), sends the custom events **`pm_returning_customer`** (the order's revenue) and **`pm_returning_customer_profit`** (its profit) to your ChatGPT Ads pixel through the **OpenAI Conversions API**. Select a conversion on one of them as your campaign's conversion and ChatGPT Ads bids on returning customers.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your Shopware sales channel connected**: Shopware 6.7 (this plugin build supports 6.7.14.0) with PHP 8.2+, an administrator who can upload extensions, Shopware's scheduled tasks and message workers running, and the channel's public HTTPS address under **Sales Channels → your channel → Domains**. You pair one sales channel with a one-time token; it reads **Active** before you link your property. See [Shopware](https://www.productmetrics.io/docs/platforms/shopware).
- **Your additional costs active**, for the profit event: [Costs](https://www.productmetrics.io/docs/using/costs).
- **Access to ChatGPT Ads Manager → Conversions**, to copy your Pixel ID and create a Conversions API key.

## In the app

### 1. Connect your Shopware store and ChatGPT Ads

Connect your store with [Shopware](https://www.productmetrics.io/docs/platforms/shopware). Then, under **Tracking → OpenAI Conversions API → Connect OpenAI**, add your **Pixel ID** and a Conversions API key from Ads Manager → **Conversions**: [ChatGPT Ads](https://www.productmetrics.io/docs/channels/openai).

Connect your store, step by step:

Then add the ChatGPT Ads destination:

On Shopware, leave **Tracking → Configure consent** on **Not configured** to use Shopware's own cookie manager, unless your shop shows OneTrust, Cookiebot, Usercentrics or Osano. `pm_returning_customer` and `pm_returning_customer_profit` also need analytics consent. Without ad personalisation consent, the event is sent marked as opted out. See [Consent](https://www.productmetrics.io/docs/using/consent).

**You should see:** in Product Metrics, the store reads **Active** after **Verify connection**; the app says **OpenAI accepted the test event**.

### 2. Check how Shopware decides returning customers

Product Metrics looks for an earlier paid order from the same customer **in the same sales channel**: by customer account, or by guest email. If it finds one, the customer is **returning**. If not, they are **new**.

- **Per sales channel.** One installation tracks one sales channel, and history is read within it. A customer who bought through another sales channel is new in this one.
- **Guests are matched by email.** A guest who orders twice with the same email is returning on the second order.
- **Paid only.** An order is sent once Shopware marks it paid, and only earlier paid orders count.

Check a few recent orders before you bid on them. Ask your assistant: "Were my last 20 Shopware orders from new or returning customers?"

**You should see:** each order counted as new, returning or unknown.

### 3. Add a conversion for pm_returning_customer

This step happens in ChatGPT Ads. Place a test repeat order first, so ChatGPT Ads has received `pm_returning_customer`: through the same sales channel, place a second paid order with the same customer account or guest email, with marketing and analytics consent accepted in your shop's cookie banner.

1. In ChatGPT Ads Manager, open **Conversions**.
2. Create a conversion with the custom event name `pm_returning_customer`, or `pm_returning_customer_profit` to bid on profit.

**You should see:** the conversion shows in Ads Manager.

### 4. Bid on returning customers in ChatGPT Ads

In your ChatGPT Ads campaign, choose your returning customer conversion as the conversion to optimise for, and optimise for its value. ChatGPT Ads then gives buyers who look like your repeat customers higher priority.

| Bid on | Conversion |
| --- | --- |
| Returning customer revenue | `pm_returning_customer` |
| Returning customer profit | `pm_returning_customer_profit` |

**You should see:** the campaign's conversion is `pm_returning_customer` or `pm_returning_customer_profit`.

### 5. Check it works

Open **Tracking → OpenAI Conversions API**: [Check tracking works](https://www.productmetrics.io/docs/using/check-tracking#4-meta-and-chatgpt-ads).

**You should see:** **Sending: On** and the delivery counts. The order check from step 2 shows your test order as returning. Shopware syncs orders within a few minutes.

## How it works on Shopware

| | On Shopware |
| --- | --- |
| **Where the history comes from** | Same sales channel, account or guest email |
| **Sent for** | Every paid order after the first |
| **ChatGPT Ads event** | `pm_returning_customer`, `pm_returning_customer_profit` |
| **Value** | The order's revenue, or its profit; a loss is sent as 0 |
| **Refunds** | Not sent: ChatGPT Ads events aren't revised |
| **Past orders** | Not imported; ChatGPT Ads accepts events up to 7 days old |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **`pm_returning_customer` doesn't arrive in Ads Manager** | It is sent only for a repeat paid order, with marketing and analytics consent. Through the same sales channel, place a second paid order with the same customer account or guest email. |
| **Orders count as neither new nor returning** | Product Metrics could not tell from the order history (step 2). Those orders still go to ChatGPT Ads as `order_created`, revenue and profit, just not as new or returning. |

## FAQ

### How do I bid on returning customers in ChatGPT Ads?

Create a conversion on `pm_returning_customer` (or `pm_returning_customer_profit` for profit) in **Ads Manager → Conversions** and select it as the campaign's conversion: ChatGPT Ads bids on the conversion you select.

### Is pm_returning_customer sent for every repeat order?

Yes, for every paid order after the first, not once per customer.

### Does a customer of another sales channel count as returning?

No. One installation tracks one sales channel and history is read within it.

### Are Shopware guest repeat orders sent to ChatGPT Ads?

Yes. Guests are matched by email, so a second order with the same email is sent as `pm_returning_customer`.

### Are past Shopware orders sent to ChatGPT Ads?

No. ChatGPT Ads accepts events up to 7 days old, so Product Metrics sends orders from the moment tracking is live.

### Does a refund remove the pm_returning_customer event?

No. Later refunds don't revise ChatGPT Ads events.

### Is pm_returning_customer sent without ad personalisation consent?

Yes, marked as opted out. It does need marketing (ad user data) and analytics consent.

### Does ChatGPT Ads get a returning customer list?

No. Customer lists go to Google Ads, Meta and Microsoft Ads. ChatGPT Ads gets returning customers as their own conversion, `pm_returning_customer`, instead.

### Can I bid on new customers in ChatGPT Ads too?

Yes. Product Metrics also sends `pm_new_customer` and `pm_new_customer_profit` once per customer. See [New customer bidding on Shopware in ChatGPT Ads](https://www.productmetrics.io/docs/bidding/new-customers/shopware-openai).
