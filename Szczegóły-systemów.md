### Słowniczek
- Tagi - strumień danych składa się z ciągu elementów powiązanych z tagami. Na przykład po otrzymaniu oferty `Python Web developer - pełny etat`, przydzielimy mu tagi `Python`, `Web`, `Pełny etat`.  
- Zapytanie - składa się z tagów połączonych ze sobą operacjami zbiorowymi. Na przykład może wyglądać w postaci `(Java suma Python) przekrój Web developer`, które oznacza że chcemy otrzymać ile jest takich ofert pracy, że mają tag `Web developer` i jednocześnie tag `Java` lub `Python`.

## Frontend
### Główne widoki 
- Dashboard / Strona Główna - wyświetlanie popularnych zapytań i możliwość przejścia do innych widoków
- Profil użytkownika - modyfikowanie informacji o swoim profilu, wyświetlanie i przechodzenie do zapisanych zapytań
- Widok zapytania - tworzenie, modyfikowanie zapytania i wyświetlanie jego wyniku 

### Tworzenie zapytań
- Drzewo zapytań będzie układane graficznie "z bloczków". Dostajemy listę dostępnych tagów i operacji, które mogą być układane dowolnie.
- Zapytanie jest w jakiejś formie wysyłane do serwera, który to musi odpowiednio odczytać, pobrać odpowiednie dane z bazy i w dobrej kolejności wykonać na nich operacje i zwrócić

### Użytkownik
- Logowanie i rejestracja - oprócz możliwości zarejestrowania się emailem i hasłem, to dobrze mieć też logowanie przez zewnętrzne usługi, np. Google. 

## Backend 
### Minimalne modele
- Szkic danych
	- Strumień danych, z którego pochodzi
	- Dzień z którego pochodzi 	
	- Tag, który jest zliczany przez ten szkic
	- Faktyczna reprezentacja szkicu danych
	- Strumień, dzień i tag są unikalne dla każdego szkicu
- Zapisane zapytania
	- Autor zapytania
	- Reprezentacja zapytania (pewnie w formie JSONa, tak jak zostało otrzymane od użytkownika)
- Użytkownik
	- Tutaj pewnie skorzystamy z gotowych modeli Django

### Interfejs
- `/auth` - autoryzacja, logowanie, rejestracja
- `/user` - wyświetlanie i zarządzanie profilem użytkownika
- `/stream` - dostępne strumienie i dostępne w danym strumieniu tagi
- `/query` - odczytywanie zapytań (użytkownika lub publicznych) i zarządzanie nimi oraz żądanie wykonania zapytania i zwrócenia wyników\
	- Kwerendy będą przyjmowane w postaci JSONa reprezentującego drzewo zapytania.
- `/sketch` - zapisywanie nowych szkiców danych 
	- Ta część API nie powinna być widoczna z poziomu normalnego użytkownika. Dostęp powinna mieć jedynie odpowiednio autoryzowana aplikacja Scrapera 
