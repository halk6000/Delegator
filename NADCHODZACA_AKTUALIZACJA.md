# Nadchodząca aktualizacja

Status: plan techniczny z 8 grudnia 2026 r. — nie jest opisem wdrożonych funkcji.

## 1. Audyt promptów, skilli i konfiguracji
- [ ] Zinwentaryzować instrukcje i pliki konfiguracyjne, ustalić ich faktyczne użycie, zależności oraz koszt kontekstu.
- [ ] Rejestrować źródła kontekstu, rozmiar wejścia i wyjścia, wywołania narzędzi, powtórzenia, czas i wyniki. Rozróżniać rzeczywiste metryki dostawcy od szacunków; nie zapisywać sekretów.
- [ ] Usunąć zbędne i powielone instrukcje, dobierać skille do zadania, ograniczyć historię do potrzebnych fragmentów. Nie pogarszać jakości.
  - Postęp (latest-next-etap-293): usunięte powielone instrukcje i doprecyzowane niejasne; skille 3D dołączane tylko do zadań 3D (sprawdzone w kodzie); historia przy nowej sesji zachowuje początek i koniec odpowiedzi. Pomiar (bez wywołań modeli): instrukcje stałe krótsze o 4–5,4% (ok. 13–27 tokenów na sesję). Wtyczki Codexa dobierane do treści zadania (wdrożone 2026-12-09): krótkie zadanie tekstowe 21 798 → 19 694 tokenów (−2 104, −9,65%; 2 powtórzenia, gpt-6-astra). Otwarte: pomiar na rzeczywistych zadaniach z dokumentami/PDF.
- [ ] Porównać efektywność przed zmianami i po nich na identycznych zadaniach.

## 2. Hierarchia agentów i delegowanie
- [ ] Architekt (duży model) tworzy plan, zakresy prac, zależności i kryteria odbioru.
- [ ] Delegator zarządza kolejką, przydziałem, budżetem i kolejnością; pozwala agentom delegować prostsze podzadania tańszym modelom zamiast samodzielnie wykonywać wszystko.
- [ ] Wykonawca dostaje cel projektu w skrócie, własny zakres, potrzebne pliki, kontrakty i kryteria ukończenia.
- [ ] Weryfikator sprawdza wynik. Ograniczyć głębokość delegowania, liczbę prób, koszty i konflikty równoległych zmian. Nie dublować pracy.
- [x] Duży model rozwiązuje trudne problemy i planuje, małe modele realizują zadania adekwatne do kompetencji. (dowód: `latest-next/zrodla/delegator/preamble.cjs` l. 28 — kierownik planuje i zleca; `latest-next/zrodla/delegator/core-threads.cjs` l. 219–220 — miniagent domyślnie najlżejszy, mocniejszy tylko na żądanie; `latest-next/zrodla/delegator/core.cjs` l. 126 — po 3 zgłoszeniach ASK_GOAL eskalacja do najmocniejszego modelu)

- [ ] Uśpienie kierownika podczas delegowania: maksymalnie 3 aktywnych agentów podrzędnych na kierownika (zachować istniejący limit). Po zleceniu partii zapisać stan sesji i identyfikatory podzadań, przejść w WAITING_CHILDREN i zwolnić slot wykonawczy/model; bez odpytywania LLM podczas oczekiwania. Scheduler wybudza kierownika dokładnie raz po zakończeniu wszystkich podzadań (także błąd/anulowanie), przekazując wyniki i statusy. Zapewnić trwałość po restarcie, brak podwójnego wybudzenia i zakleszczenia przy zagnieżdżeniu. Test: trzy równoległe zadania kończą się w różnej kolejności; zero wywołań modelu kierownika podczas oczekiwania, jedno wznowienie po ostatnim wyniku; osobno test błędu, anulowania i restartu. Najpierw sprawdzić `core-threads.cjs` i `core.cjs` w lokalnym źródle; rzeczywiste zużycie tokenów podczas oczekiwania nie jest jeszcze potwierdzone.
  - Postęp (latest-next, wdrożone 2026-12-09): kolejny etap AutoCelu czeka na koniec cyklu ZLEC, kierownik budzi się raz po ostatnim wyniku, także po błędzie i restarcie (`core-threads.cjs` l. 184–186, 230, 259). Testy: test-cykl-czeka (trzy zlecenia, błąd, zero wywołań kierownika w trakcie), test-cykl-restart. Otwarte: test anulowania, różna kolejność zakończeń, pomiar tokenów w działającym programie.

## 3. Wspólna pamięć i kontrakty kodu
- [ ] Automatyczny indeks plików, klas, metod, zmiennych, interfejsów i zależności z lokalizacją oraz rewizją Git.
- [ ] Wspólna roadmapa z zadaniami, statusem, wykonawcą i wynikami; osobny rejestr decyzji projektowych i uzgodnionych nazw.
- [ ] Przed pracą sprawdzić istniejące symbole i kontrakty; po pracy aktualizować roadmapę, decyzje i indeks. Kod jest źródłem prawdy. Nie wymyślać nazw istniejących elementów.
- [ ] Weryfikować zgodność kontraktów między agentami, szczególnie przy zmianach nazw i integracji modułów. Pobierać tylko potrzebne informacje z pamięci.

## 4. Efektywne narzędzia
- [ ] Nieznana struktura projektu: tree; wyszukiwanie symbolu: search; konkretna implementacja: read. Zweryfikować faktyczną dostępność i nazwy komend w kodzie.
- [ ] Nie wykonywać serii odczytów, gdy jedno drzewo lub wyszukiwanie wystarczy. Logować częstotliwość i skuteczność komend, zbędne odczyty i nieużywane skille.
- [ ] Stosować krótkie reguły doboru narzędzi, a tam, gdzie to uzasadnione, wymuszać je w warstwie wykonawczej.

## 5. Reguła trzech prób i odbiór rezultatu
- [x] Po pierwszej porażce poprawka; po drugiej analiza przyczyny i zmiana podejścia; po trzeciej nieudanej próbie osiągnięcia tego samego wymagania zmiana wykonawcy lub eskalacja. (dowód: `latest-next/zrodla/delegator/preamble.cjs` l. 13 — reguła 3 prób; `latest-next/zrodla/delegator/core.cjs` l. 440 — licznik powtórek, od 3. eskalacja; l. 126 — eskalacja do mocniejszego modelu)
- [ ] Liczyć powtórne zgłoszenia tego samego problemu przez użytkownika, nie każdą normalną nieudaną operację diagnostyczną. Licznik dotyczy wymagania, nie wiadomości; ograniczyć też łączny budżet prób.
- [ ] Przekazać następcy wymagania, stan kodu, wyniki testów i historię nieudanych metod.
- [ ] Sprawdzać efekt w uruchomionym programie, a nie tylko kompilację. W zadaniach 3D sprawdzać zachowanie narzędzia i wynik wizualny, jeśli dostępne są odpowiednie narzędzia. Brak możliwości testu jawnie raportować.

## 6. Specjalizacja i uczenie się ze zweryfikowanych doświadczeń
- [ ] Zbierać skuteczność modeli według kategorii zadań, jakości wyniku, ocen użytkownika, liczby poprawek, czasu i kosztu.
- [ ] Dobierać modele do rzeczywistych kompetencji, nie wyłącznie do ich wielkości; np. geometria podstawowa i anatomia mogą wymagać innych modeli.
- [ ] Agent, który odkrył skuteczną metodę, przygotowuje instrukcję/skilla dla pozostałych. Niezależnie zweryfikować i przetestować metodę przed publikacją; wersjonować skille, umożliwić cofnięcie błędnych zmian.
- [ ] Nie jest to trening wag modelu, tylko przekazywanie sprawdzonych procedur.

## 7. Tłumaczenie wizji na specyfikację
- [ ] Agent analityczny przekłada naturalny opis użytkownika na mechanizmy, ograniczenia, przypadki testowe i oczekiwane efekty.
- [ ] Przykład 3D: szpachelka z gliną dodaje i wygładza materiał; bez gliny wygładza i przemieszcza istniejący materiał, nacisk tworzy wgłębienie, kierunek ruchu określa przemieszczenie. Dłuto usuwa materiał, bez zachowania gliny. Weryfikować rzeczywiste zachowanie, nie samą obecność narzędzia.
- [ ] Wykonawca implementuje specyfikację; nie zastępuje samowolnie celu użytkownika innym zadaniem.

## 8. Kompresja kontekstu i dobór modelu
- [ ] Przetestować Claude Haiku i mały model GPT (kandydaci z rozmowy: Haiku 5.5 oraz GPT-6 Luna; dostępność, identyfikatory i aktualne ceny zweryfikować przed wdrożeniem). Silniejszy model, np. Terra/Sonnet, jako opcja dla trudnych przypadków, Astra dla zadań wymagających głębokiej analizy.
- [ ] Porównać zachowanie wymagań, ograniczeń, symboli, decyzji, stanu zadań i odnośników do źródeł po kompresji; zmierzyć koszt, czas i stopień kompresji oraz skuteczność dalszej pracy.
- [ ] Zachować oryginał historii poza kontekstem, umożliwić odzyskanie szczegółów. Nie kompresować bezpowrotnie ważnych kontraktów, wyników testów i informacji o nieudanych próbach.
- [ ] Nie zakładać przewagi konkretnego modelu ani gwarantowanych oszczędności bez testów; limity subskrypcji i ceny API rozpatrywać osobno.

## Proponowana kolejność
1. Audyt i logowanie — pomiar stanu wyjściowego.
2. Reguły narzędzi i wspólna pamięć techniczna.
3. Hierarchia, kontrakty zadań, kontrola budżetu i weryfikacja oraz reguła trzech prób.
4. Specjalizacja, kompresja kontekstu i samodoskonalenie skilli.

Cel: autonomiczny zarządca zespołu agentów, zapewniający poprawne rezultaty przy możliwie niskim koszcie i minimalnym powtarzaniu pracy.
