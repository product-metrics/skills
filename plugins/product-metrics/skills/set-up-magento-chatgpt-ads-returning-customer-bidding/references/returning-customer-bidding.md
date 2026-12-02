# Magento returning customer bidding in ChatGPT Ads

Source: https://www.productmetrics.io/docs/bidding/returning-customers/magento-openai (the same page as Markdown: https://www.productmetrics.io/docs/bidding/returning-customers/magento-openai.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send repeat orders from Magento to ChatGPT Ads as pm_returning_customer through the OpenAI Conversions API, and bid on returning customers.

Each paid Magento order reaches Product Metrics, which checks the customer's history and, for **every repeat order** (not once per customer), sends the custom events **`pm_returning_customer`** (the order's revenue) and **`pm_returning_customer_profit`** (its profit) to your ChatGPT Ads pixel through the **OpenAI Conversions API**. Select a conversion on one of them as your campaign's conversion and ChatGPT Ads bids on returning customers.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your Magento store view connected**: Magento 2.4, 2.0 or 1.9 / OpenMage, Magento Admin access, the public HTTPS shop address and the **store-view ID**, and a **developer** with access to your server who installs the Product Metrics module (Composer or ZIP), adds the store view's private configuration file and keeps Magento cron running. The connection reads **Active** before you link your property. See [Magento](https://www.productmetrics.io/docs/platforms/magento).
- **Your additional costs active**, for the profit event: [Costs](https://www.productmetrics.io/docs/using/costs).
- **Access to ChatGPT Ads Manager → Conversions**, to copy your Pixel ID and create a Conversions API key.

## In the app

### 1. Connect your Magento store and ChatGPT Ads

Connect your store with [Magento](https://www.productmetrics.io/docs/platforms/magento). Then, under **Tracking → OpenAI Conversions API → Connect OpenAI**, add your **Pixel ID** and a Conversions API key from Ads Manager → **Conversions**: [ChatGPT Ads](https://www.productmetrics.io/docs/channels/openai).

Connect your store, step by step:

Then add the ChatGPT Ads destination:

Magento's cookie restriction notice does not grant consent. Choose OneTrust, Cookiebot, Usercentrics or Osano under **Tracking → Configure consent**, or have your developer pass the visitor's choices to Product Metrics. `pm_returning_customer` and `pm_returning_customer_profit` also need analytics consent.

Without ad personalisation consent, the event is sent marked as opted out. See [Consent](https://www.productmetrics.io/docs/using/consent).

**You should see:** under **Manage Magento**, the connection is **Active** and your property is linked; the app says **OpenAI accepted the test event**.

### 2. Check how Magento decides returning customers

The Product Metrics module looks for an earlier paid order from the same customer **in the same store view**: by customer account, or by guest email. If it finds one, the customer is **returning**. If not, they are **new**.

- **Per store view.** Each store view is connected on its own, and history is read per store view. A customer who bought in one store view is new in another.
- **History stops at the order.** Only orders placed before this order was created count.
- **Cancelled orders don't count** as earlier orders.
- **No account and no email: unknown.** An order with neither is sent as `order_created`, `pm_order_revenue` and `pm_order_profit` only.

Check a few recent orders before you bid on them. Ask your assistant: "Were my last 20 Magento orders from new or returning customers?"

**You should see:** each order counted as new, returning or unknown.

### 3. Add a conversion for pm_returning_customer

This step happens in ChatGPT Ads. Place a test repeat order first, so ChatGPT Ads has received `pm_returning_customer`: in the same store view, place a second paid order with the same customer account or guest email, with marketing and analytics consent accepted in OneTrust, Cookiebot, Usercentrics or Osano.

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

**You should see:** **Sending: On** and the delivery counts. The order check from step 2 shows your test order as returning. Magento sends orders through cron, so allow a few minutes after payment.

## How it works on Magento

| | On Magento |
| --- | --- |
| **Where the history comes from** | Same store view, account or guest email |
| **Sent for** | Every paid order after the first |
| **ChatGPT Ads event** | `pm_returning_customer`, `pm_returning_customer_profit` |
| **Value** | The order's revenue, or its profit; a loss is sent as 0 |
| **Refunds** | Not sent: ChatGPT Ads events aren't revised |
| **Past orders** | Not imported; ChatGPT Ads accepts events up to 7 days old |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **`pm_returning_customer` doesn't arrive in Ads Manager** | It is sent only for a repeat paid order, with marketing and analytics consent. In the same store view, place a second paid order with the same customer account or guest email. |
| **Orders count as neither new nor returning** | Product Metrics could not tell from the order history (step 2). Those orders still go to ChatGPT Ads as `order_created`, revenue and profit, just not as new or returning. |

## FAQ

### How do I bid on returning customers in ChatGPT Ads?

Create a conversion on `pm_returning_customer` (or `pm_returning_customer_profit` for profit) in **Ads Manager → Conversions** and select it as the campaign's conversion: ChatGPT Ads bids on the conversion you select.

### Is pm_returning_customer sent for every repeat order?

Yes, for every paid order after the first, not once per customer.

### Is a customer from one Magento store view returning in another?

No. History is read per store view, so their first order in another store view isn't sent as `pm_returning_customer`.

### Does a cancelled earlier order make a customer returning?

No. Cancelled orders don't count as earlier orders.

### Are past Magento orders sent to ChatGPT Ads?

No. ChatGPT Ads accepts events up to 7 days old, so Product Metrics sends orders from the moment tracking is live.

### Does a refund remove the pm_returning_customer event?

No. Later refunds don't revise ChatGPT Ads events.

### Is pm_returning_customer sent without ad personalisation consent?

Yes, marked as opted out. It does need marketing (ad user data) and analytics consent.

### Does ChatGPT Ads get a returning customer list?

No. Customer lists go to Google Ads, Meta and Microsoft Ads. ChatGPT Ads gets returning customers as their own conversion, `pm_returning_customer`, instead.

### Can I bid on new customers in ChatGPT Ads too?

Yes. Product Metrics also sends `pm_new_customer` and `pm_new_customer_profit` once per customer. See [New customer bidding on Magento in ChatGPT Ads](https://www.productmetrics.io/docs/bidding/new-customers/magento-openai).
