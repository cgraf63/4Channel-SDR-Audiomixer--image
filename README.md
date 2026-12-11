# SHACK AUDIO MIXER – Image

Builds the ready-made SD card image for the [SHACK AUDIO MIXER](https://github.com/cgraf63/4Channel-SDR-Audiomixer) (Raspberry Pi 4 recommended, also Pi 5, 3 and Zero 2 W, 64 bit). The mixer code lives in the app repo and is cloned from there during the build.

## Building the image

GitHub: **Actions → Build image → Run workflow**.
- **Version**: optional, e.g. `0.1.0`. Left empty, the date is used.
- **Branch**: the branch of 4Channel-SDR-Audiomixer, normally `main`.

After about 20–40 minutes (arm64 runner, no emulation) the image is in the release **v&lt;version&gt;** of this repo, together with a `.sha256` and an `.info.txt` file. Pushing a tag `v0.1.0` starts the build as well.

Locally on Linux (as root; on x86 additionally `qemu-user-static`):

```bash
sudo ./build.sh --version 0.1.0
sudo ./build.sh --app /path/to/4Channel-SDR-Audiomixer   # local working copy instead of GitHub
```

## What is in the image

| File | Purpose |
|---|---|
| `build.sh` | downloads the base image (Raspberry Pi OS Lite), enlarges it, customises it in a chroot, shrinks it, packs it with xz |
| `files/customize.sh` | runs inside the image: calls `deploy/install.sh --image` of the mixer, test run, WiFi setup, service access, host name |
| `files/wifi-setup.py` | hotspot **AUDIOMIX-Setup** with a captive portal to choose the WiFi, watchdog when the WiFi is lost, WPA2 fallback, log `audiomix-log.txt` on the boot partition |
| `files/wifi-powersave-off.conf` | WiFi power saving off, otherwise the Pi responds only sporadically over WiFi |
| `files/audiomix-access.sh` | service access through `audiomix-access.txt` on the boot partition |

In the image, `/opt/audiomix` is a git checkout of 4Channel-SDR-Audiomixer. Updates therefore come later directly through **SYSTEM → Software update** in the web interface. A new image is only needed for changes to the system itself (WiFi setup, base OS).

## First start

1. Write the image with the **Raspberry Pi Imager** (*Use custom*), without customisation.
2. Connect the UMC404HD by USB and power up the Pi. With a network cable it continues directly. Without a cable the WiFi **AUDIOMIX-Setup** appears after about 1.5 minutes. Connect with your phone and choose your WiFi.
3. Open **http://audiomix.local:8080/** in the browser.

If a WiFi is saved but not in range, the hotspot opens again after 3 minutes. The mixer then keeps running at `http://10.42.0.1:8080/`.

Service access (SSH): SSH is always on, but nobody can log in until a user exists. Set one up in the mixer's web interface under **SYSTEM → SERVICE ACCESS (SSH)** (user name and password, possible once), then `ssh admin@audiomix.local`.

Alternatively, create a file `audiomix-access.txt` on the boot partition:

```
user=admin
password=MySecret123
```

On the next start the Pi creates the user (with sudo) and deletes the file.

The image system is taken from the MIC-VOICE-PROCESSOR image, which comes from the SHACK-SERVER image. Code comments and the build output are in German.
