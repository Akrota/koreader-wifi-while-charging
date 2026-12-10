<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Wi-Fi while charging for KOReader

**Keeps Wi-Fi on while your e-reader is plugged in.**<br>
No more interrupted downloads or AI requests.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-wifi-while-charging?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-wifi-while-charging/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-wifi-while-charging/releases/latest/download/wifiwhilecharging.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

## What it does

- **Stays connected.** KOReader normally turns Wi-Fi off after a few quiet minutes. While charging, it stays on.
- **Turns on by itself.** Optional, when you plug in.
- **Respects you.** If you turned Wi-Fi off by hand, it stays off.
- **Saves battery.** Once you unplug, everything works as usual.
- **English and German:** the plugin follows KOReader's language.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/network-menu.png" width="260" alt="Network menu with the new entry"><br><sub>Network menu with the new entry</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/modes.png" width="260" alt="The three modes"><br><sub>The three modes</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/how-it-works.png" width="260" alt="Help text"><br><sub>Help text</sub></td></tr>
</table>

</div>

<details>
<summary><b>All features in detail</b></summary>

Menu: gear → Network → **"Wi-Fi while charging"**, right below "Disable Wi-Fi connection when inactive". Three levels:

- **Off:** KOReader behaves as usual.
- **Keep Wi-Fi on** (default): while plugged in, Wi-Fi that is on stays on. It is never turned on by itself. The careful choice, e.g. on a power bank or a plane.
- **Keep Wi-Fi on and turn it on when plugged in:** in addition, Wi-Fi goes on shortly after you plug in. Good for home.

Wi-Fi is never turned on by itself
- if you turned it off by hand (until you turn it on yourself),
- if the [AirPlaneMode](https://github.com/kodermike/airplanemode.koplugin) plugin is installed and airplane mode is on.

Once you unplug, the normal rule applies again. You can always turn Wi-Fi off by hand.

</details>

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-wifi-while-charging/releases/latest/download/wifiwhilecharging.koplugin.zip) and unpack it. Older versions are under [Releases](../../releases).
2. Copy the folder **`wifiwhilecharging.koplugin`** into KOReader's `plugins` folder. On a Kobo that is `.adds/koreader/plugins/`.
3. Restart KOReader.

<details>
<summary><b>How it works</b></summary>

While plugged in, the e-reader does not fall asleep by itself (KOReader would turn Wi-Fi off then). The plugin uses KOReader's own switch for that. Closing the cover and the power button still work.

Also, every few minutes KOReader counts the data packets sent. While plugged in, the plugin reports "no reading" there, and KOReader skips turning Wi-Fi off. KOReader itself handles that case. If a KOReader update changes this internal spot, the plugin does not hook in and shows a note in its menu instead of crashing. Please open an [issue](../../issues) then.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh against ghosting, dark borders and a clock for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tone curve for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-by-panel view (fork of JorgeTheFox's plugin)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Double pages with detection (fork of KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Convert comics, PDF and EPUB to CBZ on the device</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic folders to series with volume numbers</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive as a cloud library</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoiler-free AI recap for books</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Guitar tabs and chords for e-ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Gesture for the ZenOS page browser</td></tr>
</table>

## Tested on

Kobo Libra Colour with KOReader 2026.07.1 and ZenOS.

## Who made this

The code was written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this project had the idea, tested the plugin on the Kobo and gave feedback, but did not write any code.

There is no warranty and no fixed support. Bug reports are welcome as an [issue](../../issues). Please attach the `crash.log` from the KOReader folder.

## License

[MIT](LICENSE)

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

KOReader schaltet das WLAN ab, wenn ein paar Minuten kaum Daten fließen (Einstellung „WLAN-Verbindung bei Inaktivität trennen“). Das spart Akku, unterbricht aber z. B. lange KI-Anfragen oder Downloads. Solange der E-Reader am Ladekabel hängt, verhindert dieses Plugin das. Auf Wunsch schaltet es das WLAN beim Einstecken auch ein.

### Was es kann

Menü: Zahnrad → Netzwerk → **„WLAN beim Laden“**, direkt unter „WLAN-Verbindung bei Inaktivität trennen“. Drei Stufen:

- **Aus:** KOReader verhält sich wie immer.
- **WLAN anlassen** (Standard): Am Ladekabel bleibt ein eingeschaltetes WLAN an. Von selbst eingeschaltet wird es nie. Die vorsichtige Wahl, z. B. an der Powerbank oder im Flugzeug.
- **WLAN anlassen und beim Einstecken einschalten:** Zusätzlich geht das WLAN kurz nach dem Einstecken an. Gut für zu Hause.

Nie von selbst eingeschaltet wird das WLAN,
- wenn du es von Hand ausgeschaltet hast (bis du es selbst wieder einschaltest),
- wenn das Plugin [AirPlaneMode](https://github.com/kodermike/airplanemode.koplugin) installiert und der Flugmodus an ist.

Ziehst du das Kabel ab, gilt wieder die normale Regel. Ausschalten von Hand geht immer.

### Wie es funktioniert

Am Ladekabel schläft der E-Reader nicht von selbst ein (dabei würde KOReader das WLAN ausschalten). Dafür nutzt das Plugin KOReaders eigenen Schalter. Hülle zuklappen und Einschaltknopf wirken weiter.

Außerdem zählt KOReader alle paar Minuten die gesendeten Datenpakete. Am Ladekabel meldet das Plugin dort „keine Messung“, dann überspringt KOReader das Abschalten. Diesen Fall sieht KOReader selbst vor. Ändert ein KOReader-Update diese interne Stelle, hängt sich das Plugin nicht ein und zeigt im Menü einen Hinweis, statt abzustürzen. Dann bitte ein [Issue](../../issues) anlegen.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
