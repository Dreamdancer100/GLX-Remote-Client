🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Client

### Hilfe am eigenen PC, ohne lange Erklärungen.

*Einmal installieren, und eine Vertrauensperson mit GLX Remote Windows kann dir jederzeit direkt auf deinem Bildschirm helfen.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Kostenlos-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Neueste Version: [Releases](../../releases/latest)  
👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de/product/glx-remote-client/)

---

## 📖 Über GLX Remote Client

### Hilfe holen, ohne lange zu erklären

Du kommst am PC nicht weiter? Mit GLX Remote Client kann dir eine vertraute Person, die GLX Remote Server nutzt, direkt auf deinem Bildschirm helfen. Du nennst ihr deine GLX-ID und dein Passwort, klickst auf Erlauben, und sie sieht und steuert deinen PC, bis das Problem gelöst ist.

### Immer bereit, ohne zu stören

GLX Remote Client wird einmal installiert und wartet dann leise unten im Infobereich neben der Uhr. Deine GLX-ID und dein Passwort bleiben gleich, bis du selbst ein neues Passwort erstellst. So kann dir dein Helfer beim nächsten Mal noch schneller helfen.

Auf Wunsch startet GLX Remote Client mit Windows. Für deine eigenen Rechner kannst du ein festes Passwort für den unbeaufsichtigten Zugriff festlegen, dann ist keine Bestätigung nötig.

### Du behältst den Überblick

Während der Hilfe zeigt ein Infofenster, wer verbunden ist: Name, PC, GLX-ID und die Dauer der Sitzung. Dort kannst du chatten, über dein Mikrofon mit dem Helfer sprechen, ihm eine Datei oder einen Screenshot schicken und die Verbindung mit einem Klick trennen.

Dateien, die dir dein Helfer schickt, landen in Downloads\GLX Remote. Den Ordner kannst du in den Einstellungen ändern.

### Sicher

Ohne dein Passwort kommt niemand auf deinen PC. Jede Verbindung musst du bestätigen, außer du hast selbst ein festes Passwort für den unbeaufsichtigten Zugriff eingerichtet. Nach fünf falschen Passwörtern sperrt GLX Remote weitere Versuche für einige Minuten.

### Einfach gehalten

GLX Remote Client läuft im GLX-Design, auf Deutsch und Englisch, mit wenigen, klaren Einstellungen. Neue Versionen findet das Programm selbst und installiert sie auf Wunsch mit einem Klick.

### Verbindung im Netzwerk und über das Internet

Im selben Netzwerk, zum Beispiel zu Hause oder im Büro, funktioniert die Hilfe schon heute direkt von PC zu PC.

Über das Internet, also wenn dein Helfer an einem anderen Ort sitzt, läuft die Verbindung über den GLX-Server.

---

## 📸 Überblick & Screenshots

### 1️⃣ Hauptfenster

<p align="center"><img src="screenshots/01.png" alt="Hauptfenster" width="850"></p>

### 2️⃣ Ansicht 2

<p align="center"><img src="screenshots/02.png" alt="Ansicht 2" width="850"></p>

### 3️⃣ Ansicht 3

<p align="center"><img src="screenshots/03.png" alt="Ansicht 3" width="850"></p>

### 4️⃣ Ansicht 4

<p align="center"><img src="screenshots/04.png" alt="Ansicht 4" width="850"></p>

---

## ✨ Funktionen

- 🚀 **Hilfe ohne lange Erklärungen:** Nenne deinem Helfer deine GLX-ID und dein Passwort, klicke auf Erlauben, und er sieht und steuert deinen PC, bis das Problem gelöst ist.
- 🧩 **Immer bereit, nie im Weg:** Läuft still im Infobereich neben der Uhr und kann mit Windows starten.
- ⚙️ **Feste GLX-ID und Passwort:** ID und Passwort bleiben gleich, bis du selbst ein neues Passwort erzeugst, so geht die nächste Hilfe noch schneller.
- 🔒 **Infofenster während der Sitzung:** Zeigt Name, PC, GLX-ID und Dauer des Helfers, damit du immer weißt, wer verbunden ist.
- 📂 **Chat und Sprache:** Schreibe Nachrichten oder sprich über dein Mikrofon mit deinem Helfer, ganz ohne Telefon.
- ⚡ **Dateien und Screenshots senden:** Schicke deinem Helfer eine Datei oder einen Screenshot; empfangene Dateien landen in Downloads\GLX Remote (änderbar).
- 🎨 **Unbeaufsichtigter Zugriff auf eigene PCs:** Lege ein festes Passwort fest und verbinde dich mit deinen eigenen Computern, ohne dass jemand auf Erlauben klicken muss.
- 🌍 **Von Haus aus sicher:** Kein Zugriff ohne dein Passwort, jede Verbindung wird bestätigt, und fünf falsche Passwörter sperren weitere Versuche.
- 🛠️ **Heimnetz und Internet:** Direkte Verbindung im selben Netzwerk, verschlüsselt über den GLX-Server im Internet.
- 📊 **Für immer kostenlos:** Keine Lizenz, keine Werbung. GLX-Design, Deutsch und Englisch, Updates mit einem Klick.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

### 🔗 Wer steuert, wer empfängt

Gesteuert wird immer von **GLX Remote Windows** aus. Alle anderen Programme der Gruppe sind Empfänger: Sie zeigen eine GLX-ID und ein Passwort, fragen vor jeder Verbindung nach und lassen sich dann sehen und bedienen.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(Helfer)"]
    W -- steuert --> W2["🖥️ GLX Remote Windows<br/>auf einem anderen PC"]
    W -- steuert --> C["💻 GLX Remote Client<br/>(installiert)"]
    W -- steuert --> Q["⚡ GLX Remote Quick<br/>(ohne Installation)"]
    W -- steuert --> A["📱 GLX Remote Android<br/>(Handy, Tablet)"]
    W -- steuert --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX-Server<br/>GLX Remote Vermittlung"]) -. reicht übers Internet durch .- W
```

| Programm | Gerät | Rolle |
|---|---|---|
| **GLX Remote Windows** | Windows 10 und 11 | **Steuert** andere Geräte und kann selbst Hilfe bekommen |
| **GLX Remote Client** | Windows | **Empfängt**, einmal installiert, wartet im Infobereich |
| **GLX Remote Quick** | Windows, eine einzelne EXE | **Empfängt**, ohne Installation, neues Passwort für jede Sitzung |
| **GLX Remote Android** | Android-Handy und Tablet ab Android 6 | **Empfängt**, Bild und Chat, Steuerung per Bedienungshilfe |
| **GLX Remote Android TV** (App „GLX Remote TV“) | Android TV, Google TV, Fire TV ab Android 6 | **Empfängt**, mit Fernbedienung im Sitzungsfenster des Helfers |
| GLX-Server (GLX Remote Vermittlung) | Server | Vermittelt Verbindungen übers Internet und reicht die Ende-zu-Ende verschlüsselten Daten nur durch |

- Im selben Netzwerk verbinden sich die Geräte **direkt**, übers Internet über den **GLX-Server**.
- GLX Remote Windows und GLX Remote Client lassen sich zusätzlich mit einer **GLX Cloud** verknüpfen. Verwalter der Cloud steuern den PC dann direkt im Webbrowser (zum Beispiel im GLX Browser, in Chrome, Edge oder Firefox).
- Installierte Version und Quick teilen sich auf einem PC dieselbe GLX-ID. Startet die installierte Version, beendet sie ein laufendes Quick. Startet Quick, während die installierte Version läuft, holt es deren Fenster nach vorn und schließt sich.

### 🖥️ Hauptfenster

| Bereich | Was du dort findest |
|---|---|
| **Hilfe bekommen** | Deine GLX-ID und dein Passwort, je mit Kopieren-Knopf, „Neues Passwort“ und der Schalter „Fernzugriff auf diesen PC erlauben“ |
| **Einstellungen** | Seitenmenü mit 5 Seiten (siehe unten) |
| **Info** | Version und Übersicht |
| **Statusleiste** | Bereit für Verbindungen, GLX-Server verbunden oder nur Heimnetz, eigene GLX-ID und PC-Name |

- **Verbindungsanfrage** mit Name und Adresse des Helfers, Erlauben oder Ablehnen, nach 60 Sekunden automatisch abgelehnt.
- Während der Sitzung zeigt ein Band im Hauptfenster „… ist verbunden und steuert diesen PC“, mit Knöpfen für Infofenster und Trennen.
- Der Client wartet im **Infobereich** neben der Uhr und startet auf Wunsch mit Windows.

### 🪪 Infofenster während der Hilfe

Solange jemand verbunden ist, zeigt ein eigenes Fenster in der Bildschirmmitte:

| Angabe | Inhalt |
|---|---|
| Helfer | Name, den der Helfer in GLX Remote Windows eingestellt hat |
| Windows-Konto, PC-Name, GLX-ID, Adresse | von wem und woher die Verbindung kommt |
| Seit, Dauer | Startzeit und laufende Uhr |
| Zugriff | „Von dir erlaubt“ oder „Unbeaufsichtigt (festes Passwort)“ |

Knöpfe oben: **Chat** (mit Zähler für ungelesene Nachrichten), **Mikrofon an/aus** (mit Pegelanzeige, leuchtet, wenn der Helfer spricht), **Datei senden**, **Screenshot senden** (Ausschnitt mit Pfeilen, Rahmen, Markieren, Stift und Text) und **Trennen**. Das X legt das Fenster nur in die Taskleiste, die Sitzung läuft weiter.

### 🛡️ Für eigene Rechner

- **Unbeaufsichtigter Zugriff:** festes Passwort mit mindestens 8 Zeichen. Dann verbindet sich dein Helfer ohne Erlauben-Klick, es erscheint nur das Infofenster.
- **Dienst für Admin-Abfragen:** Damit der Helfer auch Sicherheitsabfragen (Ja/Nein mit Schild), den Sperrbildschirm und Programme mit Adminrechten bedienen kann. Windows fragt beim Einrichten einmal nach Adminrechten.
- **Mit Windows starten:** unsichtbar im Infobereich oder mit Fenster.
- **GLX Cloud:** Mit Adresse und Kopplungscode verknüpft, steht der PC im Menü der Cloud und lässt sich von Verwaltern im Webbrowser steuern (zum Beispiel im GLX Browser, in Chrome, Edge oder Firefox).

### 🔐 Verbindung und Sicherheit

- **GLX-ID** mit 9 Ziffern (z. B. 123 456 789), bleibt auf dem Gerät gleich.
- **Passwort** mit 6 Zeichen aus Buchstaben und Ziffern ohne Verwechslungsgefahr (kein 0/O, 1/l/i).
- Jede Verbindung braucht GLX-ID und Passwort, danach die **Bestätigung** am Gerät (Anfrage läuft nach 60 Sekunden ab).
- Nach **5 falschen Passwörtern** werden weitere Versuche für **5 Minuten** gesperrt.
- **Ende-zu-Ende-Verschlüsselung:** Schlüsseltausch ECDH P-256, je Richtung ein eigener AES-GCM-Schlüssel. Der Passwortnachweis (HMAC-SHA256) ist an den Schlüsseltausch gebunden, so kann sich niemand dazwischenschalten, auch der GLX-Server nicht.
- Zum GLX-Server läuft die Verbindung zusätzlich über TLS.
- **Heimnetz:** Suche nach der GLX-ID per Rundruf (UDP-Port 47811), Verbindung direkt per TCP-Port 47810. Alternativ die IP-Adresse eingeben.

### ⚙️ Einstellungen

| Seite | Inhalt |
|---|---|
| Allgemein | 12 Designs, Sprache Deutsch oder Englisch, Einstellungen als ZIP sichern und wiederherstellen |
| Dateien | Ordner für empfangene Dateien (Standard: Downloads\GLX Remote), Ordner für Screenshots |
| Unbeaufsichtigter Zugriff | festes Passwort, Mit Windows starten, Fenster beim Start zeigen, Dienst für Admin-Abfragen |
| GLX Cloud | verknüpfen oder trennen |
| Updates | Nach Updates suchen, automatisch prüfen: Aus, 10 Min., 30 Min., 1 Std., 6 Std. oder täglich; das Setup wird vor dem Start geprüft |

**12 Designs:** GLX Neon, Dunkel, Hell, Schwarz, Ozean, Wald, Abendrot, Rubin, Sand, Lavendel, Silbermuschel, Hoher Kontrast

### ⚖️ Die drei Windows-Programme im Vergleich

| | GLX Remote Windows | GLX Remote Client | GLX Remote Quick |
|---|:---:|:---:|:---:|
| Andere Geräte steuern | ✅ | – | – |
| Hilfe bekommen (diesen PC freigeben) | ✅ | ✅ | ✅ |
| Installation | Setup | Setup | keine, eine EXE |
| Passwort | bleibt, bis du „Neues Passwort“ klickst | bleibt, bis du „Neues Passwort“ klickst | neu bei jedem Start und nach jeder Sitzung |
| Zugriff ohne Bestätigung (festes Passwort) | ✅ | ✅ | – |
| Mit Windows starten, im Infobereich warten | ✅ | ✅ | – |
| Dienst für Admin-Abfragen und Sperrbildschirm | ✅ | ✅ | – |
| Mit der GLX Cloud verknüpfen | ✅ | ✅ | – |
| Ordner für empfangene Dateien wählen | ✅ | ✅ | – (Downloads\GLX Remote) |
| Infofenster mit Chat, Mikrofon, Datei und Screenshot senden | ✅ | ✅ | ✅ |
| Meine Geräte, Sitzungsfenster, Ausschnitt-Werkzeug | ✅ | – | – |
| Einstellungen sichern und wiederherstellen (ZIP) | ✅ | ✅ | ✅ |
| Updates | Setup laden, prüfen, starten | Setup laden, prüfen, starten | öffnet die Downloadseite |
| Lizenz | 14 Tage Test, dann GLX-Token | kostenlos | kostenlos |
<!-- glx-inhalt:end -->

---

## 🧩 Systemanforderungen

- Windows 10 oder Windows 11 (64-Bit)
- Microsoft Edge WebView2 (in aktuellen Windows-Versionen enthalten)

---

## 🧪 Testzeitraum & Lizenz

Kostenlos. Der Helfer braucht GLX Remote Windows.

---

## 🔐 Datenschutz

Niemand kann sich ohne dein Passwort verbinden, und jede Verbindung muss bestätigt werden, außer du richtest den unbeaufsichtigten Zugriff selbst ein.

---

## 🔗 Mehr zu diesem Produkt

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-client/)  
Support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Remote Client gehört zu diesen GLX Programmgruppen:

**GLX Remote** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – Fernwartung für Windows-PCs, Android-Handys und Android TV
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable Fernhilfe für Windows, ohne Installation
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – Fernwartung vom Mac aus
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – kostenlose Mac-App, um Fernhilfe zu empfangen
- [GLX Remote Android](https://github.com/Dreamdancer100/GLX-Remote-Android) – kostenlose Fernhilfe für Android-Handys und Tablets
- [GLX Remote Android TV](https://github.com/Dreamdancer100/GLX-Remote-Android-TV) – kostenlose Fernhilfe für Android TV und Google TV

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Copyright © 2026 GLX Tools – Gordon Lehmann. Alle Rechte vorbehalten.  
Dies ist proprietäre kommerzielle Software. Es wird keine Open-Source-Lizenz gewährt. Dieses Repository enthält nur Release-Downloads und Dokumentation; der Quelltext wird nicht veröffentlicht.

---

<div align="center">Mit ❤️ gemacht von **Dreamdancer100**</div>
