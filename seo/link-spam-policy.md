---
trigger: link spam, Google spam policies, paid links, rel sponsored, rel ugc, nofollow, PBN, link exchange, site reputation abuse, scaled content abuse, affiliate links
---

# Link Spam Policy and Link Qualification

Shared rules for earning and publishing links without violating Google Search spam policies. Use this with `backlinks` (where a mention is worth pursuing) and `link-building-strategy` (how to earn editorial links).

**Last verified:** 2027-01-01

Re-check the source pages below before relying on a platform label. Sites change `rel` attributes without notice.

## Sources

- [Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies) — last updated 2026-11-23. Link spam, scaled content abuse, site reputation policy, user-generated spam.
- [Qualify outbound links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) — last updated 2025-12-10. `rel="sponsored"`, `rel="ugc"`, `rel="nofollow"`.
- [Link best practices](https://developers.google.com/search/docs/crawling-indexing/links-crawlable) — last updated 2025-12-10. Google crawls `<a href>` links; paid links need `sponsored` or `nofollow`.
- [Wikipedia:Spam](https://en.wikipedia.org/wiki/Wikipedia:Spam) — citation and external-link spam rules. Wikipedia marks external links `nofollow`.
- [Reddit self-promotion guidelines](https://www.reddit.com/wiki/selfpromotion) — community rules against using Reddit as a link channel.

## Do not do

Google defines link spam as creating links to or from a site primarily to manipulate rankings. These practices are named on the spam-policies page, or fall under the policies cited next to them:

| Practice | Why it is out |
|---|---|
| Buying or selling links, or posts that contain links, for ranking | Link spam: exchanging money, goods, services, or a free product for a followed link |
| Link exchanges and partner pages built only to cross-link | Link spam: "Link to me and I'll link to you" |
| Private blog networks and other sites whose main job is to link out | Link spam: low-value content created primarily to manipulate linking and ranking signals. Scaled content abuse covers many unoriginal pages made to manipulate rankings |
| Automated submissions, auto-created profiles, bulk directory blasts | Link spam: automated programs or services that create links to your site |
| Keyword-rich widget links, badge links, and footer or template links distributed across sites | Link spam: widget links and widely distributed footer links |
| Low-quality directory or bookmark links | Link spam: Google names low-quality directory or bookmark site links |
| Mass-produced pages, including thin location or keyword variants | Scaled content abuse: many pages made primarily to manipulate rankings |
| Paid or sponsored articles on a large site, placed to borrow that site's rankings | Site reputation policy, when third-party content is published mainly because of the host's established ranking signals. Advertorials with followed links are also link spam |
| Self-promotional Wikipedia citations or Reddit posts whose purpose is a link or a citation | Google user-generated spam and forum-comment link spam. Wikipedia and Reddit also prohibit promotional citation and link dropping. A Wikipedia mention can still matter for readers; the external link is `nofollow` |

Paid placement is allowed when the link is qualified. Google says buying and selling links for advertising or sponsorship is a normal part of the web when the `<a>` tag uses `rel="nofollow"` or `rel="sponsored"`.

## Qualify paid, affiliate, and user links

On pages you control:

- **Paid or affiliate links:** `rel="sponsored"`. Google still accepts `nofollow` for these, and prefers `sponsored`.
- **Links users add** (comments, forums, profiles you host): `rel="ugc"` or `rel="nofollow"`.
- **Other links you do not want to associate with the site:** `rel="nofollow"`.
- **Ordinary editorial links** you vouch for: no qualifying `rel` is required.

Values can be combined, for example `rel="ugc nofollow"`. Google says links with these attributes will generally not be followed. Treat a qualified link as a possible referral and a mention, and do not count it as ranking equity.

A URL that appears only in JSON, a script, or a button is not a crawlable link. Google's link guidance says it can generally crawl only an `<a>` element with an `href`.

## What still counts

Pursue links an editor, author, or curator chooses to add because the page helps their readers: original data, a replaced broken resource, a corrected mention, a selective guest article on a relevant publication. Keep profiles accurate so people and machines can identify the organization. See `backlinks` for which platforms are editorial, which are profile hygiene, and which to leave unused for link equity.

## Collaboration Patterns

- **`backlinks`** — platform-by-platform status, checked against live pages or dated HTML.
- **`link-building-strategy`** — outreach for broken links, digital PR, selective guest posts, and unlinked mentions.
- **`citation-hub`** and **`skyscraper-approach`** — linkable pages. The page has to be genuinely better, and it cannot be one of many near-duplicate pages.
- **`third-party-profile-consistency`** — profile hygiene. Accurate listings help identity; they are not a ranking campaign.
