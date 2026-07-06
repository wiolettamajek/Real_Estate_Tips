# Rozdział 19. System oceny mieszkania (scoring)

> „Kiedy oceniasz mieszkania sercem, każde wydaje się wyjątkowe. Kiedy oceniasz je liczbami, prawda wychodzi na jaw.”

Po obejrzeniu kilku mieszkań łatwo się pogubić: to miało lepszą kuchnię, tamto lepszy dojazd, a jeszcze inne balkon, ale gorszą cenę. Pamięć płata figle, emocje zniekształcają ocenę, a decyzja zaczyna zależeć od tego, które mieszkanie oglądałaś jako ostatnie. Rozwiązaniem jest **system oceny punktowej (scoring)** — narzędzie, które zamienia rozproszone wrażenia w porównywalne liczby. To jeden z najważniejszych rozdziałów praktycznych w tej książce: dostaniesz gotowy, kompletny framework oceny, który możesz stosować od pierwszego mieszkania.

## Co musisz wiedzieć

### Po co scoring

Scoring realizuje trzy cele:

1. **Obiektywizacja** — sprowadza różne cechy do wspólnej skali, byś mogła porównać jabłka z jabłkami.
2. **Priorytetyzacja** — poprzez wagi odzwierciedla, co jest dla *Ciebie* najważniejsze (np. dojazd, balkon, komórka, parking).
3. **Ochrona przed emocjami** — decyzja opiera się na wcześniej ustalonych kryteriach, a nie na chwilowym zauroczeniu (rozdział 20).

Scoring nie zastępuje Twojej intuicji — porządkuje ją i konfrontuje z faktami.

### Kryteria oceny

Nasz system ocenia dziesięć kryteriów, które łącznie opisują wartość mieszkania dla mieszkającej w nim osoby:

1. **Lokalizacja** — otoczenie, infrastruktura codzienna, bezpieczeństwo, ekspozycja (rozdział 5).
2. **Komunikacja / transport** — dostęp do metra, tramwaju, autobusu; realny czas i częstotliwość (rozdział 5).
3. **Jakość budynku** — stan konstrukcji, części wspólnych, windy, zarządzania, planowane remonty (rozdział 12).
4. **Układ mieszkania** — rozkład, funkcjonalność, kształt pomieszczeń, metraż.
5. **Balkon** — istnienie, metraż, ekspozycja, stan.
6. **Komórka / piwnica** — istnienie, metraż, suchość, status prawny.
7. **Parking / miejsce postojowe** — rodzaj, przypisanie, status prawny (rozdział 13).
8. **Stan prawny** — czystość księgi wieczystej, brak obciążeń i ryzyk (rozdział 10).
9. **Koszty** — cena za metr vs rynek, czynsz, koszty utrzymania, koszt remontu (rozdziały 3, 18).
10. **Efektywność energetyczna** — świadectwo, realne rachunki, docieplenie (rozdział 11).

### Skala punktowa

Każde kryterium oceniamy w skali **0–5**:

- **0** — brak / dyskwalifikujące (np. brak balkonu, gdy jest warunkiem koniecznym; poważne ryzyko prawne),
- **1** — bardzo słabo,
- **2** — słabo,
- **3** — przeciętnie / akceptowalnie,
- **4** — dobrze,
- **5** — bardzo dobrze / wzorowo.

Skala 0–5 jest wystarczająco precyzyjna, by różnicować oferty, a jednocześnie prosta w użyciu na oglądaniu.

### Kotwice ocen — żeby „4” znaczyło to samo za każdym razem (kontekst warszawski)

Największy błąd w scoringu to **rozjeżdżające się oceny**: to samo mieszkanie dostaje inną liczbę w poniedziałek i w środę, bo „dobrze” znaczy co innego po kilku oglądaniach. Lekarstwem są **kotwice** — konkretne opisy tego, co oznacza dana liczba. Poniżej propozycja zakotwiczona w realiach warszawskich; dostosuj do siebie, ale ustal ją **raz** i trzymaj się jej:

| Kryterium | 2 (słabo) | 3 (przeciętnie) | 5 (bardzo dobrze) |
| --- | --- | --- | --- |
| **Komunikacja** | tylko autobus co 20+ min, przesiadki | tramwaj lub częsty autobus, dojazd 30–45 min | metro/tramwaj ≤ 8 min pieszo, do centrum < 30 min |
| **Lokalizacja** | mało usług, daleko do zieleni | podstawowe sklepy i apteka w zasięgu | pełna infrastruktura + park w 10 min pieszo |
| **Jakość budynku** | stara substancja bez docieplenia, zaniedbane części wspólne | przeciętny blok, bez pilnych remontów | po termomodernizacji, zadbane, sprawna winda |
| **Balkon** | wąska loggia / „francuski” | zwykły balkon, przeciętna ekspozycja | duży, ustronny, dobra strona świata |
| **Komórka** | brak lub tylko „nieformalna” | jest, ale mała/wilgotna | sucha, przynależna w KW, wygodna |
| **Parking** | tylko „możliwość parkowania” na ulicy | miejsce naziemne bez pewnego przypisania | miejsce w hali/przypisane, uregulowane prawnie |
| **Stan prawny** | roszczenia/służebności do wyjaśnienia | drobne kwestie do uporządkowania | czysta KW, jasna podstawa nabycia |
| **Koszty** | cena za m² powyżej rynku + wysoki czynsz | zgodne z rynkiem | poniżej rynku, niski czynsz, mały remont |

Dla kryteriów 0–1 stosuj proste zasady: **0** = warunek konieczny niespełniony (np. brak balkonu), **1** = istnieje, ale w złym stanie. Każdą ocenę zapisuj z jednozdaniowym uzasadnieniem — „komunikacja 5, bo metro 6 min pieszo” — dzięki temu późniejsze porównanie jest uczciwe.

Nie wszystkie kryteria są równie ważne — i tu wchodzi personalizacja. Każdemu kryterium przypisujesz **wagę** odzwierciedlającą Twoje priorytety. Wagi muszą sumować się do **100%** (albo do 100 punktów wagowych — to samo).

Poniżej **przykładowy zestaw wag dla naszej bohaterki** (kobieta 40+, mieszkanie dla siebie, priorytety: komunikacja, balkon, komórka, parking). To punkt wyjścia — dostosuj do siebie:

| # | Kryterium | Waga (%) |
| --- | --- | ---: |
| 1 | Lokalizacja | 15 |
| 2 | Komunikacja / transport | 18 |
| 3 | Jakość budynku | 10 |
| 4 | Układ mieszkania | 10 |
| 5 | Balkon | 8 |
| 6 | Komórka / piwnica | 7 |
| 7 | Parking | 8 |
| 8 | Stan prawny | 12 |
| 9 | Koszty | 8 |
| 10 | Efektywność energetyczna | 4 |
| | **Razem** | **100** |

Zwróć uwagę: **komunikacja** ma najwyższą wagę, a **stan prawny** — wysoką, bo choć rzadko „ekscytujący”, potrafi przekreślić całą transakcję. Balkon, komórka i parking mają istotne, choć umiarkowane wagi, bo to warunki konieczne (o czym za chwilę). Jeśli Twoje priorytety są inne (np. jesteś rodziną z dziećmi — wtedy układ i lokalizacja rosną; inwestorem — wtedy koszty i cena za metr), po prostu przebuduj tabelę wag.

### Wzór na wynik

Dla każdego mieszkania liczysz **wynik ważony**:

$$
\text{Wynik} = \sum_{i=1}^{10} \left( \text{ocena}_i \times \text{waga}_i \right)
$$

gdzie $\text{ocena}_i$ to punkty 0–5 dla kryterium $i$, a $\text{waga}_i$ to jego waga (jako ułamek, np. 0,18 dla 18%).

Maksymalny możliwy wynik to $5 \times 1{,}00 = 5{,}00$ (gdy waga wyrażona ułamkiem) lub — jeśli wolisz operować na wagach w punktach sumujących się do 100 — maksimum wynosi $5 \times 100 = 500$. Wybierz jedną konwencję i trzymaj się jej. W tej książce dla czytelności używamy **wag w punktach (suma 100)** i **wyniku w skali do 500**.

Wtedy wzór upraszcza się do:

$$
\text{Wynik} = \sum_{i=1}^{10} \left( \text{ocena}_i \times \text{waga w punktach}_i \right)
$$

a maksymalny wynik to **500**.

### Warunki konieczne (twarde bramki)

Scoring ma jedną pułapkę: mieszkanie z zerem w kluczowym kryterium może i tak uzbierać przyzwoity wynik dzięki innym. Dlatego nakładamy **twarde bramki (must-have gates)**: jeśli mieszkanie nie spełnia warunku koniecznego, **odpada niezależnie od punktów**. Dla naszej bohaterki warunki konieczne to:

- akceptowalny dojazd komunikacją (ocena komunikacji ≥ 3),
- balkon (ocena balkonu ≥ 1, czyli musi istnieć),
- komórka/piwnica (ocena ≥ 1),
- miejsce parkingowe z realnym przypisaniem (ocena parkingu ≥ 3),
- czysty stan prawny bez poważnych ryzyk (ocena stanu prawnego ≥ 3).

Zasada: **najpierw sprawdź bramki, potem licz punkty.** Mieszkanie, które nie przechodzi bramki, w ogóle nie wchodzi do rankingu.

### Metodyka rankingu i progi decyzyjne

Po policzeniu wyników dla wszystkich mieszkań, które przeszły bramki, tworzysz **ranking** od najwyższego do najniższego. Pomocnicze progi (dla skali do 500):

- **≥ 400** — mieszkanie bardzo dobre; poważny kandydat.
- **330–399** — dobre; warte rozważenia, zwłaszcza jeśli cena i negocjacje są korzystne.
- **250–329** — przeciętne; tylko jeśli brak lepszych opcji lub bardzo atrakcyjna cena.
- **< 250** — słabe; zwykle odrzuć.

Progi to drogowskaz, nie wyrocznia. Najważniejsze jest **porównanie względne** między konkretnymi ofertami, które realnie rozważasz.

### Co robić, gdy wyniki są bardzo blisko

Jeśli dwa mieszkania dzielą **mniej niż ~15 punktów** (na skali do 500), traktuj je jako remis — różnica mieści się w błędzie Twoich subiektywnych ocen. Wtedy rozstrzygaj według kolejności:

1. **Które wypada lepiej w kryteriach o najwyższej wadze** (u naszej bohaterki: komunikacja i stan prawny)? To ważniejsze niż suma.
2. **Które ma mniej „3” w must-have** — czyli mniej ledwo-akceptowalnych warunków koniecznych?
3. **Które daje więcej pola do negocjacji** (rozdział 14) i niższy koszt remontu (rozdział 18)?
4. **Które jest bardziej „przyszło-odporne”** — lepszy budynek, plany zagospodarowania okolicy (rozdział 25), potencjał odsprzedaży.

Dopiero gdy i to nie rozstrzyga, wpuść do gry intuicję — ale świadomie, jako ostatni tie-break, a nie jako pierwszy głos.

### Diagram procesu

```mermaid
flowchart TD
    A[Ustal wagi kryteriów - suma 100] --> B[Oglądaj mieszkanie i oceniaj 0-5]
    B --> C{Czy przechodzi twarde bramki?}
    C -->|Nie| D[Odrzuć mieszkanie]
    C -->|Tak| E[Policz wynik ważony do 500]
    E --> F[Dodaj do rankingu]
    F --> G{Więcej ofert?}
    G -->|Tak| B
    G -->|Nie| H[Porównaj ranking i podejmij decyzję]
```

## Przykład z życia — pełne wyliczenie

Danuta, 46 lat, porównała trzy mieszkania, które przeszły twarde bramki. Użyła wag z tabeli powyżej (suma 100) i oceniła każde kryterium 0–5.

**Oceny (0–5):**

| Kryterium (waga) | Mieszkanie A | Mieszkanie B | Mieszkanie C |
| --- | :---: | :---: | :---: |
| Lokalizacja (15) | 4 | 5 | 3 |
| Komunikacja (18) | 5 | 4 | 3 |
| Jakość budynku (10) | 3 | 4 | 5 |
| Układ (10) | 4 | 3 | 4 |
| Balkon (8) | 4 | 5 | 3 |
| Komórka (7) | 5 | 3 | 4 |
| Parking (8) | 4 | 3 | 5 |
| Stan prawny (12) | 5 | 4 | 3 |
| Koszty (8) | 3 | 4 | 5 |
| Energia (4) | 3 | 4 | 4 |

**Wyliczenie wyniku ważonego (ocena × waga), suma do 500:**

- **Mieszkanie A:** 4×15 + 5×18 + 3×10 + 4×10 + 4×8 + 5×7 + 4×8 + 5×12 + 3×8 + 3×4 = 60 + 90 + 30 + 40 + 32 + 35 + 32 + 60 + 24 + 12 = **415**
- **Mieszkanie B:** 5×15 + 4×18 + 4×10 + 3×10 + 5×8 + 3×7 + 3×8 + 4×12 + 4×8 + 4×4 = 75 + 72 + 40 + 30 + 40 + 21 + 24 + 48 + 32 + 16 = **398**
- **Mieszkanie C:** 3×15 + 3×18 + 5×10 + 4×10 + 3×8 + 4×7 + 5×8 + 3×12 + 5×8 + 4×4 = 45 + 54 + 50 + 40 + 24 + 28 + 40 + 36 + 40 + 16 = **373**

**Ranking:** A (415) > B (398) > C (373).

Co ciekawe, „na oko” mieszkanie B (najlepsza lokalizacja i balkon) wydawało się Danucie najbardziej urokliwe, a mieszkanie C — najtańsze i w najlepszym budynku — kusiło ceną. Ale gdy uwzględniła **swoje** priorytety (komunikacja i stan prawny mają wysokie wagi), wygrało mieszkanie A: świetny dojazd, czysty stan prawny, komórka i przyzwoity balkon. Scoring nie „kazał” jej kupić A — pokazał jednak, że jej intuicyjny faworyt (B) i cenowy kandydat (C) wcale nie były najlepiej dopasowane do tego, co dla niej najważniejsze. Danuta świadomie porównała A i B, uwzględniła wynik negocjacji i podjęła decyzję **na podstawie liczb i priorytetów**, a nie chwilowego wrażenia.

## Najczęstsze błędy

- **Ocenianie z pamięci po kilku oglądaniach** zamiast na bieżąco, mieszkanie po mieszkaniu.
- **Pomijanie wag** — traktowanie wszystkich kryteriów jak równie ważnych.
- **Brak twardych bramek** — dopuszczanie do rankingu mieszkań bez warunków koniecznych.
- **„Podkręcanie” ocen** ulubionego mieszkania, by wygrało — to oszukiwanie samej siebie.
- **Traktowanie wyniku jak wyroczni** zamiast jako wsparcia decyzji.
- **Zmienianie wag pod konkretną ofertę** — wagi ustal *przed* oglądaniem i trzymaj się ich.

## Czerwone flagi

- **Ulubione mieszkanie „wygrywa” dopiero po podniesieniu jego ocen** — sygnał, że emocje sterują scoringiem.
- **Mieszkanie z wysokim wynikiem nie przechodzi twardej bramki** (np. brak realnego parkingu) — nie omijaj bramki „bo szkoda”.
- **Wszystkie mieszkania mają bardzo zbliżony wynik** — być może kryteria lub wagi są zbyt ogólne; doprecyzuj.
- **Nie potrafisz uzasadnić żadnej oceny faktami** z oglądania i weryfikacji — oceniasz wrażeniem, nie danymi.

## Wskazówki eksperta

- **Ustal wagi raz, na początku**, i nie zmieniaj ich pod konkretne mieszkanie.
- **Oceniaj na bieżąco, na oglądaniu**, korzystając z [szablonu oceny punktowej](../templates/apartment-scoring-template.md).
- **Zawsze najpierw sprawdzaj twarde bramki**, a dopiero potem licz punkty.
- **Uzasadniaj każdą ocenę faktem** — „komunikacja 5, bo tramwaj co 5 min i metro 8 min pieszo”.
- **Traktuj scoring jako wsparcie, nie zastępstwo** decyzji — jeśli liczby i intuicja się rozjeżdżają, zbadaj dlaczego.
- **Dostosuj wagi do swojego profilu** — inny zestaw dla rodziny, singla, inwestora czy seniora (patrz [buyer-personas](../future-expansion/buyer-personas.md)).
- **Porównuj przede wszystkim względnie** — który z realnych kandydatów wypada lepiej, i o ile.

## Podsumowanie

- Scoring zamienia **rozproszone wrażenia w porównywalne liczby**, chroniąc przed emocjami i błędami pamięci.
- Oceniaj **dziesięć kryteriów w skali 0–5** i waż je zgodnie z **własnymi priorytetami** (suma wag = 100).
- Stosuj **twarde bramki** dla warunków koniecznych: mieszkanie, które ich nie spełnia, odpada niezależnie od punktów.
- Licz **wynik ważony do 500**, buduj **ranking** i wspieraj się progami decyzyjnymi.
- Ustal wagi **przed** oglądaniem, oceniaj **na bieżąco** i **uzasadniaj oceny faktami**.
- Traktuj wynik jako **wsparcie decyzji**, nie wyrocznię, i dostosuj wagi do swojego profilu.
- W następnym rozdziale zajrzymy głębiej w to, co scoring ma neutralizować — **psychologię zakupu**.

> **Następny krok:** przejdź do [Rozdziału 20. Psychologia zakupu](20-buying-psychology.md) i zacznij oceniać oferty w [szablonie oceny punktowej](../templates/apartment-scoring-template.md).
