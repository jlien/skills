---
trigger: backlinks, link building, editorial links, guest posting sites, citation sources, profile hygiene, nofollow, dofollow backlinks
---

# Backlink Sources: What to Pursue, What to Keep Accurate, What to Leave Unused

A reference for where mentions and links are worth the work, organized by how the link is earned and how the platform treats it. Domain-authority scores are omitted: they do not show whether a link is editorial, qualified, or crawlable.

Use this with `link-building-strategy` for outreach, and with `link-spam-policy` for the Google rules and `rel` attributes.

**Last verified:** 2027-01-01

Platform behavior below was checked against live pages or dated HTML on that review. Re-check the `rel` on the page you care about before counting a link. Google's spam policies page was last updated 2026-11-23: [spam policies](https://developers.google.com/search/docs/essentials/spam-policies).

---

## Pursue: earned editorial and media

These need a genuine editorial reason: original data, a news angle, a replaced dead resource, or a selective contribution. They are the links worth pitching.

| Site | Type | Link treatment | Notes |
|---|---|---|---|
| Wikipedia | Independent citation | External links `nofollow` | Useful when independent editors cite a reliable source. Self-added promotional citations violate [Wikipedia:Spam](https://en.wikipedia.org/wiki/Wikipedia:Spam). Live article HTML uses `rel="nofollow"` on external links |
| LinkedIn | Articles and profile | Treat as nofollow unless a live check shows otherwise | Thought leadership and identity. Do not publish thin posts for the link |
| Medium | Open publishing | `ugc nofollow` | A 2026-11-12 HTML snapshot of a Medium story marks outbound links `rel="noopener ugc nofollow"`. Publish for readers. Do not count the link as ranking equity |
| HubSpot blog | Selective guest post | Followed on checked blog posts | Guidelines limit pitches to the Marketing, Sales, Service, and Website blogs, allow one company link, and reject link-building schemes. A HubSpot Marketing Blog post checked for this review used followed outbound links (`rel="noopener"` only) |
| Forbes | Staff reporting vs contributor | Contributor outbound link checked as nofollow | Staff reporting is earned media. A Forbes Contributor article snapshot from 2026-08-10 marks the outbound body link `rel="nofollow noopener noreferrer"`. Do not label contributor links dofollow |
| Business Insider, Newsweek, BBC, CNN | Digital PR | Editorial, re-check `rel` | Requires a newsworthy story or data |
| NBC / CBS / ABC / Fox affiliates | Localized digital PR | Editorial, re-check `rel` | Regional angles are easier to pitch |
| Relevant `.edu` and `.gov` pages | Resource citation or broken-link replacement | Editorial, re-check `rel` | Only when the page's topic matches the resource |

### How to earn these links

- **Digital PR:** original data, localized, pitched as a story. The `link-building-strategy` skill has the workflow.
- **Broken link replacement:** offer a working resource for a dead URL on a relevant page.
- **Selective guest articles:** pitch publications that already cover the topic and can reject the piece. Large-scale guest posting for links is link spam when the links pass ranking credit or use optimized anchors. See `link-spam-policy`.

---

## Do not use for link equity: self-published pages made for links

Google lists "creating low-value content primarily for the purposes of manipulating linking and ranking signals" as link spam. A free blog, site builder, or document upload created so the page can link back to the main site is that pattern, even when the host domain is large.

| Site | Why it is unused for equity |
|---|---|
| WordPress.com, Blogger, Tumblr, Wix, Weebly, Google Sites | Self-published pages on a third-party host. Fine as the organization's own site. A second copy of the site, or a thin post whose job is the outbound link, is low-value content made for links |
| SlideShare, Issuu, Scribd, Speaker Deck | Document hosts. On a live SlideShare deck checked for this review, a URL in the description was plain text, not an `<a href>`. Do not plan on a followed link. Upload a deck when the audience is on that host |
| ZenWriting.net | Remove from any active list. The homepage footer still reads "© 2019 Zen Writing" |

A real article on your own domain is the asset. Syndicating a short copy elsewhere for a link is the tactic to skip.

---

## Audience use only: image, video, and social platforms

Profile and description links on these hosts are easy to add and often exist for the profile, the audience, or the product listing. Using them as an SEO link source is the risky part. Older "dofollow" labels for this group were not reliable enough to keep.

| Site | Use | Link note |
|---|---|---|
| YouTube, Vimeo | Publish video people came to watch | Keep the channel accurate. Do not treat description links as a ranking tactic |
| Flickr, DeviantArt, Unsplash, Dribbble, Behance, Coub | Portfolio or photography presence when that is the work | Profile links are for visitors. Re-check `rel` if a link matters; do not assume followed |
| Pinterest | Visual discovery and referral visits | On a public pin checked logged-out, the destination URL was in page data and `og:see_also`. The served HTML had no `<a href>` to that destination. Google generally crawls `<a href>` links. A pin is not a crawlable backlink |
| Reddit, Quora | Answer questions in the community | Reddit's rules restrict self-promotion. Treat both as places to help readers. Re-check `rel` before counting a link |
| Flipboard, Diigo, Mix, Instapaper, Scoop.it | Optional curation for an audience already there | Google names low-quality bookmark site links as link spam. Do not build profiles or bookmark lists for links |

---

## Profile hygiene and curated listings

Complete the profiles customers and journalists already use. Keep the name, URL, and description consistent with the site. This is citation and identity work. It is a weak ranking lever, and a pile of off-topic directories is a spam pattern. Google names low-quality directory links as link spam.

Keep a listing only when the directory is relevant and curated:

| Site | Keep when | Notes |
|---|---|---|
| Crunchbase, Wellfound | The organization is a company people look up | Accurate company profile |
| GitHub | The organization publishes code | README and profile links for users of the project |
| Product Hunt | There is a real product launch | See the Product Hunt note below |
| AlternativeTo | The product is software people compare | Listing for discovery |
| Stack Overflow / Stack Exchange | Someone can answer real questions | Treat as community participation. Do not drop links into answers |
| Goodreads | The work is a book or an author page | Author profile only |
| Awwwards | The work is a design or development site submitted for review | Curated, niche |
| Steam Community | The product is a game | Niche profile only |
| Relevant trade or local directories | A human editor or a known industry list maintains the directory | Skip paid "submit to 500 directories" lists |

Removed from the old list:

- **Moz Q&A.** Closed to new posts and replies on 12 December 2024. The live forum still shows that notice.
- **About.me.** A generic bio page is profile decoration, not a curated directory.
- **BigCommerce community.** Off-niche for most organizations, and a forum profile is a weak citation.

### Product Hunt

Product Hunt's "Visit website" control is an `<a href>`, not a script button. In December 2026 HTML:

- Featured launches (Notion, Cursor, hiCreator) used `rel="noreferrer noopener"` on that button, with no `nofollow`, `ugc`, or `sponsored`.
- A launch that was live and not featured (Lovable) kept `rel="noreferrer noopener ugc"` on the same button.
- The secondary domain-text link stayed `ugc` on both featured and non-featured pages checked.

Label: **featured launch, followed visit link; otherwise `ugc`.** Featuring is Product Hunt's decision. Re-check the live button, because this changed without a durable public spec. A launch is still worth doing for the audience when the product is ready.

---

## Quick check before counting any link

1. Open the page and find the URL.
2. Confirm it is an `<a href>`, not plain text or a button.
3. Read `rel`. `nofollow`, `ugc`, or `sponsored` means Google will generally not follow it.
4. Ask whether the page exists for readers. If the page exists so the link can exist, leave it.

## Collaboration Patterns

- **`link-spam-policy`** — do-not-do list, paid and affiliate `rel` rules, source links, last-verified date.
- **`link-building-strategy`** — broken links, digital PR, guest posts, unlinked mentions.
- **`third-party-profile-consistency`** — keep the profiles you do maintain identical and current.
- **`url-consistency`** — citations and profiles should use the canonical URL.
