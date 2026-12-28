<img src="icon.svg" width="72" alt="App-Icon von Sparpfad: weiße Buchstaben SP auf Grün">

# Sparpfad

[English](README.md) | **Deutsch**

Sparpfad ist eine persönliche Budget- und Spar-App fürs Handy. Ich plane jeden Monat, trage Einnahmen und Ausgaben ein und sehe, was am Ende zum Sparen übrig bleibt.

Diese Seite stellt das Projekt vor. Der Quellcode ist privat, und die App nutze ich nur selbst. Alle Namen und Zahlen in den Screenshots sind erfunden.

<p>
<img src="screenshots/dashboard.png" width="240" alt="Dashboard mit Gesamtersparnis, Kennzahlen und Ausgaben pro Monat">
<img src="screenshots/overview.png" width="240" alt="Übersicht mit dem Restbudget des Monats und den letzten Ausgaben">
<img src="screenshots/budget.png" width="240" alt="Budgetansicht mit zwei Einnahmequellen und einem Limit für jede Ausgabenkategorie">
</p>

## Funktionen

- **Monatsplan:** Einnahmen, Ausgaben und Sparbeträge für den aktuellen Monat oder bis zu ein Jahr im Voraus, für jeden Monat oder nur für einen
- **Mehrere Einnahmen:** jede Quelle einzeln aufgeführt, erst geplant und dann als erhalten markiert
- **Ausgaben:** schnell erfasst mit Kategorie, Datum und Notiz; geplante Rechnungen lassen sich mit einem Tipp als bezahlt markieren, und bei überschrittenem Limit erscheint ein Hinweis
- **Sparen:** Ziele mit oder ohne Zielbetrag, dazu „Saved extra“: Was im Monat übrig bleibt, wird automatisch weitergetragen
- **Kredite:** geliehenes und verliehenes Geld mit Rückzahlungen, Fälligkeiten und offenem Betrag
- **Erinnerungen:** eine Kalenderdatei mit Hinweisen zu Rechnungen, Sparbeträgen, Krediten und zum Monatsanfang
- **Dashboard:** Ausgaben, Kategorien und Erspartes über 3, 6 oder 12 Monate, dazu der aktuelle Monat im Vergleich zum Vormonat
- **Backup:** alle Daten als Datei sichern und auf einem anderen Gerät wiederherstellen

<p>
<img src="screenshots/savings.png" width="240" alt="Sparansicht mit Gesamtbetrag, Geld in Sparzielen und zusätzlich Gespartem">
<img src="screenshots/loans.png" width="240" alt="Kreditansicht mit offenen Beträgen in beide Richtungen und dem Stand einer Rückzahlung">
<img src="screenshots/reminders.png" width="240" alt="Erinnerungen mit einem Tag für jede Rechnung und jedes Sparziel">
</p>

## Design

Ruhige Pastelltöne geben jedem Bereich eine eigene Farbe: Grün fürs Sparen, Blau für Einnahmen, Pfirsich für Ausgaben und Lavendel für Kredite. Die App hat einen hellen und einen dunklen Modus und passt sich größeren Bildschirmen an.

<img src="screenshots/dashboard-desktop.png" width="720" alt="Dashboard am Computer mit Diagrammen in zwei Spalten">

<img src="screenshots/dashboard-dark.png" width="240" alt="Dashboard im dunklen Modus">

## Technik

- Reines HTML, CSS und JavaScript, ohne Framework und ohne Build-Schritt
- Lässt sich zum Startbildschirm hinzufügen und funktioniert nach dem ersten Besuch auch offline
- Die Budgetdaten liegen im Browser, nicht auf einem Server
- Ein automatischer Browsertest deckt die wichtigsten Abläufe ab

Die Oberfläche der App ist auf Englisch, die Beträge sind in Euro.
