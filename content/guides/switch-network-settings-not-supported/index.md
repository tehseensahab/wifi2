---
title: "This Network's Settings Are Not Supported on Switch: Fix"
date: 2026-12-01T04:30:00Z
description: "Switch says this network's settings are not supported? Your router uses a security type the console can't use, such as WPA3 only on older models. How to fix it."
authors: ["Tehseen Arbab"]
topics: ["gaming-streaming", "how-to-fixes"]
tags: ["nintendo-switch", "nintendo-switch-2", "wpa3", "wpa2", "wifi-security", "router-settings", "wifi-7"]
summary: "Nintendo says this error appears when your network uses a wireless security type the console doesn't support. The original Switch, Switch OLED and Switch Lite don't list WPA3, so a router set to WPA3 only is a likely cause; Switch 2 adds WPA3 but drops WEP. Change the router to WPA2/WPA3 mixed mode, or give the console a WPA2 network if mixed mode still fails."
imageAlt: "Close-up of an original Nintendo Switch with a red Joy-Con controller, its screen dark, resting on a wooden surface"
imageCredit: "Photo: Compagnons / [Unsplash](https://unsplash.com/photos/selective-focus-photography-of-red-nintendo-switch-1VCvpEvcsxc)"
takeaways:
  - "Nintendo says the error means the network uses a wireless security type the console doesn't support. Nintendo ties it to the security type, not the password or signal."
  - "Original Switch, Switch OLED and Switch Lite: Nintendo lists WEP, WPA-PSK (AES) and WPA2-PSK (AES). No WPA3."
  - "Switch 2: Nintendo lists WPA-PSK (AES), WPA2-PSK (AES) and WPA3-SAE (AES), and says WEP isn't supported."
  - "TP-Link says a WPA3-only network rejects devices that only speak WPA2. The first fix to try is WPA2/WPA3 mixed mode; if the console still fails, use WPA2-only for the console's network, ideally a separate one."
  - "Wi-Fi 7 routers can trigger it: Wi-Fi CERTIFIED 7 devices are required to use WPA3, and CableLabs says some older devices may fail to connect after a Wi-Fi 7 upgrade."
faq:
  - q: "Does the Nintendo Switch support WPA3?"
    a: "Not the original models. Nintendo's compatibility table lists WEP, WPA-PSK (AES) and WPA2-PSK (AES) for Nintendo Switch, Switch OLED and Switch Lite. Switch 2 is the first to list WPA3-SAE (AES)."
  - q: "Why did my Switch stop connecting after I got a new router?"
    a: "A likely reason, in our reading, is that the new router's network uses WPA3 only, which the original Switch family doesn't list. TP-Link says WPA3-only networks reject WPA2-only devices, and ASUS notes some older devices can't use WPA3. Set the router to WPA2/WPA3 mixed mode, or put the Switch on a WPA2 network."
  - q: "Why does my Switch 2 show this error when my old Switch connected fine?"
    a: "Check whether the network uses WEP. Nintendo's table lists WEP as not supported on Switch 2, while the original Switch supports it. WEP is far weaker than WPA2 or WPA3, so the better fix is to move the router to WPA2 or WPA3 rather than keep WEP."
  - q: "Is it safe to switch my router to WPA2?"
    a: "WPA2 with AES and a long password is still a reasonable fallback, and router makers suggest it when a device can't join a WPA3 or mixed network. To keep WPA3 for everything else, put the console on a separate WPA2 network, such as a guest network, instead of downgrading your main one."
  - q: "Will connecting to 6 GHz Wi-Fi fix it?"
    a: "No. Nintendo lists only 2.4 GHz and 5 GHz for every Switch model, including Switch 2, so a 6 GHz network isn't an option for the console."
sources:
  - title: "Error Message: \"This Network's Settings Are Not Supported. Please Choose a Different Network.\""
    publisher: "Nintendo Support (Americas)"
    url: "https://en-americas-support.nintendo.com/app/answers/detail/a_id/27644/~/error-message%3A-this-networks-settings-are-not-supported.-please-choose-a"
  - title: "Compatible Wireless Modes and Wireless Security Types"
    publisher: "Nintendo Support (Americas)"
    url: "https://en-americas-support.nintendo.com/app/answers/detail/a_id/498/~/compatible-wireless-modes-and-wireless-security-types"
  - title: "WPA2 vs. WPA3: A Breakdown of Wi-Fi Security Protocols"
    publisher: "TP-Link"
    url: "https://www.tp-link.com/us/blog/2556/"
    date: "2026-07-08"
  - title: "WPA3 Wireless Authentication Method and Compatibility Issue - Introduction"
    publisher: "ASUS"
    url: "https://www.asus.com/us/support/FAQ/1042500"
    date: "2025-03-31"
  - title: "FAQ 5068: Choosing the encryption method for IoT devices on an ISP-customized Wi-Fi 7 router (title translated from French)"
    publisher: "TP-Link"
    url: "https://www.tp-link.com/fr/support/faq/5068/"
    date: "2026-04-17"
  - title: "Older macOS computers cannot connect to WPA2/WPA3 Mixed mode WiFi"
    publisher: "Linksys"
    url: "https://support.linksys.com/kb/article/442-en/"
  - title: "Wi-Fi 7 and WPA3 Security Compatibility: A Call to Action for Device Manufacturers"
    publisher: "CableLabs"
    url: "https://www.cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers"
    date: "2026-08-18"
---

**"This network's settings are not supported. Please choose a different network" means your Wi-Fi uses a security type the console can't use, according to Nintendo.** On an original Switch, Switch OLED or Switch Lite, a likely cause is a router set to WPA3 only, because Nintendo doesn't list WPA3 for those consoles. On a Switch 2, look for the opposite: an old network still on WEP. The fix is in the router's wireless security setting, not on the console: try WPA2/WPA3 mixed mode first, and if the console still won't join, give it a WPA2 network.

This guide is based on Nintendo's support articles and router makers' documentation, checked on December 1, 2026. Nintendo's pages carry no publication dates. We haven't reproduced the error ourselves.

## What the error means

Nintendo's support article for the error applies to Switch 2, Switch, Switch Lite and Switch OLED, and its explanation is one sentence: the message appears "if the network you are attempting to connect to uses a wireless security type not supported by Nintendo Switch 2 or Nintendo Switch."

Nintendo ties the error to the network's security type, not to the password or signal. In our reading, that makes a change on the router side the place to look: a new router, a firmware update, a new ISP gateway, or a security setting switched to WPA3 only.

## Which security types each Switch supports

Nintendo's compatibility table gives the full picture:

| Console | Wi-Fi bands | Wi-Fi modes | Security types supported | Not supported |
|---|---|---|---|---|
| Nintendo Switch, Switch OLED, Switch Lite | 2.4 GHz, 5 GHz | 802.11b/g/n/ac | WEP, WPA-PSK (AES), WPA2-PSK (AES) | (none listed) |
| Nintendo Switch 2 | 2.4 GHz, 5 GHz | 802.11a/b/g/n/ac/ax | WPA-PSK (AES), WPA2-PSK (AES), WPA3-SAE (AES) | WEP |

Two things follow from the table:

- **WPA3 only locks out the original Switch family.** WPA3-SAE is what routers usually label "WPA3-Personal." Nintendo lists it for Switch 2 but not for the Switch, OLED or Lite.
- **WEP locks out Switch 2.** If a Switch 2 shows the error on a network an older Switch joins without trouble, check whether that network still uses WEP.

Neither console lists 6 GHz, so a Wi-Fi 6E or Wi-Fi 7 router's 6 GHz network won't help here; the console needs the router's 2.4 GHz or 5 GHz network.

## How to fix it

Nintendo's own fix is a single step, "Updating your wireless security settings," and it suggests contacting your internet provider or network administrator if you need help. Here's how that works in practice, in the order we'd try it.

### 1. Find the router's security setting

Open your router's app or web settings and look at the wireless security (sometimes "authentication method" or "encryption") for the 2.4 GHz and 5 GHz networks. If it says **WPA3-Personal** or **WPA3 only** and your console is an original Switch, OLED or Lite, you've found the cause. If it says **WEP** and your console is a Switch 2, same.

### 2. Try WPA2/WPA3 mixed mode

TP-Link's guide puts the problem plainly: "A router set to WPA3-only mode will reject older devices that only speak WPA2." For a home with a mix of old and new devices, it recommends WPA2/WPA3 mixed mode, in which newer devices use WPA3 and older ones fall back to WPA2. Save the setting, then reconnect the Switch to the network from its Internet settings.

Nintendo doesn't say whether the original Switch joins a mixed-mode network, so treat this as the first thing to try rather than a guaranteed fix.

### 3. If mixed mode fails, give the console a WPA2 network

Mixed mode doesn't work with every older device. TP-Link notes that "some very old devices may have trouble connecting even in mixed mode" and says WPA2-only is "still a reasonable choice" in those cases. ASUS's WPA3 compatibility FAQ says that if devices can't connect, "please switch to WPA2-Personal." Linksys documents the same kind of failure with older Macs on its mixed-mode routers, where its only fix is WPA2.

You have two ways to do this:

- **A separate WPA2 network for the console.** TP-Link suggests "putting older WPA2-only devices on a separate guest network." This keeps WPA3 on your main network. Check the guest network's own security setting and that it lets the console reach the internet.
- **Switch the whole network to WPA2-Personal (AES).** Simpler, but every device drops to WPA2. Use a long password if you do this.

Nintendo adds a warning that applies to any of these changes: if you change the network's security type, you may also need to update the setting on other devices that connect to it, such as PCs and smart devices. Expect a few devices to ask for the Wi-Fi password again. Our guide to [WPA2 vs. WPA3](/guides/wpa2-vs-wpa3/) covers the security trade-offs between these modes in more detail.

### 4. On a Switch 2 with an old WEP network, upgrade the network instead

If the cause is WEP, don't look for a workaround on the console. Move the router to WPA2 or WPA3. Switch 2 supports both, and WEP is far weaker than either. If the router can't do anything newer than WEP, it's due for replacement.

## Why new Wi-Fi 7 routers trigger this

Wi-Fi 7 makes this more likely because of how it handles security. CableLabs wrote in August 2026 that "Wi-Fi CERTIFIED 7 devices are required to use WPA3 security," and that some older devices may fail to connect after people upgrade their access point to Wi-Fi 7. It's urging device makers to support a newer compatibility mechanism (RSNO elements); devices that don't support it can still connect, but only in Wi-Fi 6 mode with legacy WPA2-Personal security.

TP-Link describes the same tension on Wi-Fi 7 routers that ISPs supply. Their default is WPA2-PSK (AES) plus WPA3-Personal, some older devices can't associate properly with that combination, and TP-Link's fix is to change the security to WPA2-PSK only. The trade-off, it says: "some Wi-Fi 7 clients may be unable to negotiate to 11be rates," meaning Wi-Fi 7 speeds. That's one more reason to give the console its own WPA2 network rather than downgrading the main one, if your router allows it.

If you're shopping for a router partly for a Switch 2, our guide on [whether Switch 2 needs a Wi-Fi 7 router](/guides/nintendo-switch-2-wifi-7-router/) covers what the console can actually use.

## If the error goes away but the connection is still poor

Once the console connects, the Switch's own connection test is the next tool. Our guides to [slow Switch downloads](/guides/nintendo-switch-slow-download/) and [Switch NAT types](/guides/nintendo-switch-nat-type/) follow Nintendo's steps from there.

## Sources and verification

| Important claim | Source | Status |
|---|---|---|
| The error appears when the network uses a wireless security type the console doesn't support; Nintendo's fix is updating wireless security settings; other devices may need updating; contact ISP or network administrator | [Nintendo Support 27644](https://en-americas-support.nintendo.com/app/answers/detail/a_id/27644/~/error-message%3A-this-networks-settings-are-not-supported.-please-choose-a) | Verified |
| Bands, Wi-Fi modes and security types for Switch, OLED, Lite and Switch 2; WEP not supported on Switch 2 | [Nintendo Support 498](https://en-americas-support.nintendo.com/app/answers/detail/a_id/498/~/compatible-wireless-modes-and-wireless-security-types) | Verified |
| WPA3-only rejects WPA2-only devices; mixed mode for mixed homes; WPA2-only when mixed mode fails; guest network for older devices | [TP-Link, July 8, 2026](https://www.tp-link.com/us/blog/2556/) | Verified (general guidance, not Switch-specific) |
| Some older devices can't use WPA3; switch to WPA2-Personal if devices can't connect | [ASUS FAQ 1042500, updated March 31, 2025](https://www.asus.com/us/support/FAQ/1042500) | Verified |
| ISP Wi-Fi 7 routers: some older devices can't associate with WPA2+WPA3; WPA2-only fix may stop Wi-Fi 7 rates | [TP-Link FAQ 5068, updated April 17, 2026](https://www.tp-link.com/fr/support/faq/5068/) | Verified |
| Older Macs can't join WPA2/WPA3 mixed mode on some Linksys routers; WPA2 is the fix | [Linksys KB 442](https://support.linksys.com/kb/article/442-en/) | Qualified: undated page marked as a preview |
| Wi-Fi CERTIFIED 7 devices must use WPA3; some older devices may fail to connect after a Wi-Fi 7 upgrade | [CableLabs, August 18, 2026](https://www.cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers) | Verified |
| Whether an original Switch joins a WPA2/WPA3 mixed network | Not documented by Nintendo | Qualified: presented as a first step to try |
