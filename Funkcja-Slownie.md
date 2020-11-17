# Funkcja arkusza do zamiany kwoty słownie
robik79@gmail.com

2020-11-17

[Kod tutaj](https://github.com/rwlupus/master/blob/master/VBA/slownie.txt)

## Argumenty
* Kwota - wymagany, liczba z przedziału -10^15 : 10^15
* Grosze_Ułamkowo - opcjonalnie typu Boolean (Prawda, Fałsz, 0,1), domyślna wartość Fałsz oznacza zwrócenie groszy słownie, w przeciwnym przypadku format groszy to "00/100"
* Waluta - opcjonalnie typu String, jeśli zostanie zdefiniowany to będzie użyty zamiast złotych. **Nie odmienia się przez przypadki** dlatego najlepiej użyć kodu waluty, np. "EUR"
Zdefiniowanie waluty powoduje automatyczną zmianę formatu groszy na "00/100"

## Uwagi
Napisanie funkcji właściwie dla rozrywki, inspirowane pomysłem zaczerpniętym z:

[http://akademia-vba.pl/](http://akademia-vba.pl/2011/04/24/odwieczny-problem-funkcja-slownie/)

Oprócz dodania dodatkowych argumentów funkcji zaobserwowano następujące różnice w działaniu w stosunku do aktualnej wersji: 

"Funkcja Słownie v.1.02 (Akademia-VBA.pl)"

* dla pustej komórki stara funkcja zwraca "# Brak kwoty!", nowa zwraca pusty string
* dla kwoty mniejszej niż 1zł stara funkcja zwraca jedynie grosze, nowa zwraca "zero złotych"
* poprawione zaokrąglanie, funkcja źródłowa dla 12.9999 zwraca "dwanaście złotych sto groszy
"
* kosmetyczna i praktycznie niezauważalna zmiana: poprawione usuwanie nadmiarowych spacji w środku tekstu


Coś nie działa? Masz uwagi albo prośbę o modyfikację? Pisz.