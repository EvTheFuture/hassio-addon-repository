# Snapcast add-on for Home Assistant

This add-on allows you to run a Snapcast server and/or client on Home Assistant to get synchronized audio in multiple rooms.

[Snapcast](https://github.com/badaix/snapcast) is a multiroom client-server audio player developed by [badaix](https://github.com/badaix), where all clients are time synchronized with the server to play perfectly synced audio. It is not a standalone player, but an extension that turns your existing audio player into a Sonos-like multiroom solution.

[Read more about Snapcast here](https://github.com/badaix/snapcast)

## Features
- Synchronized multiroom playback across all connected Snapcast clients.
- Spotify source via librespot (Spotify Connect). See [Spotify limitations](#spotify-limitations).
- AirPlay source via shairport-sync, so any audio from an iPhone, iPad or Mac can be streamed into Snapcast.
- Built-in Snapweb web interface for controlling clients and switching sources.
- The last selected source per group is remembered across restarts.

## Installation
- In the Home Assistant Apps Store, add the repository: https://github.com/EvTheFuture/hassio-addon-repository
- Search for Snapcast and install the app.
- Start the app.

Prebuilt images are available for `amd64` and `aarch64`.

## Web interface
When `enable_web` is on, the Snapweb interface is available on port 1780. Use the "Open Web UI" button on the add-on page, or browse to `http://<your-ha-ip>:1780/` directly.

Snapcast plays one source per client group at a time. To hear a given source, open Snapweb and set the group's source to the stream you want (for example AirPlay or Spotify). The selection is remembered across restarts. To follow whichever source is playing, see [Automatic source switching](#automatic-source-switching).

## Streaming from an Apple device (AirPlay)
With `enable_stream_airplay` on, the add-on advertises an AirPlay receiver on the network. Pick it from the AirPlay output picker on your iPhone, iPad or Mac and start playback, then set a client group's source to the AirPlay stream in Snapweb.

Discovery relies on mDNS, so the add-on runs on the host network. If the receiver does not appear on your device, make sure no other mDNS responder is conflicting on the network.

### AirPlay connects but there is no sound
If the song title shows up in Snapweb but everything is silent, the audio is most likely blocked by the network. The connection and the song title use TCP, but the audio is sent over UDP.

Try with the Apple device on the same network as Home Assistant. If that works, allow the following in the firewall between the two networks:

- Apple device to Home Assistant: TCP 5000 (`airplay_port`) and UDP 6001-6010
- Home Assistant to Apple device: UDP, all ports (used for timing)

A VPN on the Apple device or a guest Wi-Fi can cause the same problem.

## Automatic source switching
A Snapcast `meta` source plays whichever of its sources is active. Add this entry to `custom_streams`:

```
meta:///AirPlay/Spotify?name=Auto
```

Restart the add-on and set the client groups to `Auto` once in Snapweb. If several sources play at the same time, the first one in the list is used.

The names must match `airplay_name` and `librespot_name`, and both sources must be enabled. Otherwise the server cannot start.

## Custom sources
Each entry in `custom_streams` is a Snapcast source. They are added after the Spotify and AirPlay sources, in the order they are listed. Put a `meta` source last, since it can only use sources defined before it.

This example receives audio over TCP on port 4953:

```
tcp://0.0.0.0:4953?name=TCP
```

See the [Snapcast documentation](https://github.com/snapcast/snapcast/blob/develop/doc/configuration.md) for all source types.

## Spotify limitations
Spotify is phasing out the access that librespot depends on. On affected accounts, every track is skipped without any sound and the log shows:

```
error audio key 0 1
Unable to load key, continuing without decryption
```

This happens in all versions of librespot, so updating the add-on does not help. See [librespot issue 1649](https://github.com/librespot-org/librespot/issues/1649) for the current status.

As a workaround, play Spotify on an iPhone, iPad or Mac and send it to the AirPlay stream.

## Streaming from an Android device
Android has no built-in equivalent of AirPlay, but an app can send audio to the Snapcast server over TCP. [AriaCast](https://github.com/AriaCast/AriaCast-app) is a third-party app that captures the audio on the phone and supports Snapcast. It has not been tested with this add-on.

- The app adds its own stream to the server while it is connected, so nothing has to be configured in the add-on.
- If the server is not found automatically, add the IP address of Home Assistant by hand.
- If the phone is on another subnet, allow TCP port 1705 and TCP port 4953 to Home Assistant.
- Some apps, for example Spotify and YouTube Music, may block audio capture.

## Configuration
The following configuration options exist.

### Server
- `enable`: true|false. Enable the Snapcast server.
- `enable_web`: true|false. Enable the Snapweb web interface on port 1780.
- `enable_stream_librespot`: true|false. Enable the Spotify (librespot) source.
- `librespot_name`: The name of the Spotify stream as shown in Snapcast.
- `librespot_device_name`: The name to present in Spotify Connect.
- `librespot_initial_volume`: Initial volume, 0-100 percent.
- `librespot_bitrate`: Bitrate, one of 96, 160 or 320.
- `librespot_normalize`: true|false. Use Spotify volume normalization.
- `librespot_killall`: true|false. Terminate any other running librespot instances on start.
- `librespot_disable_audio_cache`: true|false. Do not cache downloaded audio to disk.
- `librespot_params`: Value passed to the librespot source params option.
- `librespot_extra_params`: Any extra parameters to send to librespot.
- `enable_stream_airplay`: true|false. Enable the AirPlay (shairport-sync) source.
- `airplay_name`: The name of the AirPlay stream as shown in Snapcast.
- `airplay_device_name`: The name shown in the AirPlay picker on your Apple device.
- `airplay_port`: RTSP listening port for shairport-sync. Default is 5000.
- `custom_streams`: List of additional Snapcast sources, one per entry. See [Custom sources](#custom-sources).

### Client
- `enable`: true|false. Enable the Snapcast client.
- `host`: Address of the Snapcast server to connect to.
- `port`: Control port of the Snapcast server. Leave empty for the default.
- `extra_params`: Any extra parameters to use when starting the client process.

## Support my work
[![buy-me-a-coffee](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/EvTheFuture)
