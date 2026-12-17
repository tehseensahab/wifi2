---
title: "Smart Home Hub: Do You Need One, and Which Type?"
date: 2026-12-17T05:00:00Z
draft: true
description: "You need a hub for smart home devices that use Zigbee, Z-Wave or Thread, and for Matter in Google Home. Wi-Fi devices usually don't. How to tell."
authors: ["Tehseen Arbab"]
topics: ["smart-home-iot"]
tags: ["smart-home-hub", "matter", "thread", "zigbee", "z-wave", "philips-hue", "smartthings", "alexa", "google-home", "apple-home"]
summary: "You don't need a smart home hub if everything you own connects by Wi-Fi and you are happy using each maker's app. You do need one for Zigbee or Z-Wave devices, for most uses of Thread devices, and to add Matter devices to Google Home. Many people already own one, because some smart speakers, displays, streaming boxes and routers act as hubs."
imageAlt: "Smartphone showing a power icon on a purple background beside white smart bulbs, sensors and a camera on an orange background, joined by dotted lines"
imageCredit: "Photo: Jakub Żerdzicki / [Unsplash](https://unsplash.com/photos/a-cell-phone-is-connected-to-a-light-switch-We56jns_zLE)"
takeaways:
  - "The wireless standard on the box decides it. Wi-Fi devices usually need no hub; Zigbee and Z-Wave devices do."
  - "Google says you need a Matter-enabled hub before you can add Matter devices to Google Home."
  - "Apple says an iPhone on iOS 18 or later can control Matter accessories without a home hub, but recommends one for the best experience."
  - "Amazon says Matter devices can connect directly to Alexa without a separate hub, using compatible Echo devices."
  - "Not every hub covers every standard. Aeotec's Smart Home Hub 2 lists Matter, Thread and Zigbee, but not Z-Wave."
faq:
  - q: "Do I need a hub for a smart home?"
    a: "Not if all your devices use Wi-Fi and you don't mind separate apps. You need one for Zigbee or Z-Wave devices, and for Matter devices in Google Home. A hub also helps when you want devices from different brands to work together."
  - q: "Is Alexa a smart home hub?"
    a: "Many Echo devices do the job. Amazon lists Matter support across most of its Echo range, and only some models include a Thread border router. Check your exact model."
  - q: "Is a smart home hub the same as a router?"
    a: "No. A router runs your Wi-Fi and internet connection. A hub talks to smart devices. Some routers do both: eero, for example, says the eero Max 7 works as a smart home hub."
  - q: "Do Philips Hue lights need a hub?"
    a: "Not for a small setup. Philips Hue says Bluetooth models can control up to 10 lights from a phone without a Bridge. You need the Bridge for control away from home, automations and accessories."
  - q: "Will a smart home hub slow down my Wi-Fi?"
    a: "It shouldn't use much. Zigbee, Z-Wave and Thread devices talk to the hub on their own networks, so they don't take up slots on your router. Keep the hub a few feet from the router, because Zigbee and Thread share the 2.4 GHz band with Wi-Fi."
sources:
  - title: "Prepare your smart home for Matter"
    publisher: "Google Nest Help"
    url: "https://support.google.com/googlenest/answer/12391458?hl=en"
    date: 2026-12-15
  - title: "Pair and manage your Matter accessories"
    publisher: "Apple Support"
    url: "https://support.apple.com/en-us/102135"
    date: 2026-05-07
  - title: "Connect Your Device to Alexa with Matter"
    publisher: "Amazon Developer"
    url: "https://developer.amazon.com/docs/alexaplus/smarthome/matter-support"
    date: 2026-11-04
  - title: "Do I need a Hue Bridge?"
    publisher: "Philips Hue"
    url: "https://www.philips-hue.com/en-us/explore-hue/faq/controls/do-i-need-a-hue-bridge"
  - title: "How Hue works"
    publisher: "Philips Hue"
    url: "https://www.philips-hue.com/en-gb/explore-hue/how-it-works"
  - title: "Smart Home Hub 2"
    publisher: "Aeotec"
    url: "https://aeotec.com/products/smartthings-smart-home-hub-2/"
  - title: "Smart Home Hub"
    publisher: "Aeotec"
    url: "https://aeotec.com/products/aeotec-smartthings-hub/"
  - title: "Samsung Electronics Strengthens AI Home Experience with the Aeotec Smart Home Hub 2"
    publisher: "SmartThings Blog"
    url: "https://blog.smartthings.com/smartthings-updates/samsung-electronics-strengthens-ai-home-experience-with-the-aeotec-smart-home-hub-2/"
  - title: "SmartThings x Matter Integration"
    publisher: "SmartThings Support"
    url: "https://support.smartthings.com/hc/en-us/articles/11219700390804-SmartThings-x-Matter-Integration"
  - title: "eero Max 7"
    publisher: "eero"
    url: "https://eero.com/shop/eero-max-7/buy"
---

You need a smart home hub if your devices use Zigbee, Z-Wave or, in most cases, Thread, or if you want to add Matter devices to Google Home. You usually don't need one if everything connects by Wi-Fi. Before you buy, check what you have: a smart speaker, streaming box or mesh router in your home may already be a hub.

This is an explainer based on Apple, Google, Amazon and device makers' own pages. We have not tested these hubs.

## What does a smart home hub do?

A hub is a translator and a coordinator. Your phone speaks Wi-Fi and Bluetooth. Many sensors, locks and bulbs speak something else to save battery. The hub listens to them, connects them to your home network, and runs automations such as "turn on the hall light when the door opens."

Some hubs are separate boxes. Others are built into a speaker, display, TV box or router.

## Do I need a hub for my devices?

Look at the packaging or the maker's spec page for the wireless standard.

| Your device uses | Need a hub? | What to know |
|---|---|---|
| Wi-Fi | Usually no | Connects to your router; works in the maker's app |
| Bluetooth | No, for basic use | Works only when your phone is nearby |
| Zigbee | Yes | Needs a Zigbee hub or the brand's own bridge |
| Z-Wave | Yes | Needs a hub with a Z-Wave radio, which some newer hubs lack |
| Thread | Usually yes | Needs a Thread border router for remote control and automations |
| Matter over Wi-Fi | Depends on the app | See the next section |
| Matter over Thread | Usually yes | Needs a Matter controller and a Thread border router |

Matter is a common language that lets products work with several platforms. Thread is one of the wireless networks it can run on. Our [Matter vs. Thread guide](/guides/matter-thread-smart-home-explained/) covers the difference, and [do you need a Thread border router?](/guides/thread-border-router/) goes deeper on that part.

## Do I need a hub for Apple Home, Google Home or Alexa?

Each company sets its own rule, and they aren't the same.

| Platform | Hub needed for Matter? | What can act as one |
|---|---|---|
| Google Home | Yes. Google says you need a Matter-enabled hub before adding Matter devices | Nest speakers and displays, Nest Wifi Pro, Google TV Streamer (4K), select TVs |
| Apple Home | Not on iOS 18 or later, though Apple recommends one | Apple TV 4K, HomePod (2nd generation), HomePod mini |
| Alexa | No separate hub, according to Amazon | Compatible Echo devices and several eero routers |
| SmartThings | Yes, a Matter controller | A SmartThings-compatible hub |

Thread adds a second requirement. On Google's list, only some devices include it: the 2026 Google Home Speaker, Nest Hub (2nd gen), Nest Hub Max, Nest Wifi Pro and Google TV Streamer. Older Nest speakers support Matter over Wi-Fi only.

## Which type of hub should I get?

| Your situation | Hub type | Example |
|---|---|---|
| A few Wi-Fi plugs and bulbs | None | Use the maker's app or a voice assistant |
| One brand of lights | That brand's bridge, or none | Philips Hue controls up to 10 Bluetooth lights without a Bridge |
| Mostly Matter devices and one voice assistant | A speaker, display or streamer that is already a hub | Nest Hub (2nd gen), HomePod mini, a compatible Echo |
| Mixed Zigbee, Thread and Matter devices | A dedicated multi-standard hub | Aeotec Smart Home Hub 2 |
| Existing Z-Wave locks or sensors | A hub that lists Z-Wave | The earlier Aeotec Smart Home Hub |
| You're replacing your Wi-Fi anyway | A router with hub features | eero Max 7, which eero says works as a hub for Thread, Matter and Zigbee |

The Z-Wave row catches people out. The earlier Aeotec hub lists Z-Wave. The newer Smart Home Hub 2 lists Matter, Thread and Zigbee instead. If you own Z-Wave devices, newer is not better.

## When is a hub worth it even if I don't need one?

- **You have more than one or two brands.** One app and one set of automations beats five.
- **You want automations that keep working.** Google says Matter devices work locally over your home network. Wi-Fi products that depend on a maker's cloud can stop when the internet does.
- **Your router is struggling.** Zigbee, Z-Wave and Thread devices don't each take a place on your Wi-Fi network.
- **You want battery sensors.** Door, motion and leak sensors commonly use low-power standards rather than Wi-Fi.

## How do I check whether I already have a hub?

1. List your smart speakers, displays, streaming boxes and mesh routers with their exact model names.
2. Look each one up on the platform's own hub list. Names that look alike can differ.
3. Check for the standards your devices need: Matter, Thread, Zigbee or Z-Wave.
4. Update the device's software, since Matter support often arrived in an update.
5. Add one new device as a test before buying more.

If a Wi-Fi device won't join at all, a hub isn't the fix. The usual cause is the 2.4 GHz band, which we cover in [smart home device won't connect](/guides/smart-home-device-wont-connect-2-4-ghz/). To keep smart devices apart from your computers, see [guest Wi-Fi for smart home devices](/guides/guest-wifi-network-smart-home-devices/).

## Fact-check notes

| Important claim | Source | Verification |
|---|---|---|
| Google Home needs a Matter-enabled hub; hub and Thread device lists; Matter works locally | [Google Nest Help](https://support.google.com/googlenest/answer/12391458?hl=en) | Verified (copy dated December 15, 2026) |
| iOS 18 iPhones control Matter accessories without a hub; hub recommended; Thread hub list | [Apple Support, May 7, 2026](https://support.apple.com/en-us/102135) | Verified |
| Matter devices connect to Alexa without a separate hub; supported Echo and eero devices | [Amazon Developer, Nov. 4, 2026](https://developer.amazon.com/docs/alexaplus/smarthome/matter-support) | Verified |
| SmartThings needs a Matter controller, with a border router for Thread devices | [SmartThings Support](https://support.smartthings.com/hc/en-us/articles/11219700390804-SmartThings-x-Matter-Integration) | Verified; older article |
| Hue controls up to 10 lights by Bluetooth without a Bridge | [Philips Hue](https://www.philips-hue.com/en-us/explore-hue/faq/controls/do-i-need-a-hue-bridge) | Verified |
| Smart Home Hub 2: Matter, Thread, Zigbee; the earlier hub adds Z-Wave | [Aeotec Hub 2](https://aeotec.com/products/smartthings-smart-home-hub-2/); [SmartThings Blog](https://blog.smartthings.com/smartthings-updates/samsung-electronics-strengthens-ai-home-experience-with-the-aeotec-smart-home-hub-2/); [Aeotec Hub](https://aeotec.com/products/aeotec-smartthings-hub/) | Verified; the lack of Z-Wave is our reading of the listed standards |
| eero Max 7 works as a smart home hub | [eero](https://eero.com/shop/eero-max-7/buy) | Verified as eero's claim |
| Zigbee shares the 2.4 GHz band with Wi-Fi | [Philips Hue](https://www.philips-hue.com/en-us/explore-hue/how-it-works) | Verified |

## Bottom line

Start with the devices, not the hub. Wi-Fi gadgets don't need one. If you're buying Zigbee or Thread devices, or using Google Home with Matter, check the speakers, streamers and routers you already own, and buy a dedicated hub only for a standard they don't cover.
