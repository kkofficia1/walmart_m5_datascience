# Absatzprognose für eine Filiale (M5-Daten)

## Frage

Wie gut lässt sich der tägliche Absatz einer Filiale 28 Tage im Voraus vorhersagen?

Gedachte Nutzung: Die Filialleitung plant damit den Einkauf. Eine zu hohe Prognose bindet Geld und Lagerplatz (bei Lebensmitteln droht Verderb), eine zu niedrige führt zu leeren Regalen.

## Daten

[M5 Forecasting - Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy) (Kaggle): tägliche Verkaufszahlen von Walmart.

Die Daten liegen nicht im Repository. Zum Nachvollziehen die CSV-Dateien bei Kaggle herunterladen und in den Ordner `data/` legen.

## Stand

- Filiale `CA_1`, Warengruppe Hobby
- Explorative Analyse auf Artikel-, Wochentags- und Wochenebene
- Nächster Schritt: Baseline

## Beobachtungen

### Einzelartikel (HOBBIES_1_001)

- Sehr unregelmäßiger Verkauf mit einzelnen Spitzen, maximal 5 Stück pro Tag.
- In der ersten Hälfte des Zeitraums keine Verkäufe. Vermutlich wurde der Artikel erst später ins Sortiment aufgenommen (noch nicht geprüft).

### Wochentagsmuster (Warengruppe)

- Der Samstag ist im Durchschnitt der stärkste Verkaufstag.
- Bis Montag fallen die Verkäufe stark, danach schwächer bis zum Tiefpunkt am Mittwoch.
- Donnerstag liegt nur minimal höher, zum Wochenende steigen die Verkäufe deutlich.

### Verlauf über die Wochen (Warengruppe)

- Die Wochenwerte schwanken stark.
- Rund um den Jahreswechsel 2011/12 gibt es einen Einbruch, ab etwa Anfang 2013 erholt und stabilisiert sich das Niveau mit leichten Steigerungen.
- Die Ursache des Einbruchs ist offen.

### Folgerung für die Baseline

Da sich das Absatzniveau über die Jahre verschiebt, mittle ich nur die jüngsten Wochen und vergleiche n = 4, 8 und 12.

## Installation (Windows)

```
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```