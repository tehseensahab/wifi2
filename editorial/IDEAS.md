# Topic ideas (not drafted)

Check INDEX.md for overlap before using. Search Console was not used (excluded from daily runs). Re-run a WebSearch for every source URL before fetching: URLs copied from this file without a fresh search result trigger approval requests.

Updated 2027-01-01. Newest run post: guides/verizon-wifi-extender (commercial), so the next run should lean informational (troubleshooting or how-to). Week of 2026-12-28: 2/2 used (xfinity-wifi-extender-blinking-white, verizon-wifi-extender). Next run: Monday 2027-01-04 (new week). The guides in content-plan/drafts-keyword-batch-2026-12.md do NOT count toward the weekly limit.

1. **Verizon WiFi Extender Blinking Yellow: What Each Light Means** | Cluster 2 Mesh (supporting) | troubleshooting | verizon wifi extender blinking yellow (390/mo, SD 24; checked 2027-01-01), solid yellow (390, SD 28), blinking white (320, SD 30), blinking blue (90) | Fios customers see yellow lights after pairing and don't know if it's placement or failure | Sources (returned 2027-01-01, re-search): https://www.verizon.com/content/dam/verizon/support/consumer/documents/internet/verizon-wi-fi-extender-faqs.pdf , https://www.verizon.com/support/residential/internet/equipment/fios-extender-faqs , https://www.verizon.com/support/residential/internet/equipment/wi-fi-extender (its light table reverses the move advice: flag it) | Must go deeper than guides/verizon-wifi-extender's light table (per-model light states, 8-minute wait, blinking white "do not unplug", reset, re-pair order).
2. **Set Up an Xfinity Gateway Without the App** | Cluster 7 Internet plans (supporting) | how-to | set up xfinity gateway without app (390/mo, SD 23; trend unchecked), xfinity modem set up (1,900/mo, SD 7) | app-only setup frustrates new customers | Sources (returned 2026-12-21 and 2026-12-28, re-search): https://www.xfinity.com/support/articles/admin-tool-access , https://www.xfinity.com/support/internet/power-cycling-your-modem/ , https://www.xfinity.com/support/articles/xfi-gateway-led-lights | Must not repeat guides/xfinity-gateway-login, guides/replace-xfinity-modem, guides/xfinity-bridge-mode.
3. **Does iPhone Support Wi-Fi 7? iPhone Wi-Fi by Model** | Cluster 1 Wi-Fi 7 (supporting) | informational | keyword unchecked (check 'iphone wifi 7', 'does iphone 16 support wifi 7') | buyers of Wi-Fi 7 routers want to know if their phone benefits | Sources (re-search): Apple deployment guide dep268652e6c, support.apple.com/102766 | Must not repeat guides/wifi-7-explained or guides/wifi-6-vs-wifi-7; see the 2026-12-09 owner action below.

Used 2027-01-01: "Verizon WiFi Extender" (new; Ubersuggest 9,900/mo SD 37). Dropped again: AT&T IP Passthrough (still no att.com source); eero Pro 7 vs Max 7 (320/mo SD 30, but cannibalizes guides/eero-7-vs-eero-pro-7-vs-eero-max-7: consider a refresh section there instead).

Used 2026-12-28: "Xfinity WiFi Extender Blinking White" (idea #1 of 2026-12-25), written as guides/xfinity-wifi-extender-blinking-white.

Owner action (2026-12-28, optional): guides/xfinity-wifi-extender says the light "goes off once the extender is activated, but if it never lights at all after you plug the unit back in, contact Xfinity"; fine as is. Xfinity's FAQ (2026-12-11) now lists "Help Me Fix It" and a remove path that the older guide doesn't mention; could add a line.

Owner action (2026-12-21): guides/bridge-mode-double-nat-own-router, Xfinity step 2, still says to sign in with the sticker password "unless you changed it". Xfinity's Admin Tool page (Aug 31, 2026) says people who allow access from February 2026 on create a password in the app. Suggest a dated correction (daily runs don't change existing claims).

Used 2026-12-21: "Xfinity Bridge Mode" (idea #3 of 2026-12-18). Dropped: mesh roaming (10/mo).

Still open from 2026-12-11: "Does iPhone Support Wi-Fi 7?" (Cluster 1; Apple deployment guide dep268652e6c, support.apple.com/102766).

Owner action (2026-12-09): guides/wifi-7-explained's worked scenario says the two Wi-Fi 7 iPhones "get MLO and 4K QAM", and its worked example implies the 2,882 Mbps 160 MHz rate for a Wi-Fi 7 iPhone. Apple's deployment guide (Nov 3, 2026) lists every Wi-Fi 7 iPhone at maximum MCS 11 (1024-QAM) and 2,400 Mbps. Suggest a dated correction (not done: daily runs don't change existing claims).

Carried over (re-search before use): Xfinity Voice Battery Backup (must not repeat guides/xfinity-voice-modem, guides/internet-power-outage); DFS channels explainer only if it adds more than guides/160mhz-on-or-off (probably fold into that page instead).

Owner action (2026-12-01, optional): guides/asus-rt-be58u-vs-rt-be86u says ASUS's spec sheets "don't explain what Pro adds" and could link to the new guides/asus-aiprotection-vs-aiprotection-pro (ASUS Canada's plan table now answers it); guides/wpa2-vs-wpa3 and guides/nintendo-switch-slow-download could link to guides/switch-network-settings-not-supported.

Owner action (2026-11-30): guides/nintendo-switch-slow-download says "Nintendo calls these recommended speeds"; Nintendo's Switch 2 article (a_id 68370) only says to compare with 3/1 Mbps. Optional rewording. guides/best-modem-for-xfinity and guides/xfinity-xb10-vs-xb8 could link to the new guides/xfinity-x-class.

Owner action (2026-11-28): guides/netgear-cm3000-vs-arris-s34 (and any page repeating NETGEAR's July 2025 line that high-split 'is not currently used by any ISPs') now needs a dated note: Light Reading (2026-11-10, Ookla data) reports Spectrum high-split markets with ~223.60 Mbps median upload. Those pages could also link to guides/mid-split-vs-high-split. The 2026-11-21 X-Class owner action can be re-sourced to xfinity.com/support/articles/upgraded-areas-leased-equipment-required-for-upload-speeds, which still carries the X-Class sentence (re-fetched 2026-11-28).

Owner action (2026-11-22): guides/docsis-3-0-vs-3-1-vs-4-0-cable-modem should link to guides/what-docsis-is-my-modem; not done because daily runs don't edit existing posts without approval.

Owner action (2026-11-21): xfinity.com/support/articles/list-of-approved-cable-modems no longer says customer-owned modems are "not currently compatible with X-Class speeds". guides/should-i-buy-my-own-modem and guides/best-modem-for-xfinity still cite it for that; re-source or correct (owner approval).

Owner action: guides/5g-home-internet-vs-cable (2026-11-18) still quotes T-Mobile's older typical speed ranges (changed 2026-11-19). Needs a dated correction with owner approval.

Owner action (2026-11-27, optional): guides/nat-type-open-moderate-strict could link to guides/nintendo-switch-nat-type; guides/dual-band-wifi-7 could link to guides/asus-rt-be86u-vs-rt-be88u.

Owner action (2026-11-26, optional): guides/orbi-370-vs-770 and guides/eero-6-plus-vs-eero-7 could link to guides/orbi-370-vs-eero-7; guides/how-to-set-up-port-forwarding and guides/should-you-disable-wps-and-upnp could link to guides/nat-type-open-moderate-strict.

Owner action (2026-11-25, optional): guides/orbi-770-vs-870-vs-970 and guides/dual-band-wifi-7 could link to the new guides/orbi-370-vs-770; guides/how-to-change-wifi-channel could link to guides/160mhz-on-or-off.

Carried over: Foreign-made router updates until 2029 (FCC OET DA-26-789A1) as a dated section in guides/is-my-router-still-getting-security-updates (owner approval).

Used 2026-12-18: "Xfinity WiFi Extenders vs. Your Own Mesh" (idea #2 of 2026-12-14). Used 2026-12-14: "Mesh Wi-Fi Explained" (idea #3 of 2026-12-11, written as guides/what-is-mesh-wifi). Used 2026-12-09: "Wi-Fi 6 vs. Wi-Fi 7" (idea #1 of 2026-12-07; W50 Wednesday pick "How many mesh nodes" deferred because the focus cluster is Wi-Fi 7 and rotation called for commercial). Used 2026-12-07: "Wi-Fi 7 Explained" (new cluster pillar; W50 plan #1 "older devices" deferred to keep the pillar-first rule). Used 2026-12-01: "ASUS AiProtection vs AiProtection Pro" (idea #1 of 2026-11-30) and "This Network's Settings Are Not Supported on Switch" (idea #2). Used 2026-11-30: "Xfinity X-Class Internet" (idea #1 of 2026-11-29) and "Does Nintendo Switch 2 Need a Wi-Fi 7 Router?" (idea #3). Used 2026-11-28: "Mid-Split vs. High-Split" (idea #1 of 2026-11-27) and "ASUS RT-BE58U vs RT-BE86U" (idea #2). Used 2026-11-27: "Nintendo Switch NAT Type" (idea #3 of 2026-11-26) and "ASUS RT-BE86U vs RT-BE88U" (new; idea #2 'Best Budget Wi-Fi 7 Mesh Under $300' skipped: SEO-FOCUS says no new standalone best-X guides). Used 2026-11-26: "NAT Type Open vs. Moderate vs. Strict" (idea #1 of 2026-11-25) and "Orbi 370 vs. eero 7" (idea #3). Used 2026-11-25: "160 MHz Channel Width: On or Off?" (idea #2 of 2026-11-24) and "Orbi 370 vs. 770" (new). Used 2026-11-24: "OFDMA: On or Off?" and "eero 6+ vs. eero 7". Earlier runs: see git history.
