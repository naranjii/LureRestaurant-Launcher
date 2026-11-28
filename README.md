# Lure Restaurant

Co-op cooking for the end of the world: lure monsters with your food, then make them the menu. The world has ended. Fortunately, you're still open.

This repository hosts the downloadable Windows builds. Get the latest one from **[Releases](../../releases/latest)**.

## Install

1. Download `LureRestaurant-v<version>.zip` from the latest release.
2. Unzip the whole folder anywhere.
3. Run `LureRestaurant.exe` inside it.

Windows may warn about an unrecognised app the first time: choose **More info → Run anyway**.

## Updates

You only download the game once. When a new version is out, the start menu shows it under the Host / Join buttons: click **Update now** and the game downloads it, restarts and is up to date. Your settings are kept.

Everyone in a session needs the same version. A different version is refused with a "Different game version" message.

## Play with friends

**Same network (LAN):** one player clicks **Host**. The others type the host's LAN address and click **Join**.

**Over the internet with [Tailscale](https://tailscale.com):**

1. Everyone installs Tailscale and joins the same tailnet (the host can share their machine with friends).
2. The host clicks **Host**, then opens **Esc → Session** to see and copy their `100.x.y.z:7777` address.
3. Friends paste that into **Address** and click **Join**.

If friends can't connect, allow `LureRestaurant.exe` through Windows Firewall on the host (UDP port 7777).

## Handy

| Key | Action |
| --- | --- |
| Esc | Menu: Session (addresses, **Unstuck**, leave), Controls, settings |
| Enter | Ring the bell and open |
| hold V | Talk (proximity voice) |

Stuck in a wall or fell through the floor? **Esc → Session → Unstuck** puts you back at the nearest spawn.
