# Fact-check record: guides/wifi-6-vs-wifi-7 (2026-12-09)

Internal only (outside content/). Research log with verbatim quotes as returned by WebFetch on 2026-12-08/09 (some pages served from stored copies retrieved 2026-12-08 UTC).

## Research log

| # | Claim | Verbatim quote | Source | Date / effective | Geography | Qualifications |
|---|---|---|---|---|---|---|
| 1 | Wi-Fi CERTIFIED 6 launched Sept 16, 2019 | "September 16, 2019" | wi-fi.org/news-events/newsroom/wi-fi-certified-6-delivers-new-wi-fi-era | 2019-09-16 | global | — |
| 2 | Wi-Fi 6 features | OFDMA "effectively shares channels to increase network efficiency and lower latency"; MU-MIMO "allows more downlink data to be transferred at once"; 160 MHz "increases bandwidth..."; TWT "significantly improves battery life"; 1024-QAM "increases throughput ... by encoding more data in the same amount of spectrum"; beamforming "enables higher data rates at a given range" | same | 2019 | global | — |
| 3 | WPA3 required for Wi-Fi 6 cert | "requires the latest generation of Wi-Fi security, Wi-Fi CERTIFIED WPA3™." | same | 2019 | global | — |
| 4 | Wi-Fi 6E definition | "a common industry name for Wi-Fi® users to identify devices" that have "the features and capabilities of Wi-Fi 6," extended into "the 6 GHz band." | wi-fi.org/node/36509 | 2020-01-03 | global | — |
| 5 | Max speed, channel width, bands | "Max theoretical speed \| 9.6 Gbps \| 46 Gbps"; "Max channel width \| 160 MHz \| 320 MHz"; bands "2.4 GHz, 5 GHz (6 GHz with Wi-Fi 6E)" vs "2.4 GHz, 5 GHz, 6 GHz" | tp-link.com/us/blog/2574/ (Omada Editorial Group) | 2026-07-13 | US site | SMB-oriented blog |
| 6 | QAM | "4096-QAM modulation, which carries more data per transmission than Wi-Fi 6's 1024-QAM." | same | 2026-07-13 | | |
| 7 | MLO in Wi-Fi 6 vs 7 | Wi-Fi 6 "requires a device to pick one band and stay there until it re-associates." | same | | | |
| 8 | Spatial streams | "Wi-Fi 7 increases MU-MIMO support from 8×8 to 16×16, doubling the number of simultaneous spatial streams." | same | | | |
| 9 | MLO latency | "reduces latency and improves reliability by distributing traffic across multiple bands" | same | | | |
| 10 | Backward compat | "Wi-Fi 7 access points are fully backward compatible with Wi-Fi 6, Wi-Fi 5, and earlier devices." | same | | | |
| 11 | NETGEAR wrong band claim | "WiFi 6 and WiFi 7 both offer the same three bands, including the lightning-fast 6GHz band." | netgear.com/hub/technology/wifi-7-vs-wifi-6/ | "Last Updated: January 19th, 2026" | US | quoted as an error |
| 12 | NETGEAR iPhone 6E wording | "At present, Apple's iPhone does not support WiFi 6E, so a WiFi 6 network will deliver peak performance to iPhone users." | same | | | outdated |
| 13 | 12 vs 10 bits | "Each symbol transmitted can now carry 12 bits rather than 10 bits."; 4096-QAM "can deliver about a 20% higher theoretical transmission rate" | same | | | |
| 14 | Multi-RU | "In Wi-Fi 6, clients could only use one resource unit at a time." | arubanetworking.hpe.com .../wifi7/feature-benefit/ | Last modified October 20, 2026 | global | |
| 15 | Puncturing | "Preamble puncturing was introduced in IEEE 802.11ax (Wi-Fi 6) as an optional method."; static puncturing "mandatory in the 6 GHz band" | same | | | |
| 16 | 4096-QAM conditions | "stringent requirements to transmit and receive 4096-QAM which require high signal-to-noise ratio (SNR)"; "close proximity with minimal RF interference" | same | | | Aruba says "up to a 25% increase in PHY data rates"; we use 20% (NETGEAR/Wi-Fi Alliance; arithmetic 12/10) |
| 17 | MCS 12/13 = 4096-QAM; 2,882.4 Mbps | MCS 12 "4096-QAM ... 3/4"; MCS 13 "4096-QAM ... 5/6"; example "2,882.4 Mbps" for 160 MHz, 2 streams, MCS 13, 0.8 µs GI | semfionetworks.com/blog/wi-fi-7-mcs-table | 2023-10-24 | | |
| 18 | Intel laptop rate | "The benefit for a typical Wi-Fi 7 laptop is a potential maximum data rate of almost 5.8 Gbps." "This is 2.4X faster than the 2.4 Gbps possible with Wi-Fi 6/6E." Footnote: "320 MHz channels, 4096 QAM, and Multi-Link Operation is 5.76 Gbps" | intel.com .../wi-fi-7.html | undated | | theoretical |
| 19 | Intel MLO reliability | "both bands can be used concurrently to share redundant/unique data for improved reliability" | same | | | |
| 20 | Apple PHY definition | "The highest rate at which a client can transmit data over Wi-Fi." | support.apple.com/guide/deployment/dep268652e6c/web | Published Date: November 03, 2026 | global | |
| 21 | iPhone 11-14, 16e, 17e | "ax@5 GHz \| 1200 Mbps \| 80 MHz \| 11 (HE) \| 2/MIMO" | same | | | iPhone 15 (non-Pro) appears in two tables with different values; left out |
| 22 | iPhone 15 Pro | "ax@6 GHz \| 2400 Mbps \| 160 MHz \| 11 (HE) \| 2/MIMO" | same | | | |
| 23 | iPhone 16/16 Pro/17/Air | "be@6 GHz \| 2400 Mbps \| 160 MHz \| 11 (EHT) \| 2/MIMO"; second narrow fetch: top 6 and 5 GHz rows "2400 Mbps, 160 MHz, MCS 11, and 2 spatial streams"; no Mac/iPad row above 2400 Mbps | same | | | WebFetch summaries; core claim, re-verify |
| 24 | Archer AX21 v4 | "5 GHz: 1201 Mbps (802.11ax)"; "80 MHz, 2x2 ... 1201 Mbps"; "2.4 GHz: 574 Mbps (802.11ax)"; "1× Gigabit WAN Port" | tp-link.com/us/home-networking/wifi-router/archer-ax21/v4/ | undated | US | v4 only |
| 25 | RT-BE58U | "BE3600 ultimate BE performance : 688+2882 Mbps" | asus.com/ca-en ... rt-be58u/techspec/ | verified 2026-12-07 (pillar) | Canada page | not re-fetched today |
| 26 | RS100 | price "$149.99"; bands 2.4 GHz (2x2) and 5 GHz (2x2), no 6 GHz; "(1) 2.5 Gbps internet port" | netgear.com/home/wifi/routers/rs100/ | stored copy 2026-12-08 21:35 UTC | US | earlier $129.99 on 2026-11-29 per guides/netgear-rs100-vs-asus-rt-be58u |
| 27 | Xfinity gateways | XB10 "WiFi Standard (802.11): WiFi 7"; XB9 "WiFi 7"; XB8 "WiFi 6E"; XB7 "WiFi 6", "Dual-band WiFi option: Yes"; XER10 WiFi 7 tri-band; modified "2026-10-29" | xfinity.com/support/articles/wireless-gateway-compare | 2026-10-29 | US | |
| 28 | CableLabs WPA3 | "To fully leverage the benefits of Wi-Fi 7, Wi-Fi CERTIFIED 7™ devices are required to use WPA3 security."; legacy clients may "misinterpret them and may fail to connect to the access point (AP)"; non-RSNO clients "can still connect to the network but can only operate in Wi-Fi 6 mode" | cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers | 2026-08-18 (mod 2026-09-01) | | |
| 29 | Windows 24H2 | "Wi-Fi 7 is available starting with Windows 11, version 24H2" + adapter + router supporting Wi-Fi 7 and WPA3 | support.microsoft.com 26177a28 | verified 2026-12-07 for the pillar | | not re-fetched today |
| 30 | Switch 2 is Wi-Fi 6 | Nintendo lists Switch 2 as 802.11a/b/g/n/ac/ax | en-americas-support.nintendo.com a_id 498 | verified 2026-12-07 (pillar) | | |

## Calculations
- MCS 13 / MCS 11 at same width and coding rate (5/6): 12/10 = 1.2.
- 80 MHz Wi-Fi 7: 1,201 × 1.2 = 1,441.2 Mbps. 160 MHz: 2,402 × 1.2 = 2,882.4 (matches Semfio/ASUS). 320 MHz: 2,882.4 × 2 = 5,764.8 (Intel 5.76 Gbps).
- AX1800: 574 + 1,201 = 1,775. BE3600 (RT-BE58U): 688 + 2,882 = 3,570. 2,882 / 1,201 = 2.40.

## Independent fact-check (separate subagent, 2026-12-09)

5 re-fetches, no approval errors (Apple deployment guide, Microsoft 26177a28, ASUS RT-BE58U ca-en techspec live, Xfinity gateway compare, NETGEAR RS100). All calculations recomputed from subcarrier counts: 1,201 / 2,402 / 1,441.2 / 2,882.35 / 5,764.7 Mbps; 1,775; 3,570; 2.40. Verified.

Added quotes: Apple "These models also support Wi-Fi 7 in the 2.4 GHz, 5 GHz, and 6 GHz bands and Multi-Link Operation (MLO)"; Apple Wi-Fi 7 group includes iPhone 17 Pro (be@6 GHz and be@5 GHz: 2400 Mbps, 160 MHz, 11 (EHT), 2/MIMO). Microsoft: adapter "that supports Wi-Fi 7, Wi-Fi 6/6E, and WPA3"; router "that supports Wi-Fi 7, Wi-Fi 6/6E, and WPA3". ASUS RT-BE58U: "20/40/80/160 MHz bandwidth", "5GHz 2x2", "1x 2.5G for WAN/LAN". Xfinity rows confirmed for XB7/XB8/XB9/XB10/XER10.

Result: 52 claims checked. VERIFIED 34, QUALIFIED 15, NOT VERIFIED 3. NOT VERIFIED were rewritten (not removed as facts):
- Takeaway "most common Wi-Fi 6 bottleneck" -> "On many budget Wi-Fi 6 routers".
- "Most new Wi-Fi 7 routers have [a 2.5G port]" -> names RS100 and RT-BE58U only.
- FAQ "some Wi-Fi 7 routers default to WPA3 or a WPA2/WPA3 mix" -> CableLabs-attributed legacy-device problem.
Qualified items softened: Windows requirements now include WPA3; RS100 "top out at 160 MHz" -> "can't use 320 MHz" (NETGEAR lists no width); headroom sentence reworded as link-rate ceiling; console, budget-router and "usual fix" generalizations narrowed; "everything else is mostly Wi-Fi 5/6" removed.
RS100 price: newest copy retrieved 2026-12-08 21:35 UTC; stated as "December 8, 2026" in the article.

Owner action: guides/wifi-7-explained says Wi-Fi 7 iPhones get 4K QAM ("The two iPhones get MLO and 4K QAM") and implies the 2,882 Mbps 160 MHz rate for an iPhone; Apple's table lists maximum MCS 11 (1024-QAM) and 2,400 Mbps for all Wi-Fi 7 iPhones. Not changed (daily runs don't alter existing claims).
