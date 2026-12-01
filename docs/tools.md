# Tool reference

Nova MCP exposes a pre-modelled Amazon data layer. 56 tools take structured filters and return tables, so a typical seller question resolves in one call. Every call records a one-line reason, so you can see in Nova how your data was used.

## Sales, profit and diagnosis

| Tool | Returns |
| --- | --- |
| `query_metrics` | Any metric over any period, grouped by SKU, ASIN, marketplace, account or time grain |
| `find_movers` | Biggest gainers and losers for a metric versus a baseline period |
| `explain_movement` | Causal signals behind one product's movement: traffic, conversion, price, Buy Box, ads, rank |
| `query_pnl_bridge` | Order-based and cash-based P&L of the same months side by side, line by line, and what separates them (timing, refunds, reserves) |
| `query_live` | Today hour by hour against the same time yesterday: sales, ad spend, products and campaigns that move, campaigns out of budget, latest orders (Seller Central) |
| `query_promotions` | The deals, coupons and promotions running or scheduled, the products each covers and what it sold so far |

## Advertising

| Tool | Returns |
| --- | --- |
| `query_advertising` | Sponsored Products, Brands and Display at campaign, ad group, targeting, keyword, ASIN or SKU grain, Seller and Vendor programmes |
| `query_search_terms` | Customer search queries behind ad spend, for negatives and discovery |
| `list_negative_targets` | Negative keywords and product targets already in place (Sponsored Products) |
| `list_ads_setting_changes` | Change history of the bid settings: which bid, placement adjustment or bidding strategy moved, on which campaign, ad group or target, from which value to which value, on which day (Sponsored Products; bids on Sponsored Display) |
| `query_dsp` | Amazon DSP by advertiser, order, line item, product, supply, device, creative, audience or country |
| `query_sqp` | Search Query Performance: search volume, the whole market's funnel on each query and your impression and purchase share of it, with year on year change |

## Vendor Central (1P)

| Tool | Returns |
| --- | --- |
| `query_vendor_purchase_orders` | Amazon's purchase orders to the vendor: ship window, state, requested, accepted and received units, per PO or per product |
| `query_vendor_inventory` | The stock Amazon holds of the vendor's products, per ASIN and marketplace, as of Amazon's last reported week |
| `query_vendor_invoices` | The invoices issued to Amazon and their status: paid, partially paid, in progress, variances and quick pay discount |
| `query_vendor_remittances` | What Amazon paid and what it deducted, per payment or per invoice, on the payment date |
| `query_vendor_deals` | The deals and price discounts running now on the vendor's products, with what customers paid since each started against the product's usual price |

Sales, traffic, P&L and the Amazon shelf of a Vendor Central account read through `query_metrics` and `find_movers`, the same tools as Seller Central: `list_metrics` marks each metric's channel (SELLER, VENDOR) and basis.

## Inventory and supply chain

| Tool | Returns |
| --- | --- |
| `query_inventory` | FBA and AWD stock per SKU or ASIN: velocity, days of cover, stockout risk, recommended reorder quantity. With `groupBy: "stockRegion"`, stock by location with stock value at cost |
| `query_inbound_shipments` | FBA inbound shipments: in progress, received, and closed with missing units |
| `get_setup` (`domain: "stock"`) / `get_stock_worksheet` | Lead times and stock targets in place, and what is missing |
| `get_setup` (`domain: "supply_chain"`) / `get_supply_chain_products` | Warehouses, 3PL counts and open supplier orders per product |

## Catalogue, listings and customers

| Tool | Returns |
| --- | --- |
| `query_listing_health` | Suppressed, not buyable, Buy Box lost, catalog issues |
| `get_listing_content` / `update_listing_content` / `get_listing_change_status` | Read the editable content of a listing as Amazon holds it, change it (title, bullets, description, backend keywords, attributes; never price or stock) and follow the change until Amazon publishes it |
| `get_listing_prices` | The prices of a listing as Amazon holds them now, read live: price, dated sale prices, the minimum and maximum prices you allow, Business price and quantity discounts. Read only |
| `update_listing_prices` | Prepare a change of price, dated sale price, minimum or maximum price for up to 50 SKUs of one account and marketplace. Nothing is sent from the conversation: the tool returns a link, and you check and confirm each line on a Nova page. A large move asks for its own tick. Follow it with `get_listing_change_status` |
| `query_bsr` | Best Seller Rank for your own ASINs, latest or time series |
| `query_reviews` | Reviews, critical reviews, review rate and star rating per ASIN |
| `query_subscribe_and_save` | Subscribe & Save health, offers, eligibility changes |
| `list_events` / `create_events` | Dated notes on the charts (price change, A+ update, launch) to explain later movements |

## Catalogue of metrics and accounts

| Tool | Returns |
| --- | --- |
| `list_metrics` / `describe_metric` | Every metric available and its definition |
| `list_accounts` | Amazon accounts connected to your Nova workspaces |
| `list_tags` | Your custom product groupings |
| `list_cost_inputs` | Configured COGS, FBM cost and VAT category per SKU, for setup audits |

## Maintaining your inputs

Profit is only as good as the costs behind it. These tools keep them current from inside the assistant. Every write is two steps: a preview with the diff and warnings, then a commit you confirm. `get_setup` is the starting point of each area: pass the `domain` (`cogs`, `fbm`, `stock`, `supply_chain` or `vat`).

| Area | Tools |
| --- | --- |
| Cost of goods | `get_setup`, `get_cogs_worksheet`, `import_cogs` |
| FBM shipping | `get_setup`, `get_fbm_worksheet`, `import_fbm_costs`, `import_fbm_zone_rates` |
| VAT | `get_setup`, `get_vat_worksheet`, `import_vat_categories`, `set_vat_default_category` |
| Product tags | `get_tags_worksheet`, `import_product_tags` |
| TACOS targets | `get_tacos_worksheet` (each product's target and its last 30 days of sales, ad spend and TACOS), `import_tacos_targets`, `set_tacos_default_target` (organization default, owners only) |
| Stock and supply | `set_stock_defaults`, `import_supply_chain` (one line per product and warehouse: count, supplier orders, lead times, targets); `import_stock_params`, `import_external_stock` and `import_supplier_orders` are deprecated since 2026-10-22 and kept for existing callers |

These write into your Nova account only. They never touch Amazon.

## Notes

- Listing content edits on Seller Central are available to the workspace owner, previewed with Amazon's validation before they are confirmed. They never change price or quantity.
- Campaign actions are in development.
- Data covers 23 Amazon marketplaces. Orders arrive within seconds; finance transactions refresh hourly, ad spend every two hours, search terms three times a day, the other reports daily.
- Metric definitions are shared with the Nova web app, so an answer in your assistant matches the dashboard.
