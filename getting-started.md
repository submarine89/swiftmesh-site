---
layout: page
title: Getting started
eyebrow: Setup guide
description: What you need to use SwiftMesh, which radios work, and how to connect your first MeshCore companion radio.
---

# Getting started

SwiftMesh is the phone and tablet side of a MeshCore radio. You need a radio, the right firmware, and a few minutes.

<div class="toc">
<a href="#what-you-need">What you need</a>
<a href="#compatible-radios">Compatible radios</a>
<a href="#set-up">Set up</a>
<a href="#connections">Connections</a>
<a href="#first-messages">First messages</a>
</div>

## What you need {#what-you-need}

- An iPhone or iPad running iOS or iPadOS 18.0 or later.
- A LoRa radio flashed with **MeshCore companion firmware**.
- At least one other MeshCore user or repeater in range to talk to. LoRa radios do not use cell towers, so you need other radios on the same mesh settings.

<div class="callout"><p>SwiftMesh does not work on its own. It needs a MeshCore companion radio to send and receive anything.</p></div>

## Compatible radios {#compatible-radios}

SwiftMesh works with MeshCore companion radios. Common boards include Heltec, RAK and LilyGO devices. The MeshCore project keeps the authoritative, current list of supported hardware in its web flasher, so check there before you buy:

- [MeshCore web flasher](https://flasher.meshcore.io) lists supported devices and firmware builds.
- [MeshCore documentation](https://docs.meshcore.io) covers hardware, firmware types and network settings.
- [MeshCore on GitHub](https://github.com/meshcore-dev/MeshCore) has the firmware source and releases.

Choose the frequency band that matches your region (for example 915 MHz in the United States), and check your local rules for LoRa power and duty cycle.

**Firmware version:** firmware 1.19 or later is recommended. Some device settings in SwiftMesh, such as the buzzer, Bluetooth name, battery calibration, time zone and GPS, need it.

## Set up {#set-up}

<ol class="steps">
<li><strong>Flash companion firmware</strong>Use the MeshCore web flasher to install a <em>Companion</em> build for your board. Pick the Bluetooth or Wi-Fi companion variant, depending on how you want to connect.</li>
<li><strong>Install SwiftMesh</strong>Get SwiftMesh from the <a href="https://apps.apple.com/us/app/swiftmesh/id6816675638">App Store</a> on your iPhone or iPad.</li>
<li><strong>Power on the radio</strong>Make sure the radio is on and not already connected to another phone or app.</li>
<li><strong>Connect</strong>Open SwiftMesh, allow Bluetooth access when asked, then choose your radio from the list of devices it finds.</li>
<li><strong>Check radio settings</strong>Confirm frequency, bandwidth, spreading factor and coding rate match the network you want to join.</li>
<li><strong>Set your name</strong>Give your radio a name so other people can recognize you.</li>
</ol>

## Connections {#connections}

| Method | Works with | Notes |
|---|---|---|
| Bluetooth | iPhone, iPad | The usual way to connect a companion radio. |
| Wi-Fi | iPhone, iPad | Needs the Wi-Fi companion firmware and a radio on your local network. |
| USB | Mac | Supported when running SwiftMesh on a Mac. |

## First messages {#first-messages}

- **Share a channel.** To talk in a group, everyone needs the same channel. Share it from one radio and join it on the others.
- **Add contacts.** Direct messages work with contacts your radio has heard. Contacts appear after your radio hears them on the mesh.
- **Try the map.** Open the map to see nodes that share their location, and use line of sight to plan a link between two points.
- **Look at diagnostics.** The live packet monitor shows traffic your radio hears, which helps when something is not arriving.

Stuck? See the [FAQ and troubleshooting](faq.html) or [contact support](support.html).
