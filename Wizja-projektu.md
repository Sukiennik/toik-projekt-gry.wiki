# Autor

- Szymon Sukiennik


# Gry

- ~~breakout (https://github.com/jakesgordon/javascript-breakout)~~
- ~~tower (https://github.com/jakesgordon/javascript-tower-platformer)~~
- 15-puzzle (https://github.com/arnisritins/15-Puzzle)
- color-lines (https://github.com/arnisritins/Color-Lines)
- ping-pong (https://github.com/jakesgordon/javascript-pong)

# Wizja Projektu

Celem projektu jest stworzenie pary komponentów posiadających dzielony interfejs służący do komunikacji między istniejącą grą, a oddzielnym serwerem web'owym. 


## 15-PUZZLE:

Zasady: Gracz musi ułożyć 15 liczb na zamkniętym gridzie w "wężyk" rosnąco. 

Wprowadzenie poziomów trudności: wielkość grida, ograniczona ilość ruchów


## COLOR-LINES:

Zasady: Gracz próbuję ustawić kulki tego samego koloru w szeregu o minamalnej wielkości 5. Przy każdym ruchu na gridzie pojawiają się nowe kulki o różnych kolorach utrudniając tworzenie kolejnych szeregów.

Wprowadzenie poziomów trudności: ilość pojawiających się kulek, długość szeregu


## PING-PONG (w razie gdy któraś z gier jest już zajęta):

Zasady: Gracz walczy z AI w ping-pong'a. (10)

Wprowadzenie poziomów trudności: szybkość poruszania się przeciwnika, spowolnienie gracza, normalizacja punktów



# Komunikacja z serwerem:

- REST
- kontrola zwracana do serwera po wysłaniu ilości punktów
- config uzupełniany przy pierwszym http GET
- punkty i kontrola zwracana przez POST ( window.location -> response )
