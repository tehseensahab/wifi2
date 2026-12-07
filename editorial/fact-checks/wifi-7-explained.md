# Fact-check record: guides/wifi-7-explained (2026-12-07)

Internal record. Not published. Pillar of cluster 1 (Wi-Fi 7 and 6 GHz).

## Plan
- Title: "Wi-Fi 7 Explained: What It Is and Do You Need It?" | pillar | informational (with buying-decision framework)
- Primary keyword: wifi 7 explained / what is wifi 7. Secondary: is wifi 7 worth it, wifi 7 vs wifi 6, is wifi 7 backward compatible, do I need wifi 7 devices, wifi 7 speed.
- Reader: US homeowner/renter deciding whether to buy a Wi-Fi 7 router or replace an ISP gateway.
- Sub-questions: what is it; what changed (320 MHz, 4K QAM, MLO, Multi-RU/puncturing, WPA3); how fast in practice; 6 vs 6E vs 7; does it need 6 GHz; which devices support it (Windows, Apple); will older devices work / get faster; is it worth it; what to check on the box; Wi-Fi 8.
- SERP check (2026-12-07): top results are Intel, Wi-Fi Alliance, Cisco/HPE/Juniper/Extreme (enterprise), TechTarget, Android Central, Tom's Hardware, BGR, ASUS Edge Up, Consumer Reports (paywalled), NETGEAR/TP-Link/eero vs pages. They list features and theoretical speeds. Gaps: (1) box-rating math (BE3600 = sum of per-band maxima) and how it maps to one device and one ISP plan; (2) the Aug 2026 CableLabs WPA3/RSNO compatibility catch and ASUS GCMP-256 note, which feature explainers omit; (3) US-specific: FCC 6 GHz 1,200 MHz, Windows 11 24H2 requirement, phones capped at 160 MHz (Apple); (4) decision table by situation + worked example; (5) troubleshooting order for older devices.

## Research log (claim | verbatim quote | source | date | geography | qualifications)
1. Standard name/publication | "IEEE 802.11be-2024 was published on July 22, 2025." | https://grouper.ieee.org/groups/802//11/ | page undated, fetched 2026-12-07 | global |
2. WFA certification launch | "January 8, 2024" press release "Wi-Fi Alliance introduces Wi-Fi CERTIFIED 7" | https://wi-fi.org/news-events/newsroom/wi-fi-alliance-introduces-wi-fi-certified-7 | 2024-01-08 | global |
3. 320 MHz | "ultra-wide channels double today's widest channel size to facilitate multigigabit device speeds and high throughput"; available "in countries that make the 6 GHz band available to" Wi-Fi | same | 2024-01-08 | |
4. 4K QAM | "achieves 20% higher transmission rates than 1024 QAM" | same | | | vs 1024-QAM, not vs Wi-Fi 6 overall
5. MLO | "allows devices to transmit and receive data simultaneously over multiple links" | same | | |
6. Multi-RU listed | "Multiple RUs to a single STA" | same | | | no description
7. Device forecast | "more than 233 million devices expected to enter the market in 2024, growing to 2.1 billion devices by 2028" | same | 2024 forecast | global | forecast, not measured
8. Backward compat (WFA) | certification "designates products with proven interoperability, backward compatibility" | same | | |
9. WFA theoretical speed | "Wi-Fi 7 offers theoretical throughput speeds up to 46Gbps"; "the promised speeds are best-case scenarios." ; "Unless it's connected to a Wi-Fi 7 router you're not going to see any benefits." | https://www.wi-fi.org/media-content/what-is-wi-fi-7 | undated | |
10. WFA puncturing | "It jumps the line past the used portion of the resource unit and employs the empty space that was being blocked." ; "doubles the bandwidth from 160Mhz to 320MHz." | same | | |
11. Intel 2x2 laptop | "The benefit for a typical Wi-Fi 7 laptop is a potential maximum data rate of almost 5.8 Gbps." "This is 2.4X faster than the 2.4 Gbps possible with Wi-Fi 6/6E"; footnote theoretical max for a 2x2 device | https://intel.com/content/www/us/en/products/docs/wireless/wi-fi-7.html | undated | | theoretical, assumes 320 MHz
12. Intel MLO | "With MLO (Multi-Link Operation), Wi-Fi 7 devices can simultaneously connect on two bands." | same | | |
13. NETGEAR | "Last Updated: January 19th, 2026"; "WiFi 7 doubles the bandwidth to 320MHz."; "320MHz is an ultra-wide channel width available on supported 6Ghz WiFi 7 routers"; "Where WiFi 6's QAM limit was 1024, WiFi 7 offers an impressive 4096"; "Multi-Link Operation lets a WiFi 7 router connect to a client device across two different bands"; MLO must be supported by both router and client (fetch summary) | https://www.netgear.com/hub/technology/wifi-7-vs-wifi-6/ | 2026-01-19 | |
14. TP-Link 320 only on 6 GHz | "320 MHz channels are exclusive to the 6 GHz band in Wi-Fi 7." ; "The 5 GHz band supports a maximum channel width of 160 MHz." | https://www.tp-link.com/us/blog/2524/ | 2026-06-23 (verified 2026-10-31 run) | US |
15. FCC 6 GHz | "FCC Adopts New Rules For The 6 GHz Band, Unleashing 1,200 Megahertz Of Spectrum For Unlicensed Use" | https://www.fcc.gov/document/fcc-opens-6-ghz-band-wi-fi-and-other-unlicensed-uses | April 2020 (verified 2026-10-31 run) | US |
16. WPA3 mandatory on 6 GHz | "WPA3 security is mandatory for devices operating in the 6 GHz wireless band." | https://kb.netgear.com/000064415/Why-can-t-my-device-detect-the-6-GHz-wireless-band | 07/07/2025 (verified 2026-11-03 run) | |
17. Wi-Fi 7 requires WPA3 | "Wi-Fi CERTIFIED 7™ devices are required to use WPA3 security." Devices without RSNO support "can still connect to the network but can only operate in Wi-Fi 6 mode and use the legacy WPA2-Personal security." CableLabs: upgrading an AP to Wi-Fi 7 can leave some existing devices unable to connect (fetch summary) | https://www.cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers | 2026-08-18 | |
18. ASUS legacy note | "With GCMP-256, some legacy devices will not compatible with, please connect legacy devices to IoT network." ; IoT network is "2.4GHz +5GHz with WPA2-personal AES encryption"; WiFi 7 mode "(enabled by default)" | https://www.asus.com/support/FAQ/1053342 | Last Update 2025/03/26 (verified 2026-11-21 run) | global |
19. NETGEAR Wi-Fi 7 default security | Wi-Fi 7 networks "encrypted with WPA2-PSK + WPA3-Personal encryption by default"; some devices (printers, IoT devices, older devices) "are not compatible with this level of encryption"; Orbi IoT network fix | https://kb.netgear.com/000066695/How-to-resolve-issues-connecting-devices-to-your-NETGEAR-WiFi-7-network | 07/07/2025 (verified 2026-11-21 run) | |
20. TP-Link backward compat | "Yes, your old phones and laptops will still be able to connect to a Wi-Fi 7 router or Deco"; "Wi-Fi 6 devices will operate at the limits of Wi-Fi 6 technology"; older devices "won't benefit from the advanced features and improved speeds that Wi-Fi 7 offers" (fetch quote) | https://www.tp-link.com/ph/support/faq/3991 | Updated 05-03-2024 | PH page | general statement, not region-specific
21. TP-Link pre-2022 | "Since Wi-Fi 7 is hardware-dependent, client devices manufactured before 2022 are unlikely to support it." | https://www.tp-link.com/ca/support/faq/3594 | (verified 2026-11-21 run) | CA page |
22. Windows | "Wi-Fi 7 is available starting with Windows 11, version 24H2."; "A router that supports Wi-Fi 7, Wi-Fi 6/6E, and WPA3."; "A wireless network adapter that supports Wi-Fi 7, Wi-Fi 6/6E, and WPA3."; netsh wlan show drivers -> "802.11be (for Wi-Fi 7)" | https://support.microsoft.com/windows/faster-and-more-secure-wi-fi-in-windows-26177a28-38ed-1a8e-7eca-66f24dc63f09 | updated 2026 | |
23. Apple | "These models also support Wi-Fi 7 in the 2.4 GHz, 5 GHz, and 6 GHz bands and Multi-Link Operation (MLO)." N1 models listed incl. iPhone 17, 17 Pro, 17 Pro Max, iPhone Air, iPhone 18 Pro/Pro Max, iPhone Duo; max width 160 MHz for be@6 GHz and be@5 GHz | https://support.apple.com/guide/deployment/dep268652e6c | Published November 03, 2026 | global |
24. ASUS RT-BE58U rating math | "BE3600 ultimate BE performance : 688+2882 Mbps"; "5GHz 2x2"; "20/40/80/160 MHz bandwidth" | https://www.asus.com/ca-en/networking-iot-servers/wifi-7/all-series/rt-be58u/techspec/ | undated (verified 2026-11-28 run) | CA page |
25. eero 7 | "dual-band 2.4 and 5 GHz"; "wireless speeds up to 1.8 Gbps"; "BE5000 Rating"; MLO support | https://eero.com/support/articles/eero-7 | (verified 2026-10-31 run) | US |
26. ASUS Edge Up | "A new router cannot increase the speed of the internet plan you buy from your provider." | https://edgeup.asus.com/2026/is-wifi-7-worth-it-your-top-questions-about-speed-lag-and-upgrading-answered/ | 2026, undated | | promotional source
27. 6 GHz shorter range | 6 GHz has "a shorter range than the 5 GHz band." | D-Link FAQ (verified 2026-11-03 run; URL in fact-checks/6ghz-wifi-not-showing.md) | | | cite via our 6 GHz guide

## Calculations
- 688 + 2,882 = 3,570 Mbps, marketed as BE3600 (rounded).
- Intel 5.8 / 2.4 = 2.42 -> "2.4X" consistent.
- 2x2 at 160 MHz (ASUS 5 GHz radio) 2,882 Mbps is roughly half of Intel's 2x2 at 320 MHz (~5,760): 5,760 / 2 = 2,880. Consistent.

## Quotes added by the fact-checker's re-fetches (2026-12-07)
- IEEE 802.11 page: "TGbe - Extremely High Throughput (EHT)" under Inactive Task Groups; "TGbn - Ultra High Reliability (UHR)" under current Task Groups.
- Intel footnote: 2x2 "device that supports 320 MHz channels, 4096 QAM, and Multi-Link Operation is 5.76 Gbps"; about 5.19 Gbps estimated over the air at 90% efficiency.
- NETGEAR hub: "The MLO feature must be supported both on the WiFi 7 router and on the hosted WiFi 7 device."
- CableLabs: operators "would see some of their existing devices unable to connect"; "Rather than ignoring information elements ... these devices misinterpret them."
- Apple deployment guide (Nov 3, 2026): 802.11be also listed on some recent iPads and 2026 Macs (fetch summary; article only says "some recent iPads and Macs").

## Independent fact-check (separate agent, 2026-12-07)
Verdict: PASS WITH FIXES. 5 re-fetches (IEEE, Intel, CableLabs, NETGEAR hub, Apple). All 40 internal links resolve. All calculations hold (688+2882=3570; 5.8/2.4=2.42; 5.76/2=2.88; 2^10/2^12; 12/10=+20%).
- VERIFIED (~30): dates, WFA features and quotes, Intel figures, TP-Link, Microsoft, Apple N1/160 MHz, ASUS/NETGEAR security defaults, CableLabs, FCC, eero 7, Switch 2, RT-BE58U math.
- QUALIFIED -> fixed (13): Intel assumptions + 5.19 Gbps added, footnote attribution; "usual configuration"; WFA quote direction reworded; "always mandatory" -> "also mandatory"; "ISP gateways" dropped; "line-of-sight" removed; QAM fall-back softened; Wi-Fi 6 puncturing comparison softened to "most"; plan-bottleneck claim limited to ~500 Mbps with 1 Gbps caveat; FAQ "typically"; 6 GHz range "our judgment"; D-Link row "verified via that guide's research"; seven missing front-matter sources added.
- NOT VERIFIED -> fixed (2): Apple subsection rewritten (heading "Apple devices"; N1 claim limited to iPhones; iPads/Macs only "some ... listed"); "most common reason" -> "a common reason".
Status: PASS
