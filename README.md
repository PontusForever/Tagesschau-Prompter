# Anleitung: GitHub-Projekt auf dem MacBook herunterladen und starten

Diese Anleitung zeigt dir Schritt für Schritt, wie du ein Projekt von GitHub auf dein MacBook herunterlädst und anschließend startest.

## SCHRITT 1: Projekt von GitHub herunterladen

1. Öffne die GitHub-Seite mit dem Projekt, das du herunterladen möchtest.
2. Klicke auf den grünen Button **Code**.
3. Wähle **Download ZIP**.
4. Die ZIP-Datei wird auf dein MacBook heruntergeladen. Du findest sie normalerweise im Ordner „Downloads“.
5. Öffne deinen Downloads-Ordner und doppelklicke auf die ZIP-Datei. Dadurch wird sie automatisch entpackt.
6. Jetzt hast du einen normalen Projektordner.

Tipp: Verschiebe den Projektordner am besten auf deinen Schreibtisch, damit du ihn leicht wiederfindest.

## SCHRITT 2: Terminal öffnen

Das Terminal ist ein Programm auf deinem Mac, in das du Befehle eingeben kannst.

So öffnest du es:

1. Drücke gleichzeitig CMD (⌘) + Leertaste.
2. Gib „Terminal“ ein.
3. Drücke Enter.

Jetzt öffnet sich ein Fenster mit Text. Das ist genau richtig!

## SCHRITT 3: In den Projektordner wechseln

Jetzt müssen wir dem Terminal sagen, wo sich dein heruntergeladenes Projekt befindet.

Das geht ganz einfach:

1. Schreibe im Terminal folgenden Befehl (inklusive Leerzeichen am Ende):

   cd 

2. Ziehe jetzt deinen entpackten Projektordner mit der Maus direkt in das Terminalfenster.
3. Das Terminal ergänzt automatisch den vollständigen Pfad.
4. Drücke Enter.

Beispiel:

cd /Users/deinname/Desktop/mein-projekt

Der Pfad sieht bei dir wahrscheinlich etwas anders aus.

Notiz von mir: Sie können einfach den Finder öffnen, danach zum Projektordner gehen -> mit der rechten Maustaste auf den Ordner klicken, die ALT-TASTE gedrückt halten und ,,... als Pfadname kopieren" drücken. 

## SCHRITT 4: Node.js und pnpm überprüfen

Dein Projekt benötigt zwei Programme, damit es funktioniert:

- Node.js: Damit können JavaScript-Anwendungen auf deinem Mac ausgeführt werden.
- pnpm: Damit werden alle benötigten Projekt-Bestandteile heruntergeladen und installiert.

Gib nacheinander diese beiden Befehle im Terminal ein:

**1. Node.js überprüfen:**

node -v

**2. pnpm überprüfen:**

pnpm -v

Wenn jeweils eine Versionsnummer erscheint, ist alles gut.

Falls eine Fehlermeldung erscheint, muss das entsprechende Programm zuerst installiert werden.

## SCHRITT 5: Projekt installieren

Jetzt kommen die beiden wichtigen Befehle!

**Befehl 1:**

pnpm install

Was passiert?

- pnpm schaut sich das Projekt an.
- Es erkennt, welche zusätzlichen Programme und Bibliotheken benötigt werden.
- Diese werden automatisch heruntergeladen und installiert.

Warte, bis der Vorgang vollständig abgeschlossen ist. Das kann ein paar Minuten dauern.

**Befehl 2:**

pnpm --filter @workspace/tagesschau-teleprompter run dev

Was passiert?

- pnpm sucht das entsprechende Teilprojekt.
- Es startet den Entwicklungsmodus.
- Deine Anwendung wird lokal auf deinem MacBook gestartet.

Wenn alles funktioniert, erscheint im Terminal eine Meldung mit einer lokalen Adresse, zum Beispiel:

http://localhost:3000

Die genaue Adresse kann auch anders aussehen. (Genau steht es im Terminal)

## SCHRITT 6: Anwendung im Browser öffnen

Jetzt bist du fast fertig!

1. Öffne Safari oder Google Chrome.
2. Gib die angezeigte lokale Adresse in die Adresszeile ein, zum Beispiel:

http://localhost:3000

3. Drücke Enter.

Jetzt sollte deine Anwendung im Browser erscheinen und auf deinem MacBook laufen!

## ALLE WICHTIGEN BEFEHLE AUF EINEN BLICK

Diese Befehle musst du nacheinander im Terminal ausführen:

**1. In den Projektordner wechseln:**

cd 

Anschließend den Projektordner ins Terminal ziehen und Enter drücken.

**2. Projekt installieren:**

pnpm install

**3. Anwendung starten:**

pnpm --filter @workspace/tagesschau-teleprompter run dev

## WICHTIGE HINWEISE

- **Terminal geöffnet lassen:** Solange die Anwendung läuft, muss das Terminal geöffnet bleiben.
- **Anwendung beenden:** Drücke im Terminal CTRL + C. Dadurch wird die Anwendung gestoppt.
- **Beim nächsten Start:** Du musst normalerweise nicht erneut pnpm install ausführen. Es reicht, den Projektordner im Terminal zu öffnen und den Startbefehl auszuführen.
- **Diese Variante ist erstmals dauerhaft. Dadurch, dass ich dieses Projekt mit Replit AI erstellt habe, konnte ich es auch davor für maximal 30 Tage hosten kostenfrei. Es ist aber jetzt zurzeit geändert worden und ich kann gar nicht auf das Projekt zugreifen. ABER diese Repository bleibt dauerhaft öffentlich zum nutzen, wenn Sie es wieder brauchen. Nach einmal installieren sollte alles funktionieren.**

## PROBLEM?
- Schreiben Sie mich an per Schulmanager oder halt wenn ich von der Schule gehe, dann per Insta - "gr.orthodox".

Viel Erfolg!
