# Cel systemu
Celem systemu jest przetwarzanie strumieni danych i pozwolenie użytkownikowi na ich analizę, wizualizacje i eksportowanie.

# Zakres systemu 
W zakresie systemu znajduje się pobieranie danych z wybranych stron internetowych i efektywne ich zachowanie w postaci umożliwiającej późniejszą analizę. Na żądanie użytkownika system przeprowadza operacje na zebranych danych, wizualizuje je w przejrzysty sposób i pozwala na wyeksportowanie wyników do wybranego formatu. W skład systemu wchodzi też obsługa kont użytkowników z możliwością zachowania na później przeprowadzonych analiz.

# Wymagania
## Funkcjonalne
- Pobieranie strumieni danych z wybranych stron internetowych lub innych źródeł.
    - Odpowiednio przygotowany scraper.
    - Dobranie tagów danych.
    - Łatwa podmiana scrapera do pobierania innego strumienia danych.
    - Załączanie gotowego strumienia danych.
- Przetwarzanie i agregowanie danych ze wsparciem dla operacji sumy, przekroju i różnicy.
    - Implementacja algorytmu FastExpSketch.
- Przechowywanie przetworzonych danych.
    - Zapis i odczyt z bazy.
- Możliwość tworzenia zapytań przez użytkownika.
    - Wybór strumienia danych.
    - Specyfikacja zapytania jako ciąg operacji zbiorowych (suma / przekrój / różnica) tagów związanych ze strumieniem.
    - Wybór zakresu i kroku czasu, na którym ma być wykonane zapytanie.
- Wizualizacja graficzna zapytań danych.
    - Wybór formy przedstawiania danych - rysowanie wykresu / tabeli w czasie.
    - Naniesienie wielu zapytań na jeden wykres / jedną tabelę.
- Eksportowanie wyników analizy.
    - Zapisanie do pliku tekstowego i jego pobieranie przez użytkownika.
    - Obsługa standardowych formatów - CSV, JSON.
- Obsługa kont użytkowników.
    - Zakładanie konta.
    - Logowanie się na konto.
    - Edycja informacji związanych z kontem / Usuwanie konta.
- Możliwość zapisania przeprowadzonego zapytania.
    - Powiązanie zapisanego zapytania z kontem użytkownika.
    - Odtworzenie zapytania w późniejszym czasie.
    - Zastosowanie zapytania dla innego przedziału czasowego.
    - Modyfikowanie / Usuwanie zapisanych zapytań.
- Konta administratorskie o większym uprzywilejowaniu 
    - Możliwość modyfikacji gotowych zapytań znajdujących się na stronie głównej aplikacji

## Niefunkcjonalne
- Nadążanie przetwarzania za codziennym przypływem danych
- Autonomiczność w pobieraniu danych
- Prosta i przyjemna dla użytkownika obsługa systemu
- Obsługa wielu użytkowników
- Bezpieczeństwo przechowywanych danych

# Przypadki użycia 
![uml drawio](https://github.com/karoljanic/DataStreamAnalyticsApp/assets/82039813/5f1f3bba-0c87-4422-8419-af957b968a05)

