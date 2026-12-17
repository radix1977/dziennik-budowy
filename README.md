# Dziennik budowy (PWA)

Aplikacja webowa do prowadzenia dziennika budowy na telefonie z Androidem:
lista budów, wpisy dzienne z listą prac, pracownicy, sprzęt, materiały z kosztami,
zdjęcia, notatki głosowe (rozpoznawanie mowy w Chrome) i pogoda z YR (met.no) dla godzin 7, 12, 17 i 24.

## Instalacja na telefonie
Otwórz adres strony (GitHub Pages) w Chrome → menu ⋮ → **Zainstaluj aplikację**.

## Dane
Wszystkie dane są zapisywane w pamięci telefonu (IndexedDB), nie na serwerze.
Kopię danych (plik .json, także ze zdjęciami) pobierzesz w zakładce **Zespół i zasoby → Kopia danych**.

## Źródła danych
- Pogoda: [YR / MET Norway](https://api.met.no/) (bieżące odczyty), [Open-Meteo](https://open-meteo.com/) (godziny, w których aplikacja była zamknięta).
- Geokodowanie adresów offline: [GeoNames](https://www.geonames.org/) (CC BY 4.0), plik `geo-pl.json`.
