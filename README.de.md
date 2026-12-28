# Sparpfad

[English](README.md) | **Deutsch**

Sparpfad ist ein persönlicher Budget- und Sparplaner fürs Handy. Ich lege für jede Kategorie ein Monatslimit fest, trage meine Ausgaben ein und spare auf Ziele hin.

Diese Seite stellt das Projekt vor. Der Quellcode ist privat, und die App nutze ich nur selbst. Alle Zahlen in den Screenshots sind erfunden.

<p>
<img src="screenshots/overview.png" width="240" alt="Übersicht mit dem Restbudget des Monats und den letzten Ausgaben">
<img src="screenshots/dashboard.png" width="240" alt="Dashboard mit Kennzahlen und Ausgaben pro Monat">
<img src="screenshots/savings.png" width="240" alt="Sparansicht mit dem Fortschritt bei zwei Sparzielen">
</p>

## Funktionen

- **Budget:** Monatslimits pro Kategorie, mit Hinweis bei Überschreitung
- **Ausgaben:** schnell erfasst mit Kategorie, Datum und Notiz; Gelöschtes lässt sich direkt wiederherstellen
- **Sparziele:** Fortschritt und voraussichtlicher Zielmonat bei der geplanten Monatsrate
- **Dashboard:** Ausgaben, Kategorien und Erspartes über 3, 6 oder 12 Monate, dazu der aktuelle Monat im Vergleich zum Vormonat
- **Backup:** alle Daten als Datei sichern und auf einem anderen Gerät wiederherstellen

Die App passt sich größeren Bildschirmen an und hat einen hellen und einen dunklen Modus.

<img src="screenshots/dashboard-desktop.png" width="720" alt="Dashboard am Computer mit Diagrammen in zwei Spalten">

<p>
<img src="screenshots/budget.png" width="240" alt="Budgetansicht mit Limit und Fortschrittsbalken pro Kategorie">
<img src="screenshots/dashboard-dark.png" width="240" alt="Dashboard im dunklen Modus">
</p>

## Technik

- Reines HTML, CSS und JavaScript, ohne Framework und ohne Build-Schritt
- Lässt sich auf dem Startbildschirm installieren und funktioniert nach dem ersten Besuch auch offline
- Die Budgetdaten liegen im Browser, nicht auf einem Server
- Ein automatischer Browsertest deckt die wichtigsten Abläufe ab

Die Oberfläche der App ist auf Englisch, die Beträge sind in Euro.
