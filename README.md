# Crazy Grandma 👵🐈

Przeglądarkowa gra 3D (widok z pierwszej osoby) o szalonej babci Alice, która chodzi po miasteczku Bridgestone i zbiera koty. Opiekuje się Mruczkiem i resztą pupili, chodzi na zakupy, do weterynarza i na koncerty, jeździ na wycieczki (Mars, ISS, Yellowstone, trasa zabytków), zdobywa osiągnięcia, rysuje obrazki przy stoliku w salonie i rozprawia się z gangiem Zbycha Skutera.

Języki: polski (oryginał), English (US), English (UK), 中文.

## Jak uruchomić

Gra to **jeden plik `index.html`**: nie trzeba niczego budować ani instalować.

- Najprościej: otwórz `index.html` w przeglądarce (Chrome, Edge, Firefox).
- Albo lokalny serwer: `python3 -m http.server` i wejdź na http://localhost:8000
- Albo GitHub Pages: *Settings → Pages → Deploy from branch → `main` / root*. Gra będzie pod `https://<konto>.github.io/<repo>/`.

Potrzebny internet: Three.js r128 ładuje się z cdnjs, a fonty z Google Fonts.

## Sterowanie (skrót)

| Klawisz | Akcja |
|---|---|
| WASD / strzałki | chodzenie (2× W = bieg) |
| mysz | rozglądanie się (kliknij w grę, by złapać kursor) |
| E / Enter / klik myszą | interakcja (pierwszy klik chowa kursor; jeśli przeglądarka na to nie pozwala, klik od razu działa jak E, a rozglądasz się przeciągając myszą) |
| Spacja | skok |
| Shift | skradanie |
| G | polecenie dla kota / pogroź laską |
| H / prawy przycisk myszy | kręć się i uderzaj torebką (tylko w trybie AGRO, Q) |
| F | wsiądź / wysiądź z auta |
| J / K | cukierki / ciasta z mocami |
| P | mapa |
| O | osiągnięcia |
| C | zmiana kamery |
| M | dźwięk |
| L | język |
| B | puść balon z helem |
| V | zdjęcie (gdy babcia ma aparat) |
| Esc | zamknij okno |

## Zapis gry

Postęp zapisuje się w `localStorage` przeglądarki pod kluczem `crazyGrandma.v2.save` (plus `cgLang`, `crazyGrandma.v2.cam`, `crazyGrandma.v2.snd`). Zapis jest osobny dla każdej przeglądarki i domeny.

## Rozwój

Szczegóły budowy kodu i zasady (np. wszystkie teksty w 3 językach) są w [`CLAUDE.md`](CLAUDE.md). Ten plik czyta też Claude Code, jeśli pracujecie z nim nad grą.

## Historia

Ostatnie wersje (numeracja od v2):

| Wersja | Zmiany |
|---|---|
| v108 | grafiki osiągnięć, tapety, sklep z klockami „Klockownia” |
| v110 | scena i koncerty zespołu Cat&Rock |
| v112 | ciasta z mocami, umiejętności Mruczka, zadania od sąsiadów, nocne napady, boss Zbych Skuter |
| v113 | kryjówka gangu pod mostem |
| v114 | balkonik, torebka, atak obrotowy |
| v117 | pies Kostka |
| v118 | filtry i kategorie osiągnięć |
| v119 | kasztany i półka z kasztanowymi ludzikami |
| v120 | długość dnia zależna od pory roku |
| v123 | akwarium |
| v126 | limity czasu zadań z ogłoszeń |
| v127 | przywoływanie ducha Zbycha |
| v129 | rozbudowane święta |
| v131 | kosmiczne niebo (czarne dziury, supernowe) |
| v132 | wycieczka „Trasa zabytków świata” |
| v134 | stolik do rysowania, obrazki na lodówce, zeszyt prac |
| v135 | wybór koloru jak w Scratchu (suwaki, pipeta) |
| v136 | zielony owal nad chorą Kostką |
| v137 | osiągnięcia za rysowanie |
| v138 | figury, wypełnianie, losowy kolor, tekst |
| v139 | linia |
| v140 | wiewiórki w parku: orzechy u Zenka i karmienie wiewiórek, osiągnięcie „Przyjaciółka wiewiórek” |
| v141 | kręcenie torebką tylko w trybie AGRO, chleb dla kaczek z piekarni potrzebny do karmienia kaczek w stawie |
| v142 | karmienie zwierząt na farmie wymaga przysmaków: świnki jabłka lub ziemniaki (warzywniak, jabłka też z sadu na farmie), kaczki chleb z piekarni |
| v143 | karmienie koni marchewką (warzywniak) i kur ziarnem (worek ziarna u Zenka) na farmie |
| v144 | poprawki dla Windows: zapasowe źródła Three.js (jsDelivr, unpkg), czytelny komunikat zamiast zawieszenia na 97% i białego ekranu (brak WebGL, nieudane pobranie, reset karty graficznej), lżejszy start na słabszych kartach graficznych, klik myszą działa jak E także wtedy, gdy przeglądarka nie chowa kursora |
| v145 | nazwisko rodziny: Alice Wyspowa, Henryk Wyspowy, Kasia (Crazy Mum) Wyspowa, Tymek Wyspowy |
| v146 | ogródek za domem (grządki, pory roku, ślimaki, Mruczek kopie), listy i paczki w skrzynce przed domem, aparat (V) i album rodzinny Wyspowych, Klub Seniora „Jesienne Róże” (sweterki dla kotów, plotki), pogoda z konsekwencjami (wiata, ślady w śniegu, miauczenie we mgle, burza), Noc Duchów na Halloween; 21 nowych osiągnięć |
| v147 | dziadek Henryk żyje własnym życiem w domu (gazeta, okno, lodówka, miotła, lustro, sam chodzi do toalety, śpi w nocy, ławka i podlewanie w ogródku), za babcią chodzi tylko na prośbę, nie przechodzi przez ściany |
| v148 | cukierki Lindor: 40 unikatowych smaków do znalezienia na planszach (kilka naraz), każdy z małym bonusem, animacja jedzenia, pudełko na papierki w korytarzu, 3 osiągnięcia |
| v149 | Lindory wielkości kasztanów leżą na ziemi, zbiera się je przechodząc obok, je się klawiszem J (menu cukierków) |
| v150 | sweterek dla kota: do 10 pomyłek (było 3), licznik z paskiem |
| v151 | sweterek: wystarczy 10 trafień (było 14), szerszy zielony pas |
| v152 | mniejsza Kostka (skala 0,75 zamiast 1,0) |
| v153 | sweterek dla Kostki: nowy wzór „W kostkę — dla Kostki!” w klubie seniora, zakładanie i zdejmowanie przy Kostce |
| v154 | Windows/laptopy: statystyki babci, dziadka i kotów obok ekranu gry, gdy okno jest niskie (np. skalowanie 125–150%), żeby nie trzeba było przewijać; klik w grę nie przechwytuje już wskaźnika przed prośbą o ukrycie kursora |
| v156 | klawisz F znów działa jak cios laską (w AGRO), gdy obok nie ma auta; pobieranie tapet z osiągnięć działa też przy grze otwartej z pliku index.html (zwykłe pobieranie przeglądarki) |
| v157 | numer wersji na ekranie ładowania (`window.CG_VERSION`) |
| v158 | +20 smaków Lindor (razem 60): m.in. Hiper-ekstra gorzki 100%, Mleczny Kwadrat (sześcian), Mini i Maxi, jajko, serduszko, niewidzialny, kostka do gry z losowym bonusem; osiągnięcie za 60 |
| v159 | ekran ładowania pokazuje wersję w formacie „v 1.59” (setki.dziesiątki jedności) |
| v160 | wskazówki o grze pod paskiem postępu na ekranie ładowania (20 wskazówek, zmieniają się co 4,5 s, PL/EN/ZH) |
| v161 | pudełko na papierki: Lindory narysowane w swoim kształcie (kula z papierkiem, sześcian, jajko, serce, mini, maxi, przezroczysty, kostka do gry z oczkami) |
| v162 | +50 smaków Lindor (razem 110, m.in. popcornowy, miód gryczany, chałwa, kogel-mogel, ptasie mleczko, lawa wulkaniczna, motor Zbycha, tęczowy jednorożec); Lindory pojawiają się co 1–10 s (do 10 naraz, 5 w jednej scenie); osiągnięcie za 110 |
| v163 | na jednej planszy może leżeć do 25 Lindorów naraz (bez limitu łącznego) |
| v164 | +4 smaki Lindor (razem 114): rybny (śledź w czekoladzie), gofr z bitą śmietaną, pingwinowy, tort urodzinowy; osiągnięcie za komplet liczy wszystkie smaki |
| v165 | +6 warzywnych smaków Lindor (razem 120): marchewkowy z ogródka babci, buraczany, brokułowy, szpinakowy, słodka kukurydza, pomidorowy z bazylią |
| v166 | 20 nowych snów, każdy w dwóch wersjach — zwykłej i „oczami babci Alice” (razem 40 nowych wariantów; teraz 32 sny = 64 warianty) |
| v167 | kompas Lindorów w prawym dolnym rogu: strzałka i odległość do najbliższego Lindora w tej scenie; gdy tu nie ma żadnego — nazwa planszy, na której leży |
| v168 | smaki Lindor mogą się powtarzać (60% szans na nowy smak, 40% na już zebrany); po zebraniu wszystkich nadal się pojawiają; powtórka daje bonus, ale nie zmienia kolekcji |
| v169 | nowe miejsca: sklep z balonami z helem „He” (ul. Lipowa; balony lecą za babcią, B puszcza balon, więcej balonów = wyższe skoki, hel zmienia głos), Kręglarnia „Strike” (ul. Lipowa, minigra 5 rund, bar z frytkami), mini golf w parku (minigra 3 dołki z wiatrakiem); 6 osiągnięć |
| v170 | Tęczowy Lindor ma wielokolorowy papierek (w grze i w pudełku na papierki) |
| v171 | Biblioteka Miejska na ulicy Lipowej: 50 książek (10 gatunków), po 60 stron; max 3 wypożyczone, zwrot w 15 dni, kara 1 zł/dzień; czytanie w fotelu w salonie lub w czytelni (okładka, ←/→ przewracają strony, zakładka); 4 osiągnięcia |
| v172 | pojazd Szymona znów nazywa się Kukirin (PL, EN, ZH) |
| v173 | numer wersji w HUD nad porą roku i dniem („wersja v 1.73”, PL/EN/ZH), czytany z `window.CG_VERSION` |
| v174 | Nowe Miasto — duża dzielnica Bridgestone (wejście z ul. Morskiej i z końca ul. Lipowej): siatka ulic z ruchem aut i tramwajem nr 7 (6 przystanków, seniorzy za darmo); 7 sklepów (butik z 6 nowymi strojami, perfumeria, cukiernia, pasmanteria, zabawki, zoologiczny, pamiątki); plac z 7 food truckami; 3 dancingi z minigrą rytmiczną (9 tańców, taniec z dziadkiem); spa z 7 zabiegami; Centrum Rozrywki „Fajerwerk” (kino z 5 filmami, sala z kulkami, park trampolin, siłownia, ścianka wspinaczkowa); skwer z fontanną i orkiestrą; 17 osiągnięć w nowej kategorii „Miasto” |
| v175 | Rozbudowa Nowego Miasta: teatr „Komedia” (3 spektakle), muzeum „Dawne Bridgestone” (6 eksponatów), karaoke „Mikrofon” (4 piosenki), kawiarnia „Bezik” z grami (szachy, brydż, chińczyk, warcaby), karuzela na skwerze; +6 smaków Lindor (razem 126); 7 nowych zestawów w Klockowni „Kostka” (tort, choinka, żaglówka, Kostka, food truck, tramwaj, zamek); kompas Lindorów nie zasłania już osiągnięć ani mapy; 5 osiągnięć |
| v176 | Centrum Handlowe „Arkada” w Nowym Mieście (ul. Słoneczna): parter + 3 piętra + 2 poziomy parkingu, atrium ze świetlikiem, ruchome schody i winda; 150 interaktywnych sklepów w 18 kategoriach; hipermarket (zakupy do lodówki, karma, słodycze), fontanna z pokazem, informacja z wyszukiwarką sklepów, automat z pluszakami (minigra), fotele do masażu, ciuchcia, fotobudka, kącik malucha, salon VR (2 przygody), escape room „Zagadka Mruczka”, food court (10 barów), multikino; parking z parkomatem, myjnią i ładowarką; 10 osiągnięć |
| v177 | Informacja w „Arkadzie” ma kategorię „Rozrywka” (12 atrakcji, prowadzi na właściwe piętro lub do sali); pogawędki z każdym w Nowym Mieście i w „Arkadzie” (przechodnie, sprzedawcy, tancerze, muzycy, dzieci…) — imiona i tematy rozmów zależne od miejsca, przechodnie zatrzymują się i odwracają do babci; food court z widocznymi kucharzami |
| v178 | Przystań i morze (wejście z ulicy Morskiej naprzeciw domu babci, brama „⚓ PRZYSTAŃ”): własny kuter rybacki „Alicja” i wypożyczalnia łodzi (wiosłowa, motorówka, żaglówka); sterowanie łodzią (W/S biegi R-0-1-2-3, A/D ster, rozglądanie myszką, widok z mostka lub zza łodzi — C), cumowanie przy pomostach (Spacja), menu kapitana (E); Wyspa Mew i wyspa z latarnią (można zejść na ląd), łowiska z bojami, wrak; wędkowanie (minigra ze spławikiem, 9 rodzajów połowu, złota rybka), karmienie ryb z łodzi (G), Mruczek pływa z babcią i dostaje rybki (na łodzi i w salonie), skup ryb; HUD łodzi; 8 osiągnięć |
| v179 | Centrum Handlowe „Arkada”: można włączyć tryb AGRO (Q) w całej galerii (piętra, hipermarket, kino, VR, parking), także torebka-kręciołek i Sernik Wściekłego AGRO; złodziejaszki na parterze i piętrach 1–3 (do 2 naraz, omijają atrium), liczą się do zadań Pani Haliny; toalety publiczne (2 zł) na każdym piętrze przy wschodniej ścianie, za ruchomymi schodami; osiągnięcie „Ochrona „Arkady”” (przegoń 5 złodziejaszków) |
| v180 | Salon VR w „Arkadzie” w prawdziwym 3D (three.js, bez nowych zależności): rollercoaster nad Bridgestone (wjazd na szczyt, zjazd do ~80 km/h, przechyły na zakrętach, „ręce do góry” — Spacja), spacer po Księżycu z Mruczkiem w hełmie (niska grawitacja, skoki, ślady stóp, lądownik, Ziemia na niebie, 7 gwiazdek do zebrania) i nowa przygoda: rafa koralowa (pływanie wśród ławic ryb i wieloryba, 6 pereł w muszlach); rozglądanie się myszką/palcem, tryb gogli G (obraz na dwoje oczu) |
| v181 | Lotnisko i wakacje na Karaibach: lotnisko Bridgestone (linia 7 albo autem przez tunel na zachodnim końcu ul. Morskiej; parking, terminal z odprawą, tablicą odlotów, kontrolą, bramką B7, duty free, kawiarnią i taśmociągiem; płyta z samolotami, wieża i startujące maszyny). Pakiet „Karaiby” 40 zł: lot Kocią Linią z pupilami (kabina, stewardesa, okna z chmurami), wyspa Isla Gatita — hotel Flamingo (recepcja, śniadania 6–11 dla babci i pupili, pokój 207 z koszykami dla kota i psa, sen do rana, balkon, minibar), plaża (leżaki, kąpiel, zamek z piasku, muszelki, bar „Rajski Kokos”, flamingi, papugi, kraby, frisbee z Kostką), nurkowanie w lagunie z butlą (10 gatunków do odkrycia: żółw, manta, delfiny, ośmiornica, koniki morskie, błazenki, rozgwiazdy, rekin wąsaty, papugoryby, murena) i lot powrotny. 8 osiągnięć w kategorii Wycieczki. |
| v182 | Lot samolotem trwa teraz 2,5 minuty (150 s): stewardesa przechodzi z wózkiem w połowie lotu, lekkie turbulencje, więcej komunikatów kapitana i stewardesy; nadal można pominąć lot klawiszem E. |
| v183 | Punkty na mapie (waypointy): na mapie P klik stawia 📍 (przyciąga się do pobliskich miejsc i przejmuje ich nazwę), klik w punkt usuwa, X usuwa wszystkie; do 10 punktów w różnych kolorach, także w różnych scenach. W świecie każdy punkt to kolorowa smuga światła z pulsującym kręgiem i iskrami; na mapie kropka z etykietą i przerywana linia od babci. HUD w prawym górnym rogu pokazuje strzałki do 3 najbliższych punktów z odległością, a gdy punkt jest w innej scenie — prowadzi do wyjścia w jego stronę (graf przejść między poziomami, także linia 7 i samolot). Po dojściu punkt znika; osiągnięcie Nawigatorka (10 punktów). |
| v184 | Auto babci jest szybsze: na zewnątrz ok. 1,75× szybciej niż dotąd (z Shiftem jeszcze szybciej), w budynkach lekko szybsze. |
| v185 | Tymek przeprowadził się do bloku w Nowym Mieście: Osiedle Tęczowe (brama na wschodnim końcu ul. Słonecznej) z blokiem 7 (parter + 5 pięter), klatką schodową (schody w górę i w dół) i windą z wyborem piętra. Mieszkanie Tymka to m. 4,5 na 2. piętrze, a jego basen stoi teraz na dużym balkonie z widokiem na osiedle. Można wejść do 11 innych mieszkań (każdy sąsiad ma własny wystrój, rozmowę i czynność; w nocy sąsiedzi śpią). Osiedlowy plac zabaw z trampoliną (przeniesioną z parku), huśtawkami, zjeżdżalnią, ważką i piaskownicą, do tego trzepak, ławki, parking i domofon. W parku po starym domu została tablica z nowym adresem. 4 nowe osiągnięcia w kategorii Miasto. |
| v186 | Kolor punktu i teleport: na mapie P w lewym górnym rogu jest paleta „🎨 Kolor punktu” (10 kolorów albo A = automatycznie), więc nowy 📍 dostaje wybrany kolor. Klik w postawiony punkt (albo w punkt z innej sceny na liście w prawym górnym rogu) otwiera okienko: zmiana koloru, 🚀 Teleportuj (klawisz T lub Enter) i Usuń (Delete). Teleport działa w tej samej scenie i do innych scen połączonych przejściami; babcia ląduje ok. 2 m obok punktu, twarzą do niego, a punkt zostaje na mapie. Naprawiony też klawisz X (usuń wszystkie), który wcześniej nie działał na otwartej mapie. |
| v187 | Strefa mieszkalna w Nowym Mieście: z Osiedla Tęczowego (brama na wschodzie) prowadzi Aleja Osiedli z 10 nowymi osiedlami (Słoneczne, Kasztanowe, Morskie, Zielone, Kwiatowe, Bursztynowe, Sosnowe, Jaśminowe, Mewie, Gwiaździste). Każde ma 5 bloków (parter + 5 pięter) z klatką schodową, windą i 12 mieszkaniami do odwiedzenia; mieszkańcy są losowani (imię, wygląd, wystrój, rozmowa, czynność) i zawsze ci sami pod tym samym adresem. Na każdym osiedlu plac zabaw z huśtawką, piaskownica, parking, ławki i jedna atrakcja (fontanna, kosz albo ogródki). Osiedle Tęczowe ma 2 nowe bloki (11 i 13), a wszystkie jego bloki (5, 9, 11, 13 i blok Tymka) mają już klatki i mieszkania. 2 nowe osiągnięcia w kategorii Miasto. |
| v188 | Schronisko „Łapka” na skraju parku (za placem zabaw, przy plaży): babcia może oddać kotka albo Kostkę (Mruczek zostaje na zawsze). Oddany zwierzak ucieka do parku jako przybłęda i trzeba go oswoić od nowa (kotek: smakołyki i skradanie, Kostka: aport i przygarnięcie). Skarbonka dla zwierzaków (5 zł, radość +6) i osiągnięcie „Wróć do mnie!”. |
| v189 | Wielkie Muzeum Bridgestone (wzorowane na Metropolitan Museum of Art): dawne muzeum w Nowym Mieście prowadzi teraz do Wielkiego Holu z kopułami, kolumnadą i bukietem dnia (informacja: datek „płać, ile chcesz”, audioprzewodnik z ciekawostkami, plan muzeum z kartą zwiedzania; sklep muzealny, kawiarnia „Paleta”, schody na dach). 9 sal: Skrzydło Egipskie (świątynia nad sadzawką z monetą życzeń, otwierany sarkofag z mumią, Bastet, hipopotam Wiluś, złota maska, imię babci hieroglifami), Zbrojownia (konny orszak rycerzy, zbroje, samuraj, przymierzanie hełmu z widokiem przez przyłbicę), Malarstwo Europejskie (12 oryginalnych obrazów z podglądem i opisem, sztaluga kopistki, ławka), Grecja i Rzym (posągi, fontanna, wazy, mozaika, poza posągu), Skrzydło Amerykańskie (witraż, pokój z epoki z bujanym fotelem, zegar, narzuta, brąz, lampa), Chiński Ogród (brama księżycowa, karpie koi, pawilon z herbatą, porcelana), Instrumenty (6 instrumentów do zagrania), Ogród na Dachu (rzeźba, bar, luneta) i dawna galeria „Dawne Bridgestone”. Pieczątki za sale, 10 kotów ukrytych w dziełach, 6 osiągnięć. |
| v190 | Osiem nowości naraz. **Pamiętnik babci (B)**: strony z datą, zdjęciem z gry i rysunkiem dopisują się same (osiągnięcia, podróże, nowe koty, wygrane, weekendy z wnukami, kawiarnia, zagadki, dynia), zakładki Kroniki roczne, Paszport i Śledztwo. **Szachy**: pełne zasady i przeciwnicy na 3 poziomach — Henryk w domu, pan Marian i pani Zofia w kawiarni „Bezik”, środowy turniej w klubie na Lipowej z pucharami na lodówce. **Wnuki Ola i Staś** przyjeżdżają w soboty: karmienie, lista wymarzonych miejsc, łapanie uciekinierów, kładzenie spać, ocena weekendu i laurka na lodówce. **Kocia kawiarnia „Mruczące Filiżanki”** w Nowym Mieście: wynajem, goście, zamówienia, ocena i opinie, ceny, stoliki, ulepszenia, koty z rodziny w pracy, baristka. **Święta w podróży**: Wigilia pod palmą na Karaibach, Sylwester z fajerwerkami na dachu muzeum, zimowy kulig w parku. **Paryż, Tokio i Islandia** z lotniska (wieża z windą, piekarnia, portret u malarza; neony, neko-kawiarnia, Shinkansen, ramen, sakura; zorza, gejzer, gorące źródło, koniki, maskonury) i paszport z pieczątkami. **Detektyw Alice**: co kilka dni nowa zagadka, poszlaki w różnych miejscach (można je zaznaczyć na mapie), podejrzani z cechami i wskazanie winnego. **Działka ROD „Słonecznik”** (linia 7 albo autem przez lotnisko): grządki, ule z miodem, strach na wróble, wrony, olbrzymia dynia ze ślimakami i jesienny jarmark dyniowy w parku. 24 nowe osiągnięcia. |
| v191 | Na weekend do babci przyjeżdża też Tymek: trzecie wnuczę idzie za babcią (Ola i Staś po bokach, Tymek z tyłu), też potrafi uciec, jest na laurce i w pamiętniku. Podczas weekendu inne modele Tymka (salon, szkoła, park) są schowane. Ola ma kucyk, Staś krótkie włosy. |
| v192 | Autem przez Wielki Most: jadąc autem ul. Morską, przy przystanku linii 7 (x≈68) babcia wjeżdża na most i wybiera kierunek z tej samej listy co autobus. Jazda trwa 40 s (E pomija), widok zza kierownicy, pupile jadą z nią, auto zostaje na miejscu docelowym. W każdym miejscu z linii 7 (znak „Wielki Most” przy drodze) można wrócić autem do Bridgestone albo jechać dalej. Osiągnięcie „Za kółkiem przez most”. |
| v193 | Poprawiona wieża w Paryżu: nogi i podstawa rozchodzą się na cztery strony jak w prawdziwej wieży (szeroko u dołu, zbiegają się pod pierwszym tarasem), łuki z czterech stron, poprawione kolizje nóg i tor kamery przy wjeździe windą. |
| v194 | Na Wielkim Moście autem, po wyborze kierunku: **kieruję sama** albo **autopilot**. Sama: W/▲ gaz, S/▼ hamulec (i powolna wsteczna), A D/◀ ▶ kierownica, H klakson, działa też z przycisków dotykowych; licznik km/h i pozostałe metry, auta z naprzeciwka trąbią i zjeżdżają, gdy babcia wjedzie na ich pas, a stłuczka i barierka hamują auto. E (Akcja) w każdej chwili włącza autopilota, a strzałki przejmują kierownicę z powrotem. Autopilot jedzie ok. 40 s (E pomija). Osiągnięcie „Wzorowa kierowczyni” za przejazd bez stłuczki. |
| v195 | **Ruch prawostronny** w całej grze: auta na ul. Morskiej, w mieście i w Nowym Mieście jeżdżą prawym pasem, siódemka podjeżdża na przystanek od strony wschodniego tunelu, a kierowca autobusu siedzi po lewej. Na Wielkim Moście babcia (autem i autobusem) jedzie prawym pasem, auta z naprzeciwka lewym i to one zjeżdżają do barierki, gdy babcia zjedzie na ich pas. |
| v196 | Auto babci ma kierownicę po lewej stronie (jak w ruchu prawostronnym): w widoku zza kierownicy na Wielkim Moście kierowca siedzi po lewej stronie ekranu. |
| v197 | **Szkoła jazdy dla babuni** w Nowym Mieście (niebieskie drzwi z „L” w południowej pierzei Nowego Miasta, przy ulicy z=40, x=86): pan Zdzisław prowadzi 4 lekcje na placu manewrowym (ruszanie i hamowanie na liniach STOP, slalom między pachołkami, parkowanie na kopercie, światła na skrzyżowaniu) i egzamin na prawo jazdy babuni; auto „Elka” z kierownicą po lewej, widok zza kierownicy pod V, najwyżej 2 błędy. **Urodziny rodziny**: dziadek Henryk (dzień 9), Ola (13), Staś (6) i Crazy Mum Kasia (15) — przyjęcie w salonie z tortem, „Sto lat” i prezentem za 20 zł. **Numer roku** obok numeru dnia (rok 1 na start, kolejny po każdym Sylwestrze). **Klocki z Klockowni „Kostka”**: każdy złożony model można rozmontować, złożyć od nowa wg instrukcji, rozbudować albo zbudować coś zupełnie bez instrukcji (te budowle też można rozbudować i rozmontować). Usunięta tablica „Tymek się przeprowadził” w parku. |
| v198 | **Ulica Kolejowa** (brama na zachodnim końcu dolnej ulicy Nowego Miasta, z=40): **stacja paliw „Kropelka”** — auto babci ma teraz bak, który się kończy (wskaźnik paliwa i brudu przy jeździe), tankowanie do pełna (0,25 zł za 1%), sklepik (kanister +25%, hot dog, kawa, choinka zapachowa) i **myjnia automatyczna** (10 zł); gdy benzyna się skończy, przy aucie można wlać kanister albo wezwać pomoc drogową (20 zł). **Policja i mandaty**: jazda „gaz do dechy” (2× W) autem w mieście kończy się pościgiem radiowozu na sygnale — trzeba się zatrzymać (puścić gaz), potem kontrola u sierżanta Kowalczyka (prawo jazdy, pierniczek albo przeprosiny; bez prawa jazdy mandat jest wyższy, ucieczka = mandat pocztą); na Wielkim Moście stoi fotoradar (limit 110 km/h, tylko gdy babcia kieruje sama). Punkty karne (co dzień ubywa 1, przy 24 policja zatrzymuje prawo jazdy i trzeba zdać egzamin jeszcze raz), zaległe mandaty płaci się w komisariacie. **Profil babci** — nowa zakładka 🪪 w pamiętniku (B): prawo jazdy babuni z odznaką „Wzorowa!” za same trzy gwiazdki, lekcje, punkty karne i mandaty, stan auta, pieczątki z podróży pociągiem i nagrody z wesołego miasteczka. **Wesołe miasteczko**: karuzela z konikami (5 zł), diabelski młyn z widokiem na dworzec i morze (8 zł), strzelnica z kaczkami — 10 strzałów, nagrody: lizak, pluszowa kaczuszka, wielki miś, pluszowy Mruczek XXL — i wata cukrowa. **Dworzec Bridgestone Główny**: pociągiem (20 zł, z wnukami 35 zł) do **Sopotek nad morzem** (plaża, molo, latarnia, gofry, lody, zamek z piasku, kąpiel, muszelki, pensjonat „Mewka”) albo do **Zakopiątka w górach** (szlak na Kocią Kopę, owieczki, oscypki, herbata w schronisku, wóz drabiniasty / zimą kulig); Ola, Staś i Tymek jadą w wagonie i chodzą z babcią. 14 nowych osiągnięć. |
| v199 | **Licznik km/h w aucie**: podczas jazdy w prawym dolnym rogu jest tarcza z prędkością (zwykła jazda ok. 40 km/h, Shift — wolno ok. 20, 2× W — gaz do dechy ok. 80) i **znak z ograniczeniem** dla danego miejsca, z nazwą strefy. Limity zależą od terenu (ul. Morska 50, centrum Nowego Miasta 40, ul. Lipowa 30, osiedla i park 20, wesołe miasteczko 10) i od odcinka drogi: przy domu babci 30, na stacji paliw 10, przy dworcu 30, przy szkole jazdy 20 — na granicach odcinków stoją znaki, a przy zmianie limitu pojawia się komunikat. Policja goni teraz za przekroczenie limitu danej strefy (tolerancja +10 km/h, w strefach do 30 km/h +5), a mandat i punkty rosną z tym, o ile babcia przekroczyła limit. |
| v200 | **20 nowych osiągnięć** (razem 236), oparte na tym, co już jest w grze: szkoła jazdy (wszystkie lekcje na 3 gwiazdki, egzamin bez błędu), 3. rok w grze, 4 prezenty urodzinowe, klocki (rozmontuj 3 modele, złóż ponownie rozmontowany zestaw), pomoc drogowa przy pustym baku, mandat bez prawa jazdy i utrata prawa jazdy za 24 punkty, 2 km jazdy bez przekraczania limitu i jazda w strefach 10/20/30/40/50 km/h, 5 razy przez Wielki Most kierując sama, wesołe miasteczko (5 wat cukrowych; karuzela + młyn + strzelnica + wata), Sopotki (kąpiel, molo, zamek z piasku), Zakopiątko (oscypek, owieczki, wóz/kulig), 10 podróży pociągiem, wszystkie 3 przygody VR w „Arkadzie”, zorza polarna na Islandii i „Żywy eksponat” w Wielkim Muzeum. Nowe liczniki w zapisie: `S.cnt.spdOkM`, `S.cnt.fbGift`, `S.spdZ`, `S.vrK`. |
| v201 | **Bulwar Rekreacyjny** (brama na wschodnim końcu ul. Kolejowej): **aquapark „Fala”** (bilet 15 zł; 3 zjeżdżalnie — Tornado, Wąż Boa, Kamikadze — basen sportowy, trampolina, brodzik, jacuzzi, sauna, bar), **szpital i przychodnia „Pod Lipami”** (wnuki łapią przeziębienie — Kasia pisze SMS; pediatra, apteka z syropem, a w domu kuracja na kanapie: herbata z malinami, syrop i rosół; do tego pomiar ciśnienia i odwiedziny pana Józefa), **kościół św. Franciszka** (msza w niedzielę o 10:00, świeczki, organy, dzwon) z **odpustem w niedziele** (obwarzanki, balony, kapiszony, pierniki, koguciki, pamiątki), **lodowisko** zimą / **wrotkowisko** latem, **górka saneczkowa** i bitwa na śnieżki zimą, **wycieczki rowerowe z wnukami** po lesie (krótka pętla albo nad jezioro z piknikiem). **Wędkowanie z mola w Sopotkach** (minigra) i **atlas 13 ryb Bałtyku** w książce (B). **Telefon babci** (T albo 📱): SMS-y od Kasi, Henryka, wnuków i pani Krysi, babcia odpisuje — bez zadań. **Robótki dla rodziny** w klubie seniora (przy sweterkach dla kotów i Kostki): szaliki, czapki, rękawiczki, skarpety, swetry dla Henryka, Kasi, Oli, Stasia i Tymka. **Konkurs na najładniejszy ogród na osiedlu** (lato, dni 8–14; ozdoby do ogródka). **Taksówka babci** w Nowym Mieście (postój taxi, kursy z napiwkiem). **Działka ROD**: grill z sąsiadami, domek na drzewie, dmuchany basenik, drzewa owocowe (jabłoń, grusza, wiśnia, śliwa — szarlotka, kompot) i ozdobne (brzoza, wierzba płacząca, klon, świerk, magnolia, tuje). 14 nowych osiągnięć. |
| v202 | Naprawiony **stolik do klocków w salonie**: znowu można przy nim budować, rozbudowywać i rozmontowywać modele (wejścia do bloków na osiedlach nadpisywały jego punkt interakcji). |
| v203 | **Czytelniejsze podpowiedzi na ekranie ładowania**: nowa czcionka Shantell Sans (z polskimi znakami), w której „Z” nie myli się już z „3”. |
| v204 | **Obracanie przy rysowaniu i dźwięki snów**: narysowana figura, linia i tekst „pływają” nad kartką z żółtym kółkiem ↻ — można je obrócić (Shift = co 15°, R, kółko myszy, przyciski ⟲/⟳) i przesunąć, zanim się je położy. Nowe narzędzie ⬚ „Zaznacz i obróć” obraca dowolny fragment rysunku (dwuklik = cały rysunek). Każdy z 32 snów ma własne dźwięki (np. ryk dinozaurów, kocia orkiestra, palnik balonu, fortepian, bąbelki pod wodą) oraz magiczne wejście i wyjście ze snu. |
| v205 | **Oswajanie Kostki naprawione**: gdy Kostka przyniesie patyk i usiądzie obok babci, E ją przygarnia, zamiast rzucać patyk od nowa (babcia stała przy kupce patyków, więc wygrywało „Rzuć Kostce patyk”). Kostka czeka teraz 15 s i za pierwszym razem pokazuje podpowiedź. |
| v206 | **Aport z Kostką i przygarnianie razem**: gdy Kostka przyniesie patyk i usiądzie obok babci, E otwiera wybór „Przygarnij Kostkę” albo „Rzuć patyk jeszcze raz” — obie akcje są widoczne. |
| v207 | **Mini-gra ubierania choinki**: w Wigilię (tradycja „Ubierz choinkę” w salonie) i na biegunie otwiera się okno z modelem 3D choinki. Babcia obraca go myszą (przeciąganie, kółko, W/S), wybiera ozdobę (bombka, mała bombka, sopel, dzwonek, gwiazdka, laska cukrowa, serduszko, szyszka) i kolor, wiesza ją kliknięciem na gałąź, a kliknięciem zdejmuje. Do tego lampki (kolorowe, ciepłe, niebieskie), łańcuch, czubek (gwiazda złota/srebrna, szpic), „Losowo”, „Cofnij”. Układ zapisuje się w `S.xtree` i choinka w świecie wygląda dokładnie jak model; ubraną można przestroić (spot przy choince). |
