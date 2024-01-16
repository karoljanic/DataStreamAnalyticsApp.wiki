## Czym są szkice danych?
Są to struktury służące do analizy dużych strumieni danych, które pomagają w przybliżonym i efektywnym przetwarzaniu informacji w czasie rzeczywistym. Nie zachowują one dokładnych wartości. Zamiast tego gromadzą statystyki, które mogą być analizowane w szybki sposób.

## Sposób implementacji szkiców danych
Implementacja została oparta na pracy [Eficient framework for operating on data sketches](https://www.vldb.org/pvldb/vol16/p1967-lemiesz.pdf), w której przedtstawiony został efektywny algorytm tworzenia szkiców, które pozwalają na operacje teoriomnogościowe. Jest ona rozszerzeniem pracy [On the algebra of data sketches](https://vldb.org/pvldb/vol14/p1655-lemiesz.pdf).

## Dobór odpowiedniego algorytmu i języka programowania
W celu wyboru odpowiednego algorytmu tworzenia szkiców danych oraz języka programowania, który będzie wystarczająco szybki oraz elastyczny zaimplementowano dwa szkice danych - _ExpSketch_ oraz _FastExpSketch_ - w dwóch językach - _Python_ oraz _C++_. Przeanalizowano ich możliwości. Wyniki testów przedtawiają poniższe wykresy:

![Wykres 1](https://github.com/karoljanic/DataStreamAnalyticsApp/blob/main/data-sketches/investigation/charts/python/comparisons-python.png)

![Wykres 2](https://github.com/karoljanic/DataStreamAnalyticsApp/blob/main/data-sketches/investigation/charts/cpp/comparisons-cpp.png)


![Wykres 3](https://github.com/karoljanic/DataStreamAnalyticsApp/blob/main/data-sketches/investigation/charts/times-fast-exp-sketch-python-cpp.png)

### Wniosek:
Powyższe wykresy potwierdzają oczekiwaną przewagę FastExpSketch nad ExpSketch oraz języka C++ nad Pythonem.

## Konwersja drzewa wyrażenia do postaci FDNF
### FDNF
Postać DNF(disjuntive normal form) sekwencji operacji na $k$ zbiorach to postać alternatyw klauzul, gdzie kaluzule są postaci koniunkcji literałów, gdzie literałem jest zbiór lub jego dopełnienie, np.: $A \cup B = A \cap B^C\ \cup\ A^C \cap B\ \cup\ A \cap B$.
Postać FDNF(disjuntive normal form) rozszerza postać DNF o jeden warunek - w każdej koniunkcji musi wystąpić każdy zbiór lub jego dopełnienie.

### Drzewo wyrażenia
Drzewo wyrażenia jest strukturą w której wierzchołki zawierają informację o operacji na zbiorach(suma, przekrój, różnica, różnica symetryczna, dopełnienie) a dzieci opisują argumenty tej operacji(wierzchołek może mieć albo 1 albo 2 dzieci). Wierzchołki bez dzieci są reperezentują zbiór. Niech $k$ będzie liczbą różnych zbiorów występujących w drzewie a $n$ liczbą wszystkich wykonywanych operacji(liczbą wierzchołków niebędących liściem).

### Konwersja
Ponieważ w klauzuli każdy z $k$ zbiorów lub jego dopełnień musi wystąpić to różnych klauzul jest $2^k$. Oznaczmy je w następujący sposób przedstawiony na przykładzie dla $k=3$ - zbiory A,B,C:

$A \cap B \cap C:\\ \qquad 10000000$

$A \cap B \cap C^C: \qquad 01000000$

$A \cap B^C \cap C: \qquad 00100000$

$A \cap B^C \cap C^C:\\ \\ \quad 00010000$

$A^C \cap B \cap C:\\ \\ \\ \\ \quad 00001000$

$A^C \cap B \cap C^C:\\ \\ \quad 00000100$

$A^C \cap B^C \cap C:\\ \\ \quad 00000010$

$A^C \cap B^C \cap C^C: \quad 00000001$

Łatwo zauważyć, że tak skonstruowane klauzule reprezentują zbiory rozłączne. Zatem alternatywa klauzul może być wyliczana jako alternatywa
ciągów bitowych je reprezentujących(bit po bicie). Dodatkowo mając dany ciąg łatwo wyodrębnić w nim kolejne klauzule.

W takie reprezentacji zbiory A, B, C mają następujące postacie:

$A: 11110000$

$B: 11001100$

$C: 10101010$

Ponadto operacje wykonywane na zbiorach przenoszą się na operacje wykonywane bit po bicie na ciągach je reprezentujących.

Podsumowując powyższe obserwacje, algorytm wyznaczania postaci FDNF na podstawie drzewa wyrażenia składa sie z:
1. Wyznaczenia reprezentacji $k$ zbiorów jako ciągów $2^k$ bitowych.
2. Wykonania na reprezentacjach $n$ zadanych w wezłach drzewa operacji.
3. Konwersji reprezentacji na klauzule.

Konwersję reprezentacji na klauzule można wykonać rekurencyjnie dzieląc w każdym kroku ciąg na pół oraz odkładając najstarszy bit w tablicy reprezentującej klauzulę. Gdy ciąg ma długość 1 to rekurencja kończy się. Jeśli ostatni bit to 1 to tablicę dodajemy to wynikowej alternatywy klauzul.
Dodatkowo przy powrocie w górę drzewa rekursji możemy łączyć klauzule jeśli oba poddrzewa zostały dodane do alternatywy wynikowej. Zmniejszy to liczbę klauzul, która będzie analizowana w algorytmie estymującym moc wyrażenia zapisanego w drzewie.

Złożoność obliczeniowa: $O(k \cdot 2^k + n \cdot 2^k + 2^k) = O((k+n+1) \cdot 2^k)$

Złożoność pamięciowa: $O(k \cdot 2^k)$