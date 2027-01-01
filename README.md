# Yolkai

Mehrere Roblox-Accounts verwalten und bis zu sechs Clients gleichzeitig starten, für Windows 10 und 11 (64 Bit).

**[Neueste Version herunterladen](https://github.com/Cyber-Frodo/Yolkai-Releases/releases/latest)**

> [!IMPORTANT]
> Yolkai ist ein privates Projekt und **kein Produkt von Roblox oder SUNDAY**. Roblox unterstützt mehrere Clients
> gleichzeitig nicht offiziell. Eine Roblox-Aktualisierung kann das jederzeit unmöglich machen. Du benutzt Yolkai auf eigenes Risiko,
> halte dich an die Regeln von Roblox und des jeweiligen Spiels.

## Installieren

1. Unter [Releases](https://github.com/Cyber-Frodo/Yolkai-Releases/releases/latest) `Yolkai-Setup-….exe` laden und starten. Adminrechte sind nicht nötig.
2. Das Setup ist **nicht digital signiert**, Windows kann deshalb warnen. Prüfe vorher, ob die Datei von hier stammt.
   Ihre SHA-256-Prüfsumme steht in `SHA256SUMS.txt`, deine zeigt dieser Befehl in der PowerShell:

   ```powershell
   Get-FileHash .\Yolkai-Setup-*.exe
   ```

3. Yolkai aus dem Startmenü starten und unter **Accounts** einen Roblox-Account anmelden.

Du brauchst außerdem Roblox von [roblox.com](https://www.roblox.com/download), nicht aus dem Microsoft Store, und die
WebView2-Laufzeit von Microsoft. Fehlt WebView2, bietet das Setup den Download an.

## Updates

Yolkai sieht nach dem Start hier nach, ob es eine neue Version gibt. Installiert wird nur, wenn du klickst. Accounts und
Einstellungen bleiben. Du kannst ein neueres Setup auch von Hand über das alte installieren.

## Deine Daten

Accounts liegen nur auf deinem PC, die Anmeldungen sind mit dem Windows-Schutz deines Benutzerkontos verschlüsselt.
Es gibt keinen Yolkai-Server und keine Telemetrie. Beim Erkunden von Servern liest Yolkai die Spielerliste aus den Fenstern der
erkundenden Clients, diese Bilder bleiben im Arbeitsspeicher. Alles Weitere steht in [PRIVACY.md](PRIVACY.md).

**Gib nie deinen `.ROBLOSECURITY`-Cookie weiter**, auch nicht an jemanden, der dir bei Yolkai helfen will.

## Deinstallieren

Über die Windows-Einstellungen. Deine Accounts bleiben dabei gespeichert. Sollen sie auch weg, lösche danach
`%APPDATA%\de.cyberfrodo.yolkai` und `%LOCALAPPDATA%\de.cyberfrodo.yolkai`.

## Herkunft und Lizenz

Yolkai ist eine veränderte Fassung von [SUNDAY Launcher](https://github.com/SadinKai/SUNDAY) von SADINKAI, der seinerseits
auf [Fleet](https://github.com/Toluwer/Fleet) zurückgeht. Alle stehen unter der MIT-Lizenz, siehe [LICENSE](LICENSE) und
[NOTICE.md](NOTICE.md). Weder SADINKAI noch die Autoren von Fleet unterstützen oder prüfen Yolkai.

Dieses Repository enthält nur fertige Setups, Prüfsummen und Texte. Die Lizenzen aller enthaltenen Bibliotheken liegen nach der
Installation im Ordner `Lizenzen`.
