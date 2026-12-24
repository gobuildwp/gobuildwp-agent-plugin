---
name: seo-check-and-fix
description: Check the SEO of one or all connected WordPress sites and work on the most useful fixes: score, Google clicks, traffic drops, titles, broken links, speed and keywords. Use when the user asks how their SEO is doing, why Google traffic fell, or what to improve next.
---

# Check SEO and fix what matters

Find each operation with `operations_list`, read `operation_help` for its fields, then run it with `run_read_operation` if it is read-only, otherwise `run_write_operation`. Pass the exact name as `operation` and its fields in `input`. Operations named `wp_cloud_*` read what GoBuildWP Cloud already collected; without a site they cover every site on this connection. The others run on one site.

## 1. See where things stand

1. `wp_cloud_seo_score` for the score of each site, and `wp_cloud_seo_next_steps` for the to-do list behind it, biggest effect first.
2. If Google figures are missing, `wp_cloud_seo_data_status` says why. Tell the user what to connect; do not guess the numbers.
3. For Google clicks: `wp_cloud_seo_fleet_overview` for all sites, `wp_cloud_seo_site_history` for one. The newest two or three days are still filling up at Google, so compare whole weeks.

For a larger task, read the fitting guide with `wp_cloud_seo_guide` first: it lists the guides when called without a name, for example for a traffic drop, quick wins or refreshing old content.

## 2. Look closer

- Clicks fell: `wp_cloud_seo_traffic_drops`, then `wp_cloud_seo_change_effects` for what changed on the site around that day.
- Problems on pages: `wp_cloud_seo_audit_status` and `wp_cloud_seo_audit_issues`. When there is no recent audit, offer to start one with `wp_cloud_seo_audit_start`.
- Titles and descriptions: `wp_cloud_seo_titles_overview`, then `wp_cloud_seo_meta_review` for the pages.
- Speed: `wp_cloud_seo_speed_sites`. Search engines or AI bots kept out: `wp_cloud_seo_bot_access`.
- Keywords: `wp_cloud_keyword_free_ideas` costs nothing. `wp_cloud_keyword_ideas` and the other lookups use the workspace's own data provider and can cost money: show the price they return and wait for a yes before confirming it.

## 3. Suggest, then change

1. Give the user three to five fixes at most. For each: the page, what the figures show, and the change you suggest. Say which numbers are estimates.
2. Change only what the user agreed to. `wp_cloud_seo_fix_request` asks an owner or admin to approve new titles, descriptions or content fixes. It changes nothing until that person approves it in GoBuildWP Cloud.
3. After a change, mark the day with `wp_cloud_seo_note_add`, so the effect is visible in the chart later.

Never promise a ranking or a number of clicks. If a tool is not available, say which plan, connection or plugin it needs and go on with the rest.
