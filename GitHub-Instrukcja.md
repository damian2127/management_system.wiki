## Pseudo Kod
1. Zaczynamy od `git pull`.
2. Nastepnie `git branch`.
3. Jeżeli nie jesteśmy na swojej gałęzi to `git checkout <twoj_branch>` 
4. Piszemy kod.
5. Stabilne zmiany zapisujemy.

## Branch

`git branch` 

Powinniśmy zobaczyć swoją aktualną gałąź i pozostałe lokalne.
Aby zobaczyć wszystkie branche wpisujemy `git branch -a` 
Jeżeli nie jesteśmy na swojej gałęzi to przechodzimy na nią poleceniem `git checkout <twoj_branch>. Jeżeli chcemy utworzyć nowy branch to wykonujemy polecenie `git branch <nazwa>` 
Każdy branch to osobna funkcjonalność. 

### Podsumowanie: 

* Zawsze zaczynamy prace od ściągnięcia aktualnego kodu z repozytorium `git pull`
* Nazwy powinny być wymowne i jednoznacznie określać co robimy.
* Każdy branch to oddzielna funkcjonalność. Pracujemy nad jedną rzeczą by zredukować występowanie konfliktów.


## Commit 

Pamiętaj aby commit miał odpowiednią nazwę. Treść powinna odnosić się do tego co zrobiliśmy.
Ta komenda dodaje wszystkie zmiany i dodaje message do commita `git commit -am 'remove invalid default value' `

## Pull request

Po dodaniu commitów i wrzuceniu tego brancha na serwer przychodzi czas na połączenie naszych zmian ze zmianami innych osób.
Gdy już mamy zmiany na naszym branchu lokalnie, wykonujemy `git push`.
Następnie wybieramy do jakiego brancha mamy dołączyć nasze zmiany.
Jeżeli proces jest zakończony sukcesem i nie ma konfliktów to kontynuujemy. Jeżeli są konflikty najpierw musimy je rozwiązać i wybrać odpowiednie fragmenty w kodzie. Następnie wpisujemy tytuł commita i dłuższy komentarz. 
Następnie możemy przydzielić osoby do zrobienia review naszego commita.
Reviewer to osoba która zaakceptuje nasze zmiany i da "zielone światło". Jest to dobra praktyka żeby ktoś poza nami sprawdził nasz kod. Po tym wszystkim tworzymy pull request.
Zostaniemy przekierowani na stronę danego pull requestu. Teraz czekamy aż ktoś sprawdzi je i zaakceptuje. Od tego momentu Twoje zmiany zostaną połączone z główną częścią projektu.
