# Changelog

## 1.9.2 – 2026-11-30
- Prawy panel sklepu uproszczony: tylko kasa i licznik wybranego przedmiotu (np. „Torba: 0/1"). Pełny opis został pod ikoną „i".

## 1.9.1 – 2026-11-30
- Przy każdym produkcie w sklepie jest ikona „i" — najedź myszką lub dotknij palcem, by zobaczyć opis.
- Okno sklepu ma stałą wysokość — nie skacze przy zmianie produktu (długi opis przeniesiony do dymki).

## 1.9.0 – 2026-11-30
- Nowy model pojemności: każda osoba (Ty i każdy gangster) może mieć po jednym z KAŻDEGO rodzaju — torbę, aktówkę i Fiata naraz. Każdego typu możesz mieć tyle sztuk, ile masz osób.
- Licznik w sklepie pokazuje stan wybranego przedmiotu (np. „Aktówka: 0/2").
- Po utracie gangstera nadmiar sprzętu danego typu przepada (clamp do liczby osób).
- Stare zapisy (oba poprzednie modele) są automatycznie przeliczane.

## 1.8.2 – 2026-11-30
- Licznik miejsc na sprzęt w formacie m/n (przedmioty / osoby, licząc Ciebie): np. masz torbę i 1 gangstera bez sprzętu → 1/2.
- Komunikat przy braku miejsc mówi wprost, że brakuje miejsc i trzeba zatrudnić gangstera — już nie sugeruje, że masz dany przedmiot.

## 1.8.1 – 2026-11-29
- Czytelniejszy opis miejsc na sprzęt w sklepie: „Zajęte miejsca: X/Y" zamiast mylącego „Wolne 0 z 1", z podpowiedzią, że trzeba zatrudnić gangstera, by dokupić więcej.

## 1.8.0 – 2026-11-29
- Pojemność jawnie na głowę: Ty i każdy gangster macie po jednym miejscu na sprzęt. Sprzęt kupujesz do pustego miejsca, nic ponad to — nowy gangster to jedno nowe miejsce.
- Gdy gangster odchodzi (zwolnienie lub niskie morale), zabiera swój sprzęt, więc tracisz tę pojemność. Trudniej utrzymać dużą pojemność.
- Sklep pokazuje rozpiskę: kto co niesie i ile jest wolnych miejsc.
- Stare zapisy są automatycznie przeliczane na nowy model.

## 1.7.1 – 2026-11-29
- Doprecyzowano podział w sklepie: zakładka „Broń" (kurtka, gnat, kałach, amunicja) jest tylko dla Ciebie, bez limitu od gangu; zakładka „Pojemność" (torba, aktówka, Fiat) działa na osobę. Gangsterzy biją się bez broni.
- Jaśniejsze opisy i notki w obu zakładkach oraz w instrukcji.

## 1.7.0 – 2026-11-29
- Sklep ma teraz zakładki: „Pojemność" i „Broń".
- Torba, aktówka i Fiat kupowane sztuka po sztuce. Każda osoba (Ty + każdy gangster) niesie jeden element, więc więcej ludzi = więcej miejsca na sprzęt. Liczy się najlepszy sprzęt każdej osoby.
- Sklep pokazuje zajęte/dostępne miejsca na sprzęt oraz ile czego już masz.
- Menu Informacja → „Instrukcja (jak co liczone)": pełny opis mechaniki i wzorów.

## 1.6.0 – 2026-11-29
- Okno Gang: poziomy pasek morale (0–100%, kolor wg poziomu) i podpowiedź na żywo.
- Przy zmianie dniówki od razu widać, czy morale rośnie czy spada i za ile dni ludzie zaczną odchodzić, oraz dzienny koszt gangu.

## 1.5.1 – 2026-11-26
- Czysty start nie tworzy już zapisu. Zapis powstaje dopiero po pierwszym ruchu, więc pusty start pokazuje zwykły panel, a „Kontynuuj” tylko gdy jest realny stan gry.

## 1.5.0 – 2026-11-26
- Autozapis stanu gry w przeglądarce (localStorage) po każdym ruchu.
- Po odświeżeniu lub zamknięciu karty na ekranie startowym jest przycisk „Kontynuuj (dzień X)” obok „Nowa gra”.
- Zapis znika po zakończeniu gry; „Nowa gra” nadpisuje go świeżym stanem.

## 1.4.1 – 2026-11-26
- Limit pożyczki u Zdzisia też rośnie z prestiżem (1500/1000 + prestiż × 120), tak jak limit banku.

## 1.4.0 – 2026-11-25
- Dług rozdzielony na dwie pozycje: **Zdzisio** (lichwiarz) i **bank**.
- Zdzisio: pierwsza pożyczka 10%/dzień, druga 20% i ostatnia. Po pełnej spłacie licznik się zeruje i znów można wziąć 2 razy. Maksymalnie 2 pożyczki naraz — na wypadek gdy ktoś cię obrobi.
- Bank: osobna pożyczka 5%/dzień, limit zależny od prestiżu, jak wcześniej.
- Oba długi rosną co dzień. Wynik końcowy odejmuje oba.

## 1.3.0 – 2026-11-25
- Ucieczka to jedna akcja: albo czysta ucieczka (szansa w oknie), albo jeden atak na ciebie (strzały / kamienie) i uciekasz poraniony – bez kolejnych rund.
- Broń przy ucieczce: +15% szansy, ostrzeliwujesz się (zużywa amunicję), strzela/rzuca w ciebie tylko połowa napastników.
- Automatyczne tagi i GitHub Releases (workflow `.github/workflows/release.yml`) – każda wersja do pobrania w zakładce Releases.

## 1.2.0 – 2026-11-25
- Ucieczka: szansa zawsze 20–90% i jest pokazana w oknie ataku. Każda nieudana próba zwiększa szansę na następną (+10%, goniący się męczą). Trafienie w nogę obniża ją o 10% (maks. −20%).
- Złapany przez policję: pałki, konfiskata towaru i grzywna, potem koniec akcji (bez pętli bicia).
- Złapany przez dresiarzy: lanie, potem 50% szans, że zabiorą kasę/towar i odejdą.
- Po udanej ucieczce strzelają/rzucają za tobą tylko czasem (policja 50%, dresiarze 60%).
- Ostrzeżenie przy kondycji poniżej 30%.
- Numer wersji w tytule okna i w „O grze”.

## 1.1.0 – 2026-11-25
- Pełnoekranowy układ na telefony (pion 320–412 px) i osobny układ dla telefonu w poziomie.

## 1.0.0 – 2026-11-24
- Pierwsza wersja remake'u MaxDila 2000.
