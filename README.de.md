# CueKnob (Beta)

[English](README.md)

<p align="center"><img src="images/cueknob-de.png" width="640" alt="CueKnob in beiden Aussehen: Mini-Konsole und Standard"></p>

**Die Kopfhörerlautstärke deines Universal Audio Apollo vom Mac aus regeln.** Eine kleine
Menüleisten-App für Kopfhörer und Monitor: Pegel, Mute, Mono, Voreinstellungen und
wahlweise Limits.

> **Inoffiziell.** Nicht von Universal Audio, weder unterstützt noch geprüft. „Apollo“, „UAD“
> und „Universal Audio“ sind Marken ihrer Inhaber. Die App nutzt nicht dokumentierte
> Schnittstellen und kann mit jedem Update ausfallen. Nutzung auf eigenes Risiko.

> **Vor dem Start: Kopfhörer abnehmen und die Monitore leise drehen.**

## Das brauchst du
- Mac mit Apple Silicon (M1 oder neuer), macOS 13 oder neuer
- UAD-Software von Universal Audio und ein Apollo-Interface

Bisher nur an einem **Apollo Twin X** getestet (UAD-Software 11.9.0, macOS 27.2). Für andere
Modelle gibt es diese Beta.

## Laden und installieren
1. `CueKnob-….zip` unter [Releases](https://github.com/beatsandsound/cueknob/releases) laden, entpacken
   und `CueKnob.app` nach **Programme** ziehen.
2. App öffnen. macOS meldet, dass es sie nicht prüfen kann, weil sie nicht von Apple
   beglaubigt ist. Auf **Fertig** klicken (nicht in den Papierkorb legen).
3. **Systemeinstellungen → Datenschutz & Sicherheit**, nach unten scrollen, bei CueKnob auf
   **Dennoch öffnen** klicken und bestätigen.
4. In der Menüleiste erscheint ein Drehknopf-Symbol.

Die Oberfläche ist anfangs Englisch: **Settings → General → Language** für Deutsch.

## Erster Start
- Die App fragt nach einem Kopfhörer-Limit (Vorschlag −20 dB) und ob sie nach neuen Versionen
  sehen darf.
- Sie bleibt gesperrt, bis du geprüft hast: am Gerät die Kopfhörerlautstärke drehen. Läuft
  der Wert in der App mit, bis ganz herunter auf „aus“? Dann **Stimmt überein** klicken.
  Dasselbe für den Monitor.
- Läuft der Wert **nicht** mit oder kann die App den Knopf nicht lesen: nicht bestätigen,
  **Diagnose kopieren** und den Text schicken.
- Nach dem Bestätigen die Kopfhörer für die ersten Änderungen noch abgenommen lassen: Kommen
  sie am selben Kopfhörerausgang an?

## Ruhezustand
Nach dem Aufwachen braucht CueKnob ein paar Sekunden, bis alles wieder bedienbar ist.

Falls der Apollo danach offline ist: ausschalten, 10 Sekunden warten, wieder einschalten, und
sag mir bitte Bescheid. Verlass dich bei einer Aufnahme nicht auf diese Beta.

## Bitte ausprobieren
- Regler oder Fader, Plus/Minus, Mute, Voreinstellungen
- Kopfhörer-Mute: Der Regler bleibt stehen (blass), derselbe Pegel kommt zurück
- Mono für Kopfhörer und Monitor, auch in der UAD Console geklickt
- Eigene Kopfhörer-Mixe, falls du sie nutzt: Schaltet Mono den richtigen?
- Ruhezustand: Ist der Apollo danach noch online, und bleibt der Kopfhörerpegel stehen?
- Settings → General → Look → „Mini console“

## Rückmeldung
[Ein Issue anlegen](https://github.com/beatsandsound/cueknob/issues/new/choose) oder mir schreiben.
Bitte mit dem Text aus **Diagnose kopieren** (auch wenn alles geht), Thunderbolt oder USB,
was ging und was nicht. Issues sind öffentlich.

## Datenschutz
Die App sendet nichts über dich. Wenn du die Update-Prüfung erlaubst, lädt sie höchstens
einmal am Tag eine kleine Datei von GitHub; GitHub sieht deine IP-Adresse. „Diagnose
kopieren“ füllt nur die Zwischenablage: Gerät, Versionen und Mac-Modell, keine
Seriennummern.

## Entfernen
„Launch at login“ ausschalten, App beenden, in den Papierkorb legen.

## Mit KI entwickelt
CueKnob entsteht mit Unterstützung von KI-Coding-Assistenten (u. a. Claude Code).

## Lizenz
MIT-Lizenz mit Commons Clause: nutzen und weitergeben ist frei, **verkaufen nicht**. Siehe
[LICENSE](LICENSE). Der Quellcode ist während der Beta nicht veröffentlicht.
