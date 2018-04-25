# Wstęp

Celem projektu jest stworzenie 2 komponentów webowych - gier: Mahjong oraz gry polegającej na narysowaniu ścieżki Eulera (One Touch Draw). Będą one częścią systemu umożliwiającego rozwiązywanie zadań online. 

# Mahjong

Mahjong to gra polegająca na usuwaniu par jednakowych płytek z planszy przy czym płytki nie mogą być blokowane z góry ani z obu boków.

## Wymagania funkcjonalne

* użytkownik wybiera parę jednakowych płytek do usunięcia z planszy, które nie są blokowane
* płytki zostają usunięte tylko wtedy, gdy wybrane płytki są jednakowe
* nie można wybrać płytek, które są blokowane
* zakończenie gry, gdy gracz usunie wszystkie pary płytek
* konfigurowalna trudność na podstawie wieku uczestnika
* po zakończeniu gry przeniesienie na stronę z wynikami
* w komponencie zawarta krótka instrukcja gry

## Wymagania niefunkcjonalne 

* interfejs komponentu dostosowany do potrzeb serwera zadań
* gra z białym tłem i kolorowymi elementami
* możliwość gry na smartfonie - responsywność
* brak zależności w Internecie

## Konfiguracja poziomu trudności

Liczba płytek jest zależna od wieku. Może ona wynosić od 20 do 88. 

Liczbę płytek można określić wzorem:

* 20, gdy wiek <= 3
* 24 + 4 * (wiek - 4), gdy 3 < wiek < 20
* 88, gdy 20 <= wiek 

# One Touch Draw