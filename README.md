# Crossband

Virtual UniFi Protect devices for the PA gear you already have.

Crossband shows up in UniFi Protect as an **AI Speaker** or an **UP Siren PoE**, and plays
through ordinary IP paging speakers. Today that means anything that takes RTP multicast,
starting with Algo speakers. Pair the virtual speaker with any camera and that camera's
talk button speaks through your PA. Alarms, Arm Mode and Alarm Manager sounds play there
too.

- **Speaker**: camera talkback from the web UI and the app, alarm sounds, announcements,
  Test Sound, the volume slider
- **Siren**: Protect alarms and Arm Mode fire it; plays a built-in siren or any sound you upload
- **Web page**: devices, zones, a sound library, push-to-talk from a phone or browser, a live
  log, signed one-click updates (automatic if you want, or from a file with no internet)
- **Integration URL**: play a sound from a Protect alarm webhook, a script or another app
- Runs in Docker on a NAS, a Raspberry Pi or any Linux box

Not affiliated with or endorsed by Ubiquiti or Algo. UniFi and UniFi Protect are trademarks
of Ubiquiti Inc.; Algo is a trademark of Algo Communication Products Ltd. Crossband talks to
Protect the way Protect's own devices do, learned by studying how they work; a Protect
update can break it. Built and tested against Protect 7.3.

## Install

You need a Linux Docker host on the same network as Protect and the speakers (a NAS, a
Raspberry Pi, any Linux box), and one free IP address for Crossband plus one per extra
virtual device.

```
curl -fsSL https://github.com/wx4cwd/crossband-releases/releases/latest/download/crossband-install.tar.gz | tar xz
cd crossband/deploy
sh setup.sh
sudo docker compose up -d --build
```

There's also a ready-made image, `ghcr.io/wx4cwd/crossband` (amd64 and arm64, tagged by
version and `latest`). From 0.2.4 the install uses it: `sudo docker compose up -d` pulls
it, and `--build` builds from source instead.

Open `https://<that IP>`, accept the certificate warning, and set a password. Add devices
and zones on the page, then adopt them in Protect under **Devices**.

- The container uses macvlan, so the Docker host itself can't reach Crossband's IP; use
  another computer. On Synology, an adaptive load balancing bond breaks macvlan; set the
  bond to Active/Standby.
- Algo speakers: multicast receiver mode, Regular RTP. Opus works on payload type 120
  (8180 G2, firmware 5.7); for other models use **Opus Probe** on the zone, or G.722.

## Updates

**Settings > Updates** installs new releases from here, now or automatically at a set
hour. Each release also has a `crossband-<version>.update` file you can upload on that
page with no internet. Updates are signed; Crossband refuses anything else, and goes back
to the previous version if an update doesn't come up healthy.

## Integration

```
http://<ip>/api/v1/play?key=<API key>&sound=builtin:chime&zone=Zone%201
```

GET or POST, from a Protect alarm webhook or any script. The key is under
**Settings > Integration**.

## License

AGPL-3.0-or-later. Every release includes the full source in `crossband-install.tar.gz`.
