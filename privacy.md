---
layout: page
title: Privacy Policy
description: "How SwiftMesh handles your data: it stays on your device and your radio unless you turn on a feature that uses the internet."
---

# SwiftMesh Privacy Policy

Effective December 11, 2026

SwiftMesh is an app for MeshCore radio networks. It talks to your own MeshCore
radio over Bluetooth or your local Wi-Fi network. The developer of
SwiftMesh runs no servers and receives no data from the app.

## What stays on your device

Your messages, contacts, channels, node photos, map tracks, settings and
diagnostics logs are stored on your iPhone or iPad and on your MeshCore
radio. They are not sent to the developer. If you remove a
device in SwiftMesh, its messages, contacts and channels are deleted from the
app.

## What goes over the radio

Anything you send through SwiftMesh, such as messages, your node's name and
adverts, and your location if you choose to share it, is sent by your radio
over the MeshCore network. Other people's radios within range, and radios that
repeat the message, can receive it. Channel and direct messages are encrypted
by MeshCore; adverts, your node name and any location in an advert are not.
Location sharing is off unless you turn it on.

## Optional features that use the internet

These are off until you turn them on, and they send data only to the service
you choose:

- **MeshCore MQTT network (packet logger).** Sends the packets your radio hears,
  your node's public key, name, model and firmware version, and a region code
  to the public MeshCore broker you select (for example LetsMesh). That
  broker's own privacy policy applies.
- **Mesh-wide traffic.** If you turn on Show Mesh-Wide Traffic (Map
  Options, off by default), then while the Map is open SwiftMesh connects to
  the source you choose and receives packets other observers heard, to draw
  their paths. It never sends your radio's packets or your position to the
  feed, but connecting does send some things, and they differ by source:
  - *Comchan's free public feed* (mqtt.comchan.net, the default, over TLS):
    the shared login Comchan publishes, a random connection ID made fresh
    each time, your IP address, and the regions you ask for (the airport
    codes you typed, or every region if you left that empty). Nothing in
    this identifies your radio.
  - *Your own broker*: the address, login and regions you enter. The
    password is kept in the Keychain. If you turn off TLS, the login and the
    packets cross the network unencrypted; SwiftMesh warns you when you do.
  - *Your MeshCore MQTT network broker*: SwiftMesh signs in as your node, so
    the broker sees your node's public key (a lasting identifier of your
    radio, the same one the packet logger uses), a short token your radio
    signs that is valid for 24 hours, your IP address, and the region set in
    that broker's settings. The private key never leaves the radio.

  The regions you ask for say what you're interested in, not where you are.
  Received packets stay in memory for up to 30 minutes (at most 1,500) and
  are dropped when you turn the option off, change the source or quit the
  app; they are never saved or sent out over your radio. What a broker keeps
  about your connection is up to it; the chosen broker's own privacy policy
  applies.
- **MQTT (Home Assistant).** Sends your node's status to the MQTT broker you
  configure, usually your own.
- **TAK Gateway.** Sends node positions and messages to the TAK server or local
  network address you configure.

## Services SwiftMesh uses to work

- **Maps.** Map tiles come from Apple Maps and the U.S. Geological Survey
  (USGS). Requesting tiles tells those services which area you are viewing.
- **Line of sight.** When you tap Analyze Line of Sight, SwiftMesh sends your
  current location, the other node's location and points on the path between
  them to Open-Meteo's elevation service (open-meteo.com) to get terrain
  heights. Open-Meteo says its server logs may contain these coordinates and
  your IP address, are not linked to your identity or shared, and are deleted
  after 90 days. Nothing is sent unless you tap Analyze.
- **MeshCore map for paths.** If you turn on Use MeshCore Map for Paths
  (Map Options, off by default), SwiftMesh downloads the public list of
  repeaters from the official MeshCore map (map.meshcore.io) about once a
  week. It only downloads: nothing about you or your radio is sent, apart
  from the ordinary request (which includes your IP address). The filtering
  to repeaters near you happens on your device.
- **Place names, translation and Mesh Analysis.** These use Apple's services,
  some of which run on your device. Apple's privacy policy applies.

## Location

SwiftMesh asks for your location only to show you on the map, share your
position on the mesh when you choose, check line of sight, and record coverage
while wardriving. Wardriving can continue with the screen off while a session
is running. Your location is not sent to the developer. It is sent to
Open-Meteo when you analyze line of sight, and to the services you turn on
above, as described in those sections.

## Reporting a problem

If you use **Report a Problem**, SwiftMesh prepares an email with your app and
system versions, your connected node's name, model and firmware, and a
diagnostics log of recent radio activity. Nothing is sent until you review the
email and send it yourself.

## Tracking and advertising

SwiftMesh has no advertising, no analytics and no tracking, and it doesn't
share data with data brokers.

## Children

SwiftMesh isn't directed at children under 13.

## Changes

If this policy changes, the new version will be posted here with a new
effective date.

## Contact

Questions about privacy: jim@bubbleheaddesigns.com
