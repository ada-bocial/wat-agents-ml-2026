# Laboratorium 2 — sprawozdanie: plan klasyfikatora spamu

Repozytorium: https://github.com/ada-bocial/wat-agents-ml-2026

**Claude (aplikacja desktop, karta Code — Claude Code) · Opus 5.5 · poziom rozumowania: Medium**

Pełny zapis sesji jest w [sesje/](sesje/):
* [sesja-1](sesje/sesja-1/) to wykonanie laboratorium.

Szkic sprawozdania przygotował agent na podstawie ustaleń z sesji i moich decyzji. Uzupełniłam dane w nagłówku, przejrzałam treść i naniosłam poprawki po audycie.

Moje decyzje w tej sesji:

- spośród dwóch porównanych wariantów wybrałam A (zliczenia słów + Multinomial NB), a B zostaje jako alternatywa do porównania;
- do reprezentacji przyjęłam sprowadzenie do małych liter i próg `min_df=2`, żeby odciąć pojedyncze literówki i identyfikatory;
- znaki `!` i `$` pominęłam w bazowym podziale na słowa, ale wpisałam je do niewiadomych jako rzecz do sprawdzenia małą próbą, bo w danych widać, że w spamie jest ich dużo więcej.

Agent zaproponował porównanie wariantów, kroki planu, miary oceny, listę niewiadomych i sprawdzanie decyzji walidacją krzyżową na `train.csv`. Przyjęłam te propozycje po przejrzeniu ich uzasadnień. Statystyki z danych i informacje z dokumentacji scikit-learn agent zebrał na moje polecenie, bez modyfikowania plików z `data/`.

## 1. Cel i zakres

Prototyp działa lokalnie. Dostaje **tekst jednej wiadomości e-mail** (temat i treść, kolumna `text`) i zwraca **etykietę `spam` albo `ham`**. Pomaga ocenić, czy z samego tekstu wiadomości da się odróżnić spam od prawidłowej poczty. Nie jest podłączony do skrzynki i niczego nie usuwa.

Dane to podzbiór dydaktyczny korpusu Apache SpamAssassin z 2002 roku:

| plik | rola | wiadomości | ham | spam |
|---|---|---|---|---|
| `data/train.csv` | uczenie | 180 | 120 | 60 |
| `data/validation.csv` | ocena | 60 | 40 | 20 |

Pliki i podział zostają bez zmian. Sumy SHA-256 obu plików zgadzają się z `data/manifest.json`. Wynik na tym zbiorze nie potwierdzi skuteczności na współczesnej poczcie.

## 2. Wybrane podejście i uzasadnienie

### Przygotowanie danych

Dane nie wymagają czyszczenia przed uczeniem. Sprawdziłam to z agentem, tylko odczytując pliki:

- nie ma brakujących wartości ani pustych tekstów w żadnej kolumnie;
- nie ma duplikatów `message_id` ani tekstów wewnątrz zbiorów, ani dokładnych duplikatów między train a validation (także po znormalizowaniu);
- etykiety to wyłącznie `spam`/`ham` i zgadzają się ze źródłem z manifestu (`easy_ham` → `ham`, `spam` → `spam`);
- HTML praktycznie nie występuje (około 1–2% wiadomości), więc nie trzeba go usuwać.

Temat zostaje w tekście, bo jest częścią wiadomości. `message_id` nie jest cechą, służy tylko do odnajdywania wiadomości w wynikach.

### Reprezentacja tekstu: worek słów (zliczenia)

Każda wiadomość to wektor liczb: ile razy wystąpiło w niej każde słowo ze słownika.

- **Małe litery.** „FREE” i „free” to to samo słowo.
- **Tokeny to ciągi co najmniej 2 znaków alfanumerycznych.** To domyślne ustawienie `CountVectorizer` w scikit-learn. Interpunkcja, w tym `!` i `$`, jest pomijana.
- **`min_df=2`.** Do słownika trafiają tylko słowa, które występują w co najmniej 2 wiadomościach treningowych. Odcina to literówki i pojedyncze identyfikatory. W przybliżonym podziale na słowa z rozpoznania danych (liczone z własną regułą tokenów agenta — z apostrofami, bez liczb — a nie samym `CountVectorizer`) liczba unikalnych słów spada z około 7319 do 2778 przy 180 przykładach (faktyczny rozmiar słownika `CountVectorizer` po zastosowaniu tego progu może się nieco różnić).
- **Słownik budowany jest wyłącznie z `train.csv`.** Według dokumentacji słowa niewidziane przy dopasowaniu są pomijane przy przekształcaniu nowych wiadomości. Słownik zapisuję więc razem z modelem.

Reprezentacja **zachowuje** to, jakie słowa wystąpiły i ile razy. **Traci** kolejność słów, wielkość liter i interpunkcję. Utrata interpunkcji jest świadomym uproszczeniem wersji bazowej. Na danych treningowych `!` występuje średnio 6,8 razy w spamie i 0,6 razy w ham, a `$` w 55% spamu i 8% ham. Dlatego sprawdzenie tych znaków wpisałam do niewiadomych (sekcja 5, punkt 1).

Dane uzasadniają podejście oparte na słowach. W train słowa wyraźnie różnią klasy: w spamie częściej występują *please, remove, money, million, free*, w ham *wrote, re, date, server*.

### Model: Multinomial Naive Bayes

Model uczy się z przykładów, jak często każde słowo występuje w spamie, a jak często w ham, oraz jaki jest udział obu klas. Nowa wiadomość dostaje tę klasę, dla której jej słowa są łącznie bardziej prawdopodobne. Parametry: `alpha=1.0` (wygładzanie Laplace'a, czyli słowo nieobecne w klasie nie dostaje zerowego prawdopodobieństwa) i proporcje klas z train (`fit_prior=True`), czyli 2/3 ham i 1/3 spam.

Dlaczego ten model:

- według dokumentacji scikit-learn jest przeznaczony do zliczeń słów, a jako typowe zastosowanie wymienia filtrowanie spamu;
- ma praktycznie jeden parametr i dobrze radzi sobie przy małej liczbie przykładów (180) i dużej liczbie cech (około 2,8 tys.);
- łatwo go interpretować, bo prawdopodobieństwa słów w klasach można przejrzeć i zobaczyć, czego model się nauczył.

Ograniczenia: zakłada niezależność słów, a jego prawdopodobieństwa (`predict_proba`) według dokumentacji nie są wiarygodną miarą pewności.

### Porównanie z alternatywą: TF-IDF + regresja logistyczna

| | **A (wybrane): zliczenia + Multinomial NB** | **B: TF-IDF + regresja logistyczna** |
|---|---|---|
| Reprezentacja | liczba wystąpień słów | wystąpienia ważone rzadkością słowa, znormalizowane do długości wiadomości |
| Co trzeba dopasować na train | słownik, prawdopodobieństwa słów, proporcje klas | słownik, wagi IDF, wagi modelu |
| Mało danych | dobrze: liczenie częstości, jeden parametr | wymaga regularyzacji (`C`), bo cech jest dużo więcej niż przykładów |
| Nierówne klasy | prior z proporcji train | `class_weight` |
| Interpretacja | prawdopodobieństwa słów w klasach | wagi słów (dodatnie lub ujemne) |

Wybrałam A jako podejście główne, bo jest prostsze, ma mniej parametrów do ustawienia przy 180 przykładach, a dokumentacja scikit-learn wprost wymienia naive Bayes jako metodę stosowaną do filtrowania spamu. B posłuży do porównania na tym samym podziale i tymi samymi miarami. Nie będzie wybierane jako „zwycięzca” na podstawie walidacji.

## 3. Kroki planu i ich zależności

| # | Krok | Wejście | Wynik | Kto korzysta |
|---|---|---|---|---|
| 1 | Wczytanie i kontrola danych (3 kolumny, etykiety tylko `spam`/`ham`, brak pustych), bez modyfikacji plików | `train.csv`, `validation.csv` | dwie tabele | 2, 6 |
| 2 | **Dopasowanie słownika** (małe litery, tokeny ≥ 2 znaki, `min_df=2`) | tylko `text` z train | słownik: słowo → numer kolumny | 3, 5 |
| 3 | Zamiana tekstów treningowych na macierz zliczeń | teksty train + słownik | macierz 180 × około 2,8 tys. | 4 |
| 4 | **Uczenie Multinomial NB** (`alpha=1`) | macierz z kroku 3 + `label` z train | proporcje klas i prawdopodobieństwa słów w klasach | 5 |
| 5 | **Zapis artefaktu**: słownik i model razem | wyniki kroków 2 i 4 | jeden plik modelu | 6 |
| 6 | Przewidywanie na validation: tylko przekształcenie tekstów zapisanym słownikiem, bez ponownego dopasowania i bez etykiet | teksty validation + artefakt | przewidziana etykieta dla każdego `message_id` | 7 |
| 7 | Ocena: porównanie przewidywań z `label` | przewidywania + etykiety validation | macierz pomyłek, miary, listy FN i FP | sprawozdanie |
| 8 | Alternatywa B: kroki 2–7 z TF-IDF i regresją logistyczną | jak wyżej | druga macierz pomyłek | porównanie |

**Dopasowywane tylko na `train.csv`:** słownik (krok 2), w wariancie B także wagi IDF, oraz parametry modelu (krok 4). Walidacja nie wpływa na żaden z tych elementów.

**Zapisywane razem z modelem:** słownik z ustawieniami (małe litery, wzorzec tokenów, `min_df`), prawdopodobieństwa słów i proporcje klas, kolejność klas (`classes_`) oraz sumy SHA-256 plików, na których uczono. Bez słownika nie da się przekształcić nowej wiadomości tak samo jak przy uczeniu.

**Etykiety** są potrzebne przy uczeniu (krok 4) i przy ocenie (krok 7). Przewidywanie (krok 6) ich nie używa.

Pliki z uczenia i małych prób zapisuję osobno, poza `data/`.

## 4. Planowana ocena

**Dane:** `validation.csv` (40 ham, 20 spam). Te wiadomości nie biorą udziału w budowie słownika ani w uczeniu. Walidację liczę raz, na końcu. Decyzje wymagające porównań (mała próba z `!` i `$`) podejmuję walidacją krzyżową na `train.csv`, żeby walidacja pozostała niezależna.

**Porównanie:** dla każdego `message_id` zestawiam przewidzianą etykietę z prawdziwą. Klasa pozytywna to `spam`:

- **TP** — spam rozpoznany jako spam,
- **FN** — spam uznany za prawidłową wiadomość (**przeoczony spam**),
- **FP** — prawidłowa wiadomość uznana za spam (**fałszywy alarm**),
- **TN** — ham rozpoznany jako ham.

**Miary:**

| Miara | Wzór | Co pokazuje | Jedna pomyłka zmienia ją o |
|---|---|---|---|
| Macierz pomyłek | TP, FN, FP, TN | podstawa; podaję liczby, nie tylko procenty | — |
| Czułość dla spamu (recall) | TP / (TP + FN) | jaka część spamu została wykryta, czyli **przeoczony spam** | 5 pkt proc. (20 spamów) |
| Odsetek fałszywych alarmów (FPR) | FP / (FP + TN) | jaka część prawidłowej poczty trafiła do spamu, czyli **fałszywe alarmy** | 2,5 pkt proc. (40 ham) |
| Precyzja dla spamu | TP / (TP + FP) | ile oznaczonych jako spam to naprawdę spam; zależy od proporcji klas w zbiorze | — |
| Dokładność (accuracy) | (TP + TN) / 60 | tylko pomocniczo | — |

Sama dokładność może wprowadzać w błąd. Model, który zawsze odpowiada `ham`, ma na tej walidacji 66,7% dokładności i 0% czułości dla spamu. Dlatego podaję też ten punkt odniesienia.

Dodatkowo:

- listy `message_id` wiadomości FN i FP, żeby przejrzeć, dlaczego model się pomylił;
- miary w dwóch wersjach: na całej walidacji i bez 5 spamów walidacyjnych, które są bliskimi kopiami spamów treningowych (sekcja 5, punkt 2);
- domyślny próg (wygrywa bardziej prawdopodobna klasa), niedostrajany na walidacji.

## 5. Niewiadome i możliwe korekty

| # | Założenie / niewiadoma | Jak sprawdzę | Co zmienię, jeśli się nie potwierdzi |
|---|---|---|---|
| 1 | Pominięcie `!` i `$` nie traci ważnej informacji, choć w train `!` występuje średnio 6,8 vs 0,6 razy, a `$` w 55% vs 8% wiadomości | mała próba: wzorzec tokenów uwzględniający `!` i `$`, porównanie czułości i FPR walidacją krzyżową na train | jeśli czułość rośnie bez wzrostu FP, dodam te znaki do reprezentacji |
| 2 | Walidacja zawiera nowe wiadomości, ale 5 spamów walidacyjnych ma 85–93% słów wspólnych ze spamami z train, a 5 tematów wątków występuje w obu zbiorach | miary na walidacji bez tych wiadomości | przy dużym spadku jako główny wynik podam wersję bez bliskich duplikatów |
| 3 | Model uczy się cech spamu, a nie formy dyskusji na listach (w train temat z `Re:` ma 42% ham i 7% spamu, cytowanie `>` 47% vs 5%; słowa *wrote*, *newsisfree*, *url*/*date* z wiadomości RSS) | przegląd słów o największym wpływie w modelu i wiadomości FN/FP | jeśli dominują takie artefakty, usunę te nagłówki lub tokeny i sprawdzę ponownie |
| 4 | Tokeny anonimizacji (*spamassassin*, *zzzz*, po 17% w obu klasach) są neutralne | wpływ tych słów w modelu | jeśli mają duży wpływ, usunę je |
| 5 | Wynik na 20 spamach jest miarodajny | podam liczby pomyłek; rozrzut sprawdzę walidacją krzyżową na train | różnicy 1–2 wiadomości między A i B nie uznam za przewagę |
| 6 | `min_df=2` i małe litery nie usuwają ważnych słów | odsetek słów spoza słownika w walidacji, osobno dla spamu i ham | jeśli w spamie jest ich dużo więcej, obniżę `min_df` |
| 7 | Długie wiadomości (do około 20 tys. znaków) nie zaburzają decyzji NB | błędy w zależności od długości wiadomości | zliczenia binarne (`binary=True`) albo reprezentacja z wariantu B |
| 8 | Proporcja 2:1 z train jest właściwym priorem | nie da się sprawdzić na tych danych, bo proporcje ustalono na potrzeby zajęć | ustawię `class_prior`, gdy będzie znana rzeczywista proporcja |
| 9 | Wystarczy decyzja bez progu; `predict_proba` w NB nie jest wiarygodną pewnością | — | przed użyciem progu skalibruję prawdopodobieństwa na train |
| 10 | Nie wiadomo, który błąd jest gorszy, FN czy FP | decyzja zespołu; prototyp nie usuwa poczty | jeśli FP ma być bliski zera, przesunę próg (dobrany na train) |
| 11 | Wielkie litery i znaki spoza ASCII (17% spamu vs 3% ham) nie są potrzebne | przegląd wiadomości FN | rozważę dodatkowe cechy |
| 12 | Dane z 2002 roku przenoszą się na współczesną pocztę | nie do sprawdzenia na tym zbiorze | to ograniczenie zakresu prototypu |