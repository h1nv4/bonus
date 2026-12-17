# Wyniki zespołu

- **Próg spadku / rezerwa / liczba dni pokrycia:** `PROG_SPADKU = 0.3`, `REZERWA = 150` zł, `NADWYZKA_DNI = 6`

  - **Próg spadku 30%.** Dzienna sprzedaż ma odchylenie ok. 1,6 szt. Średnia z 3 dni waha się więc o ok. ±0,9 szt., a różnica dwóch takich średnich o ok. ±1,3 szt., czyli ok. 14% przy sprzedaży 9,5 szt./dzień. Próg 30% to w przybliżeniu dwa odchylenia: przypadkowy słabszy tydzień nie wywoła alarmu, a trwała zmiana rynku tak. Działa to jak histereza. Alarm wymaga co najmniej 6 użytecznych obserwacji przy tej samej cenie, a pojedynczy zły dzień go nie uruchamia. W teście progu 0,2–0,25 (przy nadwyżce 5 dni) obniżka do 78 zł następowała we wszystkich 10 przebiegach, zwykle w dniach 45–50, a mediana wyniku spadała do ok. 23 700–23 800 zł.
  - **Rezerwa 150 zł.** Zakup jest dozwolony tylko przy gotówce ≥ 550 + 150 = 700 zł. Po zapłacie za partię zostaje co najmniej 150 zł na magazynowanie (2 zł/szt.) w dniach, gdy sprzedaż jest słaba lub zerowa. Zbyt wysoka rezerwa blokuje zakupy na początku sezonu: przy 600 zł mediana spadła z 26 082,5 do 25 184,5 zł (ok. −900 zł), a średnia liczba dni bez zapasu wzrosła z 30,0 do 31,7.
  - **Nadwyżka 6 dni.** Obniżka do 78 zł jest możliwa tylko wtedy, gdy zapas z towarem w drodze przekracza 6 dni prognozowanej sprzedaży (np. przy 5,5 szt./dzień to ponad 33 szt.). To znacznie więcej niż normalny poziom zamówień (prognoza na 3 dni + 4 szt.), więc obniżka dotyczy tylko wyraźnego nadmiaru towaru, a nie zwykłego zapasu.

- **Wyniki AS-IS, TO-BE i bez zabezpieczeń** (ziarna 1–10, plik `eksperyment.csv`):

  | Wariant | Mediana wartości końcowej [zł] | Bankructwa | Śr. dni z wyczerpanym zapasem | Śr. koszt magazynowania [zł] |
  |---|---|---|---|---|
  | AS-IS (stały próg 25 szt., cena 100 zł) | 26 049,0 | 0 | 24,4 | 836,2 |
  | TO-BE (nasze ustawienia) | **26 082,5** | 0 | 30,0 | 653,8 |
  | Bez zabezpieczeń (ablacja) | 26 065,0 | 0 | 30,3 | 638,6 |

  Uzupełnienie (z tych samych przebiegów): średnia wartość końcowa wynosi AS-IS 25 994 zł, TO-BE 25 856 zł, ablacja 25 621 zł. Minimum: AS-IS 24 615 zł, TO-BE i ablacja po 22 947 zł.

  **Wyjaśnienie różnic.** TO-BE ma najwyższą medianę i ok. 22% niższe koszty magazynowania niż AS-IS (654 zamiast 836 zł). Prognoza oparta na sprzedaży dostosowuje próg zamówień do rynku: po spadku popytu w drugiej połowie sezonu sklep zamawia mniej i nie trzyma nadmiaru kurtek. Ceną za to jest więcej dni z pustym magazynem (30,0 wobec 24,4). Funkcja `analiza` pomija dni z wyczerpanym zapasem, a pozostałe dni to częściej dni słabszej sprzedaży, więc prognoza zaniża popyt. W TO-BE obniżka ceny nastąpiła tylko w 3 z 10 przebiegów (dni 52, 78 i 84). W wariancie bez zabezpieczeń nastąpiła w 5 przebiegach: do trzech z TO-BE doszły obniżki w dniu 60 (ziarno 2) i 81 (ziarno 4). To obniżyło medianę i średnią. Najgorszy przebieg (ziarno 3, obniżka w dniu 52) pokazuje, że obniżka do 78 zł prawie zawsze się nie opłaca. Marża spada z 45 do 23 zł/szt., a dodatkowa sprzedaż tego nie rekompensuje. Dlatego AS-IS, który nigdy nie zmienia ceny, ma wyższą średnią niż TO-BE mimo niższej mediany. Bankructw nie było w żadnym wariancie. Rezerwa 150 zł w tych 10 przebiegach ani razu nie zablokowała zakupu (wynik z rezerwą 0 zł jest identyczny), bo gotówka szybko rośnie po pierwszych dniach sprzedaży.

  **Kontrola poprawności** (sprawdzona w historii przebiegu, plik `historia.csv`, ziarno 7, tryb automatyczny): zamówienie z dnia 1 dociera dnia 4; cena nie zmienia się przed dniem 8; po dniu 87 nie ma zamówień; ponowne uruchomienie z tym samym ziarnem odtwarza identyczny przebieg; dni z zapasem 0 (np. dzień 3: sprzedaż 0) nie trafiają do oceny spadku popytu.

- **Kotarbiński: kiedy warto odroczyć decyzję?**
  Wtedy, gdy rozeznanie jest za słabe, a pochopna decyzja kosztuje więcej niż czekanie. U nas obniżka ceny wiąże sklep na co najmniej 7 dni i obniża marżę o połowę, więc pomyłka jest droga. Odroczenie (wymóg 6 obserwacji, próg 30%, potwierdzona nadwyżka) zmniejszyło liczbę przebiegów z obniżką z 5 do 3 i podniosło medianę o 17,5 zł, a średnią o 235 zł względem wariantu bez zabezpieczeń. Koszt czekania też istnieje: przy prawdziwym spadku popytu sklep przez kilka dni płaci za magazynowanie nadwyżki. W tym modelu był on mniejszy niż koszt pochopnej obniżki. Ekonomiczność (relacja efektu do nakładu) była więc lepsza przy wstrzemięźliwości.

- **Mazur: jak gotówka ogranicza zakup?**
  Rekomendacja (tor informacyjny) mówi, czego sklep potrzebuje. Gotówka (tor zasilający) decyduje, czy da się to wykonać. Partia kosztuje 550 zł i jest płatna od razu, a przychód pojawia się dopiero po dostawie w dniu d+3, a potem po sprzedaży. Sama prognoza nie wystarcza: zakup, po którym zabraknie pieniędzy na koszty, kończy przebieg utratą płynności. Filtr płynności (gotówka ≥ 700 zł) chroni przed tym. W naszych przebiegach nie musiał zadziałać, ale test z rezerwą 600 zł pokazał drugą stronę: za wysoka rezerwa blokuje zakupy w pierwszych dniach i obniża medianę o ok. 900 zł. Rezerwa musi więc być na tyle duża, by pokryć koszty, i na tyle mała, by nie blokować zaopatrzenia.

- **Greniewski: dlaczego sprzedaż nie zawsze mierzy popyt?**
  Sklep jest układem względnie odosobnionym: widzi tylko to, co przeszło przez jego „wejście”, czyli sprzedaż. Gdy zapas się kończy, sprzedaż równa się zapasowi, a klienci, którzy nie kupili, nie zostawiają śladu (obserwacja ocenzurowana). Przy pustym magazynie sprzedaż 0 nic nie mówi o zainteresowaniu klientów. Dlatego `analiza` używa tylko dni z zapasem > 0 i tylko przy tej samej cenie. Dochodzi też opóźnienie: towar w drodze zmieni stan magazynu dopiero za 3 dni, więc decyzja musi uwzględniać pozycję zapasową (zapas + w drodze), a nie sam stan półki. Histereza alarmu (6 obserwacji, próg 30%) chroni przed reakcją na pojedynczą, przypadkową obserwację.

- **Ograniczenia analizy i wnioski:**
  - Próba to tylko 10 ziaren i jeden typ scenariusza. Różnice median są małe (kilkadziesiąt zł), a pojedynczy przebieg (ziarno 3) zmienia średnią o kilkaset zł. Wnioski są orientacyjne.
  - Prognoza na danych nieocenzurowanych zaniża popyt, co zwiększa liczbę dni bez zapasu. W realnym sklepie warto zbierać dane o niezrealizowanym popycie: zapytania o brakujące rozmiary, wejścia do sklepu, porzucone koszyki, rezerwacje.
  - Model nie pozwala wiarygodnie oszacować elastyczności cenowej: obserwacji przy 78 zł jest mało i są zbierane już po zmianie rynku.
  - Wartość końcowa W = G + 25·(Z + T) nie jest zyskiem księgowym.
  - **Wnioski:** analiza danych pomogła przede wszystkim w zakupach. Dopasowanie zamówień do sprzedaży obniżyło koszty magazynowania o ok. 180 zł i dało najwyższą medianę. Obniżka ceny w tym modelu prawie zawsze pogarsza wynik, więc ostrożna reguła cenowa (wysoki próg, wymóg nadwyżki) jest lepsza niż szybka reakcja. Przy jeszcze wyższym `NADWYZKA_DNI` (≥ 7) obniżki znikają całkowicie, a średnia rośnie do 26 227 zł. To wskazówka, że stała cena 100 zł z dobrą polityką zakupów jest w tym scenariuszu rozsądną strategią.
