# Version 0.4.2

Änderungen gegenüber Version 0.4.1.

## Behobene Fehler

**Sensorwerte blieben nach dem Start auf 0 stehen.** Direkt nach dem Anmelden
eines Sensors schickt die ComfoConnect LAN C zunächst eine 0 und den echten Wert
erst 0,2 bis 0,4 Sekunden später. Die 0 wurde veröffentlicht, der echte Wert fiel
in die Mindestpause und ging verloren. Träge Werte wie Filterrestlaufzeit,
Feuchte, Lüfteransteuerung oder Energiezähler standen dadurch in Loxone stunden-
lang auf 0. Diese erste 0 wird jetzt zurückgehalten und der echte Wert sofort
gesendet. Folgt ausnahmsweise kein Wert nach, geht die 0 nach einer Sekunde doch
raus. *(GitHub-Issue #27)*

**Werte aus der Mindestpause gingen verloren.** Änderte sich ein Wert während der
Mindestpause, wurde er verworfen. Blieb er danach stehen, stand in MQTT dauerhaft
der vorletzte Wert, im Fall aus Issue #27 etwa neun Minuten lang eine falsche
Zulufttemperatur. Der neueste Stand wird jetzt nach Ablauf der Pause nachgereicht.
*(Pull Request #28 von kwevers)*

**Nach einem Neustart des MQTT Gateways fehlten Sensorwerte.** „Gateway neu
starten“ startet in LoxBerry auch den Broker neu. Lief das Plugin dabei weiter,
kannte das Gateway danach nur noch die Werte, die sich gerade änderten. Gemessen
waren es 9 von 67, Filtertage oder Energiezähler fehlten bis zu ihrer nächsten
Änderung. Sensorwerte werden jetzt retained gesendet, und nach jeder
Wiederverbindung mit dem Broker schickt das Plugin alle bekannten Werte noch
einmal. In der Sensorliste abgewählte Sensoren werden beim Start im Broker
gelöscht.

**Weniger überflüssige Nachrichten.** Ein Wert, der schon so in MQTT steht, wird
nicht noch einmal gesendet, etwa wenn eine Temperatur während der Pause kurz
hin- und herpendelt.

---

# Version 0.4.1

Änderungen gegenüber Version 0.4.

## Behobene Fehler

**Störungsmeldungen sperrten das Log-Snapshot-System zu.** Meldungen wie „Der
Servicemodus ist aktiv" sind ein Dauerzustand der Anlage, kein Fehler. Sie liefen
bisher als Störung und lösten damit alle paar Minuten einen neuen Log-Snapshot
aus — echte Ausfälle (Timeouts, Verbindungsabbrüche) wurden dadurch verdrängt und
waren im Nachhinein nicht mehr auffindbar. Solche Dauerzustände heißen jetzt
„Hinweis" statt „Störung" und lösen keinen Snapshot mehr aus.

**Eine unerwartete Störungsmeldung konnte Befehle wirkungslos machen.** Die
Verarbeitung einer Störungsmeldung lief ungeschützt im selben Programmteil, der
auch Sensordaten empfängt. Ein Fehler dabei hätte diesen Programmteil beendet;
das Plugin liefe nach außen weiter, Befehle kämen aber nicht mehr bei der Anlage
an. Jetzt abgesichert wie die Sensorverarbeitung.

---

# Version 0.4

Änderungen gegenüber Version 0.3.

## Behobene Fehler

**Das Plugin startete auf neueren Systemen gar nicht.** Seit paho-mqtt 2.0 muss
beim Verbindungsaufbau die Callback-Version angegeben werden — ohne diese Angabe
brach das Plugin beim Start ab und baute keine MQTT-Verbindung auf. Betraf unter
anderem LoxBerry 3.0. Der Fix funktioniert weiterhin auch mit älteren
paho-Versionen. *(GitHub-Issues #13 und #14)*

**Ein einziger nicht unterstützter Sensor legte das ganze Plugin lahm.** Meldete
sich beim Start auch nur ein Sensor nicht zurück, brach das komplette Skript ab —
danach wurde kein einziger Wert mehr übertragen. Nicht jede Anlage und nicht jeder
Firmware-Stand kennt alle Messwerte; solche Sensoren werden jetzt übersprungen und
in der Statusanzeige als „46 von 50 Sensoren aktiv" ausgewiesen.

**Abstürze beim Senden von Befehlen.** Wurde ein Befehl geschickt, den die Anlage
nicht beantwortete (zum Beispiel „Abwesend", wenn sie bereits abwesend war),
starb der MQTT-Empfangsthread. Das Plugin lief weiter und lieferte Sensorwerte,
reagierte aber auf keinen Befehl mehr — ohne erkennbare Ursache. *(Issue #11)*

**Abstürze und hängende Verbindungen beim Reconnect.** Riss die Verbindung zur
Lüftungsanlage ab, konnte sich das Plugin dabei aufhängen, ohne es zu bemerken.
Mehrere Ursachen behoben (Wettlaufsituationen zwischen den Threads, falsch
zugeordnete Antworten der Anlage, verschluckte Fehlermeldungen).

**Stiller Tod einzelner Programmteile.** Stürzte einer der Hintergrundprozesse ab,
lief das Plugin als leere Hülle weiter: Die Statusanzeige sah normal aus, es kamen
aber keine Messwerte mehr an und Befehle blieben wirkungslos. Ursache war, dass
Python solche Abstürze nur auf einem Nebenkanal meldet, am Logbuch vorbei.

Betroffen waren mehrere Stellen, die alle abgesichert wurden: die Verarbeitung
eines eingehenden Messwerts (ein einziger unerwarteter Wert hätte die gesamte
Datenübertragung stillgelegt), die fünf MQTT-Rückrufe sowie Abstürze des
Hauptprogramms. Alle landen jetzt als Fehler im Log — samt Fehlerbericht und
Log-Snapshot — und reißen nichts mehr mit.

**Verbindungsabbrüche wurden vielfach gezählt.** Ein achtstündiger Ausfall
erschien in der Statistik als 2099 Abbrüche, weil jeder Wiederholversuch mitgezählt
wurde. Die Zahl maß damit die Dauer eines Ausfalls statt deren Anzahl. Jetzt wird
einmal je Ausfall gezählt; erst wenn die Verbindung wieder stand, gilt der nächste
Verlust als neuer Vorfall.

---

## Neue Funktionen

**Statusanzeige in der Weboberfläche.** Zeigt sekündlich aktualisiert, ob alles
läuft, wie viele Sensoren aktiv sind und wann zuletzt Daten von der Anlage kamen.
Bei Störungen erscheint im Klartext, was nicht stimmt.

**Überwachung der Sensorwerte.** Erkennt den Fall, dass die Verbindung zwar steht
und die Anlage antwortet, aber keine Messwerte mehr ankommen — bisher fiel das
niemandem auf. Zeitspanne einstellbar, auf Wunsch mit automatischem Neustart.
Wird zusätzlich als `SENSOR_TIMEOUT` per MQTT gemeldet, ist also auch in Loxone
auswertbar.

**Störungsmeldungen im Klartext.** Meldet die Anlage einen Fehler, stand bisher
nur „Unhandled" im Log. Jetzt erscheint die Ursache ausformuliert, zum Beispiel
*„Fortluftdruck zu hoch. Luftauslässe, Kanäle und Filter auf Verschmutzung
prüfen"*. Über `ERROR_COUNT` und `ERROR_TEXT` auch per MQTT verfügbar, und mit
`ERROR_RESET` lassen sich Störungen quittieren.

**Abwesenheit / Urlaubsschaltung.** Die Anlage lässt sich jetzt für einen frei
wählbaren Zeitraum in den Abwesenheitsbetrieb schicken — auch über mehrere Tage,
so wie in der Zehnder-App. Über `AWAY_FOR` (Dauer in Sekunden) und `AWAY_END`
zum vorzeitigen Beenden. Der aktuelle Zustand wird über `AWAY_ACTIVE` und die
Restzeit über `AWAY_REMAINING` zurückgemeldet.

**Unterstützung für ComfoCool.** Ist ein Kühlmodul angeschlossen, werden dessen
Zustand und Kondensatortemperatur als Sensoren übertragen (`COMFOCOOL_STATE`,
`COMFOCOOL_TEMPERATURE_CONDENSOR`), und es lässt sich über `COMFOCOOL` zwischen
Automatik und Aus umschalten — wahlweise dauerhaft oder für eine bestimmte Zeit.

Ohne Kühlmodul liefern diese beiden Sensoren durchgehend 0 — die Anlage nimmt die
Anmeldung nämlich auch dann an. Wen das stört, wählt sie in der Sensorliste ab
(siehe unten).

**Sensorliste in der Weboberfläche.** Alle Sensoren stehen jetzt als aufklappbare
Tabelle in den Einstellungen — mit Haken zum An- und Abwählen und dem aktuellen
Messwert je Sensor, sekündlich aktualisiert. Zugeklappt zeigt die Kopfzeile, wie
viele aktiv sind. Abgewählte Sensoren werden bei der Lüftungsanlage gar nicht erst
angemeldet und erscheinen dann auch nicht mehr per MQTT.

Welche Sensoren es gibt, gibt weiterhin die Datei `mqtt_data.py` vor; über die
Oberfläche wird nur ausgewählt. Ein zusätzlicher Messwert braucht also nach wie vor
eine Ergänzung dort — dort stehen auch Datentyp und Umrechnung, ohne die ein
Rohwert nicht sinnvoll zu deuten ist.

Die Auswahl liegt in der Plugin-Konfiguration und übersteht damit ein Update. Neue
Sensoren aus künftigen Versionen kommen trotzdem automatisch dazu, statt von einer
eingefrorenen Kopie der Liste verdeckt zu werden.

**17 zusätzliche Sensoren** (52 → 69): Filterwechsel-Status, modulierende
Lüfterstufe, die vier Analogeingänge der Optionsbox, die ComfoFond-Gruppe für den
Erdwärmetauscher (Außen- und Erdreichtemperatur, Auslastung) sowie der
ComfoCool-Verdichter. Alle Sensoren haben jetzt eine Beschreibung mit Einheit —
`AVOIDED_HEATING_TOTAL_YEAR` sagte vorher niemandem etwas, „Eingesparte
Heizenergie im laufenden Jahr in kWh" schon.

**Befehlsübersicht in der Weboberfläche.** Ein zweiter aufklappbarer Block listet
alle 46 Topics, die das Plugin entgegennimmt — nach Themen gruppiert, mit
zulässigen Werten, Bedeutung und dem zuletzt darauf empfangenen Wert samt Uhrzeit.
Damit lässt sich prüfen, ob ein Befehl aus Loxone tatsächlich ankommt; schlug die
Verarbeitung fehl, steht der Grund daneben.

**Diagnose-Anzeige.** Manche Aussetzer fängt das Plugin im laufenden Betrieb
selbst ab — eine ausbleibende Antwort der Anlage, ein kurzer Verbindungsabbruch,
ein Aussetzer beim MQTT-Broker. Das ist richtig so, macht aber blind: Eine Anlage,
die schleichend häufiger zickt, fällt sonst erst auf, wenn gar nichts mehr geht.
Diese Ereignisse werden jetzt gezählt und in den Plugin-Einstellungen angezeigt,
jeweils mit Zeitpunkt des letzten Vorkommens.

Die Zahlen bleiben über einen Neustart hinweg erhalten (in
`data/plugins/comfoconnect/statistik.json`), sodass neben dem laufenden Betrieb
auch der Verlauf über Wochen sichtbar ist. Das ist wichtig, weil das Plugin bei
einer Störung unter Umständen selbst neu startet — und damit sonst genau die
Zahlen löschen würde, die den Vorfall belegen. Über „Statistik zurücksetzen"
unterhalb der Tabelle lässt sich jederzeit wieder bei null anfangen, etwa nachdem
die Ursache eines Problems behoben wurde.

**Log-Snapshots.** Tritt eine Störung auf, sichert das Plugin automatisch einen
Ausschnitt des Logs — zwei Minuten davor und danach — in
`data/plugins/comfoconnect/`. Ausgelöst wird nicht nur durch Fehlermeldungen,
sondern auch durch **Verbindungsabbrüche und verworfene Sitzungen**. Die fängt das
Plugin sauber ab und meldet sie deshalb nur als Warnung — ohne diesen zusätzlichen
Auslöser hätte es also ausgerechnet für den häufigsten Störfall nie einen Snapshot
gegeben. Hintergrund: Das normale Logverzeichnis liegt im
Arbeitsspeicher und wird von LoxBerry aufgeräumt, sobald es zu groß wird. Bei
einem nächtlichen Ausfall war am Morgen deshalb regelmäßig nichts mehr davon übrig.
Die Snapshots überstehen das Aufräumen und einen Neustart.

Ebenfalls neu erfasst: **Abstürze in Hintergrundprozessen**. Python meldet die von
sich aus nur auf einem Nebenkanal, am Logbuch vorbei — ein gestorbener Verbindungs-
oder Nachrichtenprozess blieb dadurch praktisch unsichtbar, während das Plugin nach
außen normal aussah und trotzdem nichts mehr tat. Solche Abstürze landen jetzt als
Fehler im Log und lösen einen Log-Snapshot aus.

Wichtig dabei: Ein Log-Snapshot enthält **immer die vollständigen Details**,
unabhängig vom eingestellten Loglevel. Das Loglevel steuert weiterhin nur, was in
der normalen Logdatei landet — es kann also dauerhaft auf „Fehler" stehen bleiben
(kleines, übersichtliches Log), und im Ernstfall liegt trotzdem die komplette
Vorgeschichte auf DEBUG-Ebene vor. Bisher musste man dafür durchgehend auf DEBUG
schalten und in Kauf nehmen, dass das Log zuwächst.

**Bedienung getrennt von den Einstellungen.** Früher startete jedes Speichern das
Plugin neu, auch wenn sich nur ein Haken geändert hatte. Jetzt gibt es drei
Schaltflächen — Starten/Stoppen, Neu starten und Speichern. Gespeichert wird ohne
Seitenneuaufbau, die Ansicht bleibt also stehen. Liegen beim Starten oder
Neustarten ungespeicherte Änderungen vor, wird nachgefragt.

**Start, Stopp und Neustart laufen in einem Dialog ab.** Solange der Vorgang
läuft, zeigt ein Kringel den Fortschritt; danach schließt sich das Fenster von
selbst. Scheitert der Start, nennt der Dialog den Grund — er liest dafür die
jüngste Fehlermeldung aus dem Plugin-Log. Vorher musste man das Log selbst
durchsehen.

**Diagnose friert nach dem Anhalten ein.** Bisher lief die angezeigte Laufzeit
weiter, obwohl längst nichts mehr lief. Jetzt steht dort der letzte Stand mit
Zeitpunkt.

**IP und PIN jederzeit änderbar,** auch im laufenden Betrieb. Die Ermittlung der
IP lässt sich auch dann anstoßen, wenn schon eine eingetragen ist.

**Installation und Update deutlich schneller.** Die benötigten Systempakete
wurden bisher bei jedem Update neu eingespielt, samt vollständigem
`apt-get update` — rund anderthalb Minuten ohne jede Wirkung. Jetzt wird geprüft,
was tatsächlich fehlt, und nur das installiert. Nebeneffekt: Fehlermeldungen
fremder Paketquellen tauchen nicht mehr im Plugin-Log auf.

**Prozesssteuerung zuverlässig.** Start und Stopp erkannten die eigenen
Hilfsprozesse als laufendes Plugin und schlugen dadurch sporadisch fehl. Die
Erkennung läuft jetzt über `/proc` und prüft Interpreter und Skriptpfad. Reagiert
ein Prozess nicht auf das Beenden-Signal, wird nach fünf Sekunden nachgesetzt.
Ein Klick auf Starten wartet außerdem nicht mehr zwanzig Sekunden — diese Pause
gilt nur noch beim Systemstart, wo sie hingehört.

**Sauberes Beenden.** Beim Neustart meldet sich das Plugin jetzt ordentlich bei
der Lüftungsanlage ab. Vorher hielt die Anlage die alte Verbindung noch mehrere
Sekunden fest, was den Neustart verzögerte.

**Dokumentation aller MQTT-Topics** in der Datei `MQTT-TOPICS.md`.

---

## Hinweise zum Update

Die Einstellungen für die Überwachung sind nach dem Update **ausgeschaltet**. Wer
sie nutzen möchte, aktiviert sie in den Plugin-Einstellungen. Der frühere
Watchdog-Schwellwert wird nicht übernommen, da er anders funktioniert (Sekunden
statt Minuten, und er achtet jetzt auf die Sensordaten statt nur auf die
Verbindung).

Alle bisherigen MQTT-Topics funktionieren unverändert weiter. Die neuen kommen
nur hinzu.

Der Cronjob für den Systemstart wird beim ersten Speichern der Einstellungen neu
geschrieben. Bis dahin startet das Plugin nach einem Neustart des LoxBerry ohne
die vorherige Wartezeit auf das Netzwerk.
