# Dziennik siłowy

Aplikacja na telefon do prowadzenia treningu siłowego: serie i ciężary, przerwy, rozgrzewka i rozciąganie z odliczaniem, kardio, historia, analiza objętości tygodnia i eksport do analizy.

- Działa offline po pierwszym otwarciu (PWA). Instalacja: otwórz stronę w Chrome → menu ⋮ → „Zainstaluj aplikację”.
- Wszystkie dane treningowe zapisują się wyłącznie w pamięci telefonu. Repozytorium zawiera tylko kod.
- Plany treningowe wczytuje się z plików JSON (Ustawienia → Plany treningowe). W kodzie jest tylko ogólny plan startowy.
- Następny blok można ułożyć w telefonie (Ustawienia → Następny blok z historii, albo baner w ostatnim tygodniu bloku). Szczegóły niżej.
- Serie rozgrzewkowe: przy pierwszym boju dnia pełna drabinka (pusty gryf ×10, potem ok. 40/60/75/85% ciężaru 1. serii; martwy ciąg od ok. 60 kg), przy boju na partię, która jeszcze nie pracowała 50/70/85%, na rozgrzaną 50% i 75%; do tego talerze na stronę. Hantle, wyciągi, maszyny i masa ciała: pierwsze ćwiczenie dnia 2 serie, pierwsze złożone na nierozgrzaną partię 1 lekka seria. Izolacja i brzuch bez serii rozgrzewkowych. Ćwiczenie na partię rozgrzaną wcześniejszym ćwiczeniem ma dopisek „Ćwiczenie nie wymaga rozgrzewki, partia gotowa do ćwiczeń” z nazwą tego ćwiczenia; izolacja i brzuch na partię, która jeszcze nie pracowała: „pierwszą serię zacznij spokojniej”. Gryf i talerze ustawia się w Ustawieniach.
- Rozgrzewka przed treningiem i rozciąganie po nim: przy każdym ruchu „Jak to zrobić? Opis i animacja” rozwija animację (schemat lub anatomia, z boku, z przodu lub z góry), kroki wykonania, co powinno być czuć i częsty błąd. W trakcie odliczania animacja i opis bieżącego ruchu są pod zegarem. Własne ruchy dodane w planie mają sam opis tekstowy.
- Widok 3D: przy każdej animacji przycisk „Widok 3D” otwiera postać 3D (X Bot z Mixamo) wykonującą ten sam ruch, z tymi samymi krokami i wskazówkami. Widok można obracać palcem i przybliżać; są ustawienia z boku, z przodu, pod kątem i z tyłu, pauza i tempo 0,5×. Biblioteka three.js i postać (ok. 3,7 MB, katalog `3d/`) pobierają się przy pierwszym otwarciu i zostają w telefonie do pracy bez internetu.
- Mięśnie w widoku 3D: powierzchnia postaci jest podzielona na grupy mięśni (czworogłowe, dwugłowe uda, pośladki, przywodziciele, łydki, brzuch, skośne, prostowniki, najszersze, czworoboczny, klatka, trzy części naramiennego, biceps, triceps, przedramiona). W trakcie ruchu pracujące grupy mają kolory jak w trybie Anatomia: skraca się pod obciążeniem, wydłuża się, napięty bez zmiany długości; główne mięśnie mocniej, pomocnicze i stabilizujące słabiej. Przycisk „Mięśnie” włącza i wyłącza kolory.
- Strzałki i kąty w widoku 3D: strzałki pokazują kierunek ruchu z instrukcji (łopatki do środka i w dół, biodra w tył, broda w dół lub nad drążek, głowa w tył), przerywane linie pokazują tor ruchu stawów i sztangi, a łuki z liczbą stopni pokazują kąty kolana, biodra, łokcia, tułowia od pionu i głowy. Napisy rozsuwają się, żeby na siebie nie nachodziły. Przyciski „Strzałki” i „Kąty” włączają i wyłączają te warstwy.
- Maszyny w widoku 3D: suwnica, hack przysiad, maszyny do uginania nóg, przywodzicieli, tylnych barków i wiosłowania oraz wyciągi mają swoje modele. Sanki, platforma, dźwignie i uchwyty ruszają się razem z ciałem, a płytki na stosie podnoszą się, gdy linka się wydłuża. Obciążenie na trzpieniach jest półprzezroczyste z boku, żeby nie zasłaniało ciała. Wyciągi mają swoje uchwyty: trójkąt, szeroki uchwyt neutralny, linę z kulkami na końcach i krótki drążek. Drążek do podciągania i poręcze stoją na słupkach, lina na rolce ma rolkę i ramę, landmine ma talerz i podstawę z osią, a pompki z obciążeniem talerz na plecach.
- Porównanie z nagraniem: przy animacji ćwiczenia przycisk „Porównaj z nagraniem”. Nagrywasz serię z boku (albo wybierasz film z galerii), aplikacja rozpoznaje sylwetkę w każdej klatce (MediaPipe Pose, Google, Apache 2.0, pliki w `pose/`), liczy powtórzenia i kąty z boku (kolano, biodro, łokieć, tułów od pionu, głowa względem tułowia), tor sztangi i czas faz. Na filmie rysuje twój szkielet, wzorzec z animacji w tej samej chwili ruchu (zakotwiczony w stawie, który się nie rusza, z długościami twoich odcinków) i tor. Pod filmem: uwagi (niepełny zakres, pochylenie tułowia, głowa, tor sztangi, za szybkie opuszczanie, spadek prędkości), wykres kąta w czasie i tabela powtórzeń. Film nie wychodzi z telefonu.
- Tempo ruchu z nagrań: fazy ruchu w animacjach (2D i 3D) mają przebieg prędkości uśredniony z nagrań prawdziwych osób — opuszczanie rusza wolno i najszybsze jest za połową, podnoszenie rusza szybciej i dłużej wyhamowuje (przy wyciągach i maszynach faza ciągnięcia/pchania jak podnoszenie). Wykroki chodzone są przeniesione z nagrania (tylna stopa zostaje, ciało przechodzi do przodu). Źródło: CMU Graphics Lab Motion Capture Database (mocap.cs.cmu.edu), baza powstała dzięki grantowi NSF EIA-0196217.
- Po ✓ ostatniej serii ćwiczenia pytanie o zapas (RIR 0, 1, 2, 3+). Zapas o 2 mniejszy niż w planie zatrzymuje dokładanie ciężaru, o 2 większy daje podwójny krok. Zapis w historii i eksporcie.
- Aplikacja sprawdza nową wersję przy każdym powrocie do niej; w trakcie treningu nowa wersja wczytuje się dopiero po zapisaniu treningu.
- Blok wybiera się z listy rozwijanej w Treningu: bieżący, nowe, potem wg ostatniego treningu. Nowy blok zaczyna się od tygodnia 1, do robionego wcześniej wracasz za ostatnim zapisanym treningiem.

## Format pliku planu

```json
{"type":"dziennik-plan","v":1,"id":"b21","name":"Blok 2.1","sub":"Opis","dayPrefix":"Trening ","weeks":4,
 "days":[{"name":"1","ex":[["Przysiad",4,6,"rampa",[3,3,2,2]],["Ab wheel",3,"max","",1]],
          "add":[["Rumuński martwy ciąg",3,10,8]],"warmup":[["krazenia",45]],"stretch":[["oddech",60]]}],
 "extra":{"sport":[[["Wznosy bokiem",3,12,10]]],"wolverine":[[]],"sila":[[]]},
 "alt":{},"guide":{},"moves":{},"patterns":{}}
```

Ćwiczenie: `[nazwa, serie, powtórzenia lub "max", uwaga, RIR (liczba lub lista na tygodnie), top set, superseria]`.
Superseria: dwa ćwiczenia dnia z tą samą literą (7. pole ćwiczenia planu albo 5. pole dodatku celu), także ćwiczenie planu z dodatkiem celu.
Ćwiczenie dodatkowe celu (`extra`): `[nazwa, serie, górna granica, dolna granica, superseria, przerwa w s, opis celu]`.
Kilka planów naraz: `{"type":"dziennik-pakiet","plans":[...],"profile":"..."}`.

## Następny blok z historii

Generator (`genPlan`) bierze bieżący plan, historię treningów, zamienniki, komentarze z bólem, profil i cel, i układa kolejny 4-tygodniowy blok. Ocena (`evalPlan`) sprawdza wynik i wystawia punkty (błąd −15, uwaga −5, informacja −1). Zasady:

- fazy na zmianę: po bloku siłowym (boje po 5–6 powt.) akumulacja (boje po 8, martwy ciąg po 6, pomocnicze 10–15), po akumulacji blok siłowy; 4. tydzień lżejszy;
- boje główne zostają; ćwiczenie pomocnicze bez postępu w 3 treningach o tym samym zakresie zmienia się na inne z tego wzorca (izolacja wg kolejności w bazie, złożone najlepiej z tym samym sprzętem);
- nie wraca nic, co użytkownik zamienił na stałe albo oznaczył bólem (także ból zapisany w profilu); jego zamienniki zostają;
- jedna partia na dzień; tył uda: jeden skłon i jedno uginanie nóg w tygodniu, skłon w dniu najdalej od martwego ciągu wg rzeczywistych dni treningów;
- najwyżej jedno ciężkie wyciskanie na przednie barki dziennie; superserie tylko z izolacji, brzucha i kondycji, bez wspólnej okolicy (np. nie wznosy bokiem z face pull);
- partie priorytetowe celu do ok. 11 serii tygodniowo, pozostałe najwyżej ok. 10, minimum na partię (np. tył uda 6, brzuch 6);
- czas dnia z modelu opartego na zapisach (odstępy między seriami, przejścia, rozgrzewka, rozciąganie, superserie, poprawka o błąd z ostatnich treningów) do ok. 1 h 50 min; najpierw superserie i seria mniej, dopiero potem usunięcie ćwiczenia;
- ćwiczenia z masą ciała: najpierw powtórzenia (cel = ostatni wynik + 2 w akumulacji), potem ciężar;
- powody każdej zmiany, czas dni i wynik oceny zapisują się w planie (`gen`) i trafiają do eksportu dla Claude.

## Cykl kilku bloków

Bloki układają się w cykle po 3 (ok. 12 tygodni, tyle co przegląd z Claude): akumulacja → siła → szczyt z tygodniem testu (`"test":{"weeks":[4]}` w pliku planu).

- Cel cyklu: szacowane 1RM bojów (start z ostatnich 4 tygodni, cel ok. +3%, do zmiany o 2,5 kg w podglądzie pierwszego bloku).
- Serie na partie priorytetowe rosną o 1 w każdym bloku (11, 12, 13 dla celu sportowego), jeśli zmieszczą się w czasie; w blokach 2–3 dzień może mieć do ok. 1 h 55 min.
- Cel osiągnięty przed testem (2 treningi na poziomie celu albo 1 wyraźnie, o 2%, powyżej): cel rośnie do najlepszego wyniku + ok. 3% w proporcji do tygodni, które zostały; poprzedni cel zostaje w historii. Ciężary na treningu dalej prowadzą podpowiedzi, niezależnie od celu.
- Cel nowego cyklu bierze tempo z poprzedniego: 80% osiągniętego przyrostu, od 2 do 6%.
- Tydzień testu: w bojach jedna ciężka trójka z 1–2 powtórzeniami w zapasie (ciężar z szacowanego 1RM) i 2 serie po 5 ok. 10% lżej, reszta jak w lżejszym tygodniu. Wyniki testu nie zmieniają podpowiedzi ani zastoju; trafiają do podsumowania cyklu.
- Cykle (`macros` w kopii) widać w Analizie i w eksporcie dla Claude: start, cel, najlepszy wynik w cyklu, test, serie na priorytety i średni czas treningu w każdym bloku.

## Budowa i testy

- `src/dziennik-silowy.html`: źródło aplikacji (jeden plik). `index.html` i `sw.js` powstają z niego przez `npm run build`.
- `tests/app.test.js`: testy aplikacji w jsdom na sztucznych danych (trening, podpowiedzi, zastój, lżejszy tydzień, plany, kopia na GitHubie, import, migracja, budowanie wszystkich animacji, generator bloku i ocena planu, model czasu, ekran podglądu bloku, cykl z tygodniem testu, lista bloków, zapas w ostatniej serii, serie rozgrzewkowe i talerze, nowe ćwiczenia w bazie, animacje i opisy ruchów rozgrzewki i rozciągania).
- `tests/collide.js`: test kolizji animacji (ciało ze sprzętem i części ciała ze sobą) względem wzorca `tests/collide-baseline.json`.
- `npm test` uruchamia oba. Zmiany trafiają na gałąź `dev`; GitHub Actions uruchamia testy i dopiero po ich zaliczeniu przenosi zmianę na `main`, skąd publikuje się strona.
- W repozytorium nie ma danych treningowych ani prywatnych planów: testy używają sztucznego planu.
