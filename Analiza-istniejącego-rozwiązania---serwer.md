## Plusy
* Serwer działa
* Kod jest sformatowany
* Wydaje się być zgodny z zasadami, zagadnienia są odpowiednio rozdzielone

## Minusy
* `Game.java` jednocześnie przechowuje dane gry (getter + setter do wszystkich pól) i zawiera logikę
* Nieużywane klasy (`Result.java`)
* Prawie nigdzie nie jest używany `final`
* Niektóre nazwy mogłyby być zmienione (np. `SuchUserExistException` -> `UserAlreadyExistsException`)
* Błędy są w całości wypisywane do logu
* Niezrozumiałe błędy pokazywane są użytkownikowi: `Nie ma użytkownika z ciasteczkiem = E10BE28E8F084118C5B7C02E7BF3A234`
* Konieczność skonfigurowania pluginów do Lomboka
* Szablony html mogłyby mieć wydzieloną wspólną część zawierającą np. biblioteki
* Niepotrzebne (w złym miejscu) dodawanie treści wyjątku, kiedy nazwa wskazuje co on oznacza (np. ` new SuchUserExistException("Użytkownika = " + name + " już istnieje")`)
* Niespójność między grupą a grą - można zmienić na 'pokój'
* Brak powrotu do poprzednio stworzonej gry
* Brak walidacji na frontendzie, np. gdy nie wypełni się żadnej gry
