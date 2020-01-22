W tym zadaniu wpłyniemy na zasięg mapy zależnie od elementu strony który wybierzemy.
W projekcie strony została ona podzielona na dwie części - mapę oraz przedmioty. 
Każdy przedmiot podzielony został na opis i zdjęcie. 
Dodatkowo, w poprzednim zadaniu nanieśliśmy na mapę kilka notatek w postaci punktów - odnoszących się do naszych przedmiotów.
W tym zadaniu chcemy osiągnąć to, że po kliknięciu na zdjęcie - nasza mapa przesunie się i przeskaluje na punkt z mapy.

**1.** Należy w naszym szablonie strony wybrać element, który będzie klikany aby przesunąć mapę

**2.** Dodajemy do niego nasłuch na kliknięcie i funkcję

**3.** Pobieranie współrzędnych bezpośrednio z mapy. Proponuję dodać ten fragment kodu zaraz po waszych deklaracjach let z mapami i mapview

Dzięki modułowi:
```js
"esri/geometry/support/webMercatorUtils"
```
możemy w prosty sposób poprzez kliknięcie pobrać współrzędne punktu z naszej mapy.

* musimy pobrać moduł i dodać go do naszej aplikacji ( "esri/geometry/support/webMercatorUtils" )
* musimy ustawić nasłuch na całą mapę. Zrobimy to w inny sposób - w skrypcie.

```js
            mapview.on("click", function(evt){
                let cords = webMercatorUtils.webMercatorToGeographic(evt.mapPoint);
                ....
            });
```

W wyniku otrzymamy obiekt cords który zawiera informację o x i y punktu klikniętego na naszej mapie.

```js
przykładowo: cords.x = 111.03034479369931
```

możecie te wyniki wywołać sobie na końcu funkcji poprzez console.log i dzięki temu otrzymacie dokładne współrzędne swojego punktu.

Zdecydowanie precyzja jest zbyt duża - przytnijcie cords.x i cords.y to 5 liczb 
Podpowiedź: https://developer.mozilla.org/pl/docs/Web/JavaScript/Referencje/Obiekty/Number/toFixed

**4.** Modyfikujemy zasięg i zoom - podobnie jak robiliśmy to tydzień temu. 

**Rezultat**
Po kliknięciu na obrazek przedmiotu - nasza mapa przesuwa się i zoomuje na niego. 
