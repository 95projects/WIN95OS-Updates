# WIN95OS-Updates

**English / Deutsch**

Update source for [Win95OS](https://github.com/95projects/WIN95OS).
Win95OS reads these files itself; there is nothing to download by hand.

Update-Quelle für [Win95OS](https://github.com/95projects/WIN95OS).
Win95OS liest diese Dateien selbst; von Hand herunterzuladen ist hier nichts.

## Use / Benutzen

Win95OS v0.3.1 or newer: Control Panel → Updates → **Open update program** →
View → Check for updates. This source is the default. Win95OS searches only
when you start it, and nothing is installed without your confirmation.

Ab Win95OS v0.3.1: Systemsteuerung → Updates → **Update-Programm öffnen** →
Ansicht → Nach Updates suchen. Diese Quelle ist voreingestellt. Win95OS sucht
nur, wenn du es anstößt, und ohne deine Bestätigung wird nichts eingespielt.

Older versions need `win95os-update.zip` from the
[release](https://github.com/95projects/WIN95OS/releases) once. A new Linux
image is not here either, only in the release.

Ältere Versionen brauchen einmal `win95os-update.zip` aus dem
[Release](https://github.com/95projects/WIN95OS/releases). Auch ein neues
Linux-Abbild gibt es nicht hier, sondern nur im Release.

## Signature / Signatur

`UPDATE.SIG` is signed. Win95OS checks it against the certificate built into
the system and says so if a file was changed or is not signed.

`UPDATE.SIG` ist signiert. Win95OS prüft sie gegen das eingebaute Zertifikat
und sagt es, wenn eine Datei verändert wurde oder nicht signiert ist.

## No guarantee / Ohne Gewähr

There is no guarantee that an update installs or runs on every system. If
writing a boot file or the kernel fails, the system may not start afterwards.
A backup beforehand avoids data loss.

Es gibt keine Garantie, dass ein Update auf jedem System installiert wird oder
danach läuft. Misslingt das Schreiben einer Bootdatei oder des Kernels, startet
das System danach eventuell nicht mehr. Eine Sicherung vorher verhindert
Datenverlust.

## Source code and license / Quellcode und Lizenz

Source code, licenses and issues / Quellcode, Lizenzen und Issues:
[95projects/WIN95OS](https://github.com/95projects/WIN95OS)

MPL-2.0; third-party parts / Fremdteile:
[HERKUNFT.md](https://github.com/95projects/WIN95OS/blob/main/HERKUNFT.md).
Pull requests are not accepted. / Pull Requests werden nicht angenommen.
