W drugim zadaniu spróbujemy popracować z mapą z Waszego konta na ArcGIS Online (AGOL)

**1.** Wejdźcie na stronę arcgis.com i zalogujcie się na swoje konta

**2.** Wybierzcie zakładkę Mapa/Map i po otworzeniu ustawcie się na punkt, który dotyczy Waszej strony. Następnie zapiszcie mapę

**3.** Jak spojrzycie (po zapisaniu w adres strony w przeglądarce) to powinniście mieć podobny adres:
```javascript
https://www.arcgis.com/home/webmap/viewer.html?webmap=21dc0eb358a04c18bf6431c7c6f53175
```
interesuje nas ciąg znaków po webmap=, jest to identyfikator naszej mapy

**4.** Wracamy do naszego kodu. Po pierwsze musimy dodać nowy moduł z arcgis api for js - podobnie jak robiliśmy to w zeszłym tygodniu z esri/Map i esri/views/MapView. Tym razem musimy dodać moduł, który pomoże nam w obsługiwaniu mapy z AGOL
```javascript
esri/WebMap
```
pamiętajcie o "", przecinku i kolejności dodawania modułów

**5.** Gdy już mamy dodany nowy moduł to musimy dodać naszą mapę z AGOL. W tym celu wykorzystamy stworzony w zadaniu 1 przycisk "AGOL"

w przypadku webmapy mieliśmy 
```javascript
let map2 = new Map({basemap:"satellite"});
```
teraz musimy dodać WebMapę, dlatego musimy stworzyć nowego let'a i używając new dodać moduł który właśnie zaimportowaliśmy
```javascript
let map4 = new ....
```
i odpowiednio skonfigurować

```javascript
portalItem: {
   id:
}
```

**6.** Pamiętajcie o dodaniu obsługi waszego nowego przycisku (identycznie jak w zadaniu 1)

**7.** Dobrze jak mapa z AGOL będzie uruchamiała się jako pierwsza - wtedy pozostałe mapy "przechwycą" jej współrzędne. 
Mapę która ma się wyświetlać jako startowa ustawiacie w module MapView:

```javascript
 let mapview = new MapView({
                container: "mapview",
                map: map4
            });
```
**8.** Wejdźcie znowu na swoją mapę w AGOL (macie ją zapisaną w zakładce "Zasoby")

![](https://github.com/rperzyna/umcsZ3/blob/master/2.PNG)

a następnie dodajcie do swojej mapy notatki - punkty na których zaznaczycie miejsca, których dotyczy Wasza strona

![](https://github.com/rperzyna/umcsZ3/blob/master/3.png)

Po zaznaczeniu punktów - zapiszcie mapę i odświeżcie swoją stronę. Punkty powinny pojawić się na Waszej stronie

![](https://github.com/rperzyna/umcsZ3/blob/master/4.PNG)