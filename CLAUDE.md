# CLAUDE.md: notatki dla osób (i Claude'a) rozwijających Crazy Grandma

## Zasady projektu
- Cała gra to **jeden plik `index.html`** (~6900 linii, ~1,3 MB): HTML + CSS + JS w jednym. Nie dzielimy go bez uzgodnienia i nie dodajemy kroku budowania.
- **Każdy tekst widoczny dla gracza** przechodzi przez `_t(pl, en, zh)`: polski, angielski (UK) i chiński. Wersja US powstaje automatycznie z UK przez `_x()` (słownik zamian typu `colour→color`, `queue→line`). Nie wpisuj samego polskiego.
- Odpowiedzi i opisy zmian dla autora: krótko, po polsku, z listą tego, co dodano.
- **Numer wersji:** przy każdej nowej wersji podbij `window.CG_VERSION` (na początku skryptu ekranu ładowania) — ten sam numer co w commicie i w README (zapis liczbą, np. `'159'`; loader i HUD nad porą roku pokazują go jako „v 1.59”).
- Po każdej zmianie sprawdź konsolę przeglądarki (zero błędów) i zrób zrzut ekranu nowej funkcji.

## Technologia
- Three.js **r128** z cdnjs (globalny `THREE`); fonty Google: Grandstander (`FD`), Nunito (`FB`), Gochi Hand.
- Scena 3D + nakładka 2D: canvas `#ui` 960×540, kontekst `c`, rysowany co klatkę.
- Dźwięk syntetyzowany w Web Audio (sekcja `AUDIO` na końcu pliku), bez plików audio.

## Mapa pliku (komentarze-nagłówki `/* ===== … ===== */`)
2D helpers → state → three.js setup → levels → bus line 7 → calendar → ŚWIĘTA → sklepy/apteka/ISS/Yellowstone → dom i pokoje → Aleja Milionerów → plac zabaw → stadion → creatures (koty, pies Kostka, akwarium, stolik do rysowania) → townsfolk → ręka i laska → particles → input → interactions → scene switching → shop/vet → update → HUD → environment → dreams → UI overlay → OSIĄGNIĘCIA → loop → AUDIO.

## Najważniejsze helpery
- 3D: `box`, `boxC`, `cyl`, `sph`, `plane`, `sign`, `canvasTex`, `mat`, `patMat`.
- 2D: `txt`, `rr`, `circ`, `poly`.
- Efekty i komunikaty: `part`, `sfx`, `float`, `say`, `toast`, `up`.
- Czynności: `activity(type, dur, {title, joy, cam, look, done, after})`, `startAnim`, `openChoice`, `closePanel`, `sp3`.
- Sceny: `go(scene, from)`, `destBase`, `mkLevel`, `LV[view].g`. Zapis: `save()`, `hud()`, `$` = `getElementById`.

## Stan gry
- Obiekt `S` jest zapisywany w `localStorage['crazyGrandma.v2.save']`. Najważniejsze pola: `S.items` (ekwipunek), `S.cnt` (liczniki do osiągnięć), `S.ach` (zdobyte osiągnięcia), `S.dog` (Kostka), `S.artBook`/`S.fridgeArt` (rysunki).
- Nowe pola zawsze dodawaj z wartością domyślną (`S.x=S.x||…`), bo stare zapisy ich nie mają.

## Osiągnięcia
- `ACH`: lista `[id, emoji, nazwa, opis, warunek]`, warunek zwykle `()=>achCnt('licznik')>=N`.
- Do każdego nowego osiągnięcia dopisz: grafikę w `ART_MAP` (`id:[motyw tła, motyw]`, motywy w `ART_M`), kategorię w `ACH_CAT` i pasek postępu w `ACH_PROG`.

## Moduł v146 (sekcja `/* ===== v146: OGRÓDEK · POCZTA · … ===== */` przed „rescue button”)
- Stan: `exS()` tworzy domyślne `S.gd` (grządki, nasiona), `S.mail`/`S.mailArc`, `S.photos`, `S.sweat`, `S.yarn`.
- Haki: `extTick(dt)` w pętli przed `renderer.render`, `extDay()` w `newDay()`, `photoGrab()` zaraz po renderze (zrzut kanwy WebGL).
- Opakowane funkcje (wzorzec „zapisz stare, wywołaj w nowej”): `aqThreaten` (G w ogródku), `holSpots` (globalne punkty: burza, dzieci, duch), `strike`, `catchKitten`, `pickWeather` (prognoza z plotek).
- Dziadek (v147): `gpH()` = stan w domu (pokój, cel, ścieżka przez korytarz `GPDOOR`), miejsca w `GPLACE`; `S.gpFollow` włącza chodzenie za babcią, wejście do domu je wyłącza. Ruch zawsze przez `collide()`.
- Lindory (v148, v158): `LTYPES` (126 smaków; nowe dopisuj NA KOŃCU — indeksy są kluczami w zapisie `got`; kształt `sh`: cube/mini/maxi/egg/heart/ghost, bonus `bo` z `LBON`), stan `lnS()` = `{got, list, pocket, cd}`; podniesione trafiają do `pocket`, jedzenie przez opakowane `candyMenu` (J); spawn w bieżącej scenie co 1–10 s (smaki się powtarzają: 60% nowy / 40% zebrany), do 25 w jednej scenie (bez limitu łącznego); `lindorTick` doklejony do `extTick`; kompas `lnCompass()` rysowany po `lindorDraw` (v167).
- Sny (v166): nowe sny przez `dream2(klucz, nazwa, zdanie po przebudzeniu, env, liczba kotów, build, upd)`; `upd(lt,u,fp,a,gm,D)` ustawia kamerę `a.dc`/`a.dl` (gdy `fp` — tylko `a.dl`, widok z głowy babci). Każdy sen losuje się w obu wersjach.
- Poziomy: `GDN` (ogródek, wejście z korytarza), `CLB` (klub, ulica Lipowa), `BLR` (balony „He”, ul. Lipowa), `BWL` (kręglarnia, ul. Lipowa); mini golf w parku (79,-16).
- Minigry v169 (`bowlGame`, `golfGame`) to nakładki DOM z własną pętlą `requestAnimationFrame` (wzór: `MG_OVL`); balony w ręce: `S.bln.held`, `balGrav()` zmniejsza grawitację.
- Biblioteka (v171): dane `LIB_G` (gatunki), `LIB_AUTH`, `LIB_B` (50 książek — nowe dopisuj NA KOŃCU, indeksy to klucze w `S.lib`), szablony zdań `LIB_GT`/`LIB_GG`; stan `libS()` = `{loans:[{b,day,page}],done,prog}`; strony generowane deterministycznie `libPage(b,p)`; czytnik `libRead(b)` (nakładka DOM), menu `libCatalog`/`libReturn`/`libReadMenu`; pokój `LIBR` (ul. Lipowa, drzwi x=53), fotel w salonie (1.45, 0.1).
- Nowe Miasto (v174, sekcja `/* ===== v174: NOWE MIASTO …`): poziom `downtown` (`NM`, x 0…193, z ±45; ulice z=-40/0/40 i x=8/68/128/188). Budynki z `nmRow(ox,oz,ry,len,lista,seed)` + `nmBld` (fasady z tekstury `nmFacade`), drzwi trafiają do `NM_DOORS` i `NM.spawn[id]`. Statyczne siatki scala `nmMerge` (na końcu sekcji) — nowe ruchome obiekty dodawaj do zbioru `dyn`. Stan `nmS()` = `S.city`. Sklepy `nmShop(id,def)`, food trucki `NM_FT`, tramwaj `NM_STOPS`, dancingi `NM_HALLS` + minigra `nmDance`, spa `NMSP`, centrum `NMH` → `nm_kino`/`nm_kulki`/`nm_tramp`/`nm_gym`/`nm_climb`. Nowe stroje: `NM_OUT` (szafa pokazuje tylko kupione).
- Rozbudowa v175: wnętrza przez `nmRoom(id,w,d,h,…)` — teatr `NMTE`, muzeum `NMMU` (`NM_EXH`), karaoke `NMKA` (`NM_SONGS`), kawiarnia `NMKW` (`NM_GAMES`); karuzela na skwerze (`NM.carR`, dodana po `nmMerge`). Zestawy klocków `BSETS`: współrzędne na płycie 6×6, `y` musi równać się wysokości stosu pod klockiem (sprawdzaj w kolejności budowania).
- Galeria „Arkada” (v176, sekcja `/* ===== v176: CENTRUM HANDLOWE …`): poziomy `mall0`…`mall3` (`ML_LV`, budowane przez `mlFloorBuild`, 140×44, atrium x ±40 z ±5), parking `mallp1`/`mallp2` (`mlPark`), wnętrza `mall_hiper`, `mall_vr`, `mall_escape`, `mall_kino`. Sklepy: kategorie `ML_CAT` (przedmioty z efektami `'joy:N'`, `'candy:k:n'`, `'serv:…'` itd., obsługa w `mlEff`), 150 sklepów w `ML_SHOPS` (stała kolejność — indeks to klucz w `S.mall.shops`). Stan `mlS()` = `S.mall`. Każde piętro i każdy pokój bez `room()` musi mieć `L.lamp` i `L.hemi` (używa ich `updateEnv`). Wejście: drzwi w północnej pierzei Nowego Miasta (x=86), parking x=120.
- Pogawędki (v177): `makePerson` jest opakowany na początku sekcji v174 — każda osoba trafia do `NM_PERS` (manekiny: `noTalk:1`). `nmTalkReg(L)` nadaje imiona i tematy (`NM_TOP`, obszar z `NM_AREA`), `nmTalkSpots` dodaje „Pogawędka” do spotów poziomów `downtown`, `nm_*`, `mall*`. Osoby w scalanych poziomach muszą być w zbiorze `dyn` przed `nmMerge`.
- Morze (v178, sekcja `/* ===== v178: PRZYSTAŃ I MORZE …`): poziom `sea` (`SEA`, chodzenie tylko po pomostach i wyspach — `SEA_WALK` w `SEA.walk`), stan łodzi `SBT` (w pamięci; `on`, `type`, `x/z/yaw/v/thr`, `at` = miejsca cumowania), łodzie `SEA_B` (model z dziobem w +x, `helm`/`seat`/`deck`/`eye`), pomosty `SEA_DOCKS`, przeszkody `SEA_OBS`. Gdy `SBT.on`, opakowany `updatePlayer` woła `seaUpdate` (sterowanie), wysokość oka/kota z `SEA.gh`. Stan zapisu `seaS()` = `S.sea` (`fish`, `used`, `rent`). HUD łodzi doklejony do `lindorDraw`.

- Salon VR (v180): `mlVR(kind)` (0 rollercoaster, 1 Księżyc, 2 rafa) tworzy w nakładce `MG_OVL` osobny `THREE.WebGLRenderer` z własną sceną (sprzątany w `close()`); każda przygoda ustawia `upd(dt)` i `hudF()`, kot w hełmie z `vrCatMesh()`, tekstury z `vrTex`. Klawisz G włącza obraz stereo (`THREE.StereoCamera`).

- Lotnisko i Karaiby (v181, sekcja `/* ===== v181: LOTNISKO …`): poziomy `airport` (`AIRP`, przez `destBase` + `DEST.airport`; autem: wjazd w tunel ul. Morskiej x<1.25 / zjazd x<-35 — opakowany `updatePlayer`), `ap_term` (`APT`), kabina `ap_cabin` (`APC`, lot = `apFly('carib'|'home')`, anim `cbfly`), wyspa `carib` (`CB`), hotel `cb_hotel` (`CBH`), pokój `cb_room` (`CBR`, sen `cbSleep` — północ na Karaibach też tu), laguna `cb_lagoon` (`CBL`, nurkowanie przez opakowany `swimUpdate` → `lagSwim`, powietrze `CBL.air`, zwierzęta `CB_ANI`). Stan `cbS()` = `S.cb` (`tix`, `ret`, `seen`, `shells`, `bf`). Zbiór `CB_LV` = poziomy karaibskie (bez pogody, `WARM`).

- Waypointy (v183, sekcja `/* ===== v183: PUNKTY NA MAPIE …`): stan `wpS()` = `S.wps` (`{id,scene,x,z,col,label,armed}`, max `WP_MAX`=10), smugi `wpMesh` (w grupie poziomu, `WPM`), klik na mapie `wpClick` (wołany z `pointerup` mapy), trasa między scenami `wpRoute` po grafie `wpGraph()` (spawny o nazwach poziomów + spoty z `go('x'`, linia 7 i lot dopisane ręcznie — nowe przejścia bez literalnego `go('…'` dopisuj tam). HUD doklejony do `lindorDraw`, dojście w `extTick`.

- Osiedla (v185, v187): Osiedle Tęczowe `osiedle` (`OSD`, brama na wschodnim końcu ul. Słonecznej w Nowym Mieście) z blokiem Tymka 7 (ręcznie: klatki `blk0`…`blk5`, sąsiedzi `BL7_RES`, mieszkanie Tymka `gson` = m. 4,5 na 2. piętrze, balkon z basenem `tbalk` — widok to klon `OSD.g` robiony przez `TBK.mkView()` na końcu sekcji v187). Pozostałe bloki są generyczne: `bl7Block(G,x,z,w,d,ry,kolor,nr,{ent,simple})` rysuje bryłę, `bkReg(L,lv,nr,osiedle,x,z,ry,kolor)` rejestruje wejście w `BK_ALL[lv]`, `bkSpots(lv)` daje spoty wejść. Wszystkie te bloki dzielą klatki `bkx0`…`bkx5` (kontekst `BKC`, tabliczki rysowane w `tick`) i wnętrze mieszkań `blkflat` (`BL7F.gen` = losowy mieszkaniec z `bkRes(blok,nr)`, deterministyczny). Aleja Osiedli `osz_ul` łączy Tęczowe z 10 osiedlami `osz1`…`osz10` (`OSZ`). Stan: `S.blkV` (sąsiedzi Tymka), `S.oszV` (odwiedzone mieszkania).

- Schronisko (v188, sekcja `/* ===== v188: SCHRONISKO …`): budynek w parku (71, 19.6), spot (71, 17.2) → `shtMenu`. `shtGiveCat(i)` usuwa kota z `S.extra` (czyści modele `XC` przez `shtClearXC`) i ustawia `S.kitten`, `shtGiveDog` zeruje `S.dog` przy `S.dogAv=1`. Oddane imiona są w `S.shelterOut`; opakowane `catchKitten`/`adoptDog` wołają `shtBack` (liczniki `shelterGive`, `shelterBack`).

- Wielkie Muzeum (v189, sekcja `/* ===== v189: WIELKIE MUZEUM …`): hol `mu_hall` (`MUH`, wejście z drzwi `nm_muzeum` w Nowym Mieście — opakowany `go` przekierowuje `nm_muzeum`+`downtown` → `mu_hall`), sale przez `muRoom(id,…)` (`MUE` Egipt, `MUA` zbrojownia, `MUP` malarstwo, `MUG` Grecja, `MUM` Ameryka, `MUC` Chiny, `MUI` instrumenty), dach `mu_roof` (`MUR`); stara galeria `nm_muzeum` wraca do holu. Eksponaty `muEx(lv,id,x,z,e,nazwa,opis,audioprzewodnik,{cat,paint,at,look,fx})` → `MU_EX`, oglądanie `muView`/`muZoom` (obrazy z `MU_P`), stan `muS()` = `S.mu` (`seen`, `cats`, `wings`, `guide`, `inst`, `copies`). Sale z pieczątką w `MU_WING`.

- v190 (sekcja `/* ===== v190: PAMIĘTNIK …`): pamiętnik `diaryAdd(e,tytuł,tekst,{k,photo,delay})` → `S.diary` (zdjęcie robione po renderze przez `window.CG_DIARY`/`diaryGrab`), książka `bookOpen(tab)` pod B (zakładki: diary/chron/pass/case, przyciski przez `bkBtn` do `DYBK` albo `bkBtn.to`); szachy `chessPlay(oid,onEnd)` (silnik `chLegal`/`chBest`, przeciwnicy `CH_OPP`, turniej `chTour` w `CLB` w środy, puchary `CUPS` na lodówce, stan `S.chess`); wnuki `S.gk` — Ola, Staś i Tymek (start w sobotę w `gkTick`, modele `GKM` [0]=Ola [1]=Staś [2]=Tymek, w weekend `gkHideTym` chowa inne modele Tymka, życzenia `GK_WISH`, jedzenie `GK_FOOD`, koniec `gkEnd` → laurka w `S.artBook`/`S.fridgeArt`); kocia kawiarnia `nm_kotek` (`CFL`, drzwi to `NMSH` w rzędzie z kawiarnią „Bezik”, stan `S.cafe`, goście `CFL.cust` — NIE zapisuj obiektów THREE w `S`, stąd `CFL.hand`); święta `HOLTR` + `holxSpots`; podróże `paris`/`tokyo`/`iceland` (`tripBase`, `TRIP_LV`, `tripLand`, `tripSleep`, bilet `cbS().tix` = id celu, paszport `S.pass`); detektyw `S.det` (`csNew`, poszlaki `CS_MESH`, `csAccuse`); działka `allot` (`ALT`, `S.allot`, `alDay` w `extDay`, jarmark w parku dni 15–21). Globalne spoty przez opakowany `holSpots`, ticki przez `extTick`. `makePerson` zawsze z `s:` — bez niego skala wychodzi NaN i postać znika.

- Most autem (v192): `carBridgeMenu()` (spot przy jeździe autem: ul. Morska (68, 4.2), w miejscach z `DEST` (-6, 12.6)), `carRide(dest)` używa poziomu `ride` z animacją typu `ride` i `anim.car` (autobus ukryty, `CARM` ustawiany w opakowanym `extTick`), przyjazd na spawn `bridgecar`.
- Most v194: po kierunku `carModeMenu(dest)` → `carRide(dest, manual)`; jazda w `carRidePath` (stan w `anim`: `x`, `z`, `v`, `auto`, `bumps`; koniec, gdy `x>=CR_END`, a `dur` to tylko 9999), HUD `carRideHUD`. Autopilot (`a.auto`) jedzie wg profilu prędkości, E pomija; w trybie ręcznym E włącza autopilota, a strzałki/WASD go wyłączają. Auta z naprzeciwka (`RD.cars2`) mają teraz `z`, `hit`, `honk` i zjeżdżają do barierki, gdy babcia wjedzie na ich pas.
- Ruch prawostronny (v195): jadąc w +x, prawa strona to +z (w −x: −z). W `ST`/`CT`/`NM` pas `lane:0` (jazda w +x) ma większe `z`, `lane:1` mniejsze; na moście babcia i autobus jadą po z=+2.1, `RD.cars2` po z=-2.1. Nowe pojazdy ustawiaj tak samo. Kierownica `CARM` jest po lewej (lokalne x=-0.3), a kamera jazdy po moście jest na środku auta, więc kierownica i miejsce kierowcy wypadają po lewej stronie ekranu.

## Pułapki
- **Kolizje nazw globalnych.** Krótkie nazwy już istnieją. Wcześniej trzeba było zmienić `BK→BKG`, `BS→KLS`, `AQ→AQR`, `HX→HLX`, `WD→WLD`. Przed dodaniem globala zrób grep.
- **Globalny CSS ustawia canvasom `position:absolute`.** Nowy canvas w DOM-ie potrzebuje `position:relative` (patrz stolik do rysowania, `#drC`).
- `startAnim(type)` sam zwiększa `S.cnt[type]` (achBump) — nie nazywaj typu animacji tak jak własnego licznika.
- Nie nazywaj parametrów `save`, `go`, `say` itp., bo przesłonią globalne funkcje.
- Okna DOM (np. `#drawBox`) blokują klawisze gry nasłuchiwaczem `keydown` w fazie capture. Pola tekstowe trzeba z tego wyłączyć.
- Salon `LR` ma wymiary 8×6 (x ±4, z ±3). Zajęte miejsca: lodówka (3.6, 0, 1.6), akwarium (-3.68, 0, 1.9), stolik (-1.1, 0, 2.52), półka z kasztanami na przedniej ścianie.
