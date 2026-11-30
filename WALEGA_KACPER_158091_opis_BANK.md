# Temat 8: Bank - Opis Projektu i Plan Testów

Autor: Kacper Wałęga  
Nr albumu: 158091  
Link do repozytorium: https://github.com/GembrixsS/Bank

---

## 1. Opis zadania

Celem projektu jest stworzenie wieloprocesowej symulacji funkcjonowania oddziału banku w języku C/C++ z wykorzystaniem mechanizmów komunikacji międzyprocesowej (IPC) i synchronizacji systemu Linux (z użyciem `fork()` oraz `exec()`, bez aktywnego czekania *busy waiting*). Symulacja odwzorowuje obsługę klientów o różnych profilach, dynamiczne działanie systemu kolejkowego (biletomatów), przepływ skierowań między stanowiskami, egzekwowanie dziennych limitów przyjęć oraz reakcję na sygnały sterujące wysyłane przez Dyrektora. Przebieg symulacji i raport dzienny zapisywane są w plikach tekstowych (logach).

### 1.1. Procesy w systemie

1. **Dyrektor:** Proces nadrzędny nadzorujący cykl życia symulacji. Inicjalizuje i sprząta zasoby IPC, kontroluje godziny otwarcia banku ($T_p$ – $T_k$), wysyła sygnały sterujące do pracowników oraz klientów, a także generuje końcowy raport dzienny.
2. **Rejestracja (Biletomat):** Procesy reprezentujące 2 automaty biletowe (co najmniej 1 zawsze aktywny). Odpowiadają za wydawanie biletów na konkretne stanowiska, weryfikację dziennych limitów przyjęć ($L_1, L_2, L_3$) oraz dynamiczne otwieranie/zamykanie drugiego stanowiska biletowego w zależności od obciążenia.
3. **Pracownik:** Niezależne procesy reprezentujące poszczególne stanowiska obsługi w oddziale:
   - **Kasjer / Dysponent (K)** – 2 pracowników obsługujących wspólną kolejkę (operacje gotówkowe, przyjmowanie opłat; brak dziennego limitu przyjęć).
   - **Doradca Klienta Indywidualnego (DKI)** – 1 pracownik (klienci detaliczni: konta, karty, pożyczki; brak limitu przyjęć).
   - **Doradca Klienta Biznesowego / Korporacyjnego (DKB)** – 1 pracownik (firmy, pakiety finansowe, faktoring; dzienny limit przyjęć: $L_1$ osób).
   - **Private Banker / Doradca Klienta Zamożnego (DKZ)** – 1 pracownik (zarządzanie majątkiem, inwestycje; dzienny limit przyjęć: $L_2$ osób).
   - **Ekspert ds. Kredytów Hipotecznych (EKH)** – 1 pracownik (kredyty hipoteczne; dzienny limit przyjęć: $L_3$ osób).
4. **Klient:** Procesy generowane w losowych odstępach czasu, różniące się wiekiem, statusem (standardowy / VIP) oraz celem wizyty. Przechodzą przez kontrolę wejścia, pobierają bilet, oczekują w kolejce do wybranego stanowiska, a następnie realizują obsługę (w tym ewentualne skierowania między stanowiskami).

### 1.2. Zasoby, reguły biznesowe i synchronizacja

Architektura opiera się na pamięci dzielonej (stan oddziału, liczniki klientów i limitów, statusy stanowisk i biletomatów), semaforach (ochrona sekcji krytycznych, limit pojemności budynku, synchronizacja dostępu do logów) oraz kolejkach komunikatów (kolejki do biletomatów i stanowisk z obsługą priorytetów oraz komunikacja zwrotna pracownik–klient).

Mechanizmy synchronizacji realizują następujące zasady:

- **Pojemność budynku ($N$):** W oddziale jednocześnie może przebywać maksymalnie $N$ klientów. Pozostali oczekują przed wejściem na zwolnienie miejsca (blokujące oczekiwanie na semaforze).
- **Godziny pracy ($T_p$ – $T_k$):** Po wybiciu godziny zamknięcia $T_k$ nowi klienci nie są wpuszczani. Klienci znajdujący się już w kolejkach do stanowisk zostają obsłużeni tego samego dnia, jednak nie mogą już zostać skierowani do żadnego innego stanowiska.
- **Klienci niepełnoletni:** Osoby poniżej 18. roku życia wchodzą do banku pod opieką osoby dorosłej. Bank obsługuje młodzież w wieku 16–18 lat (młodsi towarzyszą opiekunowi i nie są obsługiwani jako samodzielni klienci).
- **Dynamiczny system kolejkowy (Biletomaty):**
  - Każdy klient przed udaniem się do stanowiska musi pobrać bilet. Klienci wybierają automat zgodnie z zasadą **najkrótszej kolejki**.
  - Zawsze działa co najmniej 1 automat. Gdy liczba oczekujących po bilet przekroczy próg $K$ ($K \ge N/2$), uruchamiany jest 2. automat.
  - Automat zamyka się, gdy liczba klientów w jego kolejce spadnie poniżej $N/2$, przy czym przed wyłączeniem ma obowiązek obsłużyć wszystkich klientów już stojących w swojej kolejce.
- **Rozkład ruchu i kolejki stanowiskowe:**
  - Kasa (K) przyjmuje ok. 60% klientów (jedna wspólna kolejka do 2 kasjerów), DKI ok. 20%, natomiast DKZ i EKH po ok. 10% (indywidualne kolejki). Stanowisko DKB obsługuje klientów trafiających ze skierowań z DKI oraz opcjonalnie klientów korporacyjnych zgodnie z limitem $L_1$.
  - **Priorytet VIP (ok. 0,5%):** Klienci ze statusem VIP podchodzą do docelowego stanowiska bez kolejki.
- **Limity przyjęć ($L_1, L_2, L_3$):**
  - Po wyczerpaniu dziennego limitu dla DKB ($L_1$), DKZ ($L_2$) lub EKH ($L_3$) biletomat blokuje możliwość pobrania biletu na to stanowisko.
  - Po wyczerpaniu dziennych limitów przyjęć do wszystkich limitowanych stanowisk (lub braku możliwości dalszej obsługi) wejście do budynku dla nowych klientów zostaje zablokowane.
- **Skierowania między stanowiskami:**
  - **DKI $\rightarrow$ DKB / EKH / DKZ / K (ok. 10%):** Pracownik DKI samodzielnie pobiera bilet na docelowe stanowisko i przekazuje go klientowi. Jeśli docelowy doradca (DKB, EKH, DKZ) wyczerpał dzienny limit, dane klienta (`id - skierowanie do - wystawił`) zapisywane są w raporcie dziennym.
  - **DKB / EKH / DKZ $\rightarrow$ Kasa $\rightarrow$ powrót (ok. 10%):** Doradca kieruje klienta do kasy w celu uiszczenia opłaty. Po dokonaniu wpłaty klient wraca do tego samego doradcy i wchodzi do gabinetu **bez kolejki** (natychmiast po zakończeniu obsługi bieżącego klienta).

### 1.3. Interakcja z Dyrektorem (Sygnały)

System obsługuje asynchroniczne sygnały wysyłane przez Dyrektora (z użyciem `sigaction()`):

- **Sygnał 1 (`SIGUSR1` – wcześniejsze zakończenie pracy pracownika):** Wskazany pracownik dokańcza obsługę aktualnie przyjętego klienta, a następnie zamyka stanowisko przed godziną $T_k$. Wszyscy klienci oczekujący w jego kolejce nie zostają obsłużeni, a ich dane (`id - skierowanie do - wystawił`) trafiają do raportu dziennego.
- **Sygnał 2 (`SIGUSR2` – ewakuacja):** Natychmiastowe przerwanie obsługi i oczekiwania. Wszyscy klienci obecni w budynku niezwłocznie go opuszczają, procesy pracowników i biletomatów kończą pracę, a Dyrektor zwalnia zasoby IPC.

---

## 2. Plan testów symulacji

Poniższe scenariusze testowe służą weryfikacji poprawności synchronizacji, komunikacji międzyprocesowej (IPC), braku zakleszczeń (*deadlock*), braku procesów zombie oraz zgodności logiki z wymaganiami zadania.

### Test 1: Limit pojemności budynku ($N$) i obsługa kolejek stanowiskowych
- **Warunki początkowe:** Mała pojemność budynku (np. $N = 6$), wysoka intensywność generowania klientów (w tym niepełnoletnich w wieku 16–18 lat z opiekunem), duże limity $L_1, L_2, L_3$.
- **Akcja:** Uruchomienie symulacji i wygenerowanie fali 30 klientów w krótkim czasie.
- **Oczekiwany rezultat:**
  - W żadnym momencie liczba klientów wewnątrz budynku nie przekracza $N$ (nadmiarowe procesy czekają przed wejściem).
  - Dwaj kasjerzy (K) pobierają klientów równolegle ze wspólnej kolejki bez duplikacji i wyścigów (*race condition*).
  - Klienci poniżej 18. roku życia pojawiają się wyłącznie z opiekunem, a obsługiwani są wyłącznie ci z przedziału 16–18 lat.

### Test 2: Dynamiczne skalowanie automatów biletowych
- **Warunki początkowe:** $N = 10$ (próg uruchomienia 2. automatu $K = 5$), początkowo aktywny wyłącznie Automat 1.
- **Akcja:** Skokowe wpuszczenie grupy klientów tak, aby kolejka do Automatu 1 przekroczyła 5 osób, a następnie wstrzymanie napływu nowych klientów aż do rozładowania kolejek.
- **Oczekiwany rezultat:**
  - Po przekroczeniu progu $K \ge N/2$ automatycznie uruchamia się Automat 2, a nowi klienci wybierają krótszą kolejkę.
  - Gdy liczba oczekujących spadnie poniżej $N/2$, jeden z automatów przechodzi w stan zamykania – nie przyjmuje nowych klientów, ale obsługuje wszystkich już stojących w jego kolejce przed wyłączeniem.
  - Żaden proces klienta nie zostaje zawieszony w kolejce do zamkniętego biletomatu.

### Test 3: Skierowania z DKI oraz powrót z Kasy bez kolejki (weryfikacja braku zakleszczenia)
- **Warunki początkowe:** Zwiększony odsetek skierowań (na potrzeby testu podniesiony np. do 50%), limity $L_1 = 2, L_2 = 2, L_3 = 2$.
- **Akcja:** Symulacja jednoczesnej obsługi klientów u DKI oraz DKB/EKH/DKZ przy pełnych kolejkach do Kasy i doradców.
- **Oczekiwany rezultat:**
  - Klient skierowany przez DKI do stanowiska z wolnym limitem otrzymuje bilet bez ponownego stania przy biletomacie.
  - Klient skierowany przez DKI do stanowiska z wyczerpanym limitem nie blokuje DKI ani kolejki – jego dane trafiają do raportu dziennego w formacie `id - skierowanie do - wystawił`.
  - Klient wysłany przez DKB/EKH/DKZ do Kasy po opłaceniu wraca do właściwego doradcy i zostaje przyjęty przed zwykłymi oczekującymi (zaraz po wyjściu aktualnego klienta), bez zakleszczenia między Kasą a doradcą.

### Test 4: Obsługa klientów VIP oraz wyczerpanie dziennych limitów przyjęć
- **Warunki początkowe:** Niskie limity dzienne ($L_1 = 2, L_2 = 2, L_3 = 2$), wymuszenie wygenerowania kilku klientów ze statusem VIP w trakcie dużego obłożenia kolejek.
- **Akcja:** Wpuszczenie serii klientów standardowych i VIP do stanowisk limitowanych.
- **Oczekiwany rezultat:**
  - Klienci VIP są obsługiwani przed klientami standardowymi oczekującymi na to samo stanowisko.
  - Po osiągnięciu limitu $L_1$, $L_2$ lub $L_3$ biletomat odmawia wydania kolejnych biletów na dane stanowisko.
  - Po wyczerpaniu wszystkich dostępnych limitów wejście dla nowych klientów do budynku zostaje zablokowane zgodnie z regulaminem.

### Test 5: Zamknięcie banku o godzinie $T_k$
- **Warunki początkowe:** Skrócony czas pracy banku ($T_k - T_p$), kolejki do DKI oraz DKB/EKH/DKZ zapełnione tuż przed godziną $T_k$.
- **Akcja:** Upłynięcie czasu $T_k$ w trakcie aktywnej obsługi i oczekiwania klientów.
- **Oczekiwany rezultat:**
  - Po godzinie $T_k$ żaden nowy klient nie wchodzi do budynku.
  - Klienci oczekujący w kolejkach przed $T_k$ zostają obsłużeni do końca.
  - W logach brak skierowań między stanowiskami po godzinie $T_k$ (mechanizm skierowań zostaje zablokowany po zamknięciu).

### Test 6: Obsługa Sygnału 1 (`SIGUSR1` – wcześniejsze zakończenie pracy pracownika)
- **Warunki początkowe:** Aktywna symulacja w środku dnia roboczego, co najmniej 4 klientów w kolejce do wybranego stanowiska (np. EKH).
- **Akcja:** Dyrektor wysyła `SIGUSR1` do procesu EKH w trakcie obsługi klienta.
- **Oczekiwany rezultat:**
  - EKH dokańcza obsługę bieżącego klienta i kończy swój proces.
  - Pozostali oczekujący w kolejce do EKH otrzymują informację o odwołaniu wizyty, opuszczają bank bez blokady, a ich dane (`id - skierowanie do - wystawił`) zostają zapisane w raporcie dziennym.
  - Pozostałe stanowiska w banku kontynuują pracę bez zakłóceń.

### Test 7: Obsługa Sygnału 2 (`SIGUSR2` – ewakuacja) i zwalnianie zasobów IPC
- **Warunki początkowe:** Pełne obłożenie budynku ($N$ klientów wewnątrz, część przy biletomatach, część w gabinetach, część w kolejkach).
- **Akcja:** Dyrektor wysyła `SIGUSR2` (ewakuacja).
- **Oczekiwany rezultat:**
  - Wszyscy klienci natychmiast przerywają obsługę i oczekiwanie, logują ewakuację i kończą swoje procesy.
  - Wszystkie procesy potomne zostają poprawnie przejęte (`wait()`/`waitpid()` – brak procesów zombie).
  - Po zakończeniu działania programu polecenie `ipcs` potwierdza całkowite usunięcie utworzonych semaforów, segmentów pamięci dzielonej i kolejek komunikatów.