**Do zrobienia:**

1. Dodanie do Waszej mapy 4 przycisków "mapa satelitarna", Mapa topograficzna", "Mapa OSM" oraz "AGOL" (ten ostatni tylko dodajemy, użyjemy go w zadaniu2)
2. Dodanie funkcjonalności do tych przycisków tak aby po kliknięciu na każdy z nich zmieniała się mapa podkładowa

**Podpowiedzi:**
* Przycisk możecie stworzyć w pliku html, w dowolnym miejscu (wg Waszej kompozycji)
* Teraz (zajęcia z poprzedniego tygodnia) wyświetlacie mapę 
```javascript
let map1 = new Map({basemap:"satellite"});
```
W podobny sposób powinniście dodać do swojego projektu 2 pozostałe mapy, topograficzną i OSM
* wykorzystując JS powinniście pobrać element przycisku a następnie dodać do niego obsługę wyłapującą kliknięcie użytkownika
* po wyłapaniu momentu kliknięcia napisać funkcję która będzie podmieniała jedną mapę na drugą
* spróbujcie najpierw skupić się na złapaniu kliknięcia - możecie np. użyć 
```javascript
console.log('klik')
```
 jako środka funkcji i dopiero jak to się uda, próbować zmienić mapę.

**Efekt:**
Wasza mapa zmienia się po kliknięciu na jeden z trzech przycisków
![](https://github.com/rperzyna/umcsZ3/blob/master/1.PNG)

