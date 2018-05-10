# Autor

- Szymon Sukiennik


# Gry

- breakout (https://github.com/jakesgordon/javascript-breakout)
- tower (https://github.com/jakesgordon/javascript-tower-platformer)

# Wizja Projektu

Celem projektu jest stworzenie pary komponentów posiadających dzielony interfejs służący do komunikacji między istniejącą grą, a oddzielnym serwerem web'owym. 


Pierwszy z komponentów będzie obsługiwał komunikację z grą Brekout https://github.com/jakesgordon/javascript-tetris.

Zasady: 
Gracz porusza platformę i odbija piłkę. Celem jest uderzenie wszystkich klocków. Gdy gracz nie odbije piłki straci życia.
Uderzenie każdego klocka zwiększa ilość punktów.

Wiek gracza wpływa na trudność rozgrywki: ilość żyć, punktów za klocek, ile razy trzeba go uderzyć (może?)

 
Drugi z komponentów będzie obsługiwał komunikację z Tower https://github.com/jakesgordon/javascript-tower-platformer. 

Zasady:
Gracz stara się wejść jak najwyżej wierzy. Zebranie monety zwiększa ilość punktów. Kolizja z przeciwnikiem zmniejsza ilość punktów i zrzuca gracza niżej.

Wiek gracza wpływa na trudność rozgrywki: punkty za monetę, czy kolizja z przeciwnikiem kończy grę.



Komunikacja z serwerem:

- komponent gry zostaje wysłany na serwer/jest na serwerze.
- ...
