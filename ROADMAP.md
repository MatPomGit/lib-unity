# lib-unity: roadmapa

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P2 (uruchomić po potwierdzeniu odbiorcy lub środowiska)
**Szacunek:** 1–2 po dostępie do edytora PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

## Punkt wyjścia

0.1.0: ograniczony adapter odczytowy oficjalnego Unity CLI; testy z podstawionym procesem, bez odbioru na rzeczywistym edytorze.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main dcb2da1411](https://github.com/MatPomGit/lib-unity/commit/dcb2da1411aef0b86e055d1dc47125daa081a52d) · [README](https://github.com/MatPomGit/lib-unity/blob/dcb2da1411aef0b86e055d1dc47125daa081a52d/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-unity/blob/dcb2da1411aef0b86e055d1dc47125daa081a52d/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-unity/blob/dcb2da1411aef0b86e055d1dc47125daa081a52d/src/lib_unity/__main__.py).

## Kolejność realizacji

1. **Pierwsze zadanie.** Wykonać trzy opisane zapytania odczytowe na jednym wspieranym edytorze z pustym projektem. Zapisać wersje Unity i CLI oraz faktycznie dostępne odpowiedzi.
2. **Weryfikacja.** Sprawdzić brak CLI, rozłączony edytor, timeout i niepoprawny JSON. Zbudować wheel i dodać przykład odczytu z przypiętym środowiskiem.
3. **Odbiór i dalszy zakres.** Zachować listę dozwolonych zapytań; bez `command`, `eval`, modyfikacji scen i zależności LLM.

## Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.
