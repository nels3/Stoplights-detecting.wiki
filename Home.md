# Testowanie funkcji approxPolyPD i FitLine

### W comparision.cpp jest kod działający z funkcjami "fitline" i "approxPolyPD" a w fitline_best.cpp moja implementacja "fitline", gdzie pracowałam mocno nad samą tą funkcją. 

Na obrazkach poniżej przedstawiam porównanie działania tych funkcji na tym samym zdjęciu bez dużych obróbek.
Na approxpoly zaznaczone punkty zwracane przez funkcje na żółto, a czerwono zwracana linia.
 
![](https://github.com/nels3/sel_od/blob/master/31.03/try1.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/try2.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/try3.jpg)

## Funkcja FitLine
Funkcja FitLine dopasowuje do danego konturu linię która będzie minimalizacją danej funkcji (np sumy odległości punktów na konturze od prostej itp). W odpowiedzi dostajemy wektor tej linii (vx i vy) a także jeden punkt na linii (x i y). Z tego możemy łatwo znaleźć gdzie ta linia jest. 

Problemy:
- jeśli mamy jeden kontur który zakręca (co u nas jest często) to przybliża nam jedną linią, z której nie wiem tak na prawdę jak mocno zakręca i kiedy. (funkcja minimalizująca zadawana z opisu mozno nie zmienia nam tej linii wyjściowej niestety też).
- nie wiemy gdzie zaczyna się i kończy dana linia. Problem ten jest bardzo widoczny przy liniach przerywanych które zakręcają (u nas też często). Wtedy dostajemy dwie linie które się przecinają daleko od linii w których by taka "narysowana przez połączenie była". To by stwarzało problemy przy implementacji dalej jak dla mnie.

Zalety:
- bardzo szybko dostajemy nachylenie linii -> szybko można znaleźć poziome i pionowe

Tutaj zaznaczyłam punkty które nam zwraca fitline:
![](https://github.com/nels3/sel_od/blob/master/31.03/punkty_w_fitline.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/punkty_w_fitline2.jpg)

## Funkcja approxPolyPD
Funcja approxPolyPD bierze kontur i idzie nim wzdłuż linii aż punkt odchyli na konturze odchyli się od linii o daną wartość (zadaną przez nas). Wtedy stawia kolejny punkt. I tak dalej. Dzięki temu możemy łatwiej odnaleźć jak linia skręca. Czyli funkcja zwraca nam punkty przypisane do konturu.

Problemy:
- jak mamy dwa kontury takie same (czyli prawa i lewa strona) to więcej problemu z odrzuceniem linii powtarzającej się (w fitline wystarczy porównać vx/vy).
- dostajemy punkty nie linię, więc obróbka wiąże się najpierw z obliczeniem linii (która może być łamaną w 7 miejscach przykładowo).

Wyniki:
![](https://github.com/nels3/sel_od/blob/master/31.03/z_thresh1.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/z_thresh2.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/z_thresh3.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/z_thresh4.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/z_thresh5.jpg)

Zalety:
- widać dobrze że linia skręca i jak szybko.
- widać punkty leżące bezpośrednio na linii, nie ma sprawy z takim łamaniem jak na fitline.


Do tej pory więcej pracowałam z fitline (próbowałam z nią zrobić coś sensownego).
Otrzymałam takie rzeczy:

![](https://github.com/nels3/sel_od/blob/master/31.03/best_of_fitline.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/best_of_fitline2.jpg)
![](https://github.com/nels3/sel_od/blob/master/31.03/best_of_fitline3.jpg)

A tutaj widoczne punkty:
![](https://github.com/nels3/sel_od/blob/master/31.03/zwracane_punkty_fitline.jpg)

Próbowałam też zrobić dzielenie obrazu na części i na nich stosowanie fitline. Efekty były czasem zadowalające ale częściej coś typu:
![](https://github.com/nels3/sel_od/blob/master/31.03/fitline_proba_madrze1.jpg)

