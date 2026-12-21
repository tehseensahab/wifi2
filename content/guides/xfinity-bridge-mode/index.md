---
title: "Xfinity Bridge Mode: Turn It On or Fix a Missing Toggle"
date: 2026-12-21T05:00:00Z
description: "Xfinity bridge mode turns your gateway into a modem so your own router runs the network. Steps at 10.0.0.1, what you lose, and fixes for a missing toggle."
authors: ["Tehseen Arbab"]
topics: ["mesh-wifi", "internet-plans-isps", "how-to-fixes"]
tags: ["xfinity", "comcast", "bridge-mode", "xfinity-gateway", "xb7", "xb8", "xb10", "xer10", "mesh-wifi", "admin-tool"]
summary: "Xfinity bridge mode switches off the gateway's router and private Wi-Fi so your own router or mesh system can run the network. You turn it on in the Admin Tool at http://10.0.0.1 under Gateway > At a Glance. If the Enable button isn't there, you may have a known fault Xfinity employees confirmed on the XB7 and XB8 in 2026; putting your own system in access point mode is the simplest way around it."
imageAlt: "A bearded man in a gray polo shirt using a silver laptop at a wooden table, with a gray sofa, shelves and houseplants behind him"
imageCredit: "Photo: Vitaly Gariev / [Unsplash](https://unsplash.com/photos/man-working-on-a-laptop-at-a-desk-E3GshXtONKQ)"
takeaways:
  - "Bridge mode is set in the Admin Tool at http://10.0.0.1, under Gateway > At a Glance. On the XB6 and newer you have to allow Admin Tool access in the Xfinity app first."
  - "You lose Xfinity's network controls, WiFi Extenders and CyberSecure. The Xfinity WiFi Home Hotspot, on gateways that have it, stays on."
  - "Only one device can be connected to the gateway in bridge mode, so plug in your router and move everything else to it."
  - "A blank Bridge Mode row isn't always your mistake: in 2026 Xfinity employees called it a known issue on the XB7 and XB8, and users reported it on the XB6 and XB10 too."
  - "The XER10 fiber gateway is different. In a forum thread from late 2025, an Xfinity employee said there was 'no ETA' for bridge mode on it, so plan on access point mode there."
faq:
  - q: "What is Xfinity bridge mode?"
    a: "It's a setting that turns off the Xfinity gateway's routing and private Wi-Fi but leaves its modem working. Your own router then handles Wi-Fi, addresses and security for the home."
  - q: "Which port do I use for Xfinity bridge mode?"
    a: "Xfinity says any Ethernet port works, with one device connected. On plans faster than 1 Gbps, use the fastest port: XB8 owners report that's port 4, marked with a red line, and Xfinity lists two 10 Gbps ports on the XB10."
  - q: "Why is Xfinity bridge mode greyed out or missing?"
    a: "Check that no Xfinity WiFi Extenders are activated, since Xfinity says they block bridge mode, and try turning off Advanced Security, which a forum employee said also blocks it. If the button is still missing, it may be the display fault Xfinity employees acknowledged on the XB7 and XB8 in 2026. Contact Xfinity, and run your router in access point mode meanwhile."
  - q: "Does Xfinity Voice work in bridge mode?"
    a: "An Xfinity employee said on the company's forum that bridge mode leaves the modem side on and doesn't affect Xfinity Voice. Keep the phone plugged into the gateway. Xfinity's bridge mode support page doesn't mention Voice."
  - q: "Does bridge mode make Xfinity faster?"
    a: "Not by itself. Your plan and the gateway's port still set the limit. Any gain comes from your own router or mesh giving better Wi-Fi coverage than the gateway did."
  - q: "Can I turn on Xfinity bridge mode in the app?"
    a: "Xfinity's support page documents only the Admin Tool at 10.0.0.1. The app's part is allowing Admin Tool access on newer gateways."
sources:
  - title: "Use Bridge Mode on your wireless gateway"
    publisher: "Xfinity"
    url: "https://www.xfinity.com/support/articles/wireless-gateway-enable-disable-bridge-mode"
    date: 2026-08-31
  - title: "Allow Xfinity WiFi Gateway Admin Tool online access using the Xfinity app"
    publisher: "Xfinity"
    url: "https://www.xfinity.com/support/articles/admin-tool-access"
    date: 2026-08-31
  - title: "About the wireless gateway"
    publisher: "Xfinity"
    url: "https://www.xfinity.com/support/articles/about-the-wireless-gateway"
    date: 2026-10-29
  - title: "Xfinity WiFi hotspots"
    publisher: "Xfinity"
    url: "https://www.xfinity.com/support/internet/xfinity-wifi-hotspots/"
    date: 2026-08-31
  - title: "Unable to turn on Bridge Mode (thread opened February 2, 2026)"
    publisher: "Xfinity Community Forum"
    url: "https://forums.xfinity.com/conversations/customer-service/unable-to-turn-on-bridge-mode/6980c49cbef17951d8a6b119"
  - title: "XB7 bridge mode toggle does not appear"
    publisher: "Xfinity Community Forum"
    url: "https://forums.xfinity.com/conversations/customer-service/xb7-bridge-mode-toggle-does-not-appear/69750383bef17951d8d6c841"
  - title: "XER10 - Enable Bridge Mode"
    publisher: "Xfinity Community Forum"
    url: "https://forums.xfinity.com/conversations/your-home-network/xer10-enable-bridge-mode/690fb39b0d657631dc8c5c1f"
  - title: "How do I put my modem/router combo in bridge mode?"
    publisher: "eero"
    url: "https://eero.com/support/articles/how-do-i-put-my-modem-router-combo-in-bridge-mode"
  - title: "How do I install my NETGEAR or Orbi router if I use a gateway from my ISP?"
    publisher: "NETGEAR"
    url: "https://kb.netgear.com/000061926/How-do-I-install-my-NETGEAR-or-Orbi-router-if-I-use-a-gateway-from-my-ISP"
    date: 2025-07-07
---

**Xfinity bridge mode turns off your gateway's router and private Wi-Fi, so it works only as a modem and your own router or mesh system runs the network.** To turn it on, open **http://10.0.0.1** on your home network, sign in, go to **Gateway > At a Glance** and click **Enable** next to **Bridge Mode**. If that button isn't there, skip to [the missing toggle section](#bridge-mode-missing-or-greyed-out): Xfinity employees confirmed a fault that hid it on some gateways in 2026.

This is a research-based guide. We read Xfinity's support pages and its public forum on December 21, 2026, and haven't tested these gateways ourselves. Forum replies are labeled as such, because they carry less weight than a support page.

## What bridge mode changes

An Xfinity gateway is a modem and a router in one box. The modem half talks to Comcast's network. The router half gives your devices private addresses, runs the Wi-Fi and decides what traffic gets in. In Xfinity's words, bridge mode "turns off its routing capabilities while leaving the modem capabilities on."

If you plug your own router in without it, both boxes route. That's called [double NAT](/guides/bridge-mode-double-nat-own-router/). Browsing usually still works, but game consoles and port forwarding can suffer, and phones may cling to the gateway's Wi-Fi.

Here's what happens to each Xfinity feature:

| Feature | In bridge mode | What it means for you |
|---|---|---|
| Gateway's private Wi-Fi | Off | Have your own router ready before you start |
| Network controls in the Xfinity app | Not available; account management still works | Pause devices, forward ports and set names in your router's app |
| Xfinity WiFi Extenders | Can't be used | Activated extenders also stop you turning bridge mode on |
| Xfinity CyberSecure (security service) | Not available | You rely on your own router's protection, which varies by model and may cost extra |
| Other wired devices | Only one device can be connected to the gateway | Move TVs, consoles and PCs to your router or a switch behind it |
| Xfinity WiFi Home Hotspot | Stays on, where the gateway has it | Turn it off separately (below) |
| Xfinity Voice | Not affected, according to an Xfinity forum employee | Leave the phone cord in the gateway |

The "one device" rule surprises people most. If a TV box or desktop is plugged into the gateway now, plan a new home for that cable first.

## Should you use it?

Bridge mode is the usual answer when you've bought a router or mesh, but it isn't the only one. Match your situation:

| Your situation | Best setup | Why |
|---|---|---|
| You own a full router or mesh and want its features | Gateway in bridge mode | One router, no double NAT |
| You game online or host something at home | Gateway in bridge mode | Ports only have to be opened once |
| Your gateway is an XER10, or the toggle is missing | Your system in access point mode, gateway Wi-Fi off | Also avoids double NAT, with no bridge mode needed |
| You rely on Xfinity's extenders, CyberSecure or [Storm-Ready WiFi](/guides/xfinity-storm-ready-wifi/) | Keep the gateway as the router | Those features don't work with bridge mode |
| Your problem is one weak room | Move the gateway or add coverage first | Bridging doesn't fix a dead zone; see our [Xfinity extender guide](/guides/xfinity-wifi-extender/) |
| You want to stop using Xfinity's gateway | [Replace it with your own modem](/guides/replace-xfinity-modem/) | Bridge mode keeps the Xfinity box in place |

Access point mode is the mirror image of bridge mode: the gateway keeps routing and your system only provides Wi-Fi. The naming is confusing, because eero calls that setting "bridge" too. Never set both boxes that way, or nothing will be routing.

## Which gateways have bridge mode?

Xfinity's bridge mode page doesn't list models. This is what its other pages and forum support:

| Gateway | Bridge mode | Ethernet ports, per Xfinity |
|---|---|---|
| XB7 | Yes; toggle went missing for some owners in 2026 | 4 |
| XB8 | Yes; toggle went missing for some owners in 2026 | 4 |
| XB9 | We found no Xfinity statement either way | One 5 Gbps, two 1 Gbps |
| XB10 | Yes, going by owners' reports; some also saw the toggle missing | Two 10 Gbps, two 1 Gbps |
| XER10 (fiber) | No, as of the last employee reply we found | Two 10 Gbps (one is the internet input), three 1 Gbps |

The XER10 is Xfinity's gateway for homes on its fiber network. In a forum thread from November 2025, an Xfinity employee said there was "currently no ETA on when this feature will be available." (An earlier reply there said the XB10 has no bridge mode; that was a mix-up over the model name.) Owners posted browser-console tricks to force it, but they stopped working, and one owner needed a factory reset to get back online. We'd avoid those. Ask Xfinity whether that has changed before you buy a router around it.

## How to turn on Xfinity bridge mode

Do this when nobody needs the internet for a while. The Wi-Fi goes off partway through.

### Before you start

1. **Set up your own router first if it's an eero.** eero says to "set up your eero network before putting your modem/router combo in bridge mode." Other makers' setup apps differ, so check yours.
2. **Remove Xfinity WiFi Extenders.** Xfinity says that if you've activated them, "you won't be able to enable Bridge Mode."
3. **Turn off the Home Hotspot if you don't want it.** Use the Xfinity app: **WiFi > View WiFi equipment > Advanced Settings > Xfinity WiFi hotspot network**. We suggest doing it now, because the app's network controls go away in bridge mode. Xfinity also lists a route through your online account, under **Services > Internet**.
4. **Allow the Admin Tool (XB6 and newer).** In the app, go to **WiFi > View WiFi equipment > Advanced settings > Admin Tool online access**. The first time, you'll set a new admin password.

### Turn it on

1. On a device connected to the gateway, go to **http://10.0.0.1**.
2. Sign in as **admin**. If you allowed Admin Tool access in February 2026 or later, use the password you made in the app. Xfinity's bridge mode page points to the sticker under the gateway unless you've changed the password; its Admin Tool page says the sticker password may still work if you allowed access before February 2026. Stuck? See our [Xfinity gateway login guide](/guides/xfinity-gateway-login/).
3. Go to **Gateway > At a Glance**.
4. Next to **Bridge Mode**, click **Enable** and accept the warning. The gateway may restart.
5. Unplug everything else from the gateway's Ethernet ports. Then run one cable from the gateway to your router's **WAN** or **Internet** port.

### Pick the right port

Xfinity says "any ethernet port can be used." That's true for getting online, but not always for full speed. A cable link runs at the speed of its slower end.

Say you pay for 2 Gbps. Through a 1 Gbps port, your router can never receive more than 1 Gbps, so half the plan is lost before Wi-Fi even starts. To get all of it, both ends need to be faster than 2 Gbps:

- **XB8:** owners say port 4, with a red line beside it, is the 2.5 Gbps port. One reported that the Admin Tool shows it as 2,500 Mbps. Xfinity's own list only says four Ethernet ports.
- **XB10:** use a 10 Gbps port. One XB10 owner said the bottom one worked for bridging and the top one didn't, so try the other if you get no connection.
- **XB9:** use the 5 Gbps port, if bridge mode is available on yours.
- **XB7:** Xfinity lists four ports without speeds, so check the port speed in the Admin Tool.
- **Your router:** its WAN port needs 2.5 Gbps or better too. Our [multi-gig router guide](/guides/do-you-need-a-multi-gig-router/) explains which plans call for that.

On a plan of 1 Gbps or less, any port will do.

## Check that it worked

Open your router's app and find its **internet** or **WAN IP address**.

- **A public address** (not in any range below): the gateway is almost certainly bridged and your router is in charge.
- **Starts with 10.** (usually 10.0.0.): the gateway is probably still routing, since its own page sits at 10.0.0.1. Go back and check the toggle.
- **192.168. or 172.16. to 172.31.:** another router is probably in between.
- **100.64. to 100.127.:** this usually points to [provider-level NAT](/guides/what-is-cgnat/), not double NAT.
- **No address, or one starting with 169.254.:** use the no-internet steps next.

Then look for your old network name on a phone. The gateway's private Wi-Fi should be gone. If you see hidden or "xfinity" networks, that isn't proof that it failed: Xfinity says bridge mode doesn't turn off the Home Hotspot, and forum users have reported hidden networks in bridge mode without a full explanation from Xfinity.

## No internet after enabling bridge mode

Work through these in order. The restart sequence comes from an experienced volunteer on Xfinity's forum; the rest is our own checklist unless noted.

1. **Check the cable.** It should go from the gateway to the router's WAN port, not a LAN port, and be the only thing plugged into the gateway.
2. **Restart in sequence.** Unplug both boxes for 60 seconds. Start the gateway and let it boot fully. Then start your router.
3. **Check your router's mode.** It must be in router mode. In one forum case marked as solved, the owner believed a second-hand router had been left in access point mode; a factory reset of that router and a fresh setup fixed it.
4. **Set the internet type to automatic (DHCP).** Remove any fixed address left over from another provider.
5. **Try another gateway port.** This is worth doing on an XB10, given the report above.
6. **Test the gateway alone.** First make sure the computer's firewall is on, because a bridged gateway doesn't protect it. Unplug the router, connect the computer to the gateway by Ethernet and restart the gateway so it recognizes the new device. If the computer gets online, the problem is probably in the router; unplug the computer as soon as you've finished. If it doesn't, [check for an outage](/guides/is-xfinity-down/) and contact Xfinity.

## Bridge mode missing or greyed out

Early in 2026, owners reported that the Bridge Mode row on the At a Glance page was blank, with no Enable or Disable button. An Xfinity employee described it as "a known issue affecting XB7 and XB8 gateways where the option to turn Bridge Mode on or off isn't showing." Owners of XB6 and XB10 gateways described the same thing.

In a thread opened on February 2, 2026, an Xfinity administrator wrote that "it appears that the fix was recently pushed out," but later acknowledged that "some modems are still having the issue." An owner in that thread was still reporting a greyed-out toggle around May 2026. We found no later Xfinity statement that every gateway is fixed.

Try these, from least to most disruptive:

1. **Rule out a real block.** Remove activated WiFi Extenders, which Xfinity's support page says block bridge mode. An Xfinity forum employee said Advanced Security blocks it too, though the support page doesn't say so and owners who turned it off still had no button. If it makes no difference, turn it back on.
2. **Restart the gateway.** An Xfinity administrator suggested unplugging it for 30 seconds so it can pick up its firmware again. Several owners said a restart didn't help, so don't spend long on it.
3. **Ask Xfinity to turn it on from its end.** One owner said support did this, even though the button never appeared. In the [same thread](https://forums.xfinity.com/conversations/customer-service/xb7-bridge-mode-toggle-does-not-appear/69750383bef17951d8d6c841), an Xfinity employee linked another owner's case to an old modem stuck on the account, and said the gateway needs a factory reset once that's cleared. Ask support to check for it.
4. **Factory reset, only with support's go-ahead.** Results were mixed: an XB8 owner and an XB10 owner said it fixed the problem, another owner said a hard reset "did not work," and an XB6 owner couldn't sign in to the Admin Tool afterward. Expect to set up the gateway again.
5. **Stop waiting and use access point mode.** Turn off the gateway's Wi-Fi and put your router or mesh in access point mode. NETGEAR lists this as one of its two setups for provider gateways, and eero gives the same advice when a gateway has no bridge mode (eero's name for the setting is bridge). You lose some of your router's features, but it ends the double NAT.

### If you go with access point mode

This is the fallback for XER10 owners too. The order below is our suggestion:

1. Set up your router or mesh as normal, then switch it to access point mode in its app (called bridge mode on eero).
2. Connect it to the gateway by Ethernet. Your other wired devices can stay plugged into the gateway, because it's still the router.
3. Turn off the gateway's own Wi-Fi. An owner in the XER10 thread suggested switching off each band in the Admin Tool at 10.0.0.1, and turning off the "xfinity" hotspot in the app.
4. Do port forwarding and other router settings on the gateway from now on, not in your mesh app.

Our [double NAT guide](/guides/bridge-mode-double-nat-own-router/) compares the two modes in more detail.

## How to turn bridge mode off

You'll need a computer and an Ethernet cable, because the gateway has no private Wi-Fi to join.

1. Make sure the computer's firewall is on. Then unplug your router from the gateway and plug the computer in instead.
2. Go to **http://10.0.0.1** and sign in as **admin**.
3. Go to **Gateway > At a Glance** and set **Bridge Mode** to **Disable**.
4. Wait for the gateway's Wi-Fi to come back, then reconnect your devices.

If your own router stays plugged in after this, you're back to double NAT. Unplug it or switch it to access point mode.

## Setting up mesh behind it

With mesh, only the main unit plugs into the gateway. Satellites connect to the main unit by Wi-Fi, or by Ethernet through the main unit or a switch behind it. Don't plug a satellite into the bridged gateway: Xfinity allows one device there. Our [backhaul guide](/guides/mesh-wifi-wired-vs-wireless-backhaul/) covers wiring the satellites, and [what mesh Wi-Fi is](/guides/what-is-mesh-wifi/) helps if you're still deciding whether you need it.

If your gateway sits in a far corner because of the coax outlet, bridging helps you work around that. Once the gateway's Wi-Fi is off, only your main unit's position matters, and a longer Ethernet cable lets you move it toward the middle of the house.

## Sources and verification

| Important claim | Source | Status |
|---|---|---|
| Steps at 10.0.0.1, one device, any port, no extenders or CyberSecure, hotspot stays on, Ethernet needed to turn it off | [Xfinity bridge mode page](https://www.xfinity.com/support/articles/wireless-gateway-enable-disable-bridge-mode) (updated Aug. 31, 2026) | Verified |
| Admin Tool access in the app; new password; sticker password only for access allowed before February 2026 | [Xfinity Admin Tool page](https://www.xfinity.com/support/articles/admin-tool-access) (updated Aug. 31, 2026) | Verified |
| Home Hotspot switch and online-account route | [Xfinity hotspot page](https://www.xfinity.com/support/internet/xfinity-wifi-hotspots/) (updated Aug. 31, 2026) | Verified |
| Port counts and speeds; XER10 is a fiber gateway | [Xfinity gateway page](https://www.xfinity.com/support/articles/about-the-wireless-gateway) (updated Oct. 29, 2026) | Verified |
| Missing toggle is a known issue on XB7 and XB8 | [Xfinity forum, employee reply](https://forums.xfinity.com/conversations/customer-service/xb7-bridge-mode-toggle-does-not-appear/69750383bef17951d8d6c841) | Verified as an employee statement |
| A fix was pushed out; mixed reset results | [Xfinity forum, administrator and owner replies](https://forums.xfinity.com/conversations/customer-service/unable-to-turn-on-bridge-mode/6980c49cbef17951d8a6b119) | Qualified: others still reported the fault |
| 30-second restart advice | [Xfinity forum, administrator reply](https://forums.xfinity.com/conversations/your-home-network/bridge-mode-option-to-enable-or-disable-are-gone/699774d60c51890e5b2d641e) | Qualified: no confirmed success in the thread |
| XER10 has no bridge mode | [Xfinity forum, employee reply](https://forums.xfinity.com/conversations/your-home-network/xer10-enable-bridge-mode/690fb39b0d657631dc8c5c1f) | Qualified: thread from November 2025 |
| Voice isn't affected | [Xfinity forum, employee reply](https://forums.xfinity.com/conversations/home-phone-service-equipment/xb7-xfinity-voice-bridge-mode/65dda32045834d314f4405df) (thread opened Feb. 27, 2024) | Qualified: not on the support page |
| XB8 port 4 is 2.5 Gbps | [Xfinity forum, owner report](https://forums.xfinity.com/conversations/your-home-network/confirm-xb8-port-4-is-25g-ethernet/666e1fe809e34b487ca44e5a) | Qualified: owner report |
| XB10 bottom 10 Gbps port worked, top didn't | [Xfinity forum, owner report](https://forums.xfinity.com/conversations/your-home-network/xb10-in-bridge-mode-with-an-asus-rtbe96u-router/68fb098fd631ed0baaafa015) | Qualified: one owner |
| Hidden networks in bridge mode | [Xfinity forum thread](https://forums.xfinity.com/conversations/your-home-network/a-now-internet-gateway-in-bridge-mode-should-have-wifi-off-but-still-has-5-hidden-wifi-networks/683dda4feaeeb163417700f5) | Qualified: user reports |
| Restart order; second-hand router fix | [Xfinity forum, volunteer and owner replies](https://forums.xfinity.com/conversations/your-home-network/connect-router-to-gateway-in-bridge-mode/67555a589d81813139b4ae0d) | Qualified: community advice |
| eero setup order and fallback | [eero](https://eero.com/support/articles/how-do-i-put-my-modem-router-combo-in-bridge-mode) | Verified |
| NETGEAR's two gateway setups | [NETGEAR](https://kb.netgear.com/000061926/How-do-I-install-my-NETGEAR-or-Orbi-router-if-I-use-a-gateway-from-my-ISP) (updated July 7, 2025) | Verified |
