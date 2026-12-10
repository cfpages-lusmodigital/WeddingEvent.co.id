# Indexability Audit

- Site: `https://weddingevent.co.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 12 |
| WORTHY | 5 |
| FIX-FIRST | 0 |
| NOT-INDEXABLE | 7 |
| Hard failures | 7 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 80 | NOT-INDEXABLE | canonical, sitemap, title |
| `/blog/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/cdn-cgi/l/email-protection/` | 48 | NOT-INDEXABLE | robots_meta, robots_txt, canonical, sitemap, word_count, title, meta_description, structured_data |
| `/kontak-kami/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/privacy-policy/` | 87 | WORTHY | sitemap, title, meta_description |
| `/tentang-kami/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/terms-and-conditions/` | 87 | WORTHY | sitemap, title, meta_description |
| `/wp-content/uploads/astra-sites/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/sucuri/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/wp-staging/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/wp-staging/logs/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/wpforms/cache/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
