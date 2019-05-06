#Dodanie gry
## Pliki gry
W celu dodania nowej gry należy w `/server/src/main/resources/tasks` stworzyć folder gry z odpowiadającą jej nazwą.
Powinny się w nim znaleźć: 
- `config.json` - plik konfiguracyjny gry. Powinien mieć następującą strukturę:
```
{
   "name": String, //nazwa gry
   "config": [ //opcjonalna lista parametrów gry wraz z ich domyślnymi wartotościami

        {
            "name": “String,
            "value": Any,
            "required": Boolean
        }
	    ,...
   ]
}
```


- `index.html` - dokument html, który jest odpowiedzialny za wyświetlanie gry. Powinny się w nim znaleźć krótki opis gry oraz jej skrypt.

- `img/thumbnail.png` - opcjonalnie możliwe jest dodanie obrazka który zostanie wyświetlony na stronie wyboru gry. W tym celu w folderze gry należy stworzyć folder o nazwie `img` i umieścić w nim plik obrazka nazwany `thumbnail.png`.

## Pobieranie konfiguracji
`GET /{game_name}/config` - służy do pobrania konfiguracji gry przed jej rozpoczęciem, format odpowiedzi jest następujący:
```
{   
    "group": String,
    "nick": String,
    "age": Integer,
    "config": [ 
        {
            "name": “String,
            "value": Any,
            "required": Boolean
        }
        ,...
    ]
}
```
## Publikacja wyniku
`POST /{game_name}/end` - służy do wysłania wyniku po zakończeniu gry, zawartość rządania powinna być następująca
```
{   
    "group": String,
    "nick": String,
    "age": Integer,
    "result": Number
}
```
