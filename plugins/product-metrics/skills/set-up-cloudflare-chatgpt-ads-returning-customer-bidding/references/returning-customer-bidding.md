# Returning customer bidding in ChatGPT Ads on any website with Cloudflare

Source: https://www.productmetrics.io/docs/bidding/returning-customers/cloudflare-openai (the same page as Markdown: https://www.productmetrics.io/docs/bidding/returning-customers/cloudflare-openai.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Send repeat orders from your website to ChatGPT Ads as pm_returning_customer through the OpenAI Conversions API, and bid on returning customers.

Each purchase on your website reaches Product Metrics, which checks the customer's history and, for **every repeat order** (not once per customer), sends the custom events **`pm_returning_customer`** (the order's revenue) and **`pm_returning_customer_profit`** (its profit) to your ChatGPT Ads pixel through the **OpenAI Conversions API**. Select a conversion on one of them as your campaign's conversion and ChatGPT Ads bids on returning customers.

## Prerequisites

- **[Editor or admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** on the property in Product Metrics, with Pro (Full Signal Tracking).
- **Your website on Cloudflare Tracking**: its domain on Cloudflare DNS with the record proxied (the orange cloud), a workspace admin who signs in to Cloudflare and approves Product Metrics (that is the whole setup), and the website linked to your property. See [Any website (Cloudflare)](https://www.productmetrics.io/docs/platforms/cloudflare).
- **Your additional costs active**, for the profit event, with **Product cost fallback (%)** set: a website sends no product costs. See [Costs](https://www.productmetrics.io/docs/using/costs).
- **Access to ChatGPT Ads Manager → Conversions**, to copy your Pixel ID and create a Conversions API key.

## In the app

### 1. Connect your website and ChatGPT Ads

Connect your website with [Any website (Cloudflare)](https://www.productmetrics.io/docs/platforms/cloudflare). Then, under **Tracking → OpenAI Conversions API → Connect OpenAI**, add your **Pixel ID** and a Conversions API key from Ads Manager → **Conversions**: [ChatGPT Ads](https://www.productmetrics.io/docs/channels/openai).

Connect your website, step by step:

Then add the ChatGPT Ads destination:

On Cloudflare Tracking, Product Metrics reads consent from the banner chosen under **Tracking → Configure consent** (OneTrust, Cookiebot, Usercentrics or Osano). `pm_returning_customer` and `pm_returning_customer_profit` also need analytics consent. Without ad personalisation consent, the event is sent marked as opted out. See [Consent](https://www.productmetrics.io/docs/using/consent).

**You should see:** the gateway card says **Gateway setup complete**; the app says **OpenAI accepted the test event**.

### 2. Check how your website decides returning customers

Cloudflare Tracking reads each purchase from your **order confirmation page**, not from a shop system, so it has no order history to look up. A buyer is **returning** when they are identified and Product Metrics has already seen them pay on your website. Product Metrics can't confirm that anyone is new.

- **No new customers.** Website orders are never sent as `pm_new_customer`.
- **Returning from what Product Metrics has seen.** History starts when tracking went live: a customer who bought before that is not recognised as returning.
  
- **Everything else is unknown.** An order that isn't returning is sent as `order_created`, `pm_order_revenue` and `pm_order_profit` only.
- **Want order history?** **Custom Store / Webhook Integration** lets a developer send every order from your backend, including the customer's order history. The website still needs Cloudflare Tracking to link visits to orders.

Check a few recent orders before you bid on them. Ask your assistant: "Were my last 20 website orders from new or returning customers?"

**You should see:** whether the order counts as returning or unknown.

### 3. Add a conversion for pm_returning_customer

This step happens in ChatGPT Ads. Place a test repeat order first, so ChatGPT Ads has received `pm_returning_customer`: place two test orders on your website as the same identified customer, finishing each through to the order confirmation page, with marketing and analytics consent accepted in OneTrust, Cookiebot, Usercentrics or Osano.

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

**You should see:** **Sending: On** and the delivery counts. The order check from step 2 shows your test order as returning. A test order shows up under **Check your purchases** within two minutes.

## How it works on a website

| | On a website |
| --- | --- |
| **Where the history comes from** | Purchases Product Metrics has seen on your website |
| **Sent for** | Every paid order after the first |
| **ChatGPT Ads event** | `pm_returning_customer`, `pm_returning_customer_profit` |
| **Value** | The order's revenue, or its profit; a loss is sent as 0 |
| **Refunds** | Not sent: ChatGPT Ads events aren't revised |
| **Past orders** | Not imported; ChatGPT Ads accepts events up to 7 days old |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **`pm_returning_customer` doesn't arrive in Ads Manager** | It is sent only for a repeat paid order, with marketing and analytics consent. Place two test orders on your website as the same identified customer, finishing each through to the order confirmation page. |
| **Orders count as neither new nor returning** | Product Metrics could not tell from the order history (step 2). Those orders still go to ChatGPT Ads as `order_created`, revenue and profit, just not as new or returning. |

## FAQ

### How do I bid on returning customers in ChatGPT Ads?

Create a conversion on `pm_returning_customer` (or `pm_returning_customer_profit` for profit) in **Ads Manager → Conversions** and select it as the campaign's conversion: ChatGPT Ads bids on the conversion you select.

### Is pm_returning_customer sent for every repeat order?

Yes, for every paid order after the first, not once per customer.

### How does Product Metrics know a website buyer is returning?

The buyer is identified and Product Metrics has already seen them pay on your website. Every other order is sent as revenue and profit only.

### Does a customer who bought before tracking went live count?

No. History starts when tracking went live, so earlier purchases on your website aren't known.

### Does pm_returning_customer_profit work without product costs?

Yes. Profit uses your **Product cost fallback (%)** plus your additional costs.

### Does a refund remove the pm_returning_customer event?

No. Later refunds don't revise ChatGPT Ads events.

### Is pm_returning_customer sent without ad personalisation consent?

Yes, marked as opted out. It does need marketing (ad user data) and analytics consent.

### Does ChatGPT Ads get a returning customer list?

No. Customer lists go to Google Ads, Meta and Microsoft Ads. ChatGPT Ads gets returning customers as their own conversion, `pm_returning_customer`, instead.

### Can I bid on new customers in ChatGPT Ads from my website?

Not with Cloudflare Tracking alone: website orders are never sent as `pm_new_customer`. See [New customer bidding on any website (Cloudflare) in ChatGPT Ads](https://www.productmetrics.io/docs/bidding/new-customers/cloudflare-openai).
