# Datenschutz in Yolkai

Yolkai hat keinen eigenen Server, keine Werbung, keine Telemetrie und keine automatischen Absturzberichte.
Es spricht nur mit Roblox und, für Updates, mit GitHub.

## Was auf deinem PC gespeichert wird

| Ort | Inhalt |
| --- | --- |
| `%APPDATA%\de.cyberfrodo.yolkai` | Accounts, Einstellungen, Verlauf, Startpläne, Logs, vorbereitete Client-Ordner |
| `%LOCALAPPDATA%\de.cyberfrodo.yolkai` | Zwischenspeicher der Oberfläche, gespeicherte Auswahlen, beobachtete Personen |
| `%LOCALAPPDATA%\Programs\Yolkai` | das Programm selbst |

Zu jedem Account gehören Name, Bild und die **Roblox-Anmeldung** (Cookie). Diese Anmeldung ist mit Windows DPAPI
verschlüsselt und nur mit deinem Windows-Benutzerkonto lesbar. Fehlt dieser Schutz, speichert Yolkai sie nicht.
Programme, die unter deinem Windows-Konto laufen, können den Schutz aufheben. Installiere deshalb nichts, dem du nicht traust.

Beim Deinstallieren bleiben die beiden Datenordner liegen, damit eine Neuinstallation deine Accounts wiederfindet.
Willst du alles entfernen, lösche sie danach selbst.

## Anmelden

**Account hinzufügen** öffnet ein eigenes Fenster, das nur `www.roblox.com` laden darf. Nach der Anmeldung übernimmt
Yolkai den Cookie, verschlüsselt ihn und löscht ihn aus dem Fenster. Dein Passwort liest und speichert Yolkai nicht.
Der Cookie wird nicht angezeigt und nicht ins Protokoll geschrieben.

## Was deinen PC verlässt

- **An Roblox:** was die jeweilige Funktion braucht, also Anmeldung, Spiele- und Nutzersuche, Status, Startticket.
- **An GitHub:** Kurz nach dem Start und danach alle sechs Stunden fragt Yolkai nach der neuesten Version. GitHub sieht
  dabei deine IP-Adresse und die Kennung „Yolkai“, aber keine Accountdaten. Geladen und installiert wird nur nach deinem Klick.

Accountliste und Anmeldungen gehen an niemanden sonst.

## Übernahme aus SUNDAY

Ist SUNDAY auf dem PC, kann Yolkai dessen Accounts nach einem Klick kopieren. Ohne Klick liest Yolkai dort nichts,
es prüft nur, ob die Datei vorhanden ist. SUNDAYs Daten bleiben unverändert.

## Zwischenablage

Yolkai liest sie nur, wenn du auf einen Knopf wie „Einfügen“ klickst, und schickt den Inhalt nirgendwohin.

## Logs weitergeben

Logs können Accountnamen, Pfade und deinen Windows-Benutzernamen enthalten. Sieh sie durch, bevor du sie teilst.
**Nie weitergeben:** `.ROBLOSECURITY`-Cookies, Passwörter und die Datei `yolkai-state.sqlite3`.
