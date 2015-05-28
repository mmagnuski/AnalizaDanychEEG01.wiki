### Co to są funkcje?
Funkcje to procedury, które przyjmują pewne argumenty wejściowe (*input*), coś z nimi robią i coś nam zwracają (*output*). Funkcje w matlabie używamy pisząc w command window coś w stylu:
```matlab
output = funkcja(input);
```

Przykładem funkcji jest średnia (ang. *mean*). Funkcji `mean` używamy na liście wartości liczbowych (wektorze) aby otrzymać średnią liczb. Lista liczb jest więc argumentem wejściowym, średnia jest natomiast tym, co funkcja `mean` zwraca. Spróbujcie:
```matlab
wartosci = [1, 3, 8];
srednia = mean(wartosci);
```

Bardzo przydatną funkcją, z której będziemy dziś korzystać jest funkcja `plot`. Pozwala ona wyświetlić listę wartości (wektor) jako linię na wykresie. Najpierw stwórzmy wektor (listę wartości liczbowych):
```matlab
wektor = [3, 8, 1, 2, 5, 6, 3, 9];
```
Następnie skorzystajmy z funkcji `plot` aby wyświetlić wartości wektora jako linię:
```matlab
plot(wektor);
```

