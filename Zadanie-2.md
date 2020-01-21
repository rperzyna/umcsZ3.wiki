W drugim zadaniu spróbujemy popracować z mapą z Waszego konta na ArcGIS Online (AGOL)

1. Wejdźcie na stronę arcgis.com i zalogujcie się na swoje konta
2. Wybierzcie zakładkę Mapa/Map i po otworzeniu mapy zapiszcie ją bez wprowadzania zmian (to później)
3. Jak spojrzycie (po zapisaniu w adres strony w przeglądarce) to powinniście mieć podobny adres:
```
https://www.arcgis.com/home/webmap/viewer.html?webmap=21dc0eb358a04c18bf6431c7c6f53175
```
interesuje nas ciąg znaków po webmap=, jest to identyfikator naszej mapy

4. Wracamy do naszego kodu. Po pierwsze musimy dodać nowy moduł z arcgis api for js - podobnie jak robiliśmy to w zeszłym tygodniu z esri/Map i esri/views/MapView. Tym razem musimy dodać moduł, który pomoże nam w obsługiwaniu mapy z AGOL
```
esri/WebMap
```
pamiętajcie o "", przecinku i kolejności dodawania modułów

5. Gdy już mamy dodany nowy moduł to musimy dodać naszą mapę z AGOL. 
