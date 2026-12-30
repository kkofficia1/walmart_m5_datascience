# Absatzprognose für eine Filiale (M5-Daten)

## Frage

Wie gut lässt sich der tägliche Absatz einer Filiale 28 Tage im Voraus vorhersagen?

Gedachte Nutzung: Die Filialleitung plant damit den Einkauf. Eine zu hohe Prognose bindet Geld und Lagerplatz (bei Lebensmitteln droht Verderb), eine zu niedrige führt zu leeren Regalen.

## Daten

[M5 Forecasting - Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy) (Kaggle): tägliche Verkaufszahlen von Walmart.

Die Daten liegen nicht im Repository. Zum Nachvollziehen die CSV-Dateien bei Kaggle herunterladen und in den Ordner `data/` legen.

## Stand

- Start mit der Filiale `CA_1`
- Erster Plot für den Artikel `HOBBIES_1_001`

### Erste Beobachtungen

- Der Verkauf ist sehr unregelmäßig, mit einzelnen Spitzen und höchstens 5 Stück pro Tag.
- In der ersten Hälfte des Zeitraums wurde der Artikel nicht verkauft.
- Vermutung (noch zu prüfen): Er kam erst später ins Sortiment. Prüfung über `sell_prices.csv`.

## Geplantes Vorgehen

1. Zeit vor der Einführung eines Artikels entfernen
2. Wochentagsmuster auf Artikel- und Warengruppenebene untersuchen
3. Baseline: Mittelwert der letzten n gleichen Wochentage (Vergleich z. B. n = 4, 8, 12)
4. Bewertung auf zurückgehaltenen 28 Tagen mit MAE oder RMSE
5. Danach ein Machine-Learning-Modell, das die Baseline schlagen muss

## Installation (Windows)

```
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```