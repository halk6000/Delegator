# Historia zmian

Zmiany udokumentowane w repozytorium. Wersja aplikacji nie została jeszcze oznaczona tagiem wydania.

## Nieopublikowane

- 2026-12-09: Wtyczki Codexa dobierane do zadania: dokumenty, PDF, arkusze, prezentacje, szablony i wykresy włączane tylko, gdy treść zadania na nie wskazuje; własna przeglądarka i computer-use Codexa wyłączone (Delegator ma `browser_*`). Mniej instrukcji w kontekście sesji. Test: test-wtyczki-kontekst.
- 2026-12-09: Zlecenia ZLEC mogą mieć wiele linii (do pustej linii, z wyjątkiem list, wcięć i „Kryterium”); wcześniej miniagent dostawał tylko pierwszą linię. Test: test-zlec-wieloliniowy.
- 2026-12-09: Słownik fraz w promptach: krótsza legenda słownika, do trzech fraz zamiast dwóch (tylko gdy oszczędza tokeny) i stabilne kody przy wznowieniu sesji; odpowiedź modelu dekodowana do oryginalnych fraz. Testy: test-dictionary-literal-code, test-dictionary-reuse-live.
- 2026-12-09: Kolejka wątków: komunikat podaje pozycję zadania w kolejce oraz osobno czas oczekiwania i wykonania; przy wyłączonej autokontynuacji zadanie wstrzymane limitem jest oznaczone jako czekające na ręczne wysłanie. Test: test-kolejka-status.
- 2026-12-09: Każde zlecenie wykonawcy dostaje własny katalog wynikowy (`zlecenia/<id>`), żeby spóźniony miniagent nie nadpisał plików innego zlecenia. Test: test-zlecenia-katalog.
- 2026-12-09: Zlecenia ZLEC w AutoCelu: kolejny etap czeka, aż miniagenci cyklu skończą (bez pustych zapytań do kierownika); kierownik budzi się raz po ostatnim wyniku, także po błędzie i po restarcie programu (przerwane zlecenia oznaczone „bez raportu”). Testy: test-cykl-czeka, test-cykl-restart.
- 2026-12-09: Audyt promptów: przy nowej sesji (zmiana modelu, rotacja) historia zachowuje z odpowiedzi modelu początek i koniec (wynik i następny krok) zamiast samego początku; limit 400 znaków bez zmian.
- 2026-12-09: Audyt promptów, etap 1: usunięto zdublowaną regułę AutoCelu z instrukcji wspólnych, ujednolicono regułę kopii u wykonawcy, doprecyzowano ścieżki skilli i zakładanie repo przez gh, skrócono instrukcje kierownika i przeglądarki (wydanie latest-next-etap-250 jeszcze bez tych zmian).
- 2026-12-09: Zaznaczono w `NADCHODZACA_AKTUALIZACJA.md` punkty potwierdzone kodem Delegatora: rola kierownika z miniagentami (pkt 2) i reguła trzech prób (pkt 5).

## Bez oznaczonej wersji — 2026-11-18

- Utworzono publiczne repozytorium Delegator.
- Dodano wielojęzyczną licencję (polski, angielski, niemiecki, ukraiński).
- Przeniesiono licencję z README do osobnego pliku `LICENSE.md` i dodano do niej odnośnik.

> Historia obejmuje tylko zmiany potwierdzone commitami w tym repozytorium. Funkcje programu i wcześniejsze wersje zostaną opisane po ich udokumentowaniu.
