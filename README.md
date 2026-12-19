<div align="center">

# 💥 BOOMROUND

**Schneller Top-Down-Arena-Shooter im Retro-Look.**
Runde für Runde ballern, Glücksrad drehen, stärker werden – und am Ende den Gegner mit einem Finisher erledigen.

[**⬇️ Download (Windows)**](https://github.com/Liamro11/BOOMROUND/releases/latest/download/BOOMROUND.zip)

![Hauptmenü](docs/menu.png)

</div>

---

## 🎮 Worum geht's?

Du und bis zu 7 andere Spieler (oder Bots) startet in einer kleinen Arena. Wer als Letzter steht, gewinnt die Runde.
Zwischen den Runden dreht jeder am **Glücksrad** und bekommt neue Fähigkeiten: Schnellfeuer, Dash, Regeneration, Zwilling, Kritisch …
Wer zuerst genug Runden gewinnt, gewinnt das Match.

![Arena](docs/arena.png)

## ✨ Features

- **Solo gegen Bots**: 1–5 Bots, Schwierigkeit von *Leicht* bis *Irre*
- **Online mit Freunden per Lobby-Code**: Einer hostet, die anderen tippen den 4-stelligen Code ein. Fertig.
  Keine IP-Adresse, keine Portfreigabe, kein Tailscale nötig.
- **Glücksrad-Draft** zwischen den Runden mit 45 Fähigkeiten-Karten und 38 Waffen
- **23 Finisher**, mit denen du deine Gegner stilvoll erledigst (Disco, Guillotine, Feuerwerk …)
- **Shop & Ankleiden**: Münzen sammeln, Skins und Finisher freischalten
- **Map-Editor**: eigene Arenen bauen, testen und in Solo und Multiplayer spielen
- Fässer, Fallen, Laser, Powerups und Schränke zum Verstecken
- Tasten frei belegbar, Maus-Empfindlichkeit einstellbar
- **Auto-Update**: Beim Start prüft das Spiel, ob es eine neue Version gibt, lädt sie und startet neu. Du musst nie wieder etwas herunterladen.

| Glücksrad | Finisher |
|---|---|
| ![Glücksrad](docs/gluecksrad.png) | ![Finisher](docs/finisher.png) |

## 🚀 Installieren & spielen

1. [**BOOMROUND.zip herunterladen**](https://github.com/Liamro11/BOOMROUND/releases/latest/download/BOOMROUND.zip)
2. Zip entpacken, alle Dateien im selben Ordner lassen
3. `BOOMROUND.exe` starten
   (Falls Windows SmartScreen meckert: *Weitere Informationen* → *Trotzdem ausführen*)
4. Ab jetzt aktualisiert sich das Spiel beim Start von selbst.
   Tipp: Den Ordner nicht unter *Programme* entpacken, sondern z. B. auf dem Desktop, damit das Update schreiben darf.

### Mit Freunden spielen

1. **Multiplayer** → **Spiel hosten**: Du bekommst einen Code, z. B. `RZUX`
2. Schick den Code deinem Freund
3. Er geht auf **Multiplayer**, tippt den Code ein → **Beitreten**

## ⌨️ Steuerung

| Taste | Aktion |
|---|---|
| `W` `A` `S` `D` | Bewegen |
| Linke Maustaste | Schießen |
| `Shift` / Rechte Maustaste | Dash |
| `E` | In den Schrank |

Alles lässt sich unter **Optionen → Tasten belegen** ändern.

## 🛠️ Wie funktioniert der Multiplayer?

Alle Spieler verbinden sich mit einem kleinen Relay-Server, der die Daten zwischen ihnen weiterleitet.
Dadurch funktioniert es auch hinter jedem Router, ohne dass irgendwer etwas einstellen muss.
Die aktuelle Server-Adresse steht in [`relay.txt`](relay.txt). Der Server trägt sie dort automatisch ein,
und das Spiel holt sie sich beim Start.

---

<div align="center">

Gemacht mit [Godot 4](https://godotengine.org) · Waffen-Sprites: greenpixels (CC BY 4.0) · Super Pixel Effects Gigapack – Will Tice / unTied Games

</div>
