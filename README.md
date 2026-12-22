# Kroniki Meiji · Droga do Hashiry

[Zagraj w przeglądarce](https://kubeusz04.github.io/ds/)

Fanowski projekt **Secret Passage Studio**. Przygoda dla jednej lub dwóch osób, dostępna po polsku, angielsku, koreańsku i japońsku. W stu decyzjach poprowadzisz własnego bohatera przez Japonię roku 1884.

[Pobierz wersję 13.2.0 na Androida](https://kubeusz04.github.io/ds/Kroniki-Meiji-v13.apk?v=13.2.0)

## Jak zacząć

Wybierz **Stwórz postać**, żeby grać jako gość. Dobierz rysy twarzy, fryzurę, strój, broń i tło. Kliknij kłódkę, by zachować ulubione elementy podczas losowania. W zakładce **Bohater** możesz wpisać historię, cechy i umiejętności. O wyniku w grze decydują wybory podczas wyprawy. Wygląd i własne opisy nie dodają punktów.

Wybierz **Karta i eksport**, by obejrzeć i pobrać kartę A4, jej wersję PNG lub postać na przezroczystym tle. Własny plik postaci JSON zachowuje wygląd i opisy. Aby przenieść całą wyprawę z odpowiedziami, skorzystaj z zapisu gry albo z synchronizacji profilu. Postacie z poprzednich wersji otwierają się w klasycznym kreatorze. Możesz przejść do nowej pracowni i wrócić do poprzedniego wyglądu.

Używaj wersji 13.2.0 lub nowszej na obu urządzeniach. Starsze wydania mogą nie rozpoznać hasła i nowych warstw portretu.

## Profile i znajomi

1. Otwórz **Zaloguj / Załóż profil → Utwórz profil**. Wybierz nick i unikalne hasło od 15 do 256 znaków. Możesz użyć kilku słów i spacji. Nick służy do logowania i zaproszeń. Imię bohatera wybierzesz w kreatorze.
2. W zakładce **Postacie** utwórz nową postać lub wybierz **Przypisz postać gościa**, aby skopiować własny wcześniejszy zapis z urządzenia.
3. Aby zagrać na dwóch urządzeniach, dodajcie się po nicku w zakładce **Znajomi**. Po przyjęciu zaproszenia wybierzcie **Zaproś do wyprawy**.
4. W **Moich postaciach** otwórz kartę, wybierz **Pokaż znajomemu**, wskaż osobę i potwierdź podgląd. Znajomy znajdzie wynik w zakładce **Znajomi** pod przyciskiem **Karty znajomego**. Możesz udostępnić do ośmiu kart jednej osobie, aktualizować je lub wycofać.

### Dostęp do profilu

- **Masz starszy profil?** Na urządzeniu, na którym jeszcze działa, otwórz go i wybierz **Ustaw hasło**. Jeśli masz tylko plik klucza, wybierz **Wczytaj klucz profilu**, potem ustaw hasło. Postacie, odpowiedzi i znajomi pozostaną powiązani z tym samym kontem.
- **Kopia zapasowa.** W profilu rozwiń **Kopia profilu → Pobierz klucz profilu**. Zachowaj plik poza folderem gry i nigdy nie udostępniaj go znajomym. Po utracie hasła możesz wczytać ten klucz i wybrać **Ustaw nowe hasło**. Bez prywatnego klucza nie ma resetu przez e-mail.
- **Wspólne urządzenie.** Po grze wybierz **Wyloguj się**. Po odświeżeniu i zamknięciu gry profil chroniony hasłem wymaga ponownego logowania. Lokalna historia wypraw i zapisy gry pozostają na urządzeniu. Chroń również dostęp do telefonu i danych przeglądarki.
- **Zmiana hasła.** W profilu wybierz **Zmień hasło**. Zmiana obowiązuje przy następnym logowaniu online. Wcześniej pobrane klucze i otwarte sesje nadal działają. Aby odświeżyć logowanie offline na drugim urządzeniu, zaloguj się tam przez internet.

Gra korzysta z istniejącej bazy Firebase bez Firebase Authentication. Hasło służy do odszyfrowania klucza profilu na urządzeniu. Gra nie wysyła hasła do bazy. Użyj innego hasła niż w pozostałych usługach.

## Ranking graczy

Ranking **Ogólny** można przeglądać także jako gość. Aby do niego dołączyć, ukończ wyprawę na profilu, otwórz końcowe akta i wybierz **Ranking graczy → Ogólny → Opublikuj wynik**. Sprawdź podgląd i potwierdź publikację.

Każdy profil ma jedno miejsce. Decydują kolejno ranga, liczba pokonanych demonów i liczba odpowiedzi. Identyczne wyniki zajmują to samo miejsce. Gracze zobaczą też nick i tryb gry. Imię bohatera, odpowiedzi i zapis zostają prywatne. Możesz zaktualizować swój rekord lub wycofać go bez utraty zapisu.

Zakładka **Znajomi** porównuje twój najlepszy wynik z ukończonymi wyprawami, które znajomi ci udostępnili. Udostępnienie karty znajomemu nie publikuje jej w rankingu ogólnym. Gra sprawdza podpis profilu pod publicznym wpisem. Serwer nie weryfikuje przebiegu wypraw.

## Kontynuacja na innym urządzeniu

1. Otwórz swój profil na urządzeniu z zapisem. Jeśli postać należy do gościa, skopiuj ją przez **Postacie → Przypisz postać gościa**.
2. Poczekaj na **Zapis w chmurze**. Po kliknięciu statusu możesz także wybrać **Synchronizuj teraz**.
3. Na drugim urządzeniu włącz internet i wybierz **Zaloguj / Załóż profil → Zaloguj się**. Wpisz ten sam nick i hasło. Po pierwszym logowaniu urządzenie może otworzyć swój zapis także offline, jeśli ma dostęp do gry.
4. Wybierz **Kontynuuj**, **Moje postacie** lub **Wróć do duetu**. Przy kolejnych zmianach urządzenia wystarczy poczekać na potwierdzenie synchronizacji. Jeśli gra była otwarta, kliknij powiadomienie o nowym zapisie.

**Wczytaj zapis** służy do ręcznego przywracania wyprawy z pliku. Jest przydatne dla gości, starszych zapisów i kopii awaryjnych. Przy zwykłej zmianie urządzenia wystarcza zalogowanie do zsynchronizowanego profilu.

Pełne zapisy solo i duet na jednym ekranie synchronizują się automatycznie w ramach profilu. W grze online wróć do wspólnej wyprawy z listy znajomych. Tryb gościa zapisuje się na urządzeniu. Udostępniane karty nadal nie zawierają odpowiedzi ani pełnego zapisu.

Po grze offline wróć do sieci na urządzeniu, na którym grasz. Jeżeli oba urządzenia zmieniły tę samą wyprawę, możesz pobrać obie kopie przed wyborem wersji do kontynuacji.

Zachowaj prywatny klucz profilu w bezpiecznym miejscu. Nie dodawaj go do repozytorium. W duecie online partner widzi imię, wygląd, wiek i wzrost postaci. Twoje opisy z kreatora pozostają na Twoim urządzeniu. Zachowaj je w osobnym pliku postaci JSON.

## Twórzmy grę razem

Tłumaczenia powstały z pomocą AI. Jeśli chcesz pomóc je poprawić, napisz do mnie. Udostępnię Ci teksty do korekty. Chętnie też wysłucham pomysłów fanów na kolejne przygody, stroje i zasady gry.

[Wyślij e-mail](mailto:musicnokokyuichinokata@gmail.com) · [Secret Passage Studio na Ko-fi](https://ko-fi.com/secretpassagestudio)

To niezależny projekt fanowski. Secret Passage Studio nie jest powiązane z twórcami ani wydawcami oryginału.
