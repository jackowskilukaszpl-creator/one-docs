## Rezerwacja pracy • ChatGPT i Codex
Obowiązuje przed pierwszą zmianą, również przy lokalnym Git i bezpośrednim SSH. Czytanie bez edycji jest dozwolone. Dla tej samej pracy nie uruchamiaj dwóch agentów.

1. Odczytaj najnowszy main, gałąź zadania i WORK.json **z gałęzi coordination** tego projektu wraz z SHA pliku. Sprawdź bieżące zadania, zmiany lokalne, otwarte wdrożenia i status Actions. Jeśli status active należy do innej sesji, także tego samego agenta, zatrzymaj zmiany. Przy braku dostępu lub rozbieżności też zatrzymaj się.
2. Ze stanu free przejdź do active przez GitHub update_file z branch=coordination i SHA odczytanego pliku. Zapisz status, agent (ChatGPT albo Codex), session (nowy UUID), task, started UTC, base (pełny SHA main) i permit null. Konflikt oznacza ponowny odczyt, nigdy nadpisanie. Potwierdź własny session w GitHub przed każdą paczką, publikacją i SSH. Nie przejmuj rezerwacji po czasie. Przy awarii tylko po zgodzie właściciela i potwierdzeniu, że poprzednia praca i wdrożenia ustały.
3. Kod, opis celu, zakres, testy i ograniczenia zapisuj w Git zgodnie z regułami projektu i zakresem zgody. Zachowuj historię. Odnotuj częściowy wynik także przy przerwaniu. Nie publikuj danych prywatnych, treści spraw, sekretów ani logów. W publicznym projekcie używaj tylko neutralnych identyfikatorów.
4. Poczekaj na zakończenie powiązanych przebiegów. Zapisz w WORK.json status free, permit null, unikalny session, finished UTC oraz report obejmujący zmiany, SHA, testy, wynik wdrożenia, linki do Actions i dalsze kroki. Aktualizuj po SHA własnej rezerwacji. Nie zwalniaj przy trwającym wdrożeniu. Historia commitów coordination jest dziennikiem pracy. Nie scalaj tej gałęzi z main.

# GitHub Actions

GitHub Pages publikuje stronę z main zgodnie z dotychczasową konfiguracją. Sprawdź Project verification oraz wynik Pages. Publikuj tylko publiczną dokumentację.
Kontrola po push na main lub ręcznie z Actions. Sprawdź wynik dla właściwego SHA.
