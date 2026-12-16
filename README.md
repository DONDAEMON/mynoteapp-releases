# MyNoteApp – Downloads

Verschlüsselte Notiz-App für mehrere Rechner mit gemeinsamem NAS-Ordner – ohne Cloud.
Hier liegen nur die **fertigen, signierten Versionen**. Von hier holen sich installierte Rechner
auch ihre automatischen Updates.

## Installieren – eine Datei herunterladen und starten

> **Zeigt ein Link „Not Found“?** Dann hat der Herausgeber noch keine Version veröffentlicht
> (unter [Releases](https://github.com/dondaemon/mynoteapp-releases/releases) ist noch nichts zu sehen).
> Die Links funktionieren automatisch, sobald die erste Version da ist.

Gebraucht werden **Google Chrome oder Microsoft Edge** und **Python 3**
(unter Windows bietet die Installation an, Python automatisch einzurichten). Ein GitHub-Konto ist nicht nötig.

**Windows**
1. **[MyNoteApp-Installieren-Windows.cmd](https://github.com/dondaemon/mynoteapp-releases/releases/latest/download/MyNoteApp-Installieren-Windows.cmd)** herunterladen
   (fragt der Browser nach, *Beibehalten* wählen).
2. Doppelklicken. Warnt Windows: *Weitere Informationen → Trotzdem ausführen*.
3. Fragen mit Enter bestätigen. Fertig – Symbol **MyNoteApp** auf dem Desktop.

**Ubuntu, Debian, Linux Mint**
1. **[MyNoteApp-Linux.deb](https://github.com/dondaemon/mynoteapp-releases/releases/latest/download/MyNoteApp-Linux.deb)** herunterladen.
2. Doppelklicken und *Installieren* wählen – oder im Terminal: `sudo apt install ./MyNoteApp-Linux.deb`
3. Fertig – Eintrag **MyNoteApp** im Anwendungsmenü.

**Anderes Linux**
1. **[MyNoteApp-Installieren-Linux.sh](https://github.com/dondaemon/mynoteapp-releases/releases/latest/download/MyNoteApp-Installieren-Linux.sh)** herunterladen.
2. Im Terminal im Download-Ordner: `sh MyNoteApp-Installieren-Linux.sh`
3. Fertig – Eintrag **MyNoteApp** im Anwendungsmenü.

Die Installationsdatei lädt die neueste Version, **prüft deren Signatur** und installiert ohne Admin-Rechte.
Erneut ausgeführt, aktualisiert sie eine bestehende Installation.
Alternativ: unter [Releases](https://github.com/dondaemon/mynoteapp-releases/releases/latest) die ZIP-Datei laden, entpacken, `install.cmd` bzw. `sh install.sh`.

## Einrichten

- **Erster Rechner:** *Neuen Arbeitsbereich anlegen* → Sie sind Admin. Den **Wiederherstellungscode**
  ausdrucken und sicher aufbewahren. Dann *Einstellungen → NAS-Ordner wählen…* und unter
  *Benutzer verwalten…* die Kollegen anlegen (jeder erhält einen Einmal-Code).
- **Weitere Rechner:** *Mit bestehendem NAS-Ordner verbinden* → denselben Ordner wählen → eigenen Namen,
  Einmal-Code und neues Passwort eingeben.

## Updates

Laufen automatisch: Die App sucht bei jedem Start nach einer neuen Version. Unten rechts erscheint dann
**„Neue Version … ist bereit“ → Jetzt installieren**. Installiert wird nur, was mit dem Schlüssel des
Herausgebers signiert ist.

Ausführliche Anleitung: Datei `LIESMICH.txt` bzw. `README.md` im ZIP.
