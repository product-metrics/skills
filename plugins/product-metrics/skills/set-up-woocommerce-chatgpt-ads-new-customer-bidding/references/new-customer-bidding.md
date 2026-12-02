# WooCommerce new customer bidding in ChatGPT Ads

Source: https://www.productmetrics.io/docs/bidding/new-customers/woocommerce-openai (the same page as Markdown: https://www.productmetrics.io/docs/bidding/new-customers/woocommerce-openai.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send first orders from WooCommerce to ChatGPT Ads as pm_new_customer through the OpenAI Conversions API, and bid on new customers.

For a customer's first paid WooCommerce order, Product Metrics sends the custom events **`pm_new_customer`** (the order's revenue) and **`pm_new_customer_profit`** (its profit) to your ChatGPT Ads pixel through the **OpenAI Conversions API**, **once per customer**. Select a conversion on one of them as your campaign's conversion and ChatGPT Ads bids on new customers.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your WooCommerce store connected**: a WordPress administrator login, WordPress 6.4+ and PHP 8.1+ with WP-Cron running, and the shop at the root of an HTTPS domain (no subfolder, no custom port). You install the Product Metrics plugin, connect it with a one-time setup token, choose your paid order statuses and link the store to your property. See [WooCommerce](https://www.productmetrics.io/docs/platforms/woocommerce).
- **Your additional costs active**, for the profit event: [Costs](https://www.productmetrics.io/docs/using/costs).
- **Access to ChatGPT Ads Manager → Conversions**, to copy your Pixel ID and create a Conversions API key.

## In the app

### 1. Connect your WooCommerce store and ChatGPT Ads

Connect your store with [WooCommerce](https://www.productmetrics.io/docs/platforms/woocommerce). Then, under **Tracking → OpenAI Conversions API → Connect OpenAI**, add your **Pixel ID** and a Conversions API key from Ads Manager → **Conversions**: [ChatGPT Ads](https://www.productmetrics.io/docs/channels/openai).

Connect your store, step by step:

Then add the ChatGPT Ads destination:

On WooCommerce, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). Left on **Not configured**, consent counts as not given. `pm_new_customer` and `pm_new_customer_profit` also need analytics consent.

Without ad personalisation consent, the event is sent marked as opted out. See [Consent](https://www.productmetrics.io/docs/using/consent).

**You should see:** the plugin says **Store connected successfully.** and **Webhooks: 2 of 2 active**; the app says **OpenAI accepted the test event**.

### 2. Check how WooCommerce decides new customers

Product Metrics looks for an earlier paid order from the same customer in **WooCommerce**: by customer account, or by **billing email** for guest orders. If it finds one, the customer is **returning**. If not, they are **new**.

- **Paid means the statuses you chose.** Only orders in the statuses selected under **Paid order statuses** (usually **Processing** and **Completed**) are sent, and only those count as earlier orders.
- **Guests are matched by billing email.** A guest who orders twice with the same billing email is returning on the second order.
- **Unpaid, failed and cancelled orders don't count**, as long as you left those statuses unselected.

Check a few recent orders before you bid on them. Ask your assistant: "Were my last 20 WooCommerce orders from new or returning customers?"

**You should see:** each order counted as new, returning or unknown.

### 3. Add a conversion for pm_new_customer

This step happens in ChatGPT Ads. Place a test order first, with an email address that has never ordered from your store and with consent accepted, so ChatGPT Ads has received `pm_new_customer`.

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

## How it works on WooCommerce

| | On WooCommerce |
| --- | --- |
| **Where the history comes from** | Account or guest billing email, paid statuses only |
| **Sent for** | The first paid order per customer |
| **ChatGPT Ads event** | `pm_new_customer`, `pm_new_customer_profit` |
| **Value** | The order's revenue, or its profit; a loss is sent as 0 |
| **Refunds** | Not sent: ChatGPT Ads events aren't revised |
| **Past orders** | Not imported; ChatGPT Ads accepts events up to 7 days old |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **`pm_new_customer` doesn't arrive in Ads Manager** | It is sent only for a first paid order, with marketing and analytics consent. Place a test order with an email address that has never ordered from your store. |
| **Orders count as neither new nor returning** | Product Metrics could not tell from the order history (step 2). Those orders still go to ChatGPT Ads as `order_created`, revenue and profit, just not as new or returning. |

## FAQ

### How do I bid on new customers in ChatGPT Ads?

Create a conversion on `pm_new_customer` (or `pm_new_customer_profit` for profit) in **Ads Manager → Conversions** and select it as the campaign's conversion: ChatGPT Ads bids on the conversion you select.

### Are WooCommerce guest orders sent as new customers?

Yes, a guest's first paid order is. Guests are matched by billing email, so a second order with the same billing email is returning.

### Which WooCommerce orders reach ChatGPT Ads?

Only orders in the statuses you selected under **Paid order statuses**, usually **Processing** and **Completed**.

### Are past WooCommerce orders sent to ChatGPT Ads?

No. ChatGPT Ads accepts events up to 7 days old, so Product Metrics sends orders from the moment tracking is live.

### Does a refund remove the pm_new_customer event?

No. Later refunds don't revise ChatGPT Ads events.

### Is pm_new_customer sent without ad personalisation consent?

Yes, marked as opted out. It does need marketing (ad user data) and analytics consent.

### Can I bid on returning customers in ChatGPT Ads?

Yes. Product Metrics also sends `pm_returning_customer` and `pm_returning_customer_profit`: create a conversion on one in **Ads Manager → Conversions** and select it as the campaign's conversion. See [Returning customer bidding on WooCommerce in ChatGPT Ads](https://www.productmetrics.io/docs/bidding/returning-customers/woocommerce-openai).
