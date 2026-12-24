---
name: traffic-and-sales-report
description: Report on visitors, conversions, campaigns, shop orders and other sales of connected WordPress sites, and explain why they rose or fell. Use when the user asks for website statistics, a traffic or sales report, or why visitors or revenue changed.
---

# Report on traffic and sales

Find each operation with `operations_list`, read `operation_help` for its fields, then run it with `run_read_operation` if it is read-only, otherwise `run_write_operation`. Pass the exact name as `operation` and its fields in `input`. Operations named `wp_cloud_*` read what GoBuildWP Cloud already collected; without a site they cover every site on this connection. The others run on one site.

## 1. Choose the source

- All sites at once: `wp_cloud_site_analytics_overview`.
- One site over time, also when it is offline: `wp_cloud_site_analytics_history`.
- One detailed report from the site itself, such as sources, campaigns, countries or devices: `wp_insights_report`. One page: `wp_insights_page`.
- WooCommerce orders, products, coupons and refunds: `wp_store_insights_report`.
- Downloads, memberships, courses and donations: `wp_sales_report`.
- Google Analytics, when it is connected: `wp_cloud_google_analytics_report`.

When a report is empty, `wp_insights_status` shows whether analytics is turned on for that site. Offer to turn it on, and do it only after the user agrees.

## 2. Compare fairly

1. Ask for the period only when the request leaves it open and it matters; otherwise use the last 28 days against the 28 days before.
2. Compare whole weeks. Do not compare a part of a month with a full one.
3. Do not add up figures from different sources. GoBuildWP and Google Analytics count visitors in different ways, so name the source of each figure.

## 3. Explain a rise or fall

1. `wp_cloud_site_analytics_unusual` lists days that were far from normal.
2. `wp_cloud_site_analytics_timeline` shows what was done on the site around that day: updates, content changes and notes.
3. Say what the figures show first, then what may have caused it, and keep the two apart. Two things on the same day are not proof.

## 4. Write the report

Start with the answer in one or two sentences. Then a short table: visitors, conversions, orders and revenue, each with the change against the period before. End with one to three things to do next. Reports hold totals only; they never contain names, emails or addresses of customers.

To mark a day on the site's chart, use `wp_insights_note_add` after the user agrees.
