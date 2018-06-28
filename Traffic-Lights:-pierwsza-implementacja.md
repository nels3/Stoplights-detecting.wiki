## Pierwsza implementacja znajdowania sygnalizacji świetlnej. 
### Pomysł:
1. Bierzemy obraz i wyciągamy z niego czerwoną barwę. 
2. Rozmywamy go.
3. Stosujemy HoughCircle (patrz niżej)
4. Gdy znajdziemy czerwony okrąg to zapamiętujemy jego parametry.
5. Tworzymy prostokąt na podstawie znalezionego czerwonego okręgu tak by obejmował poniższą część sygnalizatora
6. Z następnych klatek bierzemy tylko ROI ograniczony przez prostokąt z punktu 5
7. Wyciągamy z niego zieloną barwę
8. Sprawdzamy kiedy HoughCircle znajdzie okrąg -> START. (patrz niżej)

### Uwagi:
ad 0 Mamy światła RED-GREEN nie RED-YELLOW-GREEN.

ad 1 Przy wyciąganiu podajemy zakres barwy czerwonej. Jeszcze będę przeprowadzać testy na różnych "odcieniach" czerwonego, typu nasłoneczniony czy przyciemniony.

ad 1 Czerwona barwa na zakresie H (z HSV) jest przy wartościach 0-20 i 210-255 <- jeszcze muszę sprawdzić czy da się wziać obie 

ad 1 Tutaj jeszcze można by dodać usunięcie prawej/lewej strony obrazu z kamer jeśli sygnalizator będzie po konkretnej stronie. To łatwe w implementacji, więc do zastosowania w ostatecznym programie.

ad 2 Rozmywanie przez funckcje GaussianBlur

ad 3 HoughCircle ma dużo fajnych parametrów go przyspieszających. Na pewno warto jeszcze przetestować takie jak param1, param2, i maxradius. 

-> Param1 mówi nam jak blisko siebie mogą być okręgi. Jeśli damy ten parametr jako duży to unikniemy tego, że jeden okrąg pojawi się jako dwa

-> Param2 mówi, jak bardzo okrąg może być fałszywy. Tzn. im mniejszy ten parametr tym większe mogą być odkrzywienia od idealnego okregu. U nas może występować elipsa a także częściowe przysłonięcie elipsy przez "daszek" sygnalizatora, dlatego ten parametr jest ważny.

-> maxradius (i minradius) mówi nam jaki promień może mieć maksymanie (minimalnie) nasz okrąg. Jeśli damy te ograniczenia przy szukaniu czerwonego światła to będzie działo się to jeszcze szybciej. Domyślnie minimalny to 1 a maksymalny to największy wymiar klatki obrazu.

ad 4 Aktualnie sprawdzamy czy mamy jeden okrąg. Tutaj potrzebne zabezpieczenia: co jeśli coś będzie w tle. Można dodać że jeśli czerwony okrąg pojawia się w paru klatkach po sobie to dopiero uznaje, że faktycznie tam jest sygnalizator. Na razie jak raz znajdzie jeden czerwony okrąg to przechodzi do części znajdowania zielonego światła (jeśli jest więcej ale są blisko siebie to też)

ad 5 Prostokąt tworzący ROI implementujemy jako znajdujący się troszkę niżej niż czerwone kółko o wymariach na sztywno związanych z promieniem okręgu czerwonego. 

ad 7 to samo co w ad 1

ad 8 Tutaj sprawdzamy tylko małą część obrazu, co jest fajne (chyba, że coś na początku źle wyhaczyło z czerwonym oczywiście). Na razie szukam zielonego okręgu na kolejnych klatkach. Myślę, że zamiast tego lepiej sprawdzać czy nie zmieniła się drastycznie liczba zielonych pikseli na obrazku. To powinno działać szybciej niż HoughCircle (a chcemy szybko wiedzieć że jest zielone światło) i być bardziej niezawodne.
Do sprawdzenia void cv::findNonZero (InputArray src, OutputArray idx)

### To do:
Zmiana wykrywania zielonego światła
-> Wtedy można bardziej dopracować (zmniejszyć) prostokąt do ROI, bo Hough Circle potrzebuje większego obszaru wokół okręgu by go znaleźć.
Więcej testów w różnych warunkach (by znaleźć dobry zakres czerwonej barwy) (oraz ad 1 i ad 7).

Nadzieje:
Nie jest źle. Dużo można jeszcze dopracować, ale jest tutaj szansa, że będzie dobrze i szybko działało.

Wady:
Testy czy nie wyłapuje innych dziwnych rzeczy. A Hough Circle ma do tego skłonności, szczególnie jeśli manewrujemy param2.


### Przykładowe obrazki z działania programu:
![](https://github.com/nels3/Stoplights-detecting/blob/master/image/street_lights.jpg)
Największy obrazek to gdy skanujemy cały obraz. Zaznaczone jest na nim kółko, które program wyłapał. Pod nim prostokąt tworzący ROI. Po lewej na górze klatka gdy nie ma światła zielonego zapalonego (widzimy małą część pikseli wykrytych przy detekcji zielonego) i poniżej gdy jest zapalone (tutaj dużo zielonych pikseli).
