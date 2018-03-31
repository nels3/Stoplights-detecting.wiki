Testowanie funkcji approxPolyPD i FitLine

Tutaj przedstawiam porównanie działania tych funkcji na tym samym zdjęciu bez dużych obróbek.

![](https://github.com/nels3/sel_od/tree/master/31.03/try1.jpg)
![](https://github.com/nels3/sel_od/tree/master/31.03/try2.jpg)
![](https://github.com/nels3/sel_od/tree/master/31.03/try3.jpg)

Funkcja FitLine dopasowuje do danego konturu linię która będzie minimalizacją danej funkcji (np sumy odległości punktów na konturze od prostej itp). W odpowiedzi dostajemy wektor tej linii (vx i vy) a także jeden punkt na linii (x i y). Z tego możemy łatwo znaleźć gdzie ta linia jest. 
Problemy:
- jeśli mamy jeden kontur który zakręca (co u nas jest często) to przybliża nam jedną linią, z której nie wiem tak na prawdę jak mocno zakręca i kiedy. (funkcja minimalizująca zadawana z opisu mozno nie zmienia nam tej linii wyjściowej niestety też).
- nie wiemy gdzie zaczyna się i kończy dana linia. Problem ten jest bardzo widoczny przy liniach przerywanych które zakręcają (u nas też często). Wtedy dostajemy dwie linie które się przecinają daleko od linii w których by taka "narysowana przez połączenie była". To by stwarzało problemy przy implementacji dalej jak dla mnie.
Zalety:
- bardzo szybko dostajemy nachylenie linii -> szybko można znaleźć poziome i pionowe

Funcja approxPolyPD bierze kontur i idzie nim wzdłuż linii aż punkt odchyli na konturze odchyli się od linii o daną wartość (zadaną przez nas). Wtedy stawia kolejny punkt. I tak dalej. Dzięki temu możemy łatwiej odnaleźć jak linia skręca. Czyli funkcja zwraca nam punkty przypisane do konturu.
Problemy:
- 