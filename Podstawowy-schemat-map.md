Aktualnie mapy to pliki tekstowe, które reprezentują dane według tego schematu:
-plik zaczyna się liczbą lokacji na mapie, a opis każdej lokacji składa się z:
 -numeru lokacji i liczby komponentów opisu, a każdy komponent to napis:
  -"koordynaty", poprzedzający dwie liczby oznaczające położenie;
  -"drogi", poprzedzający jedna liczbę oznaczająca ilość połączeń i liczby oznaczające numery połączonych miast;
  -"gracz", poprzedzający jedną liczbę oznaczająca numer gracza;
  -"liczebnosc", poprzedzający jedną liczbę oznaczającą początkową liczbę ludków w lokacji;
  -"poziom", poprzedzający jedną liczbę oznaczającą początkowy poziom domku;
  -"typ", poprzedzający jeden napis oznaczający początkowy typ domku;

Jeśli komponent nie wystąpi w opisie, to nadawane są domyślne wartości. 
Domyślna lokacja musi mieć koordynaty powinna mieć drogi, bo inaczej można przemarszować do każdej innej lokacji.
Lokacja bez opcjonalnych parametrów to: neutralne miasto pierwszego poziomu z 50 początkową liczebnością.

Przykładowy opis mapy, to:

6
1 3
koordynaty 300 400
drogi 1 6
gracz 1
2 3
koordynaty 1100 400
drogi 1 4
gracz 2
3 2
koordynaty 700 200
drogi 2 4 6
4 2
koordynaty 900 400
drogi 3 2 3 5
5 2
koordynaty 700 600
drogi 2 4 6
6 2
koordynaty 500 400
drogi 3 1 3 5