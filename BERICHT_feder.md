# Bericht: Feder = Kondensator (Nacht 04./05.12.2026)

Alle Pushes gingen beim ersten Versuch durch.

## 1. Stand

Die Pflicht und die Kür K1 (Durchschlag) sind fertig und geprüft: Alle Tests sind grün, kein Blocker ist offen, Rad und Membran sind bis auf die Kopfleiste pixelgleich. Der Zweig `feder-kondensator` ist deshalb in `main` übernommen, die Seite läuft auf ohmstrom.de (um 03:03 geprüft, Antwort 200). K2 (Zeigerschatten) habe ich bewusst nicht gebaut, die Begründung steht in Abschnitt 4.

## 2. So kommst du dran

- **Seite:** https://ohmstrom.de/wechselstromtechnik/phasenverschiebung/?bild=feder
- **Datei zum Herunterladen (läuft offline):** https://github.com/Baithovenn/baithovenn.github.io/blob/main/wechselstromtechnik/phasenverschiebung/index.html, dort „Download raw file“
- **Prüfbilder:** https://github.com/Baithovenn/baithovenn.github.io/tree/main/pruefbilder/feder
  - `zustaende.json` enthält zu jedem Bild den wahren Zustand.
  - `vergleich/` zeigt Rad und Membran vorher und nachher.
- **Stand vor der Nacht:** Tag `vor-feder`.
- **Mit online gegangen**, weil der Zweig darauf aufbaut: die Übersicht `/wechselstromtechnik/` und „Sinus und Zeiger“ unter `/wechselstromtechnik/ohm/`. Die Startseite ist unverändert und verlinkt keine der beiden Seiten.

## 3. Bitte selbst ansehen

Alle Adressen beginnen mit `https://ohmstrom.de/wechselstromtechnik/phasenverschiebung/`.

1. `?bild=feder`, dann „Senkrecht stellen“ drücken und 8 s zusehen. Der Strahl kommt sofort, die Scheibe läuft erst schnell, dann zäh. Passt das Tempo (RC = 1,5 s)? Zum Vergleich `&groesse=weich` und `&groesse=hart` anhängen: Die Endspannung ist gleich, der Weg verschieden.
2. `?bild=feder`, „Senkrecht stellen“, 3 s warten, „Hahn schließen“, „Wenden“: Die Scheibe bleibt stehen. Dann „Hahn öffnen“: Es gibt einen kräftigen Stoß. Kann man „zu“ und „offen“ aus der letzten Reihe lesen?
3. `?bild=feder&fuellung=einseitig`, „Senkrecht stellen“, warten, „Wenden“: Die Scheibe geht nur bis zur Mitte zurück. Liest man Bauch B als Luft?
4. `?bild=feder&moment=2`: Die Automatik wartet zuerst, bis die Schwingung eingeschwungen ist (Hinweis unten), dann hält sie an. Die Scheibe steht dabei nur etwa ¼ des Hubs aus der Mitte. Reicht das? Siehe Abschnitt 5, Punkt 5.
5. `?bild=feder&stufe=4&auto=1` (1,6 Hz): Laufen die weißen Winkel im Keil ruhig stromab?
6. `?bild=feder&groesse=zuschwach`, „Senkrecht stellen“: Nach gut 4 s bricht die Scheibe, und das Wasser läuft frei durch, bis du „Neu“ drückst. Ist der Bruch aus 8 m eindeutig?
7. `?bild=rad` und `?bild=membran`: Beide sind unverändert, nur in der Kopfleiste steht ein dritter Reiter. Dadurch bricht die Erklärzeile rechts jetzt in zwei Zeilen um.

## 4. Entscheidungen, die ich für dich getroffen habe

- **Bedienung in den vorhandenen Karten:** Hahn steht unter der Sanduhr, Füllung und Hals unter dem Schreiber. Alternative: eine zweite Zeile, dann wäre die Sanduhr etwa 16 % kleiner.
- **Momente warten auf das Einschwingen**, höchstens etwa 36 s, mit Hinweis. Alternative: sofort anhalten. Dann stimmte der Text nicht mehr (Strom teils nur bei 27 %).
- **Momente nur bei „beidseitig“ und offenem Hahn.** Alternative: Tasten immer frei. Dann kämen die Momente 1, 3 und 4 nie.
- **Federweg-Maßstab fest:** Die weiche Feder voll geladen füllt den ganzen Hub. Alternative: Maßstab je Feder, dann zeigt der Weg nicht mehr C.
- **Strom doppelt gezeigt:** als Keil mit Winkeln und als roter Pfeil, gekappt bei 2·U/R. Alternative: nur ein Band.
- **Hahn:** Der Griff sitzt seitlich am Hals, „zu“ steht groß, „offen“ klein. Die Taste heißt „Hahn schließen“ bzw. „Hahn öffnen“. Alternative: Griff im Hals, der verdeckt aber den Strahl.
- **Federn grau:** gedrückt Anthrazit mit Lücken, gedehnt hell, die Drahtdicke zeigt die Härte. Alternative: Blaugrau, das verschmolz mit dem Strahl.
- **Wasser auf einer Seite:** Bauch B ist weiß mit „Luft“, das Lineal zeigt das u des Modells. Alternative: das Lineal nach der Lage zeigen, das widersprach dem Schreiber.
- **„1.6 Hz“ bleibt mit Punkt**, weil die Korrektur das Rad-Bild geändert hätte. Alternative: korrigieren.
- **K1 als eigene Taste „zu schwach“** statt als vierte Stufe am Schieber, der Schieber ist dafür kürzer. Alternative: vierte Stufe, dann bricht die Zeile um und die Sanduhr wird kleiner.
- **K1: Die Automatik läuft nach dem Bruch weiter**, nur die Momente sind gesperrt. Alternative: Automatik anhalten.
- **K2 nicht gebaut**, aus zwei Gründen:
  - Der Text lässt zwei Lesarten zu. Ist die Höhe die Quelle, ergibt sich wegen R eine schiefe Ellipse; bei 0,2 Hz liegt i nur 28° vor u. Ist die Höhe die Spannung an Feder bzw. Rad, ergibt sich ein exakter Kreis, aber nicht am Ende A.
  - Ein Schalter im Rad-Bild hätte die alten Rad-Bilder verändert und damit die Übernahme in `main` blockiert.
  - Alternative: Lesart B auf einem eigenen Zweig bauen.
- **Übernahme in `main` trotz geänderter Kopfleiste:** Der verlangte dritte Reiter ändert sie zwangsläufig. Zeichnung, Schreiber und Bedienung von Rad und Membran sind pixelgleich. Alternative: `main` nicht anfassen.
- **Tests außerhalb des Repos** (`~/projects/ohmstrom-tests/phasenverschiebung/`), weil sie Dateien außerhalb des Repos lesen. Alternative: die Tests ins Repo legen.

## 5. Offen (Mängel: keine. Schönheitsfehler mit Vorschlag)

1. **Schreiber:** Nach dem Start steckt alles im letzten Kästchen, der rote Endpunkt liegt hinter dem blauen. Bei 1,6 Hz sind es etwa 19 Perioden, die 90° sind nicht ablesbar. Das betrifft auch das Rad. Vorschlag: ein eigener Auftrag für den Schreiber.
2. **„1.6 Hz“ mit Punkt** bei Rad und Feder. Vorschlag: in `fText` ein Komma setzen, dafür darf sich das Rad-Bild ändern.
3. **Kopfleiste von Rad und Membran zweizeilig.** Vorschlag: die Erklärzeile kürzen oder unter die Reiter setzen.
4. **„offen“ ist klein** (etwa 18 px) und liegt teils auf der gestrichelten Linie. Vorschlag: den roten Pfeil an Engstelle B setzen, dann ist Platz für ein großes „offen“.
5. **Kleiner Weg bei Moment 2 und 4** (etwa ¼ des Hubs). Vorschlag: RC auf 0,75 s senken, oder den Maßstab auf „mittel“ setzen, dann läuft die weiche Feder an den Anschlag (passt zu K1).
6. **Keilrichtung aus 8 m:** Sicher zeigt sie nur der rote Pfeil. Vorschlag: nach dem Test am Display entscheiden.
7. **Winkel bei 0,8 und 1,6 Hz** springen ins Bild, statt weich einzublenden. Bei weicher Feder kurz vor dem Hals fehlen sie manchmal. Vorschlag: die Einblendung an die Zeit koppeln.
8. **Randfall Drahtdicke:** Wechselt man von „weich voll geladen“ auf „hart“, sieht die Feder dünn aus.
9. **Stoß beim Wenden** etwa 1,5·U/R statt 2·U/R, weil die Taste 0,8 s lang dreht. Das ist physikalisch richtig. Vorschlag: lassen.
10. **K1 bei „einseitig“:** Nach dem Bruch endet der Strahl am Zylinder, Bauch B bleibt Luft. Vorschlag: entscheiden, ob dann Wasser nach B laufen soll.
11. **K1:** Wechselt der Hinweis, rücken Pause und Momente um bis zu 16 px. Vorschlag: dem Hinweis eine feste Breite geben.
12. **Kartentitel „Federweg ist Spannung“** (dein Wortlaut): Bei harter Feder ist die Spannung gleich, der Weg aber kürzer. Vorschlag: „Federspannung ist Spannung“.
13. **Übersicht `/wechselstromtechnik/`:** Die Kachel „Phasenverschiebung – in Arbeit“ ist nicht verlinkt. Vorschlag: verlinken, wenn du so weit bist.
14. **Nicht geprüft:** echtes Clevertouch-Display, echter Touch (nur nachgestellt), Firefox und Safari.

## 6. Prüftabelle

| Prüfung | Ergebnis |
|---|---|
| A1 waagerecht | bestanden |
| A2 Laden, 63 % nach RC | bestanden |
| A3 Hahn zu hält / entlädt exp. | bestanden |
| A4 einseitig ≥ 0, beidseitig −CU, 2·U/R | bestanden |
| A5 90° ±1°, arctan(ωRC) ±2° | bestanden |
| A6 doppelte Frequenz, 2 % | bestanden |
| A7 weich / eng doppelt | bestanden |
| A8 30 gegen 120 Bilder/s, 1 % | bestanden |
| A9 alte Tests unverändert (1288/0) | bestanden |
| Feder-Modelltest gesamt | 2979 Prüfungen, 0 Fehler (von mir um 02:50 gelaufen) |
| B Fotos 1920 + 3840 | bestanden (19 + 7, dazu 3 zu K1) |
| B Konsole sauber | bestanden |
| B Maus und Touch drehen | bestanden (Touch nachgestellt) |
| B unter 8 ms je Bild | bestanden (Median ≤ 5,4 ms) |
| B Rad/Membran gegen vorher | bestanden: unter der Kopfleiste 0 px Unterschied |
| C blinde Durchsicht | bestanden: in 6 Durchgängen alle 19 Zustände richtig gelesen. Unsichere Antworten stehen in Abschnitt 5 |
| D fachliche Gegenprobe | bestanden: 6 Durchgänge, kein Vorzeichen- oder Seitenfehler |
| K1 Modell (96/0, alle 6 eingebauten Fehler gefunden) | bestanden, von mir gelaufen |
| K1 im Browser, Pflicht-Browsertests (102 OK) | bestanden, von mir gelaufen |
| K1 blinde Durchsicht / Gegenprobe | nicht geprüft (nur ich habe die Fotos angesehen) |
| K2 | nicht gebaut |
| Echtes Display, Firefox, Safari | nicht geprüft |

## 7. Runden

**Plan aus Runde 0:**
- Glas, Bäuche, Lineal, Drehen, Wenden, Automatik und Schreiber übernimmt die Feder vom Rad, getauscht wird nur der Einsatz im Hals.
- Der Einsatz ist ein Zylinder mit Engstellen an beiden Enden, ihre Weite folgt dem Hals. Darin sitzt eine Scheibe zwischen zwei Federn, ein blauer Zeiger zeigt auf eine Skala ohne Zahlen.
- Die Physik steht in reinen Funktionen mit exaktem Schritt.
- q > 0 heißt: Die Scheibe steht Richtung B, der Strom fließt von A nach B.

| Runde | Gefunden, behoben in der nächsten Runde |
|---|---|
| 1 | Weg zu klein, Stromstärke nicht ablesbar, Momente vor dem Einschwingen, Lineal falsch bei „einseitig“, Legende, graue Kurve |
| 2 | Strahl ohne Form, Hahn und Feder verdecken den Strahl, „Hahn zu“ als Zustand gelesen, leerer Bauch wie Wasser |
| 3 | gedrückte Feder wie zweite Scheibe, gedehnte Feder blass, offener Hahn ohne Wort |
| 4 | Strahl als Punktsäule, „auf“ als Pfeilbeschriftung gelesen |
| 5 | Winkel im Keil laufen bei fallendem Strom stromauf |
| 6 | kein Blocker, kein Mangel |
| K1 | gebaut und geprüft, ohne eigene blinde Runde |

---

## Auftrag für morgen früh

```
Nachtrag Feder-Einsatz (ohmstrom, main, wechselstromtechnik/phasenverschiebung).
BERICHT_feder.md gelesen. Bitte:
1. Weg an Moment 2/4: [RC 0,75 s | Maßstab "mittel" | lassen]
2. "offen" groß, roter Pfeil dafür an Engstelle B.
3. Titel: [lassen | "Federspannung ist Spannung"]
4. Kopfleiste Rad/Membran wieder einzeilig (Kopfleiste darf sich ändern).
5. "1.6 Hz" -> "1,6 Hz" (Rad-Bild darf sich ändern).
6. K1 einseitig nach Bruch: [Wasser läuft nach B | lassen]
7. K2 Zeigerschatten: Höhe = [Quelle am Ende A | Spannung an Feder/Rad],
   Schalter im Rad-Bild erlaubt: [ja | nein].
8. Kachel Phasenverschiebung auf /wechselstromtechnik/: [verlinken | noch nicht]
Am Display geprüft: [ja/nein]. Aufgefallen: ...
Eine Fix-Runde, dann Bericht.
```
