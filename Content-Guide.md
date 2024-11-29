## Poradnik dla twórców treści oraz tłumaczy

Słowem wstępu - witam was na krótkim przypomnieniu (a może szkoleniu 😃) z tworzenia nowych branchy oraz Pull Requestów.

Pierwsze co musicie zrobić - to zapoznać się z [instrukcją](https://github.com/KN-Algo/strona-internetowa/wiki/Setup) odnośnie uruchomienia strony. Bez tego nie macie jak zacząć.

> Chciałbym również zaznaczyć, że piszę ten poradnik o 2.00 w nocy i stan będzie aktualny na 29.11.2024. Poszczególne stany faktyczne na niżej zamieszczonych zrzutach ekranu mogą się różnić od stanu faktycznego - co jest naturalnym procesem rozwoju strony.

---

## Utworzenie nowego brancha

Po pojawieniu się dla was taska na Githubie - czy to widocznego z poziomu `Issues` czy Projektu (tablicy zadań), przed przystąpieniem do prac, należy utworzyć nowego brancha i na nim pracować. Dlaczego? Żeby przez przypadek czegoś nie popsuć 😸

Robimy to w następujący sposób:
1. Przechodzimy do widoku taska i widzimy taki piękny napis jak na obrazku.

![image](https://github.com/user-attachments/assets/2b770193-3388-4ffa-929c-deb9fc72cde1)

2. Po nazwaniu odpowiednio brancha oraz utworzeniu go z głównej gałęzi `main`, dostaniemy komendy od Githuba jak otworzyć brancha u siebie w repozytorium lokalnym.

3. Zmieniamy brancha na tego nowoutworzonego i commitujemy do woli! (oczywiście z rozumem)

## Stuktura projektu

Po sklonowaniu repozytorium, otworzeniu go w waszym ulubionym edytorze, struktura powinna wyglądać mniej więcej w ten sposób:

![image](https://github.com/user-attachments/assets/8e9c9eae-6790-4a24-b385-f3e88362da1d)

Jak możecie się domyśleć - was najbardziej będą interesować trzy foldery:
- `translations`
- `src`
- `img`

![image](https://github.com/user-attachments/assets/791385f6-a8ea-4506-9556-9e84cbcee3d6)

Widoczne wyżej pliki, albo są nazwane po lokalnych tłumaczniach (`pl.php`), albo posiadają odpowiedni suffix (np. `events-pl.json`).

Wiem, że folderu `img` nie zaznaczyłem - do niego dojdę w odpowiednim dla niego czasie.

Tego rodzaju pliki oraz tylko te trzy foldery będą was intersować.


#### Jak nazywać nowe pliki?

- dla plików tłumaczeń treści na stronie: dla języka angielskiego - `en.php`, dla niemieckiego - `de.php`,
- dla plików tłumaczeń projektów i wydarzeń w `JSON` - odpowiadające im suffixy. Dla angielskiego: `events-en.json`, dla niemieckiego `events-de.json`

## Edycja plików

Przechodzimy do głównej części poradnika - na początek zaczniemy od tłumaczeń treści na stronie, następnie do tłumaczeń dodawanych w przyszłości przez was wydarzeń i projektów.

Nasza strona na ten moment (29.11.2024) ma wspierać tylko 3 języki: polski, angielski oraz niemiecki.

### Tłumaczenie treści na stronie

Jak można było się domyśleć - plik `pl.php` odpowiada za tłumaczenie polskie treści twardo obecnych na stronie - opisów opiekunów, treści na stronie głównej, zawartości strony z rekrutacją oraz innych. Tak mniej więcej prezentuje się jego zawartość:


```php
<?php
return [

    // Navbar
    'main-page' => 'Strona Główna',
    'team' => 'Zespół',
    
     [...]

    // index.php
    'main-content-1' => 'Koło Naukowe Algo zrzesza studentów chcących poszerzać swoje horyzonty, chętnych do rozwoju w różnych dziedzinach nauki.',

    [...]

    // about.php
    'title-about-page' => 'ZESPÓŁ | KN ALGO',

    'leaders' => 'Prowadzący',

    [...]

    'fill-all-fields' => 'Wypełnij wszystkie pola formularza',
    'email-error' => 'Niepoprawny adres email',
];
```

Jest to znana nam wszystkim struktura mapy (słownika) z danymi typu `klucz-wartość`. Do zadań tłumaczy służy tylko i wyłącznie tłumaczenie **wartości** danych kluczy. Jeśli zedytujecie jakiś klucz, treść na stronie się sypnie i będzie brzydko wyglądać 😛

Tworzymy nowy plik w tym samym folderze, nazywamy go odpowiednio dla języka w jakim będziemy go tłumaczyć (patrz wyżej), możemy nawet skopiować już istniejący plik, i podmieniamy wartości kluczy na odpowiednie tłumaczenie. Bułka z masłem 😄 

### Tłumaczenie wydarzeń i projektów

Tutaj sprawa wygląda delikatnie inaczej, z racji tego, że te treści są generowane dynamicznie i łatwiej je zaciągać w ten sposób. Tak prezentuje się przykładowy plik `events-pl.json`:

```json
{
    "events": [
        {
            "name": "Wizyta Αλγο w Mitsubishi Electronics!",
            "shortDescription": "lorem",
            "longDescription": "lorem lorem lorem",
            "images": []
        }
    ]
}
```

Jak widzicie, tutaj podobnie jest stuktura `klucz-wartość` jednak w delikatnie innej formie. W przypadku tego pliku, sprawa jest prosta - nie ma zdjęć, jest tylko jedno wydarzenie. Natomiast tutaj, w `projects-pl.json` rzeczy się już delikatnie komplikują:

```json
{
    "projects": [
        {
            "name": "Magazyny i fabryki",
            "shortDescription": "lorem",
            "longDescription": "lorem lorem lorem",
            "images": [
                {
                    "src": "fabryki1.jpg",
                    "alt": "Pierwsze zdjęcie"
                },
                {
                    "src": "fabryki2.jpg",
                    "alt": "Drugie zdjęcie"
                },
                {
                    "src": "fabryki3.jpg",
                    "alt": "Trzecie zdjęcie"
                }
            ]
        }, 
        {
            "name": "Muzyczny kontroler",
            "shortDescription": "lorem",
            "longDescription": "lorem lorem lorem",
            "images": []
        }
    ]
}
```
Posty już są dwa i w pierwszym z nich jest kilka zdjęć. Zalecam zwrócić szczególną uwagę na sposób uporządkowania elementów w tej strukturze. W tych plikach, jak się również już mogliście domyślić, do tłumaczenia są dla każdego projektu/wydarzenia:
- `name`,
- `shortDescription`,
- `longDescription`,
- oraz `alt` dla każdego zdjęcia jakie występuje.

## Dodawnie zdjęć

No tak, dodałem informacje do `JSON-a` ale nie wrzuciłem zdjęć, gdzie mam to zrobić?

Na intuicję, otwieramy folder `img` i widzimy takie dwa piękne foldery oznaczone na zielono:


![image](https://github.com/user-attachments/assets/352ebc54-86bb-40e9-9423-fdc54e613431)


tutaj wrzucamy odpowiednio nazwane zdjęcia - nie ma żadnych podfolderów, ani nic takiego. Zdjęcia z wydarzeń lęcą do folderu `events` a z projektów do folderu `projects`.

## Zakończenie prac i Pull Request

Po wykonaniu wszystkich prac, pushujemy swoje zmiany (`git push`) na naszego brancha. Następnie wybrana osoba (albo jedyna pracująca) tworzy Pull Requesta do `main`.

Jeśli nie wiecie jak to zrobić - dajcie znać - pomogę!

> UWAGA! Z racji bycia w organizacji, nie mogę ustawić w darmowej wersji branch protection rules, także błagam was, nie róbcie mi force push na maina, bo pozabijam!

Po utworzeniu i opisaniu PR, zaznaczanie mnie jako `Reviewer` - ja to w wolnej chwili sprawdzę, zmerguje do maina i wrzucę na serwer.

---

To wszystko, dziękuję bardzo za uwagę! ❤️ ~ Adrian