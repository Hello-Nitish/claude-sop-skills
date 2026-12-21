_Part 3 of section: Analysis Framework_

### 7. New and Lost Backlinks

**DataForSEO only:** `backlinks_backlinks` with date filters for 30/60/90 day changes

**Verification Crawler:** For known links, verify current status with `"${CLAUDE_PLUGIN_ROOT}/scripts/claude-seo" run verify_backlinks.py --target <url> --links <file> --json`

Read each result's `status` (add `--head-only` for a fast page-existence check without link parsing):

| `status` | How to interpret it |
|----------|---------------------|
| `verified` | Link to the target found on the page. Read `rel_attributes` and `page_nofollow` before calling it followed. |
| `link_removed` | Page loads but its HTML has no link to the target. |
| `unverifiable_js` | Page looks JS-rendered; the link may exist. Report as unconfirmed, not removed. |
| `lost` | Source page is gone: a GET returned 404 or 410. |
| `server_error` | Source server answered 5xx. Temporary until proven otherwise: recheck later, never report as lost. |
| `exists` | `--head-only`: page is reachable, link not checked. A `redirect_url` here is only an https or www switch. |
| `moved` | `--head-only`: page redirects to another host or path (`redirect_url`). Rerun without `--head-only` to see if the link survived. |
| `error` | Not checked (blocked URL, timeout, or HTTP 403/429 where the host refused the checker). Read `error`; say "could not check", not "lost". |

- `page_nofollow: true`: the page has a robots nofollow (meta robots or `X-Robots-Tag`), so every link on it is nofollow even when `rel_attributes` is `["follow"]`. Count the link as nofollow.
- `redirect_url`: the final URL when the source redirected, otherwise `null`. The link was checked on that final page; update the stored source URL when `status` is `moved`.

**Note:** Free sources cannot track new/lost links over time. If this section is requested without DataForSEO, inform the user: "Link velocity tracking requires the DataForSEO extension. Free sources provide point-in-time snapshots only."

**Red flags:**
- Sudden spike in new links (possible negative SEO attack)
- Sudden loss of many links (site penalty or content removal)
- Declining velocity over 3+ months (content not attracting links)
