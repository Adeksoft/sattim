# Sattım

**Point of sale and inventory for small retailers** · Android case study by [Adem Kurt](https://github.com/ademkurt-dev) at [Adeksoft](https://github.com/Adeksoft)

[**Get it on Google Play ↗**](https://play.google.com/store/apps/details?id=com.sattim.app) &nbsp; · &nbsp; [25-second walkthrough · MP4](https://github.com/Adeksoft/sattim/raw/refs/heads/main/workflow.mp4) &nbsp; · &nbsp; [Support in Turkish](https://isletme-yonetimi.web.app/)

![Sattım — one sale, from barcode to balance](./cover.png)

A customer buys two iced teas and a soda on credit. The cashier needs to finish the sale, the shop owner needs an accurate stock count, and both need to know what the customer still owes after a partial payment.

I built Sattım so a shop can follow those changes from the same sale. The app brings barcode checkout, inventory, customer credit and sales reports together on Android.

## Follow one sale

The [illustrated walkthrough](https://github.com/Adeksoft/sattim/raw/refs/heads/main/workflow.mp4) uses sample data and simplified English screens. All amounts are in Turkish lira.

| Step | At the counter | In the records |
| --- | --- | --- |
| **01 · Checkout** | Scan two iced teas at ₺49 each and one soda at ₺28. | The cart totals **₺126**. |
| **02 · Payment** | Select the customer and record the sale on credit. | The amount owed increases by **₺126**. |
| **03 · Inventory** | Check the remaining units after the sale. | Tea drops from 72 to 70 units. Soda drops from 8 to 7. |
| **04 · Collection** | The customer comes back and pays ₺100. | **₺26** remains due on the sale. Stock stays unchanged. |

## Inside the app

These screenshots show the Turkish interface. Select an image for a closer look.

<table>
<tr>
<td width="33%" valign="top"><strong>Quick sale</strong><p>Scan a barcode or search by name. Adjust quantities in the cart.</p></td>
<td width="34%" valign="top"><strong>Order review</strong><p>Check the total and choose cash, card, bank transfer or credit.</p></td>
<td width="33%" valign="top"><strong>Stock levels</strong><p>Compare each product’s remaining units with its low-stock threshold.</p></td>
</tr>
<tr>
<td><a href="./checkout.png"><img src="./checkout.png" alt="Product search and barcode checkout" width="100%"></a></td>
<td><a href="./payment.png"><img src="./payment.png" alt="Customer, discount and payment options" width="100%"></a></td>
<td><a href="./stock.png"><img src="./stock.png" alt="Inventory by category and stock threshold" width="100%"></a></td>
</tr>
</table>

## Engineering decisions

### What if the connection drops just after checkout?

The server may have recorded the sale even if the cashier never saw a confirmation. Sattım keeps the pending attempt on the device. On retry, it checks the server record against the original request. A match clears the pending state without recording another sale. If the lookup fails, the attempt stays available for recovery.

### What if two devices sell the last unit?

The server validates stock and records the sale and inventory movement in a Firestore transaction. An integration test starts two competing purchases with one unit left and a stock policy that blocks shortages. It expects exactly one successful sale.

### What if a product’s cost changes next week?

Sattım saves the unit cost known at checkout with the sale. Updating the catalog later leaves that historical cost intact. This lets a shop owner review an earlier sale using the cost at the time.

## Architecture

![Flutter and Dart connect barcode input and local storage to Firebase services and Google Play Billing](./architecture.png)

| Area | Technology | Responsibility |
| --- | --- | --- |
| Mobile | Flutter, Dart | Checkout, held carts, customer accounts and reports |
| Camera | Mobile Scanner | Barcode capture and product lookup |
| Backend | Firebase Authentication, Cloud Functions, Cloud Firestore | Account access, sale validation and shared records |
| Files | Cloud Storage | Product images and cloud backups |
| Distribution | Google Play Billing | In-app subscriptions |

**My role** · I designed the checkout flow, built the Flutter app and backend services, and managed Android releases through Google Play Console.

## Product links

[Google Play](https://play.google.com/store/apps/details?id=com.sattim.app) · [Support](https://isletme-yonetimi.web.app/) · [Privacy policy](https://isletme-yonetimi.web.app/privacy/) · [More from Adeksoft](https://github.com/Adeksoft)

This is a public portfolio for a commercial product. The application source code and backend implementation remain private.

