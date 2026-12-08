# Laboratorium 1 — sprawozdanie

Repozytorium: https://github.com/ada-bocial/wat-agents-ml-2026

**Claude (aplikacja desktop, karta Code — Claude Code) · Opus 5.5 · Medium**

W trakcie sesji nie zmieniałam modelu ani poziomu rozumowania. Pełny zapis sesji jest w [sesje/](sesje/):

* [sesja-1](sesje/sesja-1/) to instalacja skilla `sprawdz-przed-oddaniem`,
* [sesja-2](sesje/sesja-2/) to wykonanie laboratorium.

Sprawozdanie zredagował agent na podstawie moich poleceń i odpowiedzi z sesji 2, a następnie je przeczytałam i poprawiłam.

## 1\. Jaki wynik zlecono, jakie zmiany były dozwolone i o jakie informacje do odbioru poproszono agenta?

Zleconym wynikiem był raport dla `data/exercise.csv` zapisany w `results/exercise-summary.json` oraz uruchomienie gotowego testu.

W pierwszej wiadomości poprosiłam agenta, żeby na podstawie zadania i `README.md` wyjaśnił działanie `describe_data.py`, jak go uruchomić i jak działa test, pokazał jedną wiadomość z `data/exercise.csv` z opisem pól oraz sprawdził mój folder i wersję Pythona — z wyraźnym zastrzeżeniem, żeby na razie niczego nie uruchamiał i nie zmieniał. Agent nie uruchamiał Pythona i nie zmienił plików, a do przejrzenia folderu użył poleceń tylko do odczytu (`ls`, `head`, `cat`, odczyt `PATH`) i sam o tym poinformował.

W etapie 1 nie wolno było zmieniać kodu, danych ani testów. W etapie 2 dopuszczalna była tylko zmiana jednej etykiety w `data/exercise.csv`.

Sama w rozmowie wprost poprosiłam głównie o sprawdzenie folderu i wersji Pythona, a w kolejnych krokach przeszłam dalej hasłem „od razu przejdźmy do kroku 3” oraz kliknięciem „Tak, uruchom test”. Natomiast szczegółowy podział na zakres odbioru (wskazanie ścieżki raportu, odczyt `input_file` i liczebności, wynik i zakres testu) zaproponował i zrealizował sam agent ze swojej inicjatywy.

## 2\. Jak powstał raport?

* **Wejście:** `data/exercise.csv` (8 wiadomości).
* **Polecenie** (uruchomione w folderze `lab1/project`):

```text
  py -3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json
  ```

* **Narzędzie:** agent wybrał polecenie, a aplikacja Claude Code wykonała je swoim narzędziem PowerShell.
* **Środowisko:** mój komputer (Windows 11), Python 3.13.0. Wynik `py -3 --version` brzmiał `Python 3.13.0`, a pole `runtime` w raporcie wskazuje `...\Python313\python.exe`. Mam też zainstalowany Python 3.9, ale nie został użyty.
* **Wynik procesu:** `Report saved: ...\results\exercise-summary.json` oraz `Messages: 8; labels: {'ham': 5, 'spam': 3}`, kod wyjścia 0.

Przed uruchomieniem nie było folderu `results/`, więc raport (zapisany o 13:08:45) pochodzi z tego uruchomienia. `input_file` wskazuje `...\lab1\project\data\exercise.csv`, czyli plik z polecenia. Suma `input_sha256` (`95e9049f…`) zgadzała się z sumą `exercise.csv` w `data/manifest.json`.

**Liczebności w etapie 1:** 8 wiadomości, w tym 5 ham (`exercise-001`, `003`, `004`, `006`, `008`) i 3 spam (`002`, `005`, `007`). Zgadza się to z etykietami w `manifest.json`.

**Końcowy raport:** [project/results/exercise-summary.json](project/results/exercise-summary.json). Jest to raport z ponownego uruchomienia w etapie 2 (13:44:04), dlatego pokazuje 8 wiadomości, w tym 4 ham i 4 spam (szczegóły w punkcie 5).

## 3\. Który fragment wyjaśniłam?

**Fragment:** `project/README.md`, linia 18 („Counting physical lines in the CSV does not count messages”), razem z plikiem `project/tests/fixtures/messages.csv`.

**Moje wyjaśnienie:** skrypt czyta CSV jako rekordy wiadomości, a nie zwykłe linie tekstu, bo treść maila potrafi zajmować kilka linijek.

**Mały przypadek:** plik testowy ma 10 linii. Ile wiadomości policzy skrypt?

**Przewidywanie (zapisane przed sprawdzeniem):** skrypt policzy 3 wiadomości, czyli tyle, ile jest rekordów w `messages.csv`. Raport powstanie, bo w danych nie ma błędów, a kod wyjścia będzie 0. Uczciwie zaznaczam, że agent już w pierwszej odpowiedzi wspomniał, iż plik testowy ma 3 wiadomości (2 ham, 1 spam) i że liczba linii to nie liczba wiadomości, więc znałam już ten kontekst z jego wcześniejszej wiadomości.

**Sprawdzenie:** bezpieczna próba bez zmieniania plików projektu.

* Policzenie linii pliku dało 10.
* Uruchomienie `describe_data.py` na tym pliku z raportem zapisanym poza projektem (w folderze tymczasowym) dało `Messages: 3; labels: {'ham': 2, 'spam': 1}` i kod wyjścia 0.
* `git status` nie pokazał zmian w projekcie.

**Wniosek:** przewidywanie było trafne. 10 linii to nagłówek i 3 wiadomości po 3 linie. Tekst w cudzysłowie jest jednym polem, nawet gdy zawiera znaki nowej linii. (Dodatkowa obserwacja agenta: `Measure-Object -Line` w PowerShellu pokazało 7 linii, bo pomija puste linie).

## 4\. Jak uruchomiono gotowy test, jaki był wynik i czego dotyczyło sprawdzenie?

Polecenie, uruchomione w `lab1/project` po raporcie z etapu 1:

```text
py -3 -m unittest discover -s tests -v
```

Wynik: `test_cli_writes_expected_counts ... ok`, `Ran 1 test`, `OK`, kod wyjścia 0. Suma kontrolna `results/exercise-summary.json` przed testem i po nim była taka sama, więc test nie zmienił mojego raportu.

Moimi słowami: test odpala skrypt na osobnych, sztucznych wiadomościach testowych w folderze tymczasowym, żeby sprawdzić, czy program działa zgodnie z oczekiwaniem i nie psuje moich plików z `data/` ani gotowego raportu. Sprawdza też, czy program kończy się bez błędu (kod 0), czy plik raportu się tworzy i czy policzone liczby wiadomości oraz etykiet zgadzają się z wartościami wpisanymi w teście na sztywno. Taki test potwierdza działanie na tym małym zestawie testowym, ale nie gwarantuje, że na innych danych wszystko zadziała idealnie albo że model będzie dobrze klasyfikował prawdziwy spam.

## 5\. Etap 2: zmiana etykiety

**Zmiana:** `exercise-001`, etykieta `ham` zmieniona na `spam`. Agent zmienił tylko tę etykietę i niczego nie uruchamiał. Porównanie z kopią sprzed zmiany pokazało jedną zmienioną linię (`",ham` → `",spam`). Inne pola, kod i dane testowe pozostały bez zmian.

**Moje przewidywania (zapisane przed ponownym uruchomieniem):**

1. Stary raport nie opisuje już aktualnych danych. Po zmianie etykiety zmienia się zawartość pliku, a z nią suma kontrolna.
2. Liczba ham spadnie z 5 na 4, liczba spam wzrośnie z 3 na 4, a łączna liczba wiadomości nadal będzie 8.
3. Potrzebne operacje: ponownie uruchomić `describe_data.py`, żeby przeliczyć etykiety i wygenerować aktualny raport z nową sumą. Potem odczytać ten plik i porównać go z przewidywaniem i z poprzednim raportem.

Uczciwie zaznaczam, że przed zapisaniem moich przewidywań agent napisał już wprost w rozmowie o zmianie „ham −1, spam +1, łączna liczba bez zmian” oraz opisał, jakie kroki wykonać.

**Sprawdzenie przed ponownym uruchomieniem:** w starym raporcie `input_sha256` = `95e9049f…`, a aktualny plik ma `7dc8080d…`. Stary raport był więc nieaktualny.

**Ponowne uruchomienie** (to samo polecenie co w punkcie 2) dało `Messages: 8; labels: {'ham': 4, 'spam': 4}` i kod wyjścia 0. Nowy raport zapisano o 13:44:04.

||przed zmianą (13:08:45)|przewidywanie|po nowym wykonaniu (13:44:04)|
|-|-|-|-|
|ham|5|4|4|
|spam|3|4|4|
|razem|8|8|8|
|`input_sha256`|`95e9049f…`|zmieni się|`7dc8080d…` (zgodna z aktualnym plikiem)|

Wynik zgadza się z przewidywaniem. Między raportami zmieniły się tylko liczby ham/spam i suma kontrolna. Liczebności nie były poprawiane ręcznie, a testu w tym etapie nie uruchamiałam ponownie. (Jak zauważył agent, sama łączna liczba wiadomości nie pokazałaby, że dane się zmieniły — widać to w `label_counts` i `input_sha256`).

## Uwagi techniczne

* Agent dodał na moje polecenie plik [../.gitattributes](../.gitattributes), który wyłącza zamianę końców linii dla plików `.csv`, `.eml`, `.json` i `.jsonl`. Git na Windows (`core.autocrlf=true`) zamieniłby LF na CRLF, a wtedy sumy SHA-256 po sklonowaniu repozytorium nie zgadzałyby się z raportem i z `manifest.json`. Agent sprawdził to symulacją klonowania:

  * bez tego pliku `exercise.csv` nie zgadzał się z raportem, a 0 z 12 plików `.eml` zgadzało się z manifestem,
  * z tym plikiem wszystkie sumy się zgadzały.
* Zapis sesji jest natywnym eksportem Claude Code (pliki `.jsonl` z `%USERPROFILE%\.claude\projects\...`), skopiowanym bez zmian.

