Pierwsza implementacja znajdowania sygnalizacji świetlnej.
Pomysł:
1. Bierzemy obraz i wyciągamy z niego czerwoną barwę. (Tutaj jeszcze można by dodać usunięcie prawej/lewej strony obrazu z kamer jeśli sygnalizator będzie po konkretnej stronie)
2. Rozmywamy go.
3. Stosujemy HoughCircle (patrz niżej)
4. Gdy znajdziemy czerwony okrąg to zapamiętujemy jego parametry.
5. Tworzymy prostokąt na podstawie znalezionego czerwonego okręgu tak by obejmował poniższą część sygnalizatora
6. Z następnych klatek bierzemy tylko ROI ograniczony przez prostokąt z punktu 5
7. Wyciągamy z niego zieloną barwę
8. Sprawdzamy kiedy HoughCircle znajdzie okrąg -> START.

HoughCircle ma dużo fajnych parametrów go przyspieszających. Na pewno warto jeszcze przetestować takie jak param1, param2, i maxradius.

Przykładowe obrazki z działania programu:
![](https://github.com/nels3/sel_od/blob/master/street_lights.jpg)
Największy obrazek to gdy skanujemy cały obraz. Po lewej na górze klatka gdy nie ma światła zielonego zapalonego i poniżej gdy jest zapalone.