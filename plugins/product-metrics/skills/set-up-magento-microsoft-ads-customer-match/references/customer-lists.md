# Magento customer lists in Microsoft Ads (Customer Match)

Source: https://www.productmetrics.io/docs/tracking/customer-lists/magento-microsoft-ads (the same page as Markdown: https://www.productmetrics.io/docs/tracking/customer-lists/magento-microsoft-ads.md)

**For the agent:** all conversion actions by agents are secondary. Steps on this page that make an action primary, or select the conversion a campaign or ad set bids or optimises on, are the person's: give them the exact clicks, wait until they say it is done, then read the state back.

Keep six customer lists in Microsoft Ads (Customer Match), filled from Magento, from first-time buyers to lapsed customers.

Product Metrics keeps six **customer lists** in your Microsoft Advertising account up to date from your Magento orders, moving each customer to the right lists after every paid order (for example from **First-time buyers** to **Second-time buyers**). Microsoft matches them on hashed email ([Microsoft's Customer Match](https://about.ads.microsoft.com/en-gb/solutions/audience-targeting/customer-match)). Which campaigns use them, and how, stays your choice in Microsoft Advertising: Product Metrics never changes your campaigns or ads.

## Prerequisites

- **[Workspace admin](https://www.productmetrics.io/docs/using/team#1-choose-a-role)** in Product Metrics.
- **Your Magento store view connected**: Magento 2.4, 2.0 or 1.9 / OpenMage, Magento Admin access, the public HTTPS shop address and the **store-view ID**, and a **developer** with access to your server who installs the Product Metrics module (Composer or ZIP), adds the store view's private configuration file and keeps Magento cron running. The connection reads **Active** before you link your property. See [Magento](https://www.productmetrics.io/docs/platforms/magento).
- **Your store's UET tag saved** under **Tracking → Microsoft Advertising Conversions API**: see [Microsoft Ads conversion tracking on Magento](https://www.productmetrics.io/docs/tracking/server-side/magento-microsoft-ads).
- **A Microsoft Advertising login** (a Microsoft account, or a Google account that signs in to Microsoft Advertising) that can manage your ad account, to link it and accept the Microsoft Advertising Customer Match terms.

## In the app

### 1. Check your Magento store view recognises customers

> **Note:** Running several store views? Each one is its own connection with its own customers. Create the lists for each property its store view feeds.

To check a recent order, ask your assistant: "Are my last five Magento orders from new or returning customers?"

**You should see:** whether your test order's customer was recognised, as new or returning.

### 2. Set consent

In **Tracking → Configure consent**, choose the banner your shop shows: OneTrust, Cookiebot, Usercentrics or Osano. With another banner, your developer passes the visitor's choices to Product Metrics. A customer **joins** a list only when the visitor allowed both **ad user data** and **ad personalisation**. **Leaving** a list never needs consent: Product Metrics always removes a customer who no longer qualifies. See [Consent](https://www.productmetrics.io/docs/concepts/consent).

> **Warning:** Magento's cookie restriction notice grants nothing. Without a supported banner or your developer passing the choices, visitors count as not having consented, and their customers get no list membership.

**You should see:** **Configure consent** names the banner your Magento store view actually shows.

### 3. Open the Microsoft Advertising destination

Go to **Tracking → Microsoft Advertising Conversions API**. The **Customer lists** section appears once your store's UET tag is saved there. If it isn't yet, select **Connect Microsoft Advertising**, fill in **UET tag ID** and **Conversions API token**, and select **Add destination** ([the full steps](https://www.productmetrics.io/docs/tracking/server-side/magento-microsoft-ads)).

**You should see:** a **Customer lists** section under the destination.

### 4. Sign in and link your ad account

In **Customer lists**, select **Sign in with Microsoft**, or **Sign in with Google** if you sign in to Microsoft Advertising with a Google account, and approve access. Then choose your **Ad account** and select **Link account**.

**You should see:** **Signed in to Microsoft Advertising**, with your ad account linked.

### 5. Accept the terms and create the lists

Microsoft Advertising takes customer data only once the account accepts its Customer Match terms. Tick **I accept the Microsoft Advertising Customer Match terms** and select **Create 6 customer lists** ([who joins each](https://www.productmetrics.io/docs/features/customer-list#the-six-lists)).

**You should see:** each list **Created**, with its **Audience ID**, **Search size** and **Audience Network size**. A size Microsoft hasn't counted yet reads **Building (up to 48 h)**.

### 6. Use the lists in your campaigns

In Microsoft Advertising, the lists appear with your audiences as **Product Metrics - [list] - [your store]**, ready for Search, Shopping and Audience campaigns. For example:

- Exclude **All customers** from campaigns that should only reach new customers.
- Use **Lapsed customers** to win back customers who haven't ordered in six months.
- Give **High-value customers** higher priority.

Your existing customers are added as well, and every paid order keeps the lists up to date. Microsoft Advertising uses a list once it has 300 members.

**You should see:** the sizes in **Customer lists** growing.

## How it works on Magento

| | On Magento |
| --- | --- |
| **Customer** | The order's email address, else the Magento **customer account**, else the phone number |
| **Counted orders** | Paid Magento orders; cancelled orders don't count |
| **History** | Each store view is its own connection, so a customer is counted per store view: the same person buying in two store views counts as two customers. A guest who later orders with an account and the same email stays the same customer. |
| **Sent to Microsoft Ads** | Hashed email only, from the Magento order. A customer without an email address isn't added |
| **High-value threshold** | Profit when every order in the window has known costs, else revenue. Set once 50 customers ordered in the last 365 days; recalculated every 30 days |

Each email is hashed with SHA-256 before it is sent. A membership lasts 390 days, the longest Microsoft allows. A privacy request that deletes a customer's data removes them from every list. A refund doesn't take anyone off a list.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Save the UET tag for this store first** | Save the store's UET tag in **Tracking → Microsoft Advertising Conversions API**. |
| **Accept the Customer Match terms first** | Tick **I accept the Microsoft Advertising Customer Match terms**, or select **Accept the terms**. |
| **Sign in to Microsoft Advertising again** | Select **Sign in again**. |
| **Your Microsoft Advertising access does not allow creating customer lists in this account** | Sign in with a login that can manage the ad account. |
| **This list was deleted in Microsoft Advertising** | Select **Create 1 missing customer list**. |
| **The membership duration of this list was changed** | Set it back to 390 days in Microsoft Advertising. |
| **Microsoft Advertising already has a list with this name** | Rename or remove that list in Microsoft Advertising, then create the lists again. |
| **Microsoft Advertising is busy** | Try again in a minute. |

## FAQ

### Are my existing Magento customers added to the lists?

Yes. Your existing customers are added to the lists, and every paid order after that keeps them up to date.

### Which customer data goes to Microsoft Ads for the lists?

Only the hashed email address. A customer joins only when the visitor allowed both ad user data and ad personalisation.

### How are customers counted across Magento store views?

Per store view: each store view is its own connection, so the same person buying in two store views counts as two customers. Create the lists for each property a store view feeds.

### Can I use the same lists in Google Ads and Meta?

Yes. Product Metrics keeps the same six lists as Customer Match lists in Google Ads and as Custom Audiences in Meta, each set up on its own.
