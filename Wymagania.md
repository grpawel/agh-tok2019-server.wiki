## Wymagania funkcjonalne
* **Ekran z wynikiem gry:**
  - **pokazuje kolor gracza;**
  - **poprawić formatowanie wyniku;**
  - **pokazać aktualne miejsce w rankingu;**
* **Odświeżanie strony nie powinno zmieniać gry**
  - **Serwer ma zapamiętać grę przypisaną do użytkownika**
* **Refactor kodu:**
  - Podzielenie `Game.java` na klasy: przechowującą dane o grze i je przetwarzającą
  - Usunięcie nieużywanmych klas
  - Dodanie final do pól klas (może wymagać zmian adnotacji lomboka)
  - Ujednolicić nazewnictwo (SuchUserExistException -> UserAlreadyExistsException)
  - Poprawić logowanie błędów
  - Wydzielić wspólną część szablonów zawierającą np. nagłówki

* Przypisać kolor do gracza
  - wyświetlić na ekranie wyników danej gry
  - ekran wyników pokazuje kolory odpowiednich graczy

* Dodać możliwość wybrania pokoju poprzez parametr URL
* Kody QR z WiFi i z adresem strony
  - wyświetlone na cały ekran obok siebie;
  - mniejsze, jednocześnie z rankingiem;
  - tekst z zawartością - adres strony lub nazwa i hasło Wi-Fi;
* Poprawienie listy gier przy tworzeniu pokoju
  - Poprawienie wyglądu
  - Dodanie miniatur
  - Całe pole zachowujące się jak checkbox
  - Możliwość zaznaczenia wszystkich gier 1 kliknięciem
  - Rozwijanie opcji gry
  - W formie tabeli
* Poprawienie błędów pokazywanych użytkownikowi
  - Zmienić komunikaty takie jak `Nie ma użytkownika z ciasteczkiem = E10BE28E8F084118C5B7C02E7BF3A234` gdy próbuję dodać się do nieistniejącej grupy` na bardziej zrozumiałe
  - Powinny pojawiać się w odpowiednich okolicznościach
  - Dodanie 404 dla nieistniejących endpointów
* Zmiana wykresu wyników na bardziej czytelny 
  - pokazać top 10 graczy na wykresie
  - reszta graczy w formie np. listy z przydomkami graczy
  - uwzględnić kolory graczy
* Ujednolicenie szaty graficznej na podstawie projektu
* Możliwość usunięcia pokoju i stworzenia nowego
  - Gracze powinni być powiadomieni o konieczności zmiany pokoju nie później niż po skończeniu gry
  - Serwer powinien w dalszym ciągu obsługiwać wiele pokojów, stworzonych przez różnych użytkowników
  - Użytkownik może administrować jednym serwerem na raz
* Informacja o końcu gry i konieczności dołączenia do innego pokoju

## Wymagania niefunkcjonalne
* Użytkownik powinien móc się znaleźć w rankingu
* Wygląd strony nie powinien znacząco odbiegać od obecnych standardów
* Ujednolicić nazewnictwo - "gra" i "pokój" a nie "zadanie" i "gra"/"grupa"

# Na 2. iterację:
* Poprawienie listy gier przy tworzeniu pokoju
* Wykres