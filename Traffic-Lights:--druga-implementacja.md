## Druga implementacja znajdowania sygnalizacji świetlnej. 
edit. To do: Nowa wersja z robieniem ROI na początku w danym miejscu gdzie spodziewamy się sygnalizatora. 
### Pomysł:
1. Pobieramy obraz i znajdujemy na nim największy czarny obszar
2. Tworzymy z czarnego obszaru prostokąt i na jego podstawie tworzymy ROI
3. Filtrujemy następną klatkę na czerwony kolor w ROI
4. Rozmywamy go.
5. Stosujemy HoughCircle
6. Gdy znajdziemy czerwony okrąg to zapamiętujemy jego parametry (gdzie jest i promień)
7. Tworzymy prostokąt na podstawie znalezionego czerwonego okręgu tak by obejmował poniższą część sygnalizatora
8. Na następnej klatce bierzemy tylko wcześniej znalezione ROI i filtrujemy na zieloną barwę.
9a. Sprawdzamy kiedy na tym obszarze pojawi się duża zmiana liczby zielonych pikseli
9b. Sprawdzamy kiedy HoughCircle znajdzie okrąg w tym obszarze

Kod znajduje się w trafficlight_second.cpp.
W plikach: trafficlight_odroid.cpp i light_odroid.cpp kod testowany na odroidzie. Jeszcze w fazie developmentu.
W fazie testów każda część algorytmu.

### Uwagi:
ad 0 Mamy światła RED-GREEN nie RED-YELLOW-GREEN.

ad 1/2 Na razie nie znalazłam wad

ad 3 Przy wyciąganiu podajemy zakres barwy czerwonej. Jest wzięte w kodzie pod uwagę jasność i ciemność czerwonej barwy

ad 4 Rozmywanie przez funckcje GaussianBlur

ad 5 HoughCircle ma dużo fajnych parametrów go przyspieszających. Na pewno warto jeszcze przetestować takie jak param1, param2, i maxradius. 

-> Param1 mówi nam jak blisko siebie mogą być okręgi. Jeśli damy ten parametr jako duży to unikniemy tego, że jeden okrąg pojawi się jako dwa

-> Param2 mówi, jak bardzo okrąg może być fałszywy. Tzn. im mniejszy ten parametr tym większe mogą być odkrzywienia od idealnego okregu. U nas może występować elipsa a także częściowe przysłonięcie elipsy przez "daszek" sygnalizatora, dlatego ten parametr jest ważny.

-> maxradius (i minradius) mówi nam jaki promień może mieć maksymanie (minimalnie) nasz okrąg. Jeśli damy te ograniczenia przy szukaniu czerwonego światła to będzie działo się to jeszcze szybciej. Domyślnie minimalny to 1 a maksymalny to największy wymiar klatki obrazu.

ad 6 Aktualnie sprawdzamy czy mamy jeden okrąg. Jest on wyszukiwany tylko w obszarze sygnalizatora. Parametry dobrze dobrane, ale przyda się więcej testów. Czasem lepiej działa jak wykrywamy czarny kolor i w nim szukamy okręgu (bo nasz okrąg będzie niewykryty i ten obszar ładnie widoczny <-testować)

ad 7 Prostokąt tworzący ROI implementujemy jako znajdujący się troszkę niżej niż czerwone kółko o wymariach na sztywno związanych z promieniem okręgu czerwonego. 

ad 8 Tutaj sprawdzamy tylko małą część obrazu, co jest fajne (chyba, że coś na początku źle wyhaczyło z czerwonym oczywiście). 

ad 9a Sprawdzamy czy nie ma drastycznej zmiany w ilości zielonych pikseli na bardzo małym obszarze klatki (funkcja countNonZero)

ad 9b Możemy też sprawdzać czy nie ma zielonego okręgu za pomocą HoughCircle. Na etapie testów co lepsze.

## To do:
Testy z większą ilością zdjęć.

Wymyślenie jak testować na odroidzie z kamerką.

Sprawdzenie czy nie znajdować koloru na formacie RGB zamiast HSV.

Dopracowanie wyszukiwanie czerwonego światła. Czasem lepiej wykrywać obszar ciemny wokół, bo wtedy okrąg bardziej "okrągły" według HoughCircle.

### Nadzieje:
Jeszcze można rozwijać kod w wielu miejscach.

### Wady:
Testy czy nie wyłapuje innych dziwnych rzeczy. A Hough Circle ma do tego skłonności, szczególnie jeśli manewrujemy param2.


## Przykładowe obrazki z działania programu:

### Pierwsze zdjęcie testowe

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/2.jpg)

Wczytywany obrazek

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/1.jpg)

Obrazek z wyłapanym czarnym obszarem i utworzonym prostokątem

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/3.jpg)

Obszar ROI gdzie jest sygnalizator. Tutaj szukamy czerwonego kółka.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/4.jpg)

Obrazki pokazujące jak wygląda czerwone światło sygnalizatora i wykryty okrąg.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/5.jpg)

ROI z obszarem, w którym szukamy zielonego światła. Na górze gdy tego światła nie ma a na dole gdy to światło jest.

### Drugie zdjęcie testowe

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/6.jpg)

Wczytywany obrazek

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/7.jpg)

Obrazek z wyłapanym czarnym obszarem i utworzonym prostokątem

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/8.jpg)

Obszar ROI gdzie jest sygnalizator. Tutaj szukamy czerwonego kółka.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/9.jpg)

Obrazki pokazujące jak wygląda czerwone światło sygnalizatora i wykryty okrąg.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/10.jpg)

ROI z obszarem, w którym szukamy zielonego światła. Na górze gdy tego światła nie ma a na dole gdy to światło jest.
