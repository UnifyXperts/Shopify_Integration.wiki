This page tells what data Shopify Integration uses, and where that data goes.

## The app runs on your site

Shopify Integration runs on your own ERPNext site. UnifyXperts does not host it, and does not get, keep or process any data from it.

## Data that the app moves

The app moves data only between your ERPNext site and the services that you connect:

- **Your Shopify store.** The app reads orders, customers, addresses, payments, payouts and locations. It sends tracking numbers, fulfillments and stock levels, when you turn those features on.
- **TaxJar,** through Frappe's TaxJar Integration app, when you choose a TaxJar Tax Handling that sends invoices to TaxJar.

The data stays in the database of your site, under your control.

## Secrets

The Shopify access token and the client secret are kept in Password fields of your site, which ERPNext stores encrypted.

## Emails

When a sync fails, the app sends an email to the address that you set in **Error Alert Email**. It uses the email account of your site.

## Contact

For a question about this policy, write to support@unifyxperts.com.

Last changed: December 15, 2026
