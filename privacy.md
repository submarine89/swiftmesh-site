---
layout: page
title: Privacy Policy
description: "How SwiftMesh handles your data: it stays on your device and your radio unless you turn on a feature that uses the internet."
---

# SwiftMesh Privacy Policy

Updated December 15, 2026 for SwiftMesh 1.0.2

SwiftMesh connects to MeshCore radios. The developer does not operate a
server that collects your mesh traffic. Some features contact other services,
and you can choose to send a problem report.

## What stays on your devices

SwiftMesh stores messages, contacts, channels, map tracks, settings and
diagnostic logs locally on your iPhone, iPad or Mac. Your radio also keeps
its own data. Widgets and a paired Apple Watch can display information from
the app. Removing a radio profile in SwiftMesh removes its messages,
contacts and channels from the app.

Catch Me Up and Shorten Draft process text on your device. Catch Me Up
selects excerpts from unread messages. Shorten Draft proposes changes
for you to review before replacing your text.

## Backups

New app backups are encrypted with a password you supply. They can contain
data across radio profiles, including conversations, scheduled messages,
contacts, waypoints, location tracks and radio logs. You choose where to
save the file. A storage provider such as iCloud Drive may sync the file to
other devices. Keep your password separate from the backup.

Restoring replaces local app data across profiles. Restored schedules stay
on hold until you schedule the messages again. An older backup without a
schedule clears the existing queue. Previously exported plain JSON files
remain readable without a password. Deleting data from the app does not
delete copies you exported.

## What goes over the radio

MeshCore encrypts channel and direct text messages. Radios that share a
channel key can read messages on that channel. Adverts, node names and
locations included in adverts can be received in the clear. You choose
whether to share a location.

**Nearby photos and voice clips.** SwiftMesh uses the microphone when
you record a clip. A contact can request a photo or voice clip you offer.
You approve each transfer. Other radios in range can receive the request,
a public key prefix and the approved media. SwiftMesh cannot verify the
requester's identity from a key prefix alone. Only share content you are
comfortable broadcasting.

## Local API on Mac

If you enable the local API, clients with its access token can request
status and send messages through your radio. By default the service is
available only on your Mac. Allowing network access exposes the service
to other devices on your network. It uses plain HTTP, so others on that
network may see the token and traffic. Use only on a trusted network.

## Optional features that use the internet

These integrations are off until you enable them. Each operator controls
what it retains.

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

- **Link previews.** SwiftMesh can contact websites and image hosts to
  preview links in messages you send. Previews of received links are off
  by default. Turning them on allows requests for links other people send
  you. Sites can see your IP address and the requested resource.
- **Maps.** Map tiles come from Apple Maps and the U.S. Geological Survey
  (USGS). Requesting tiles tells those services which area you are viewing.
- **Line of sight.** When you tap Analyze Online, SwiftMesh sends your
  current location, the other node's location and points on the path between
  them to Open-Meteo's elevation service (open-meteo.com) to get terrain
  heights. Open-Meteo says its server logs may contain these coordinates and
  your IP address, are not linked to your identity or shared, and are deleted
  after 90 days. See [Open-Meteo’s privacy terms](https://open-meteo.com/en/terms).
- **MeshCore map for paths.** If you turn on Use MeshCore Map for Paths
  (Map Options, off by default), SwiftMesh downloads the public list of
  repeaters from the official MeshCore map (map.meshcore.io) about once a
  week. It only downloads: nothing about you or your radio is sent, apart
  from the ordinary request (which includes your IP address). The filtering
  to repeaters near you happens on your device.
- **Place names, translation and Mesh Analysis.** These use Apple's services,
  some of which run on your device. Apple's privacy policy applies.

## Location

SwiftMesh uses location to show your position, estimate distance, check
line of sight, record coverage and share a position when you choose.
Enabling route origins lets SwiftMesh save your device’s location for
route history and nearby node retention while connected. Turning it off
stops new origins from being saved. Clear the radio’s route history to
remove saved origins. Wardriving can continue with the screen off while a session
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
