# Fact-check record: guides/netgear-rs100-vs-asus-rt-be58u (2026-11-29)

Internal record. Not published. Nothing physically tested. All fetched 2026-11-29. Quotes capped at 125 chars by the fetch tool.

## Research log (claim | verbatim quote | source | geography)
NETGEAR RS100, https://www.netgear.com/home/wifi/routers/rs100/ (US):
- "Nighthawk WiFi 7 Router RS100, 3.6 Gbps" ; "BE3600 WiFi 7 Performance" ; "WiFi Bands | 2.4 GHz (2x2)<br>5 GHz (2x2)" ; per-band rates/channel widths absent
- "Covers up to 2,000 sq. ft." ; "Supports up to 50 connected devices"
- "Ports | (1) 2.5 Gbps internet port" ; "(4) 10/100/1000 Mbps Gigabit Ethernet LAN ports" ; USB absent
- "Powerful quad-core 2.0 GHz processor" ; "(2) high-performance internal antennas and high-power amplifiers"
- "Supports VPN to remotely access your home network more securely" ; "Built-in security with WPA3, Guest WiFi, VPN"
- "An optional NETGEAR Armor™ subscription, powered by Bitdefender®, adds enhanced security and privacy across your network, connected devices, and personal data" ; "Trial included."
- MLO / Multi-Link: absent
- "1 Maximum wireless signal rate derived from IEEE 802.11be specifications." ; actual throughput and coverage "will vary and be lowered by network, your country’s regulation, and environmental conditions"
- Price: "$129.99current price $129.99 $149.99original price $149.99"; no stock text; "Add To Cart"; banner "BLACK FRIDAY + CYBER MONDAY: Save up to $400 on Orbi and Nighthawk."
NETGEAR KB 000070808 (RS100 1.2.7.4): "June 04, 2026" ; applies to "RS100" ; "Addes patch for WiFi stability." ; "Fixes various security issues." ; "This firmware addresses security vulnerabilities." ; no MLO mention.
ASUS RT-BE58U, https://www.asus.com/ca-en/networking-iot-servers/wifi-7/all-series/rt-be58u/techspec/ (Canada):
- "BE3600 ultimate BE performance : 688+2882 Mbps" ; "WiFi 7 (802.11be) (5GHz): up to 2882 Mbps" ; "WiFi 7 (802.11be) (2.4GHz): up to 688 Mbps" ; "5GHz 2x2" ; "2.4GHz 2x2" ; "5 GHz", "2.4 GHz" ; "20/40/80/160 MHz bandwidth"
- "2.0 GHz quad-core processor" ; "256 MB Flash" ; "1 GB RAM" ; "1x 2.5G for WAN/LAN," "1x 1G for WAN/LAN," "3 x 1G LAN," "USB 3.2 Gen 1 x 1" ; "External antenna x 4" ; "461g" ; "238 x 147 x 193 mm"
- "AiMesh, • Primary AiMesh Router, • AiMesh Node" ; "AiProtection, • Router Security Assessment, • Malicious Site Blocking, • Two-Way IPS, • Infected Device Prevention and Blocking"
- "Instant Guard, VPN Client L2TP, VPN Client Open VPN, VPN Client PPTP, VPN Client WireGuard," "VPN Server IPSec, VPN Server Open VPN, VPN Server PPTP, VPN Server WireGuard, VPN Fusion" ; no MLO on spec page
ASUS RT-BE58U product page, https://www.asus.com/me-en/networking-iot-servers/wifi-7/all-series/rt-be58u (Middle East English; same text as global page logged 2026-11-28):
- "Multi-Link Operation (MLO) enables buffering-free connection by intelligently combining" "switching between the 2.4 GHz and 5 GHz bands." ; "*Supported MLO modes and bands may vary by device. Please refer to device specifications for details."
- "Coverage up to 2,000 sq. ft." ; WireGuard "(via Ethernet)" "Up to 300Mbps" ; OpenVPN "(via Ethernet)" "Up to 150Mbps"
- "for you and your kids, all without subscriptions." ; "commercial-grade cloud protection powered by Trend Micro™"
- "Actual data throughput and WiFi coverage will vary from network conditions and environmental factors"
- USB tethering: "Convenient USB 4G LTE and 5G mobile tethering" (global page, logged 2026-11-28; not re-quoted today)
- Page meta conflicts noted (meta says 7200 Mbps and 2.6GHz CPU; body says 3600 Mbps and 2.0 GHz): body/spec values used.
ASUS firmware page https://asus.com/supportonly/rt-be58u/helpdesk_bios:
- "ASUS RT-BE58U V2 Firmware version 3.0.0.6.102_39536" "2026/10/21" "This version of firmware is only applicable to RT-BE58U of HW Ver: 2.0." 
- "ASUS RT-BE58U Firmware Version 3.0.0.6.102_40338" "2026/10/12" (HW Ver A1) "Security Fixes"
B&H RT-BE58U (US): "In Stock" ; no product price visible ; "Up to 3570 Mb/s Throughput" ; "1x RJ45 2.5 GbE WAN" "4x RJ45 Gigabit Ethernet LAN" ; "CPU: Quad-Core: Up to 2 GHz" ; "RAM: 1 GB" ; "1x USB-A 3.0 / 3.1/3.2 Gen 1"
Failed / no price: B&H RS100 (client_error); Newegg and Micro Center RT-BE58U (no visible price).
Arithmetic: 688 + 2,882 = 3,570.

## Independent fact-check (separate subagent, 2026-11-29)
Re-fetched: NETGEAR RS100 US ("current price $129.99", "$149.99original price $149.99", no stock text, no MLO/USB); ASUS me-en RT-BE58U ("Convenient USB 4G LTE and 5G mobile tethering allows you to stay connected anytime ― on the go … or even during internet outages"; MLO sentence + footnote; "all without subscriptions") -> USB tethering line now dated 2026-11-29.
- VERIFIED: price, shared specs, MLO stated vs not mentioned, ports, USB, antennas, RAM/flash, AiMesh, AiProtection list, Trend Micro, VPN list and speeds, both firmware entries, B&H listing, arithmetic (688+2,882=3,570; 5 ports each).
- QUALIFIED -> fixed: "free security tools"/"security ... without a subscription" -> family protection and parental controls ASUS says need no subscription; "simpler" removed; four-gigabit-LAN differentiator removed; VPN wording -> wider listed protocol choice; "multi-gig LAN ports" -> more than one multi-gig port; ASUS product page labeled Middle East English; per-band rates "not on its RS100 page"; "what you'll pay over time"/"annual fee" removed; firmware "current" -> "updates in 2026"; HW-version label wording; 320 MHz sentence tied to 6 GHz with internal link; "apartment" removed; "paid" removed.
- NOT VERIFIED -> fixed: RS300 named as step up (not in log) removed. RT-BE86U guide's two Canadian part numbers confirmed by reading that published guide.
- Cover: no free unused router photo left on Unsplash; white cable coil used, alt text says what it is.
- Result: publish.
