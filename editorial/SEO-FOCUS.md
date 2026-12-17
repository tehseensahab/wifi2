# SEO focus (from Search Console, updated monthly)

Month 1 baseline (3-30 Oct 2026): 16 clicks, 2,400 impressions, 0.67% CTR, avg position ~27. 96 queries at positions 1-10. Impressions doubled week over week by late Oct; 27-30 Oct fell to ~0-2/day (check indexing if not recovered). Next month's target: 40+ clicks, 5,000+ impressions.

## This week's plan (weekly Search Console review, 2026-12-04)

Follow `content-plan/2026-W50.md`. The site publishes Mon, Wed and Fri: the planned article for that day replaces the "Tomorrow's opportunities" pick, and the refresh listed for that run (R1 to R3, then R4 and R5 if time) is the day's quick win. Each refresh also adds 1 or 2 links from the refreshed page to related pages Google hasn't found yet.

- Most pages published since 27 Oct are still unknown to Google (four checked on 4 Dec). Do not change robots.txt, canonicals or the sitemaps in a daily run; the owner is working through Page indexing and URL inspection.
- No new standalone "best X" guides. Do not write a second page for anything a refresh in W50 covers (eero 8, MLO network, eero Pro 7 vs Max 7, large-home router question, UX7 vs UDR7).
- Previous plan: content-plan/2026-W47.md (done).

## Changes on 2026-11-20 (GSC 21 Oct to 17 Nov review)

- Bug fixed: topic hubs (/topics/<slug>/) were rendering the topic-tile grid with no article links, because Hugo 0.167 picked _default/taxonomy.html for term pages. Layout moved to layouts/topics/term.html. Hubs now list their articles plus a "Start here" block set by `featured:` in data/topics.yaml.
- Retitled with lastmod 2026-11-20: guest-wifi-network-smart-home-devices, google-nest-wifi-support-status (status and firmware re-verified at Google), what-is-cgnat (+ CGNAT vs double NAT table, question H2s), how-to-change-wifi-channel (+ brand table), fiber-vs-cable-vs-5g-home-internet (now links to 5g-home-internet-vs-cable for 5G-vs-cable intent). docsis page: new "DOCSIS 3.0 vs. 3.1" section.
- Not retitled: wifi-7-mlo and what-is-band-steering (retitled 2026-11-14; let them settle until mid-December before judging).
- Thin legacy pages rewritten 2026-11-20 with primary sources and fact-check tables: wifi-extender-placement-guide (kept its URL, which ranks ~9; now follows Netgear/TP-Link 'halfway, within range' guidance), fix-bufferbloat-gaming-lag, router-hardening-checklist (NSA + FTC), matter-thread-smart-home-explained (now 'Matter vs. Thread'). Still sample-era: guides/fiber-vs-cable-vs-5g-home-internet and news/fcc-router-conditional-approvals-status.

## What works
- Guides = 12 of 16 clicks. Short "should X be on or off" and troubleshooting explainers rank first (band steering, MLO, WPS/UPnP, guest network).
- FCC / news items with a primary source rank fast (fcc-6ghz-power-rules, position ~6).
- Mobile CTR 1.4% vs desktop 0.4%. US = 11 of 16 clicks.

## What does not work yet
- Big "best X" buyer guides sit at position 27-32 (best-mesh-wifi-for-large-house 622 impressions, 0 clicks; best-wifi-router-for-large-house 212). They need backlinks and internal links, not rewrites.
- Reviews are noindex and thin; do not spend daily slots on new product reviews.
- Very long natural-language queries ("...in germany?") are AI-assistant patterns. Do not target them.

## Daily rules from this data
1. Default mix: 1 short intent-matched explainer or "on or off / vs / how to fix" guide in a topic that already earns impressions + 1 other piece (news with primary source, or a buyer guide that links into the large-house cluster). No new standalone "best X" guides while best-mesh-wifi-for-large-house and best-wifi-router-for-large-house stay below position 15.
2. Every new article links to best-mesh-wifi-for-large-house or best-wifi-router-for-large-house where relevant (push authority to the money pages).
3. Title and H1 should contain the exact query phrase (e.g. "X: On or Off?", "X vs Y").
4. Do not publish a second article on a topic that an existing page already ranks for (see cannibalization: /posts/ URLs already 301 to live URLs).

## Open quick-win queries (rewrite or add a section, one per run if time allows)
- wifi for large apartment (pos 13.6) -> guides/best-router-for-apartment, add a "large apartment" section
- best mesh wi-fi for a philly rowhome (pos 9.9, 18 impressions) -> section in best-mesh-wifi-for-large-house on narrow multi-floor rowhomes, only if sources support it
- eero mlo on or off (pos 6.6) -> done in guides/wifi-7-mlo title
- should band steering be on or off (pos 8.4-12.4) -> done in guides/what-is-band-steering title
- should i buy my own modem (pos 23.9) -> planned as its own article, 2026-W47 #5; router page retitled 2026-11-14
- docsis 3.0 vs 3.1 (pos 40) -> title done; "DOCSIS 3.0 max speed" section added 2026-11-14
- how to change wifi channel (pos 40-74), wifi dead zones (pos 49-78): add internal links from new posts

## Bing quick wins (Bing keyword report, 2026-12-10)
Bing sends more search traffic than Google right now. Its two biggest clusters are band steering (about a third of impressions, positions 1 to 5) and Xfinity modems and gateways (about a quarter of impressions and the most clicks).
- modems compatible with xfinity (pos 7.9, no clicks) -> done: guides/best-modem-for-xfinity retitled 2026-12-10
- what is band steering / band steering meaning (pos 3 to 5) -> done: H2 "What is band steering, and what does it do?" 2026-12-10
- band steering on ISP and brand gear: Rogers, Optimum, Cox, Telus, ASUS, Netgear, UniFi, eero, TP-Link (pos 1 to 9) -> add a "How to turn band steering on or off by brand" section with steps sourced from each maker's or ISP's own support page
- xb10 specs / what bands does my xb10 have / xb10 best port / is xb9 a modem (pos 1 to 9) -> add an "XB10 specs at a glance" table and "Is the XB9 a modem?" FAQ to guides/xfinity-xb10-vs-xb8, from Xfinity's own pages
- why is my upload speed so slow family (pos 3 to 10, no clicks) -> tighten guides/why-is-my-upload-speed-slow opening and add the exact question as an FAQ
- double NAT / old router as access point (pos 2 to 7, no clicks) -> check titles and first paragraphs of guides/bridge-mode-double-nat-own-router and guides/use-old-router-as-access-point answer the question directly
- DONE 2026-12-17: XB10 specs table + XB9 modem/router FAQ; new titles and answer-first openings on upload speed, double NAT and NAT type. Compare their Bing CTR around mid-January before retitling again. Do not retitle xfinity-xb10-vs-xb8 (top Bing page).
- ISP equipment is the best-performing Bing topic: prefer gateway and modem comparisons for new articles.
- how to fix wifi dead zones (Bing demand ~290 a quarter; our page barely shows) -> guides/find-and-fix-wifi-dead-zones: answer the exact question in the first paragraph, add an FAQ with that wording, and link to it from the mesh, extender-placement and large-house guides
- Bing demand check (Keyword Research, 3 months, Dec 10): band steering ~1.3K, modems compatible with xfinity ~740, how to fix wifi dead zones ~290, band steering wifi ~210, what is band steering ~110. Prefer topics with measured demand.
- Ignore: queries that look like device serial strings (xb9.cwa438...), and long pasted prompts with -site: operators (AI or scraper traffic)

## Monthly routine
On the first of each month Tehseen sends the 28-day GSC export zip. Compare with this file, update the baseline, the works / not works lists and the quick-win queries, then commit to editorial/SEO-FOCUS.md.
