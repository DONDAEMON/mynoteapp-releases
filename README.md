# MyNoteApp – Downloads

Verschlüsselte Notiz-App für mehrere Rechner mit gemeinsamem NAS-Ordner – ohne Cloud.
Hier liegen nur die **fertigen, signierten Versionen**. Von hier holen sich installierte Rechner
auch ihre automatischen Updates.

## Herunterladen

**[→ Neueste Version](../../releases/latest)** – dort die Datei `MyNoteApp-<version>.zip` herunterladen.
(Die Datei `manifest.json` daneben ist die Signatur für die automatischen Updates und wird nicht gebraucht.)

## Installieren

Gebraucht werden **Google Chrome oder Microsoft Edge** und **Python 3** (unter Windows bietet die
Installation an, es automatisch einzurichten).

**Windows**
1. ZIP entpacken (Rechtsklick → *Alle extrahieren…*).
2. **`install.cmd`** doppelklicken. Warnt Windows: *Weitere Informationen → Trotzdem ausführen*.
3. Fragen mit Enter bestätigen. Fertig – Symbol **MyNoteApp** auf dem Desktop.

**Linux**
```bash
unzip MyNoteApp-*.zip -d MyNoteApp && cd MyNoteApp && sh install.sh
```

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
