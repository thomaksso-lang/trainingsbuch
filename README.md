# Trainingsbuch

Persönliche Web App zum Dokumentieren von Krafttraining, Körperwerten und Ausdauer. Leitet aus den Einträgen Analysen und eine Empfehlung für die nächste Einheit ab.

## Nutzung

Live unter https://thomaksso-lang.github.io/trainingsbuch

Auf dem Handy über das Browsermenü zum Home Bildschirm hinzufügen, dann läuft sie wie eine App und auch offline.

## Aufbau

Vier Ansichten. Heute mit Tagesplan, Wochenfortschritt je Disziplin und Kalorienziel. Eintragen mit RiR je Satz und gruppiertem, bearbeitbarem Verlauf. Konfiguration mit Plan, Wochentagen, Werten und Backup. Analyse mit Kraftverlauf, Körpergewicht, Wochenvolumen, Ausdauerleistung, Watt gegen Herzfrequenz und Excel Export.

## Trainingsplan

Unter Plan lassen sich Trainingstage und Übungen anlegen oder aus einer Excel Vorlage importieren. Die Vorlage liegt im Repository als vorlage-trainingsplan.xlsx. Der Import läuft ohne KI direkt im Browser. Die Gewichtsempfehlung für die nächste Einheit folgt der doppelten Progression, gesteuert über Reps in Reserve.

## Datenschutz

Alle Trainingsdaten bleiben ausschließlich lokal im Browser des Geräts. Es gibt keinen Server und keine Übertragung. Sicherung und Geräteumzug laufen über die Backup Funktion unter Ziele, die eine JSON Datei exportiert und importiert.
