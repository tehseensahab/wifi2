---
title: "Devices Won't Connect to a Wi-Fi 7 Router? How to Fix It"
date: 2026-12-11T05:00:00Z
description: "Devices won't connect to your Wi-Fi 7 router? It's often the security settings, not age. The fix order, ASUS/NETGEAR/eero settings, and what each costs."
authors: ["Tehseen Arbab"]
topics: ["wifi-6e-7", "how-to-fixes", "smart-home-iot"]
tags: ["wifi-7", "wpa3", "wpa2", "iot-network", "printer", "smart-home", "mlo", "troubleshooting", "rsn-override"]
summary: "When a printer, smart plug or older laptop won't join a new Wi-Fi 7 router, the cause is usually the router's newer security settings, not the device's Wi-Fi generation. Put the device on a WPA2 IoT or guest network first; only turn off the router's Wi-Fi 7 mode or MLO if that fails, because those switches cost your newest devices their Wi-Fi 7 features."
imageAlt: "Home office desk with a monitor, a mechanical keyboard, a gray Brother laser printer and a sticker-covered PC case against a white wall"
imageCredit: "Photo: Qi Li / [Unsplash](https://unsplash.com/photos/a-desk-with-a-computer-and-printer-on-it-5Tebpx2JEr4)"
takeaways:
  - "Wi-Fi 7 routers are backward compatible on 2.4 GHz and 5 GHz, but their default security settings can lock out older gadgets. NETGEAR's Wi-Fi 7 networks default to WPA2 + WPA3, and ASUS turns on Wi-Fi 7 mode and MLO by default."
  - "CableLabs said on August 18, 2026 that some legacy devices misinterpret the newer security information Wi-Fi 7 routers advertise, rather than ignoring it, and 'may fail to connect.'"
  - "The least costly fix is a separate WPA2 network for older devices: ASUS's IoT network or the Orbi IoT network (both WPA2 AES), or a guest network (NETGEAR's Nighthawk guest option is WPA-Personal + WPA2-Personal). Your main network keeps WPA3 and Wi-Fi 7."
  - "Turning off Wi-Fi 7 mode or MLO, or switching the main network to WPA2 only, also fixes many old devices, but Wi-Fi 7 needs WPA3: Wi-Fi 7 certification requires WPA3, and Cisco says clients that connect using WPA2 'cannot use MLO or Wi-Fi 7.'"
  - "If a device still fails on a WPA2-only network, the problem is more likely the device itself (firmware, driver or Wi-Fi hardware), not WPA3."
faq:
  - q: "Is Wi-Fi 7 backward compatible with older devices?"
    a: "Yes, on the radio side. Wi-Fi 7 routers also broadcast on 2.4 GHz and 5 GHz, so older phones, laptops and smart-home devices can connect at their own generation's speeds. The catch is security: Wi-Fi 7 certification requires WPA3, and some older devices mishandle the newer security information the router advertises. A separate WPA2 network for those devices usually solves it."
  - q: "Why did my printer stop connecting after I got a Wi-Fi 7 router?"
    a: "Most likely the new router's security mode. NETGEAR names printers first among devices that can't connect to its Wi-Fi 7 networks, which default to WPA2 + WPA3. Put the printer on the router's IoT or guest network set to WPA2-Personal (AES), then re-add it on your computer, since its IP address may have changed."
  - q: "Should I just turn off WPA3 on my Wi-Fi 7 router?"
    a: "Not on your main network if you can avoid it. Turning the main network down to WPA2 can let old devices back in, but it also costs your Wi-Fi 7 phones and laptops their Wi-Fi 7 features, and you lose WPA3's protections. Run WPA2 only on a separate IoT or guest network that holds the older devices."
  - q: "Do smart plugs and other 2.4 GHz devices work with Wi-Fi 7 routers?"
    a: "Yes. Wi-Fi 7 routers keep a 2.4 GHz band, and ASUS's IoT network, for example, runs on 2.4 GHz and 5 GHz with WPA2-Personal AES. If a 2.4 GHz-only device still fails during setup, the problem may be band steering or a combined network name rather than Wi-Fi 7; our 2.4 GHz smart-home guide covers that."
  - q: "My new phone or laptop shows Wi-Fi 6 on my Wi-Fi 7 router. Is it the same problem?"
    a: "It's related. Wi-Fi 7 needs WPA3, so a device on a WPA2 network, or one that doesn't support the newer WPA3 compatibility mode, connects in Wi-Fi 6 mode. Check that the device is on the WPA3 or WPA2/WPA3 main network rather than the IoT network, and update its software or drivers."
sources:
  - title: "Wi-Fi 7 and WPA3 Security Compatibility: A Call to Action for Device Manufacturers"
    publisher: "CableLabs"
    url: "https://www.cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers"
    date: "2026-08-18"
  - title: "How to resolve issues connecting devices to your NETGEAR WiFi 7 network (000066695)"
    publisher: "NETGEAR"
    url: "https://kb.netgear.com/000066695/How-to-resolve-issues-connecting-devices-to-your-NETGEAR-WiFi-7-network"
    date: "2025-07-07"
  - title: "IoT devices can't connect to WiFi 7 (BE) router's WiFi signal? (FAQ 1054763)"
    publisher: "ASUS"
    url: "https://www.asus.com/us/support/FAQ/1054763"
    date: "2025-06-03"
  - title: "How to ensure WiFi 7 router compatibility with existing ASUS router and connected devices? (FAQ 1053365)"
    publisher: "ASUS"
    url: "https://www.asus.com/us/support/FAQ/1053365"
    date: "2025-05-13"
  - title: "What is encryption in the eero app?"
    publisher: "eero"
    url: "https://eero.com/support/articles/what-is-wpa3"
  - title: "TP-Link Wi-Fi 7 Router and Deco: Frequently Asked Questions (FAQ 3594)"
    publisher: "TP-Link"
    url: "https://www.omadanetworks.com/us/support/faq/3594/"
  - title: "Recommended settings for Wi-Fi routers and access points"
    publisher: "Apple"
    url: "https://support.apple.com/102766"
    date: "2026-07-14"
  - title: "Migrate to Wi-Fi 7 and 6 GHz"
    publisher: "Cisco"
    url: "https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.pdf"
  - title: "Unlocking Wi-Fi 7: The Real-World State of Client Security"
    publisher: "Arista Networks"
    url: "https://www.arista.com/assets/data/pdf/Whitepapers/Unlocking-Wi-Fi-7-The-Real-World-State-of-Client-Security.pdf"
    date: "2026-06-10"
  - title: "WPA3-Personal Compatibility Mode Overview"
    publisher: "mrn-cciew (Rasika Nayanajith)"
    url: "https://mrncciew.com/2025/09/24/wpa3-personal-compatibility-mode-overview/"
    date: "2025-09-24"
  - title: "Faster and more secure Wi-Fi in Windows"
    publisher: "Microsoft"
    url: "https://support.microsoft.com/windows/faster-and-more-secure-wi-fi-in-windows-26177a28-38ed-1a8e-7eca-66f24dc63f09"
  - title: "Intel Wireless Wi-Fi Drivers 24.70.0 release notes (September 2026)"
    publisher: "Intel"
    url: "https://downloadmirror.intel.com/926939/ReleaseNotes_WiFi_24.70.0.pdf"
---

**If a printer, smart plug, thermostat or older laptop won't connect after you install a Wi-Fi 7 router, the cause is usually the router's newer security settings, not the device's age or its Wi-Fi generation.** Wi-Fi 7 routers still broadcast on 2.4 GHz and 5 GHz for older devices, but they advertise WPA3 and Wi-Fi 7 security information that some older devices can't handle. The fix that costs least is to give those devices their own network on WPA2-Personal (AES), usually called an IoT or guest network, and leave your main network on WPA3. Turning off the router's Wi-Fi 7 mode or Multi-Link Operation (MLO) works too, but it costs your newest phones and laptops their Wi-Fi 7 features.

This guide goes deeper than the short checklist in our [Wi-Fi 7 explainer](/guides/wifi-7-explained/): what's actually going wrong, the order to try fixes, the exact settings on ASUS, NETGEAR, eero and TP-Link routers, and how to tell a security problem from a device that's simply too old.

## First, match your symptom

| What you see | Most likely cause | Try first |
|---|---|---|
| Older device doesn't list the network at all, but other devices see it | The device only has 2.4 GHz, or it's looking for a 5 GHz or 6 GHz name it can't use | Check its bands; see our [2.4 GHz smart-home guide](/guides/smart-home-device-wont-connect-2-4-ghz/) |
| Device sees the network, then says "can't connect," "incorrect password" or times out with the right password | Security mismatch (WPA3, WPA2/WPA3 mixed, or GCMP-256 encryption) | Move it to a WPA2 (AES) IoT or guest network |
| Device connects but gets no IP address, or drops every few minutes | Security mismatch; eero lists missing IP addresses and intermittent disconnects as symptoms of legacy devices on WPA3 or mixed encryption, and warns those modes can affect roaming | WPA2-only network for that device; then update its firmware |
| Worked on day one, then failed after a router firmware update or a reset | A reset (which ASUS recommends after firmware updates) restores defaults such as Wi-Fi 7 mode and MLO | Recheck the IoT network and security settings |
| Device was fine on the old router with the *same* network name and password | Saved profile no longer matches the new security type | Forget the network on the device and rejoin |
| A Wi-Fi 7 phone or laptop connects but shows Wi-Fi 6 | The device is on a WPA2 network, or doesn't support the newer WPA3 compatibility mode | See "The opposite problem" below |
| Only the 6 GHz network is missing | The device lacks 6 GHz, or 6 GHz requires WPA3 | See [6 GHz Wi-Fi not showing up](/guides/6ghz-wifi-not-showing/) |

## Why a Wi-Fi 7 router locks out some older devices

On the radio side, Wi-Fi 7 is backward compatible. TP-Link's Wi-Fi 7 FAQ says its Wi-Fi 7 routers and Deco units also broadcast 2.4 GHz and 5 GHz, so older devices use those bands, and only 6 GHz requires a 6 GHz-capable device. ASUS says the same: "Your existing phones and laptops can still connect to the traditional 2.4GHz or 5GHz bands." So when an old device fails, the radio is rarely the reason. Three things usually are.

### 1. The router advertises security information older devices misread

Every router repeatedly broadcasts a short announcement called a **beacon**, listing the network's name, speeds and security options. Wi-Fi 7 routers put more in it. Part of that is a newer way of describing security called **RSN Override** (RSN is the "robust security network" information that tells devices which encryption the network accepts). It's the basis of what the Wi-Fi Alliance calls **WPA3-Personal Compatibility Mode**: the router keeps a basic description that older devices understand and places the WPA3 and Wi-Fi 7 security details in separate, newer elements. Network engineer Rasika Nayanajith's overview of the feature says it was added in version 3.4 of the Wi-Fi Alliance's WPA3 specification, and explains the motivation: some older WPA2 devices aren't built to parse the extra entries that a mixed WPA2/WPA3 network otherwise has to list, and refuse to associate.

The trouble is that some older devices also stumble on the new elements. CableLabs, the cable industry's research lab, described the problem in an August 18, 2026 post aimed at device makers: "Rather than ignoring information elements and features they don't recognize, these devices misinterpret them." Those devices "may fail to connect to the access point." CableLabs also asked manufacturers to make sure devices "correctly process larger management frames, including longer beacons and probe responses," which suggests longer Wi-Fi 7 announcements can cause trouble too.

**What this means for you:** a device with this bug isn't broken and doesn't lack Wi-Fi capability. It's confused by what the router says about itself. A network that advertises only WPA2 removes the WPA3 and Wi-Fi 7 security details it's most likely to misread.

### 2. Wi-Fi 7 routers ship with stricter defaults

Router makers have to balance Wi-Fi 7 features against compatibility, and their defaults differ:

- **NETGEAR** says its Orbi and Nighthawk Wi-Fi 7 networks use "WPA2-PSK + WPA3-Personal" by default, which it calls "the best blend of compatibility and security available." Yet the same article says printers, smart (IoT) devices and older devices "are not compatible with this level of encryption," meaning that WPA2 + WPA3 default itself.
- **ASUS** turns on both its **Wi-Fi 7 mode** and **MLO** (Multi-Link Operation, which lets a Wi-Fi 7 device use more than one band at once; see our [MLO guide](/guides/wifi-7-mlo/)) by default. Its compatibility FAQ warns that "some legacy devices might not compatible with WiFi 7 nor GCMP-256 encryption." **GCMP-256** is a stronger encryption cipher that Wi-Fi 7 uses; many older devices only support the AES (CCMP) cipher that WPA2 uses.
- **eero** sets 2.4 GHz and 5 GHz to Standard (WPA2) by default and 6 GHz to Enhanced (WPA3), which can't be changed because WPA3 is required on 6 GHz. eero's article doesn't say which eero models it covers.

### 3. Wi-Fi 7 itself needs WPA3, so "just use WPA2" has a cost

This is why the router can't simply fall back to WPA2 for everyone. Cisco's Wi-Fi 7 migration guide spells out the security a Wi-Fi 7 link needs: for home-style password networks, WPA3 with a newer key method (SAE-EXT-KEY) and GCMP-256, plus Protected Management Frames (PMF) and Beacon Protection, which it says are required "regardless of the selected security type." On a network that also accepts WPA2, Cisco says "clients that connect using WPA2 cannot use MLO or Wi-Fi 7." CableLabs states the underlying rule: "Wi-Fi CERTIFIED 7™ devices are required to use WPA3 security." Arista Networks' June 2026 white paper puts it the same way from the device side: clients that don't support the new security features "can still associate with a Wi-Fi 7 AP" but "will have to fall back to using older Wi-Fi protocols e.g., 802.11ax" (Wi-Fi 6). Both documents describe business Wi-Fi, but the security rules come from Wi-Fi 7 itself, so the same trade-off applies to home routers.

That's the whole dilemma in one sentence: **the settings that let old gadgets back in are the same ones that switch Wi-Fi 7 off for new ones.** The answer, for most homes, is two networks.

## The fix order (least costly first)

Work down this list and stop when the device connects. Each step says what it costs.

1. **Restart the device and the router, then forget and rejoin the network.** ASUS lists a restart of both the IoT device and the router as its first step. If you kept your old network name and password on the new router, the device's saved profile may expect the old security type, so forget it and enter the password again. *Cost: nothing.*
2. **Check the basics.** Confirm the password (ASUS shows it under Network in the web interface or app) and that the device is in range of the router. A 2.4 GHz-only device must see a 2.4 GHz network; if it can't, the [smart-home 2.4 GHz guide](/guides/smart-home-device-wont-connect-2-4-ghz/) covers band steering and setup apps. *Cost: nothing.*
3. **Move the device to a WPA2 IoT or guest network.** ASUS and NETGEAR both point to this fix; eero's equivalent is setting the bands to Standard (WPA2), step 5 below. The older device gets the simple WPA2 network it understands, and your main network keeps WPA3 and Wi-Fi 7 for everything else. Router-specific steps are below. *Cost: one more network name to manage; some guest networks block devices from seeing each other, which matters for printers and casting (see the note after this list).*
4. **Update the device's firmware or driver.** ASUS's first suggestion for Wi-Fi 7-capable devices is to update the network card driver. For printers and smart-home gear, check the maker's app or support page for a firmware update; CableLabs' post is addressed to device makers since devices need to handle the new elements correctly. *Cost: time; old devices may have no update.*
5. **Change the main network's encryption.** On ASUS, change the main network's WPA encryption to AES; on NETGEAR Nighthawk routers without an IoT network, NETGEAR's documented option is to turn off Smart Connect and set the 2.4 GHz and 5 GHz networks to WPA-Personal + WPA2-Personal; on eero, set 2.4 GHz and 5 GHz to Standard (WPA2). *Cost: Wi-Fi 7 devices that connect over WPA2 lose WPA3 and, per Cisco's rules above, can't use Wi-Fi 7 or MLO. Only do this if step 3 isn't possible.*
6. **Turn off Wi-Fi 7 mode and MLO.** ASUS documents both switches for devices that cannot be upgraded to Wi-Fi 7. *Cost: no Wi-Fi 7 features for any device on that network. Our [Wi-Fi 7 mode guide](/guides/wifi-7-mode-on-or-off/) explains what you give up.*
7. **If it still fails on a WPA2-only network, suspect the device.** At that point the router is offering the oldest secure setup most routers support. The device may have a fault, or Wi-Fi so old it only supports deprecated security. Replacing it may be cheaper than weakening your whole network.

**A note on guest networks and printers.** Guest networks are often isolated from your main network, which is the point for visitors but a problem for a printer that your laptop on the main network needs to reach. A dedicated IoT network, where your router has one, is the better home for a printer. If you must use a guest network, check whether it lets guest devices reach your main network. NETGEAR's own Nighthawk guest-network steps turn that access off (the "Allow guests to see each other and access my local network" box is left unchecked), which keeps a printer out of reach of your laptop. Our guide to [guest Wi-Fi for smart-home devices](/guides/guest-wifi-network-smart-home-devices/) covers the trade-offs.

## Router-by-router settings

These are the paths the makers document. Menus change with firmware, so if a label differs, look for the same words nearby.

### ASUS (BE-series Wi-Fi 7 routers)

ASUS has the most complete set of options, covered in FAQs 1054763 (updated June 3, 2025) and 1053365 (updated May 13, 2025):

- **IoT network (recommended):** ASUS describes it as "2.4GHz +5GHz with WPA2-personal AES encryption" and says "We recommend using the IoT network to ensure compatibility." Its name is your network name with IoT added, for example ASUS-test_IOT. You can see its password in the web interface under **Network > [IoT WiFi name]** or in the ASUS Router app under **Setting > Network > [IoT WiFi name]**.
- **Main network encryption:** **Network >** your main network's Wi-Fi profile > **WPA encryption**, set to AES, then Apply.
- **Wi-Fi 7 mode:** **Network >** your main network's Wi-Fi profile > **WiFi 7 mode** (on by default).
- **MLO:** **Wireless > MLO > Enable MLO** (on by default).
- **Older ASUS mesh nodes:** you can add older AiMesh routers to a Wi-Fi 7 ASUS router, but "If MLO is enabled on AiMesh Primary router, the node without MLO will not broadcast 6GHz WiFi."

ASUS also suggests checking whether an older device supports WPA3 at all, with its maker or the Wi-Fi Alliance's product finder. It recommends a factory reset after updating the router's firmware, so recheck these settings after any update.

### NETGEAR (Orbi and Nighthawk Wi-Fi 7)

NETGEAR's article 000066695 (updated July 7, 2025) applies to its Wi-Fi 7 Orbi (RBE-series) and Nighthawk (RS-series) models.

- **Orbi:** log in at orbilogin.com, go to **BASIC > Wireless**, enable the **IoT network**, choose its bands, name and password, and pick an encryption type. NETGEAR recommends **WPA2-PSK [AES]**. Click Apply.
- **Nighthawk:** NETGEAR says there's no dedicated IoT network on these routers yet. Its two options: at routerlogin.com, **BASIC > Wireless**, turn off Smart Connect and set the 2.4 GHz and 5 GHz networks to **WPA-Personal + WPA2-Personal**; or set up a **guest network** with WPA-Personal + WPA2-Personal for the problem devices. The guest-network route keeps your main network untouched, so start there.

NETGEAR's article doesn't describe turning off Wi-Fi 7 or MLO as a fix.

### eero

eero's encryption setting is in the app: **Settings > Network settings > Encryption**, chosen per band, with three options: **Standard (WPA2)**, **Hybrid (WPA2 + WPA3)**, which eero says "Allows both WPA3-capable and WPA2-only devices to connect," and **Enhanced (WPA3)**, which devices without WPA3 can't join. eero's advice for legacy devices that fail on Hybrid or Enhanced, with symptoms such as "not getting an IP address or disconnecting intermittently," is to set 2.4 GHz and 5 GHz back to Standard, update the device, or contact its maker. It also warns that Hybrid or Enhanced may affect roaming between eero units. To see which security a device actually uses, tap it in the app, then **Device information** and look under **Security**.

eero's article doesn't list models, and we didn't find an eero help page on an IoT network or an MLO switch, so check the app on your system.

### TP-Link (Archer BE and Deco BE)

TP-Link's Wi-Fi 7 FAQ says older phones and laptops "can work with" its Wi-Fi 7 routers and Deco units over 2.4 GHz and 5 GHz, and that devices made before 2022 are unlikely to support Wi-Fi 7 themselves. It also says older Deco units can join a Wi-Fi 7 Deco network, but MLO works only on Wi-Fi 7 Deco units with compatible firmware. The FAQ doesn't cover WPA3 or an IoT network, and we didn't find a TP-Link US support page on the legacy-device problem. Use the same approach: a guest or IoT network on WPA2-Personal for the older devices, the main network on WPA2/WPA3 or WPA3.

### Any router: Apple's baseline

Apple's router settings page (published July 14, 2026) gives a sensible default for mixed homes: "Set to WPA3 Personal for better security, or set to WPA2/WPA3 Transitional for compatibility with older devices." It also recommends one network name for all bands. That's for your main network. Older devices that fail even on WPA2/WPA3 Transitional are the ones to move to the separate WPA2 network.

## Worked example: one house, four devices

A family replaces a five-year-old router with a NETGEAR Orbi 770 (an RBE770-series system, covered by NETGEAR's article). They keep the old network name and password. Afterward:

- **A 2016 inkjet printer** sees the network but says the password is wrong.
- **Six 2.4 GHz smart plugs** won't finish setup in their app.
- **A 2019 Windows laptop with an Intel Wi-Fi 6 AX200 card** connects, then drops.
- **An iPhone 16** connects fine.

**Reasoning, device by device.** The printer has the right password, so the "wrong password" message points to a security mismatch: the Orbi's default WPA2 + WPA3 network, plus Wi-Fi 7 security elements in its beacons, which the printer may misread as CableLabs describes. It goes on the **Orbi IoT network with WPA2-PSK [AES]**, then gets re-added on the family's computers, because its IP address may change on the new network.

The smart plugs are 2.4 GHz-only. The IoT network can include 2.4 GHz, so they join it too, which also keeps them off the main network.

The laptop is the interesting case. It's new enough to support WPA3 in principle, so the first step is a driver update rather than a network change. But Intel's September 2026 driver package (24.70.0) lists the AX201, AX210 and AX211 and not the AX200; Intel says the AX200 was removed in release 24.30.1. So the family checks the laptop maker's support page for the newest driver it offers. If the drops continue, the laptop joins the IoT network as well. It loses nothing: it's a Wi-Fi 6 device, so it was never going to use Wi-Fi 7.

The iPhone 16, a Wi-Fi 7 phone in Apple's deployment guide (see our [Wi-Fi 6 vs. Wi-Fi 7 guide](/guides/wifi-6-vs-wifi-7/)), stays on the main network, where it can connect over WPA3 and use Wi-Fi 7.

**What the family did not do:** switch the whole network to WPA2 or turn off Wi-Fi 7. Either would have fixed the printer, and both would have cost the phone its Wi-Fi 7 link.

## The opposite problem: a Wi-Fi 7 device shows up as Wi-Fi 6

Sometimes everything connects, but a new Wi-Fi 7 phone or laptop reports Wi-Fi 6. Given the rules above, the usual reasons are:

- **It's on a WPA2 network.** If you put it on the IoT or guest network, or turned the main network to WPA2, it connects as Wi-Fi 6. Cisco: clients that connect using WPA2 "cannot use MLO or Wi-Fi 7."
- **It doesn't support the newer compatibility mode yet.** CableLabs says that on a network using WPA3 compatibility mode, clients without RSN Override support "can still connect to the network but can only operate in" Wi-Fi 6 mode and use WPA2-Personal. CableLabs says device makers "should prioritize support for WPA3-Personal Compatibility Mode (PCM) and RSNO elements." A software or driver update is the fix, when the maker ships one.
- **Router setting or Windows version.** If the router's Wi-Fi 7 mode or MLO switch was turned off during troubleshooting, no device gets Wi-Fi 7. On Windows, Microsoft says "Wi-Fi 7 is available starting with Windows 11, version 24H2," with an adapter and a router that support Wi-Fi 7 and WPA3; see [Wi-Fi 7 not working on Windows 11](/guides/wifi-7-not-working-windows-11/).

## Three myths, corrected

**"Wi-Fi 7 routers aren't compatible with older devices."** They are, at the radio level. TP-Link and ASUS both say older phones and laptops connect over 2.4 GHz and 5 GHz. The failures come from security settings and from how some devices read the router's announcements, which is why a separate WPA2 network fixes most of them.

**"Turn off WPA3 and you're done."** It may fix the old device, but it takes Wi-Fi 7 away from new ones and drops WPA3's protection for everything on that network. Our [WPA2 vs. WPA3 guide](/guides/wpa2-vs-wpa3/) explains what WPA3 adds. Isolate WPA2 on its own network instead.

**"If it won't connect, the router is faulty."** If many devices connect and a few older ones don't, the router is probably working as designed. CableLabs addressed its post to device makers, not consumers. A [router reset](/guides/reset-router/) is worth trying only if *nothing* connects.

## When this advice doesn't apply

- **Nothing connects, including new phones.** That's not a legacy-device problem. Check the router's internet light and the modem first, or see our guide to [Wi-Fi that keeps disconnecting](/guides/wifi-keeps-disconnecting/).
- **A game console.** Nintendo's Switch has its own error wording for this; see ["This network's settings are not supported" on Switch](/guides/switch-network-settings-not-supported/).
- **ISP gateways.** Many ISP Wi-Fi 7 gateways have fewer settings than retail routers. If yours has no IoT or guest network and no security choice, you can put your own router behind it for older devices, or ask the ISP.
- **Business-grade or prosumer access points** (Cisco, Meraki, Aruba, UniFi and others) have more granular security options than the consumer menus above; follow the maker's Wi-Fi 7 deployment guidance instead.
- **Devices that only support WEP or original WPA.** NETGEAR's Nighthawk option still includes WPA-Personal, but a device that old is a security risk on any network. Replacement is the safer fix.

## Sources and verification

| Important claim | Source | Status |
|---|---|---|
| Some legacy devices misinterpret newer security elements and may fail to connect; devices should handle longer beacons; clients without RSNO support run in Wi-Fi 6 mode on WPA2 | [CableLabs, August 18, 2026](https://www.cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers) | Verified |
| RSN Override added in WPA3 spec v3.4; some WPA2 clients can't parse extra RSN entries and refuse to associate | [mrn-cciew, September 24, 2025](https://mrncciew.com/2025/09/24/wpa3-personal-compatibility-mode-overview/) | Qualified (independent engineer's blog) |
| NETGEAR Wi-Fi 7 default WPA2-PSK + WPA3-Personal, which some printers, IoT and older devices can't use; Orbi IoT network (WPA2-PSK [AES]); Nighthawk Smart Connect/guest options | [NETGEAR KB 000066695](https://kb.netgear.com/000066695/How-to-resolve-issues-connecting-devices-to-your-NETGEAR-WiFi-7-network) | Verified |
| ASUS restart, password, driver, Wi-Fi 7 mode and MLO steps; both on by default; IoT network naming | [ASUS FAQ 1054763](https://www.asus.com/us/support/FAQ/1054763) | Verified |
| ASUS GCMP-256 legacy warning; IoT network on WPA2-Personal AES; AES encryption option; AiMesh 6 GHz note | [ASUS FAQ 1053365](https://www.asus.com/us/support/FAQ/1053365) | Verified |
| eero Standard/Hybrid/Enhanced options, defaults, legacy-device symptoms and advice | [eero support](https://eero.com/support/articles/what-is-wpa3) | Verified (models not listed) |
| Older devices use 2.4/5 GHz on TP-Link Wi-Fi 7; pre-2022 devices unlikely Wi-Fi 7; MLO only on Wi-Fi 7 Deco | [TP-Link FAQ 3594](https://www.omadanetworks.com/us/support/faq/3594/) | Verified |
| WPA3 Personal or WPA2/WPA3 Transitional; one name for all bands | [Apple, July 14, 2026](https://support.apple.com/102766) | Verified |
| Wi-Fi 7 personal networks need SAE-EXT-KEY and GCMP-256; PMF required; WPA2 clients can't use MLO or Wi-Fi 7 | [Cisco Wi-Fi 7 migration guide](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.pdf) | Qualified (enterprise guide, undated) |
| Clients without the new security features fall back to 802.11ax | [Arista, June 10, 2026](https://www.arista.com/assets/data/pdf/Whitepapers/Unlocking-Wi-Fi-7-The-Real-World-State-of-Client-Security.pdf) | Qualified (enterprise white paper) |
| Wi-Fi 7 on Windows from Windows 11 24H2; adapter and router must support Wi-Fi 7 and WPA3 | [Microsoft Support](https://support.microsoft.com/windows/faster-and-more-secure-wi-fi-in-windows-26177a28-38ed-1a8e-7eca-66f24dc63f09) | Verified |
| Intel driver 24.70.0 adapter list; AX200 removed in 24.30.1 | [Intel release notes, September 2026](https://downloadmirror.intel.com/926939/ReleaseNotes_WiFi_24.70.0.pdf) | Verified |
