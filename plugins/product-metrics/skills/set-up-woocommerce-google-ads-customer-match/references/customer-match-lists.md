# WooCommerce Customer Match lists in Google Ads

Source: https://www.productmetrics.io/docs/tracking/customer-lists/woocommerce-google-ads (the same page as Markdown: https://www.productmetrics.io/docs/tracking/customer-lists/woocommerce-google-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Create six Google Ads Customer Match lists and keep them filled from WooCommerce through the API, with no CSV upload, from first-time buyers to lapsed customers.

Product Metrics creates six [**Customer Match**](https://support.google.com/google-ads/answer/6379332) lists in your Google Ads account and keeps them up to date from your WooCommerce orders, moving each customer to the right lists after every paid order (for example from **First-time buyers** to **Second-time buyers**). It syncs them through Google's API, so there is no CSV file or template to upload. You choose where to use them: Product Metrics never changes your campaigns.

## Prerequisites

- **[Workspace admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** in Product Metrics. Google Ads needs [Merchant Center](https://www.productmetrics.io/docs/using/merchant-center) connected.
- **Your WooCommerce store connected**: a WordPress administrator login, WordPress 6.4+ and PHP 8.1+ with WP-Cron running, and the shop at the root of an HTTPS domain (no subfolder, no custom port). You install the Product Metrics plugin, connect it with a one-time setup token, choose your paid order statuses and link the store to your property. See [WooCommerce](https://www.productmetrics.io/docs/platforms/woocommerce).
- **Google Ads connected** to your property, with its conversion actions created and conversion tracking on in Google Ads, and a Google login allowed to manage the account, to accept the Customer Match terms. See [Google Ads](https://www.productmetrics.io/docs/channels/google-ads).

## In the app

### 1. Check your WooCommerce store recognises customers

> **Note:** Only the order statuses you marked as paid under **Orders & product data** count towards a customer's paid orders, so they decide whether someone is a first-time, second-time or loyal buyer.

To check a recent order, ask your assistant: "Are my last five WooCommerce orders from new or returning customers?"

**You should see:** whether your test order's customer was recognised, as new or returning.

### 2. Set consent

In **Tracking → Configure consent**, choose the banner your store shows: OneTrust, Cookiebot, Usercentrics or Osano. Clear your full-page cache after you change it. A customer **joins** a list only when the visitor allowed both **ad user data** and **ad personalisation**. **Leaving** a list never needs consent: Product Metrics always removes a customer who no longer qualifies. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

> **Warning:** With any other banner, or with **Configure consent** left on **Not configured**, Product Metrics can't read the visitor's choice and treats it as not given. Those customers get no list membership.

**You should see:** **Configure consent** names the banner your WooCommerce store actually shows.

### 3. Accept the Customer Match terms

Google Ads only accepts customer lists once the account has accepted its Customer Match terms. You do this yourself in the Google Ads web interface. Google's [Customer Match policy](https://support.google.com/google-ads/answer/6299717) sets which accounts may use the lists.

**You should see:** creating the lists in the next step doesn't fail with a Customer Match terms error.

### 4. Create the lists

Product Metrics creates the six lists ([who joins each](https://www.productmetrics.io/docs/features/customer-list#the-six-lists)), or adopts matching ones it already manages, and tags each with its Google Ads customer type.

In Product Metrics, select **Tracking** → **Google Ads** → **Customer lists** → **Create 6 customer lists**.

**You should see:** all six lists created. If some lists exist already, the button reads **Create 2 missing customer lists** or **Set up 1 customer list**.

### 5. Use the lists in your campaigns

In Google Ads, the lists appear with your other audience lists as **Product Metrics - [list] - [your store]**. For example:

- Exclude **All customers** from a campaign that should only find new customers.
- Use **Lapsed customers** to win back customers who haven't ordered in six months.
- Tell Performance Max who your **High-value customers** are.

Your existing customers are added as well, and every paid order keeps the lists up to date.

**You should see:** the lists show members in Google Ads.

## How it works on WooCommerce

| | On WooCommerce |
| --- | --- |
| **Customer** | The billing email, else the WooCommerce **customer account**, else the phone number |
| **Counted orders** | WooCommerce orders in a status you marked as paid in the plugin (usually Processing and Completed) |
| **History** | Each connected WooCommerce store is counted on its own. A guest who later orders with an account and the same email stays the same customer. |
| **Sent to Google** | Hashed email and phone and, when all four are known, hashed first and last name with unhashed country and postcode, from the WooCommerce order's billing details: email, phone, name, postcode and country |
| **High-value threshold** | Profit when every order in the window has known costs, else revenue. Set once 50 customers ordered in the last 365 days; recalculated every 30 days |

Each member stays on a list for 540 days. Everything is hashed with SHA-256 and sent through Google's Data Manager. A privacy request that deletes a customer's data removes them from every list. A refund doesn't take anyone off a list.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Creating the lists fails with a Customer Match terms error** | Accept the Customer Match terms in the Google Ads web interface, then create the lists again. |

## FAQ

### Are my existing WooCommerce customers added to the lists?

Yes. Your existing customers are added to the lists, and every paid order after that keeps them up to date.

### Which WooCommerce order statuses count as paid?

The statuses you marked as paid in the plugin under **Orders & product data**, usually Processing and Completed. Only those decide whether someone is a first-time, second-time or loyal buyer.

### Are WooCommerce guest orders counted?

Yes. The billing email identifies the customer first, with or without an account, else the phone number. A guest who later orders with an account and the same billing email stays the same customer.

### What if my cookie banner isn't OneTrust, Cookiebot, Usercentrics or Osano?

Product Metrics can't read the visitor's choice and treats it as not given, so those customers get no list membership.

### Do I need a Customer Match list template?

No. Product Metrics syncs the six lists through Google's API from your WooCommerce orders, so there is no template or CSV file to fill in or upload.
