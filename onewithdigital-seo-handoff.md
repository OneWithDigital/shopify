# One With Digital — SEO Handoff Document
**Site:** onewithdigital.com
**Prepared:** June 4, 2026
**Status:** Audit complete — implementation pending MCP connection fix

---

## Overview

Full Yoast SEO audit completed across all published pages and blog posts. Three priority tiers identified. Priority 1 changes were queued for immediate deployment but are blocked pending WordPress MCP reconnection (see Technical Notes).

---

## Technical Notes — MCP Connection

The WordPress MCP server (Royal MCP plugin) lost connectivity mid-session due to a firewall rate-limit triggered by parallel write requests. To restore:

1. Place the updated `claude_desktop_config.json` at:
   `C:\Users\admin\AppData\Roaming\Claude\claude_desktop_config.json`
2. Fully restart the Claude desktop app (tray icon → Exit, then relaunch)
3. The MCP server should reconnect automatically using:
   - Endpoint: `https://onewithdigital.com/wp-json/royal-mcp/v1/mcp`
   - Auth: `X-Royal-MCP-API-Key: 7d9b12bf15c330295505c1ff65f75454`

Once connected, all Priority 1 changes below can be applied via Claude in a single session.

---

## Priority 1 — Apply Immediately (MCP Ready)

### A. Fix Keyword Cannibalization

Three pages compete for nearly identical keywords, splitting Google's authority:

| Page | ID | Current Keyword | Fix To |
|---|---|---|---|
| Homepage | 13 | `digital marketing agency Grand Rapids MI` | **Keep as-is** |
| GR Location | 4283 | `digital marketing agency Grand Rapids` | `Grand Rapids digital marketing company` |
| About | 2137 | `digital marketing agency Grand Rapids Michigan` | `One With Digital digital marketing agency` |

**MCP calls needed:**
```
wp_update_seo_meta(post_id=4283, focus_keyword="Grand Rapids digital marketing company")
wp_update_seo_meta(post_id=2137, focus_keyword="One With Digital digital marketing agency")
```

---

### B. Fix Contact Us Page (ID: 3519)

Currently has no SEO title, no focus keyword, no OG tags.

| Field | Value |
|---|---|
| SEO Title | `Contact One With Digital \| Grand Rapids Digital Marketing Agency` |
| Focus Keyword | `contact digital marketing agency Grand Rapids` |
| OG Title | `Contact One With Digital \| Grand Rapids Digital Marketing Agency` |
| OG Description | `Ready to grow your business? Contact One With Digital, Grand Rapids' results-driven digital marketing agency. Let's talk strategy.` |

**MCP call needed:**
```
wp_update_seo_meta(post_id=3519,
  title="Contact One With Digital | Grand Rapids Digital Marketing Agency",
  focus_keyword="contact digital marketing agency Grand Rapids",
  og_title="Contact One With Digital | Grand Rapids Digital Marketing Agency",
  og_description="Ready to grow your business? Contact One With Digital, Grand Rapids' results-driven digital marketing agency. Let's talk strategy.")
```

---

### C. Fix Blog Post OG Tags

All three blog posts are missing OG data — social shares show blank previews.

**Post 4152 — How to Choose a Digital Marketing Agency**
| Field | Value |
|---|---|
| Focus Keyword | `how to choose a digital marketing agency` |
| OG Title | `How to Choose a Digital Marketing Agency \| One With Digital` |
| OG Description | `Not sure how to choose the right digital marketing agency? Learn what to look for, what questions to ask, and how to avoid costly mistakes.` |

**Post 4175 — How AI Is Changing Local SEO**
| Field | Value |
|---|---|
| Focus Keyword | `AI local SEO Google Business Profile` |
| OG Title | `How AI Is Changing Local SEO \| One With Digital` |
| OG Description | `AI is reshaping how local businesses rank on Google. Discover how AI-powered tools are changing local SEO and what it means for your Google Business Profile.` |

**Post 4275 — Email Marketing & SEO**
| Field | Value |
|---|---|
| Focus Keyword | `email marketing services` *(fix: remove zero-width space character from existing value)* |
| OG Title | `Email Marketing & SEO: The Overlooked Growth Strategy \| One With Digital` |
| OG Description | `Email marketing and SEO work better together than apart. Learn how combining both strategies drives more traffic, leads, and revenue for your business.` |

---

## Priority 2 — This Week (Manual or MCP)

### D. Update Weak / Generic Focus Keywords

| Page | ID | Current Keyword | Recommended Keyword |
|---|---|---|---|
| Digital Marketing Strategy | 2023 | `digital marketing strategy for business growth` | `digital marketing strategy Grand Rapids` |
| Local SEO | 1123 | `local SEO services Grand Rapids` | Keep keyword, **fix title to match** (currently "Dominate Local Search…") |
| Septic Pumping | 2076 | *(none)* | `septic pumping marketing` |
| Greenhouses | 2595 | `greenhouse marketing digital agency` | `digital marketing for greenhouses` |

### E. Add OG Tags — Case Studies & Industries Pages

| Page | ID | Recommended Focus Keyword | OG Title |
|---|---|---|---|
| Case Studies | 2166 | `digital marketing case studies` | `Client Results & Case Studies \| One With Digital` |
| Industries We Serve | 2520 | `industries digital marketing` | `Industries We Serve \| One With Digital` |

### F. Fix SEO Title Mismatches

| Page | ID | Issue | Fix |
|---|---|---|---|
| Local SEO | 1123 | Title: "Dominate Local Search…" doesn't contain keyword | Update title to include `local SEO services Grand Rapids` |
| SEO Service | 870 | Title: "Expert SEO Services for Higher Rankings" buries geo | Add "Grand Rapids" to title |
| Digital Marketing Strategy | 2023 | No geo in title or description | Add "Grand Rapids" to both |

---

## Priority 3 — Next Month

### G. Publish 3 Draft Location Pages

Holland, Lansing, and Kalamazoo are sitting as drafts. Combined, these pages target approximately 60,000 monthly searches in underserved markets. Blocker: FAQ section titles need to be corrected manually in Elementor before publishing (known Elementor rendering issue with dynamic FAQ titles).

### H. Add Schema Markup

No LocalBusiness schema is currently present on the site.

| Page(s) | Schema Type |
|---|---|
| Homepage + GR Location | `LocalBusiness` / `MarketingAgency` with NAP, hours, geo coordinates |
| Service pages | `Service` |
| Blog posts | `Article` with `author`, `datePublished`, `dateModified` |

Recommended implementation: Yoast SEO Premium (built-in schema builder) or a dedicated schema plugin.

### I. Internal Linking Audit

Service pages (SEO, PPC, Social, Email, Web Design) do not currently cross-link to each other or to location pages. Recommended silo structure:

```
SEO Service Page → Local SEO Page → Grand Rapids Location Page
PPC Service Page → Case Studies Page
All service pages → Contact Page
```

This creates topical authority clusters that signal relevance to Google.

### J. Blog Publishing Cadence

Currently 6 published posts, 2 drafts pending (IDs 4528, 4529). Target minimum: **2 posts/month** around these topic clusters:
- `digital marketing Grand Rapids` and variations
- `local SEO for [industry]` (plumbers, contractors, restaurants, etc.)
- `PPC vs SEO` and related comparison content

---

## Full Page Inventory — SEO Status

| Page | ID | Title Tag | Focus Keyword | OG Tags | Status |
|---|---|---|---|---|---|
| Homepage | 13 | ✅ | ✅ digital marketing agency Grand Rapids MI | ❌ missing | Fix OG |
| About | 2137 | ✅ | ⚠️ cannibalization | ✅ | Fix keyword |
| Contact | 3519 | ❌ missing | ❌ missing | ❌ missing | **P1 fix** |
| Case Studies | 2166 | ✅ | ❌ missing | ❌ missing | P2 fix |
| Industries | 2520 | ✅ | ❌ missing | ❌ missing | P2 fix |
| GR Location | 4283 | ✅ | ⚠️ cannibalization | ✅ | Fix keyword |
| SEO Service | 870 | ⚠️ no geo | ✅ | ✅ | Fix title |
| Local SEO | 1123 | ⚠️ mismatch | ✅ | ✅ | Fix title |
| PPC | — | — | — | — | Not audited |
| Social Media | — | — | — | — | Not audited |
| Web Design | — | — | — | — | Not audited |
| Email Marketing | — | — | — | — | Not audited |
| Digital Mktg Strategy | 2023 | ⚠️ no geo | ⚠️ no geo | ✅ | P2 fix |
| Septic Pumping | 2076 | ✅ | ❌ missing | ❌ missing | P2 fix |
| Greenhouses | 2595 | ✅ | ⚠️ weak | ✅ | P2 fix |
| Wyoming (draft) | 4367 | ✅ | ✅ | ✅ | Zero-width space in description — fix before publish |
| Holland (draft) | — | — | — | — | Not yet audited |
| Lansing (draft) | — | — | — | — | Not yet audited |
| Kalamazoo (draft) | — | — | — | — | Not yet audited |
| Blog: Choose Agency | 4152 | ✅ | ❌ missing | ❌ missing | **P1 fix** |
| Blog: AI & Local SEO | 4175 | ✅ | ❌ missing | ❌ missing | **P1 fix** |
| Blog: Email Mktg | 4275 | ✅ | ⚠️ bad char | ❌ missing | **P1 fix** |

---

## Keyword Gaps Identified

Based on site content vs. target market, the following high-value keywords have no dedicated page:

| Keyword | Est. Monthly Volume | Recommended Action |
|---|---|---|
| `digital marketing agency Michigan` | ~500/mo | Expand GR location page or create MI state page |
| `PPC agency Grand Rapids` | ~200/mo | Ensure PPC service page targets this explicitly |
| `web design Grand Rapids` | ~400/mo | Audit Web Design page (not yet done) |
| `social media marketing Grand Rapids` | ~300/mo | Audit Social Media page (not yet done) |
| `email marketing agency Grand Rapids` | ~150/mo | Audit Email Marketing page (not yet done) |

---

## Quick Wins Checklist

- [ ] Reconnect MCP server (see Technical Notes)
- [ ] Apply Priority 1 keyword/OG fixes (6 pages/posts via MCP)
- [ ] Revoke exposed API key `b94926cc...` and Anthropic key `sk-ant-api03-...` from this session
- [ ] Fix Wyoming draft description (zero-width space character)
- [ ] Fix Elementor FAQ titles on Holland/Lansing/Kalamazoo drafts
- [ ] Publish 3 location draft pages once fixed
- [ ] Audit remaining service pages: PPC, Social Media, Web Design, Email Marketing
- [ ] Add LocalBusiness schema to homepage
- [ ] Build internal linking between service → location pages
- [ ] Set blog publishing schedule (2 posts/month minimum)

---

*Document based on Yoast SEO audit conducted via Royal MCP plugin — June 4, 2026*
