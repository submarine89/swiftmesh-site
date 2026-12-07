---
layout: page
title: FAQ and troubleshooting
eyebrow: Help
description: Answers to common SwiftMesh questions, plus fixes for connection and message delivery problems.
---

# FAQ and troubleshooting

<div class="toc">
<a href="#basics">Basics</a>
<a href="#connecting">Connecting</a>
<a href="#messages">Messages</a>
<a href="#privacy">Privacy and data</a>
<a href="#still-stuck">Still stuck</a>
</div>

## Basics {#basics}

<details markdown="1"><summary>What is SwiftMesh?</summary>
<div markdown="1">
A free iPhone and iPad app for MeshCore LoRa mesh radios. It lets you message people, view a map of nodes, and manage your radio with no cell signal or internet.
</div>
</details>

<details markdown="1"><summary>Is it free?</summary>
<div markdown="1">
Yes. There are no ads, no accounts and no tracking.
</div>
</details>

<details markdown="1"><summary>Do I need a radio?</summary>
<div markdown="1">
Yes. SwiftMesh needs a MeshCore companion radio, such as a Heltec, RAK or LilyGO board running companion firmware. See [Getting started](getting-started.html).
</div>
</details>

<details markdown="1"><summary>Which firmware version should I use?</summary>
<div markdown="1">
Firmware 1.19 or later is recommended. Some settings in the app need it. Get firmware from the [MeshCore web flasher](https://flasher.meshcore.io).
</div>
</details>

<details markdown="1"><summary>Which iPhones and iPads are supported?</summary>
<div markdown="1">
SwiftMesh runs on iPhone, iPad and iPhone Duo, with layouts for large screens. It requires iOS or iPadOS 18.0 or later.
</div>
</details>

## Connecting {#connecting}

<details markdown="1"><summary>SwiftMesh cannot find my radio</summary>
<div markdown="1">
Work through these in order:

1. Confirm the radio is powered on and flashed with **companion** firmware, not repeater or room server firmware.
2. Allow Bluetooth for SwiftMesh in iPhone or iPad Settings.
3. Make sure no other phone or app is already connected to the radio. Many radios only allow one connection at a time.
4. Turn Bluetooth off and on, then scan again.
5. Restart the radio.
6. For Wi-Fi radios, confirm the radio and your device are on the same network.
</div>
</details>

<details markdown="1"><summary>It says "Reconnecting" and never finishes</summary>
<div markdown="1">
This usually means the radio went out of range, lost power, or another app took the connection. Move closer, check the radio's battery, close other apps that talk to the radio, then reconnect. Restarting the radio clears most stuck states.
</div>
</details>

<details markdown="1"><summary>Can I use a USB connection?</summary>
<div markdown="1">
USB is supported when running SwiftMesh on a Mac. On iPhone and iPad, use Bluetooth or Wi-Fi.
</div>
</details>

## Messages {#messages}

<details markdown="1"><summary>My messages are not arriving</summary>
<div markdown="1">
Check these, in order:

1. **Radio settings match.** Both radios must use the same frequency, bandwidth, spreading factor and coding rate.
2. **Same channel or known contact.** For group messages you need the same channel. For direct messages the contact must be known to your radio.
3. **Range.** LoRa depends heavily on line of sight. Buildings, hills and trees cut range. A repeater placed high up often fixes it.
4. **Repeaters.** Companion radios do not repeat messages. A message that needs more than one hop needs repeaters in between.
5. **Look at the live packet monitor** in SwiftMesh to see whether your radio is hearing anything at all.
</div>
</details>

<details markdown="1"><summary>How do I join a group channel?</summary>
<div markdown="1">
Someone on the channel shares it with you, and you add it in SwiftMesh. Everyone on a channel must use the same channel details.
</div>
</details>

<details markdown="1"><summary>I do not see any contacts</summary>
<div markdown="1">
Contacts show up after your radio hears other radios on the mesh. If you are the only radio nearby, or no repeater links you to anyone, the list stays empty. Wait a while, move to a higher spot, or ask a nearby user to send an advertisement.
</div>
</details>

<details markdown="1"><summary>Why does an Emergency report get through Focus?</summary>
<div markdown="1">
Emergency MECP reports are designed to break through Focus so urgent alerts are seen. You can still control notifications for normal channels, including muting them or only notifying on mentions.
</div>
</details>

<details markdown="1"><summary>Can I see where my signal is weak?</summary>
<div markdown="1">
Yes. Use signal history, route tracing and coverage mapping to see how your links perform. Line-of-sight tools on the map help you plan a new node location.
</div>
</details>

## Privacy and data {#privacy}

<details markdown="1"><summary>What data does SwiftMesh collect?</summary>
<div markdown="1">
None on any server, because the developer runs none. Your data stays on your device and goes over your own radio. Some optional features use the internet, such as map tiles or an MQTT connection you configure yourself. The full details are in the [Privacy Policy](privacy.html).
</div>
</details>

<details markdown="1"><summary>Who can read my messages?</summary>
<div markdown="1">
Messages travel over the MeshCore network between radios. The privacy of the radio protocol is defined by MeshCore itself, so check the [MeshCore documentation](https://docs.meshcore.io) for how channels and direct messages are protected, and do not assume a public channel is private.
</div>
</details>

<details markdown="1"><summary>Does location sharing work without internet?</summary>
<div markdown="1">
Sharing your position over the mesh uses your radio, not the internet. Offline maps let you view the map without a data connection once they are downloaded.
</div>
</details>

## Still stuck {#still-stuck}

In the app, go to **Settings > About > Report a Problem** and send a report. The **User Guide** is in the same place. You can also email [jim@bubbleheaddesigns.com](mailto:jim@bubbleheaddesigns.com) or visit [Support](support.html).
