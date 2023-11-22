![diagramsekwencji drawio](https://github.com/karoljanic/DataStreamAnalyticsApp/assets/82039813/dc3f7325-9e0b-4724-979f-e90873606616)
![diagramsekwencjiscrape drawio](https://github.com/karoljanic/DataStreamAnalyticsApp/assets/82039813/6a55abed-e1fd-4e5a-860f-d67c57892039)
![AktywnosciUML drawio](https://github.com/karoljanic/DataStreamAnalyticsApp/assets/82039813/159eb246-ecc4-4997-bf32-353e2a894c61)

### Słowniczek
- Tagi - strumień danych składa się z ciągu elementów powiązanych z tagami. Na przykład po otrzymaniu oferty `Python Web developer - pełny etat`, przydzielimy mu tagi `Python`, `Web`, `Pełny etat`.  
- Zapytanie - składa się z tagów połączonych ze sobą operacjami zbiorowymi. Na przykład może wyglądać w postaci `(Java suma Python) przekrój Web developer`, które oznacza że chcemy otrzymać ile jest takich ofert pracy, że mają tag `Web developer` i jednocześnie tag `Java` lub `Python`.

## Frontend
### Główne widoki 
- Dashboard / Strona Główna - wyświetlanie popularnych zapytań i możliwość przejścia do innych widoków - https://github.com/karoljanic/DataStreamAnalyticsApp/issues/14
- Profil użytkownika - modyfikowanie informacji o swoim profilu, wyświetlanie i przechodzenie do zapisanych zapytań - https://github.com/karoljanic/DataStreamAnalyticsApp/issues/17
- Widok zapytania - tworzenie, modyfikowanie zapytania i wyświetlanie jego wyniku - https://github.com/karoljanic/DataStreamAnalyticsApp/issues/13

### Tworzenie zapytań
- Drzewo zapytań będzie układane graficznie "z bloczków". Dostajemy listę dostępnych tagów i operacji, które mogą być układane dowolnie.
- Zapytanie jest w jakiejś formie wysyłane do serwera, który to musi odpowiednio odczytać, pobrać odpowiednie dane z bazy i w dobrej kolejności wykonać na nich operacje i zwrócić

### Użytkownik
- Logowanie i rejestracja - oprócz możliwości zarejestrowania się emailem i hasłem, to dobrze mieć też logowanie przez zewnętrzne usługi, np. Google. 

## Backend 
### Minimalne modele
- https://github.com/karoljanic/DataStreamAnalyticsApp/issues/23
- Szkic danych
	- Dzień z którego pochodzi 	
	- Tag, który jest zliczany przez ten szkic
	- Typ danych, które zawiera szkic
	- Faktyczna reprezentacja szkicu danych
	- Dzień, tag i typ są unikalne dla każdego szkicu
- Zapisane zapytania
	- Autor zapytania
	- Reprezentacja zapytania (pewnie w formie JSONa, tak jak zostało otrzymane od użytkownika)
- Użytkownik
	- Tutaj pewnie skorzystamy z gotowych modeli Django

### Interfejs
- `/auth` - autoryzacja, logowanie, rejestracja
	- https://github.com/karoljanic/DataStreamAnalyticsApp/issues/22
- `/user` - wyświetlanie i zarządzanie profilem użytkownika
- `/stream` - dostępne strumienie i dostępne w danym strumieniu tagi
- `/query` - odczytywanie zapytań (użytkownika lub publicznych) i zarządzanie nimi oraz żądanie wykonania zapytania i zwrócenia wyników
	- Kwerendy będą przyjmowane w postaci JSONa reprezentującego drzewo zapytania.
	- https://github.com/karoljanic/DataStreamAnalyticsApp/issues/21
- `/sketch` - zapisywanie nowych szkiców danych 
	- Ta część API nie powinna być widoczna z poziomu normalnego użytkownika. Dostęp powinna mieć jedynie odpowiednio autoryzowana aplikacja Scrapera 
	- https://github.com/karoljanic/DataStreamAnalyticsApp/issues/24
