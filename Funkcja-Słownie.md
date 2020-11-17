# Funkcja arkusza do zamiany kwoty pisanej słownie.

## Argumenty
* Kwota - wymagany, liczba z przedziału -10^15 : 10^15
* Grosze_Ułamkowo - opcjonalnie typu Boolean (Prawda, Fałsz, 0,1), domyślna wartość Fałsz oznacza zwrócenie groszy słownie, w przeciwnym przypadku format groszy to "00/100"
* Waluta - opcjonalnie typu String, jeśli zdefiniowany zostaje użyty zamiast złotych. **Nie odmienia się przez przypadki** dlatego najlepiej użyć kodu waluty, np. "EUR"
Zdefiniowanie waluty powoduje automatyczną zmianę formatu groszy na "00/100"

## Uwagi
modSlownie.bas zawiera opis funkcji który jest widoczny w oknie dialogowym Wstawianie Funkcji.
Opis ten zawarty jest w ukrytych atrybutach modułu, dlatego zalecane jest zaimportowanie całego modułu z okna VB edytora
z menu: File/Import File (CTRL+M) i wskazanie modułu zapisanego wcześniej na dysku.

