Welcome to the PresDesk-2.0 wiki!


PresDesk — Wprowadzenie i architektura projektu
PresDesk to dwujęzyczny (PL/EN) panel redakcyjny i terminarz meczowy w chmurze, hostowany na GitHub Pages i połączony z Supabase. Projekt powstał pod potrzeby pracy redakcyjnej i wyjazdów na mecze (m.in. dla SektorZ), aby trzymać w jednym miejscu rozkład spotkań, akredytacje, legitymację prasową oraz linki robocze.

Zakres funkcji
Terminarz meczowy: filtrowanie po drużynach i dyscyplinach (m.in. piłka nożna, hokej, koszykówka, siatkówka), z rozróżnieniem sekcji takich jak Cracovia vs Cracovia hokej, Resovia kosz oraz Developres Rzeszów.

Obsługa PL/EN: przełączanie języka interfejsu i opisów roboczych.

Akredytacje i legitymacja: szybki dostęp do statusów zgłoszeń i danych prasowych w terenie.

Baza linków: współdzielone odnośniki potrzebne podczas przygotowań i relacji.

Architektura i dane
Frontend: statyczny index.html (HTML, Tailwind CSS, vanilla JS) wdrażany na GitHub Pages, z planowanym widokiem kalendarza miesięcznego obok listy.

Backend i autoryzacja: Supabase Auth (z własnymi szablonami e-maili potwierdzających) oraz PostgreSQL z Row Level Security (RLS).

Model synchronizacji: stan aplikacji trzymany jest w tabeli public.app_data (id = 1) w kolumnie jsonb, a aktualizacje tablicy fixtures wykonuje się bezpiecznie bez nadpisywania pozostałych sekcji.

Tryb awaryjny: przy braku aktywnej sesji lub błędach RLS (42501) aplikacja nie powinna wykonywać INSERT/UPSERT z poziomu niezalogowanego klienta, tylko bezpiecznie przejść w tryb lokalny/logowania.

Struktura repozytorium
index.html — główna aplikacja i logika filtrowania.

assets/ — ikony, favicony i zasoby graficzne (w tym warianty pod przeglądarki i urządzenia mobilne).

docs/ — notatki techniczne i dokumentacja.

README.md — skrócony opis uruchomienia i konfiguracji.

Zasady dodawania meczów i aktualizacji
Zachowaj spójność kluczy: przy dopisywaniu nowych spotkań (np. przez SQL w Supabase) pilnuj pól id, team, sport, city, home, away, opponent, is_home, date oraz status, aby zgadzały się z normalizacją filtrów w UI.

Obsługa dat niepotwierdzonych: mecze bez ustalonej godziny lub dnia oznaczaj jako status: 'tbd' (z date: null), żeby nie psuły sortowania ani siatki kalendarza.

Unikaj duplikatów: przy masowych dopiskach scalaj tablice po id zamiast podmieniać cały obiekt data.

Plan rozwoju
Wdrożenie widoku kalendarza miesięcznego z obsługą dni „Do ustalenia / TBD” oraz rozszerzenie listy drużyn (m.in. Wisła Kraków i Wieczysta Kraków).

Ujednolicenie assetów graficznych i opisów w repozytorium oraz uporządkowanie zadań w GitHub Projects.

Docelowe dodatki: eksport do .ics, lekkie formatowanie stref czasowych i ewentualne powiadomienia (np. digest przez Edge Functions/cron lub webhooki).