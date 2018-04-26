# Autor

- Szymon Sukiennik


# Gry

- javascript-tetris (https://github.com/jakesgordon/javascript-tetris)
- javascript-tiny-platformer (https://github.com/jakesgordon/javascript-tiny-platformer)

# Wizja Projektu

Celem projektu jest stworzenie pary komponentów posiadających dzielony interfejs służący do komunikacji między istniejącą grą, a oddzielnym serwerem web'owym. 


Pierwszy z komponentów będzie obsługiwał komunikację z grą Tetris https://github.com/jakesgordon/javascript-tetris.
Gracz jest odpowiedzialny za sterowanie klockami, natomiast serwer będzie odpowiadał ~~za szybkość ich poruszania (akceleracje?), zliczanie punktów~~, stan gry, przesłanie konfiguracji początkowej (mającej wpływ na trudność rozgrywki) itd.
 
Drugi z komponentów będzie obsługiwał komunikację z grą Tiny-platformer https://github.com/jakesgordon/javascript-tiny-platformer. Celem gracza jest zebranie wszystkich "monet" przy straceniu jak najmniejszej ilości "żyć". Gracz jest odpowiedzialny za sterowanie swoją "postacią", a sama gra komunikuje się z serwerem przesyłając mu ilość punktów oraz stan gry. Sam serwer przy rozpoczęciu gry może przesłać konfigurację początkową (decydującą o trudności rozgrywki).
