# Product

Ivy Collection is a premium bag e-commerce order form targeting Indonesian customers. It's a single-page storefront where users browse a curated bag catalog, select a product, set quantity, fill in shipping/payment details, and submit an order.

Orders are submitted to a Google Apps Script endpoint which writes data to a Google Sheet. The UI language is Indonesian (Bahasa Indonesia).

Key flows:
- Browse bag catalog → select one bag → set quantity → fill customer form → submit order
- On success, a confirmation modal is shown and the form resets
- Order data includes customer info, bag details, pricing, and payment method
