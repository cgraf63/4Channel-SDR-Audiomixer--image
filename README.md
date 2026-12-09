# SHACK AUDIO MIXER – Image

Baut das fertige SD-Karten-Image für den [SHACK AUDIO MIXER](https://github.com/cgraf63/4Channel-SDR-Audiomixer) (Raspberry Pi 4 empfohlen, auch Pi 5, 3 und Zero 2 W, 64 Bit). Der Code des Mixers liegt im App-Repo und wird beim Bau von dort geklont.

## Image bauen

GitHub: **Actions → Image bauen → Run workflow**.
- **Version**: optional, z. B. `0.1.0`. Leer lassen ergibt das Datum.
- **Branch**: der Branch von 4Channel-SDR-Audiomixer, normalerweise `main`.

Nach etwa 20–40 Minuten (arm64-Runner, ohne Emulation) liegt das Image im Release **v&lt;version&gt;** dieses Repos, zusammen mit einer `.sha256`- und einer `.info.txt`-Datei. Ein Tag `v0.1.0` löst den Bau ebenfalls aus.

Lokal unter Linux (root; auf x86 zusätzlich `qemu-user-static`):

```bash
sudo ./build.sh --version 0.1.0
sudo ./build.sh --app /pfad/zu/4Channel-SDR-Audiomixer   # lokale Arbeitskopie statt GitHub
```

## Was im Image steckt

| Datei | Zweck |
|---|---|
| `build.sh` | Basis-Image (Raspberry Pi OS Lite) laden, vergrössern, im chroot anpassen, verkleinern, mit xz packen |
| `files/customize.sh` | läuft im Image: ruft `deploy/install.sh --image` des Mixers auf, Probelauf, WLAN-Einrichtung, Service-Zugang, Hostname |
| `files/wifi-setup.py` | Hotspot **AUDIOMIX-Setup** und Captive Portal für die WLAN-Wahl, Wächter bei WLAN-Verlust, WPA2-Fallback, Protokoll `audiomix-log.txt` auf der Boot-Partition |
| `files/wifi-powersave-off.conf` | WLAN-Stromsparen aus, sonst ist der Pi im WLAN nur sporadisch erreichbar |
| `files/audiomix-access.sh` | Service-Zugang über `audiomix-access.txt` auf der Boot-Partition |

`/opt/audiomix` ist im Image eine Git-Kopie von 4Channel-SDR-Audiomixer. Updates kommen deshalb später direkt über **SYSTEM → Software-Update** in der Oberfläche. Ein neues Image braucht es nur für Änderungen am System selbst (WLAN-Einrichtung, Basis-OS).

## Erster Start

1. Das Image mit dem **Raspberry Pi Imager** schreiben (*Eigenes Image verwenden*), ohne Anpassungen.
2. UMC404HD per USB anschliessen, Pi einschalten. Mit Netzwerkkabel geht es direkt weiter. Ohne Kabel erscheint nach etwa 1,5 Minuten das WLAN **AUDIOMIX-Setup**. Mit dem Handy verbinden und dein WLAN wählen.
3. Im Browser **http://audiomix.local:8080/** öffnen.

Ist ein WLAN gespeichert, aber nicht erreichbar, öffnet der Hotspot nach 3 Minuten wieder. Der Mixer läuft dann unter `http://10.42.0.1:8080/` weiter.

Service-Zugang (SSH): auf der Boot-Partition eine Datei `audiomix-access.txt` anlegen:

```
user=admin
password=MeinGeheimnis123
```

Beim nächsten Start legt der Pi den Benutzer an (mit sudo), schaltet SSH ein und löscht die Datei. Danach: `ssh admin@audiomix.local`.

Das Image-System ist vom MIC-VOICE-PROCESSOR-Image übernommen, dieses vom SHACK-SERVER-Image.
