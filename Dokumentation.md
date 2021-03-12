# Environment
Wir verwenden für die Erstellung des Dokuments über die Produktvision Latex. Empfohlen wird hierfür die folgende Kombination:
* TexLive
* TexStudio
* Inkscape
* OS: Support für Windows/Linux im Team vorhanden

# Setup
## TexLive
Für die Installation von TexLive auf Windows findet sich hier ein Installer: [TexLive-Windows-Installer](http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe)

Für anderweitige Installationsmöglichkeiten siehe: [TexLive-Homepage](https://www.tug.org/texlive/)
## TexStudio
Die nötigen Installationsdateien für TexStudio finden sich hier: [TexStudio-Homepage](https://www.texstudio.org/) (Downloads)
## Inkscape
Für das Einbetten von .svg Dateien benötigen wir ausserdem noch Inkscape, welches sich hier herunterladen lässt: [Inkscape-Homepage](https://inkscape.org/release/inkscape-1.0.2/)
## Zusätzliche Fonts
* [Asap](https://www.1001fonts.com/asap-font.html)
* [Nimbus Mono](https://www.1001fonts.com/nimbus-mono-font.html)

Windows: Hierbei einfach die nötigen Files herunterladen, dann per Rechtsklick auf die .otf Datei "Installieren" auswählen.
## Besonderheiten
Damit die .tex Dateien auch korrekt kompiliert werden können sind folgende Zusätze nötig:
* Dokument mittels LuaLatex bauen (sollte ohnehin passieren, da MagicComment)
* Inkscape muss per PATH zu finden sein. ([see](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/), einfach den Installationsorder von Inkscape verlinken. Bspw. 'C:/Program Files/Inkscape/bin')
* ```--no-shell-escape``` Option dem build-Befehl hinzufügen ([see](https://tex.stackexchange.com/a/99476))

## Zusatz
* Glossar und Bibliographie erscheinen erst, nachdem sie per Tools->... kompiliert und anschliessend in die Hauptdatei eingebaut wurden.
* Für TexStudio lässt sich die Sprache für Spell Checks per Optionen->Settings->Language Check einstellen