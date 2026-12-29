# DarkCyan – historia zmian

Numeracja `X.Y.Z`: **Z** – drobna poprawka, **Y** – zmiana lub nowość w wyglądzie,
**X** – duża przebudowa. Aktualny numer jest w pliku `VERSION`.

Wersje **0.x** to rozwój: motyw jest dopracowywany i wciąż mogą się w nim zmieniać rzeczy.
**1.0.0** będzie wtedy, gdy motyw zostanie uznany za skończony; potem `1.0.x` – poprawki błędów.

> 12.11.2026 numeracja została zmieniona: wydania z 8–12 listopada miały wcześniej numery
> 1.0.0–1.2.2 (1.0.0 → 0.4.0, 1.0.1 → 0.4.1, 1.1.0 → 0.5.0, 1.2.0 → 0.6.0, 1.2.1 → 0.6.1,
> 1.2.2 → 0.6.2). Zawartość wydań się nie zmieniła.

## 0.18.0 – 2026-12-29

Pasek tytułu, ramki okien i menu Openboxa w stylu Marco.

### Nowości
- **Openbox** (`openbox-3/`, np. Mabox, BunsenLabs): szklany pasek tytułu z cyjanową poświatą przy dolnej krawędzi, cyjanowe przyciski
  i czerwony „X”, podświetlenie pod kursorem, wyszarzone okno nieaktywne, menu i okienko Alt+Tab w tych samych kolorach. Openbox nie
  wczytuje PNG, więc wszystko jest zrobione z gradientów o kolorach wziętych z grafik Marco. Wybór: `obconf` albo lxappearance → „Obramowanie okien”.
- **Pięć stopni poświaty paska** – w motywie jest środkowy (3); wszystkie, od najsłabszego `DarkCyan_OB1` do najmocniejszego `DarkCyan_OB5`,
  są w osobnej paczce `DarkCyan-openbox-0.18.0.tar.gz` przy tym wydaniu.
- Inaczej niż w Marco (ograniczenia Openboxa): kwadratowe przyciski, ikona programu zamiast przycisku menu, poświata równa na całej szerokości.

## 0.17.0 – 2026-12-29

Przyciski płynnie przenikają pod kursorem – w GTK3, GTK4 i programach libadwaity.

### Nowości
- **Płynne przejście przycisków:** po najechaniu i zjechaniu kursorem tło, obwódka, napis, ikona i strzałka zmieniają się razem
  przez 200 ms (czas i krzywa jak w libadwaicie), zamiast przeskakiwać od razu. Dotyczy zwykłych przycisków, przełączników,
  pasków narzędzi, list rozwijanych, pokręteł, paska ścieżki i nagłówków kolumn w GTK3 i GTK4.
- **Libadwaita:** przyciski w pasku miały płynne tylko tło, a obwódka, ikona i napis przeskakiwały od razu – teraz wszystko idzie
  razem (1.5, 1.7 i 1.9).
- Przyciski okna (minimalizuj, maksymalizuj, zamknij) zmieniają się od razu, jak w Marco. W nagłówkach kolumn od razu zmienia się
  sama obwódka. Przy wyłączonych animacjach w systemie wszystko działa jak dotąd.

### Technicznie
- Grafika obwódki podświetlonego przycisku ma rozmiar obwódki zwykłej (79×25 zamiast 25×25) – GTK przy przenikaniu grafik
  o różnych rozmiarach gubił boczne krawędzie. Wygląd w spoczynku i pod kursorem bez widocznych zmian.

## 0.16.4 – 2026-12-29

Celluloid (i inne zwykłe okna GTK4 z paskiem libadwaity) z ramką Marco.

### Poprawki
- **Celluloid** ma zwykłe okno GTK4 z paskiem libadwaity w środku, a reguły ramki obejmowały tylko okna libadwaity – zostawał
  wysoki pasek 36 px (w starszych wersjach 46 px) bez poświaty, z czarnym pasem na dole i przyciskami bez fazy. Teraz pasek ma
  24 px, poświatę i przyciski Marco jak inne okna. Celluloid 0.29 (Mint 27), 0.27 (LMDE 7) i 0.26 (Mint 22).
- **Dialogi libadwaity otwierane jako osobne okna** („O programie”, Preferencje i komunikaty w takich programach) – pasek 24 px,
  „X” z lewą fazą, proste rogi.
- **Celluloid 0.29 – playlista:** spod panelu nie prześwitują już przyciski okna, czas i ikony odtwarzania.
- **Celluloid 0.29 – pełny ekran:** nad filmem tylko przyciski, bez szarej belki za nimi.
- **Przyciski w pasku programów libadwaity** (wszystkich, nie tylko Celluloida): pod kursorem, wciśnięte i z otwartym menu mają
  jasnocyjanowe szkło z ciemną ikoną/napisem, a w zwykłym stanie szkło z poświatą u dołu – jak w programach GTK3/GTK4.
  Reguły libadwaity zerowały grafikę przycisku, więc od 0.15.0 ciemna ikona była na czarnym tle.
- **Przyciski w pasku libadwaity schowane w pudełku** (Skaner dokumentów: „Skanuj” i „⋮”, Kalendarz GNOME: tytuł, Zegary: „+”):
  prostokątne z obwódką w każdym stanie – były zaokrąglone, pod kursorem prostokątne, a z fokusem w „kółku”.

## 0.16.3 – 2026-12-13

Szare zamiast czarnych okna programów Qt 6.5+, które biorą kolory z GTK3 (np. VirtualBox 7.2).

### Poprawki
- **Tło okien Qt 6.5+** (moduł `gtk3` / `xdgdesktopportal`, np. VirtualBox 7.2 z własnym Qt 6.8): Qt bierze tło okien,
  list i przycisków z nazwanego koloru GTK3 `insensitive_bg_color`, a w motywie (po DarkCold) był on całkiem przezroczysty,
  bo GTK używa go jako tła wyłączonych elementów – Qt rysował to jako czarne okna. Teraz GTK ma do tego osobny kolor
  `insensitive_bg_transparent` (dalej przezroczysty – wygląd GTK bez zmian), a `insensitive_bg_color` jest pełnym
  kolorem tła okna #252525. Programy Qt5 i Qt 6.4 (np. z `qt6gtk2`) tego koloru nie czytają – bez zmian.

## 0.16.2 – 2026-12-08

Libadwaita: dialogi w wąskich oknach (np. Kalkulator GNOME) z ramką Marco i ikona programu w pasku (Xfce).

### Poprawki
- **Dialog w wąskim oknie** („O programie”, Preferencje…): gdy okno jest węższe niż ok. 450 px, libadwaita nie pokazuje
  dialogu na środku, tylko wysuwa go od dołu jako arkusz. Od 0.12.0 ramkę Marco miały tylko dialogi na środku okna –
  arkusz od dołu był zaokrąglony, z czarnym pasem pod paskiem tytułu i „X” bez lewej fazy, a do tego wystawał w prawo
  poza okno (np. „X” w Preferencjach widać było w połowie; libadwaita ostrzegała „exceeds AdwBreakpointBin width”).
  Teraz arkusz ma pełną ramkę Marco (pasek 24 px z poświatą, boki i dół) leżącą na ramce okna – jak drugie okno dosunięte
  od dołu – prostokątne rogi, „X” z fazą jak w innych dialogach i pełną szerokość okna; przyciemnienie pod nim obejmuje też
  ramkę okna. Libadwaita 1.5, 1.7 i 1.9 (Mint 22, LMDE 7, Mint 27). Dialogi w szerokich oknach bez zmian.
- **Pasek okna libadwaity z ikoną programu** (np. Kalkulator GNOME w Xfce): Xfce przenosi ustawienie przycisków z Xfwm4
  do programów GTK, więc w pasku z lewej jest ikona programu. libadwaita daje jej odstęp 9 px z każdej strony (pod swój
  pasek 46 px) – w naszym pasku 24 px rozpychało to pasek do 34 px: przyciski i treść zjeżdżały w dół, a tło paska Marco
  kończyło się w połowie. Teraz ikona ma 16 px z odstępem 4 px i pasek znowu 24 px. Libadwaita 1.5, 1.7 i 1.9; okna bez
  ikony (MATE, Cinnamon) bez zmian. Programy GTK3/GTK4 bez libadwaity miały to dobrze.

## 0.16.1 – 2026-12-08

Poprawka błędu z 0.15.0: niewidoczne napisy pod ikonami na pulpicie Xfce.

### Poprawki
- **Napisy ikon na pulpicie Xfce** (xfdesktop) są białe z czarnym cieniem – jak na pulpitach MATE i Cinnamona.
  Motyw nie miał reguł dla pulpitu Xfce, więc xfdesktop brał swój zapasowy wygląd, a w nim kolor tekstu
  zaznaczenia – od 0.15.0 ciemny (pod jasny cyjan). Na ciemnej tapecie napisów nie było widać (kontrast 1,2:1,
  teraz 17:1 na tle #1c1c1c). Zaznaczona ikona bez zmian (ciemny napis na cyjanie, 6,1:1), tylko bez rozmytego
  czarnego cienia pod napisem. Sprawdzone w xfdesktop 4.20.1 (Linux Mint 27).

## 0.16.0 – 2026-12-08

Ramka okien Xfwm4 (Xfce) jak Marco – ostatnia ramka, która wyglądała jeszcze jak w DarkCold.

### Wygląd
- **Ramka Xfwm4 z grafik Marco** (`xfwm4/`): narożniki paska, boki, dół i przyciski okna 1:1 jak w Marco – porównanie
  piksel po pikselu: 0 różnic, także w oknie nieaktywnym i z przyciskiem pod kursorem. Pasek 24 px zamiast 27 px, tytuł
  jak w Marco (cyjanowy, w oknie nieaktywnym przygaszony, czarny cień 1 px). Wcześniej pasek nie miał cyjanowej
  poświaty (szary połysk i czerń z DarkCold).
- **Poświata paska** (wariant C z trzech): jasna na całym pasku, wygasa ok. 60 px przed przyciskami. Marco rozciąga
  poświatę na szerokość okna, a Xfwm4 grafik nie skaluje (tylko je powtarza), więc jej zasięg nie może rosnąć razem
  z oknem.
- **Przycisk menu jak w Marco zamiast ikony programu** (`show_app_icon=false`). Wcześniej w lewym rogu paska była ikona
  programu, a w programach bez ikony – pusty biały kwadrat.

### Znane różnice względem Marco (ograniczenia Xfwm4)
- Długi tytuł ucina się ok. 120 px wcześniej (wygaszanie poświaty zajmuje miejsce na pasku), tytuł bywa przesunięty o 1 px.
- Po maksymalizacji przyciski stoją przy samej krawędzi ekranu (Marco: 2 px od krawędzi).
- Przycisk okna nieaktywnego pod kursorem wygląda jak w oknie aktywnym pod kursorem (Xfwm4 nie ma osobnej grafiki).

### Porządki
- Usunięte stare grafiki XPM ramki Xfwm4 z DarkCold – ramka składa się teraz z grafik PNG z `metacity-1`.

## 0.15.2 – 2026-12-08

Poprawka błędu z 0.15.0: ciemny napis w przyciskach, które pod kursorem nie dostają jasnego cyjanu.

### Poprawki
- **Pasek ścieżki w oknie otwierania/zapisu pliku (GTK3 – m.in. Firefox, Pluma):** przycisk folderu pod kursorem
  i przycisk bieżącego folderu miały szare tło z czarnym napisem (kontrast 1,7:1 – prawie nieczytelne). Reguła
  z motywu bazowego zostawiała tym przyciskom zawsze zwykłe tło, a od 0.15.0 napis przycisku pod kursorem jest ciemny.
  Teraz pod kursorem i w bieżącym folderze jasny cyjan z ciemnym napisem i ikonami (5,2:1) – tak jak każdy inny przycisk,
  pasek ścieżki GTK4 i pasek ścieżki Caja (wariant C). Przed 0.15.0 pasek w ogóle nie reagował na kursor, a bieżący
  folder nie był wyróżniony.
- **Przyciski w pasku stanu pod kursorem (GTK3 – np. „Szerokość tabulacji” i wybór języka w Plumie):** napis zostawał
  cyjanowy na jasnym cyjanie (2,0:1), bo reguła z motywu bazowego koloruje każdy napis w pasku stanu. Teraz ciemny (5,3:1).

## 0.15.1 – 2026-11-20

Dokończenie jaśniejszego cyjanu z 0.15.0 – miejsca, w których został jeszcze stary, ciemny odcień.

### Wygląd
- **Pasek tytułu aktywnego okna:** cyjanowa poświata u dołu paska jaśniejsza i bardziej cyjanowa w środku, przy
  brzegach okna dalej gaśnie do czerni (wariant B – ten sam przepis co aktywne karty). Marco, Muffin (Cinnamon), okna
  GTK3/GTK4 z własnym paskiem i libadwaita (1.5/1.7/1.9); w labwc dolny kolor gradientu paska #005c82 → #0f91bc.
  Pasek okna nieaktywnego bez zmian.
- **GTK3 i GTK4:** kostka wyłączonego przełącznika (cyjanowa poświata), pionowy pasek postępu (jak poziomy od 0.15.0),
  gałka suwaka pod kursorem, wciśnięty suwak i strzałki paska przewijania pod kursorem, uchwyt podziału okna.
  Grafiki, które były już jasne, nie jaśnieją ponad nowy przycisk (nie bieleją).
- **GTK2 (stare programy, wtyczka GTK2 w qt5ct):** to samo co w GTK3 – jasny cyjan przycisku pod kursorem i wciśniętego
  (też na pasku narzędzi i w liście rozwijanej), podświetlonej pozycji menu, nagłówka kolumny, paska postępu, aktywnej
  karty, suwaków i pasków przewijania – i ciemny tekst na nim (#060A0F). Na pasku postępu tekst nad wypełnieniem jest
  ciemny, nad pustą częścią cyjanowy. Pola wyboru i opcji oraz pozycje paska menu zostają cyjanowe (ciemne tło).
- **Strzałki GTK2 jak w GTK3/GTK4:** jednolity trójkąt (kształt ikon strzałek GTK3 w MATE, 16 px) – cyjanowy #65d0f0
  na ciemnym tle, ciemny #060A0F na jasnym cyjanie (lista rozwijana i nagłówek kolumny pod kursorem, wciśnięte,
  podświetlona pozycja menu), przygaszony cyjan w wyłączonych. Od początku motywu strzałki GTK2 były złote, cieniowane
  (spadek po motywie bazowym), a nieaktywne zawsze wskazywały w dół.
- **Cinnamon:** podświetlona pozycja menu z tym samym połyskiem co przycisk (jak w GTK3) i ciemnym tekstem, przycisk
  listy okien pod kursorem w jasnym cyjanie z ciemnym tekstem, aktywny przycisk listy okien z nową poświatą.

### Poprawki
- **GTK2: tekst listy rozwijanej pod kursorem** był cyjanowy na jasnym cyjanie (słabo czytelny) – napis leży obok
  przycisku, nie w nim, więc nie łapała go reguła ciemnego tekstu.

## 0.15.0 – 2026-11-20

### Wygląd
- **Jaśniejszy, bardziej cyjanowy przycisk pod kursorem, wciśnięty i zaznaczony** (np. lista rozwijana w MATE Tweak,
  przełączniki, przyciski pasków narzędzi, nagłówki kolumn; także wypełnienie paska postępu) – grafika
  `button-hover.png` w GTK3 i GTK4: środek gradientu #035170 → #0e83ab, połysk i poświata zachowane (wariant B z 4).
  Dotąd ciemny, mocno nasycony cyjan wyglądał na niebieski obok płaskiego #3299BB suwaków. Tekst, ikony i strzałki na
  tym tle są ciemne (#060A0F, jak w zaznaczonych wierszach) – kontrast 4,8:1 (cyjanowy tekst miałby ~2,5:1).
  To samo w libadwaicie (1.5/1.7/1.9): przyciski paska po najechaniu i wciśnięte oraz „Zapisz” – jasny cyjan, ciemny napis
  (przełącznik widoków w pasku bez zmian – libadwaita rysuje mu tło paska, więc napis zostaje cyjanowy).
- **Pozostałe cyjanowe akcenty w tym samym odcieniu:** poświata u dołu zwykłych przycisków i list rozwijanych, aktywne
  karty (u góry, na dole i z boku – tekst zostaje cyjanowy) i włączony przełącznik. Przemalowane tylko cyjanowe piksele
  grafik, płynnie – wygaszające się końcówki gradientów zostają ciemne, więc przejścia są takie jak wcześniej.
- **Podświetlona pozycja menu** (menu Caja na pulpicie, menu kontekstowe, paski menu programów, podmenu): ten sam
  połysk co przycisk zamiast prostego przejścia w starym odcieniu i ciemny tekst, strzałka podmenu, skrót i znacznik wyboru
  (wariant M3; wcześniej cyjanowy tekst miał 3,8:1). Menu w dymkach GTK3/GTK4 bez zmian (płaskie, 0.7.0).

## 0.14.0 – 2026-11-16

### Linux Mint 27 (libadwaita 1.9, Cinnamon 6.8)
- **Nowy katalog `libadwaita-1.9`.** libadwaita 1.9.1 Minta czyta z motywu jeden plik `libadwaita-1.9/gtk.css`
  (tryb ciemny i wysoki kontrast są w nim jako `@media`), a nie cztery jak 1.5/1.7. Zbudowany z arkusza Mint-L 1.9
  tymi samymi regułami co 1.5/1.7: kolory DarkCyan, ramka Marco, dialogi wewnętrzne, przyciski okna z Marco.
  Sprawdzone na libadwaicie 1.9.1 Minta z GTK 4.22 (Ubuntu 26.04): okna i dialogi jak w 1.7, Kalendarz 50 i Archiwa
  44.6, tryb ciemny systemu bez zmian, 0 ostrzeżeń parsera.
- **Przyciski okna w libadwaicie 1.9:** GTK 4.22 dodaje im klasę `.image-button`, przez co łapały je reguły płaskich
  przycisków paska Mint-L (5–7 klas, zerowały tło) i znikały grafiki Marco – te reguły pomijają teraz przyciski okna.
- **Okna komunikatów GTK3 z ramką Marco.** W Mincie 27 komunikaty (np. „Przenieść do kosza?” w Nemo) rysują własną
  ramkę (CSD) i Muffin ich nie obramowuje – były bez ramki (tak samo w motywach Minta). Teraz: ramka jak w zwykłym
  oknie – pasek 24 px z poświatą (pusty: bez tytułu i przycisków), boki i dół 6 px, wersja dla okna nieaktywnego,
  także bez kompozytora. Wcześniej w miejscu paska mógł się pojawić biały pas 16 px. GTK3 Minta 27 daje komunikatom
  pusty pasek nagłówka (18 px) i dokłada do niego własny CSS o wyższym priorytecie niż motyw (tło w kolorze okna,
  `min-height: 0`) – motyw robi ten pasek przezroczystym (`opacity: 0`) i dopełnia go marginesem do 24 px, więc spod
  spodu widać grafikę ramki.

### labwc (Wayland – np. MATE-Wayland na Ubuntu 26.04)
- **Nowy katalog `labwc/`: ramka okien dla kompozytora labwc.** labwc nie obsługuje grafik paska ani ramki, więc:
  przyciski to grafiki Marco (z wersjami po najechaniu i dla okna nieaktywnego), pasek to gradient z kolorów grafiki
  Marco (szary połysk u góry, cyjanowa poświata od dołu; w oknie nieaktywnym bez poświaty), ramka – ciemna linia 1 px,
  tytuł cyjanowy / przygaszony, menu okna i przełącznik okien w kolorach DarkCyan. Kanciaste rogi i kolejność
  przycisków jak w Marco ustawia się w `rc.xml` labwc (opis w README): `<cornerRadius>0</cornerRadius>`,
  `<titlebar><layout>menu:iconify,max,close</layout></titlebar>`. Sprawdzone na labwc 0.9.3 i w MATE-Wayland.
- **labwc w README:** jak włączyć ramkę DarkCyan w MATE-Wayland (kopia `/etc/xdg/mate-wayland-desktop` w
  `~/.config/mate-wayland-desktop`) i w innych sesjach labwc.

### Poprawki
- **Okno GTK4 w tle (np. Archiwa pod „O programie”):** pasek tytułu wchodził na prawą ramkę i przyciski okna stały
  przy samej krawędzi – reguła paska dla okna nieaktywnego była silniejsza od odsunięcia paska od ramki. Dotyczy też
  libadwaity 1.5/1.7.

## 0.13.0 – 2026-11-14

### Wygląd (GTK3)
- **Programy na libhandy z ramką Marco** (np. Dyski / gnome-disks): okno libhandy rysuje się inaczej niż zwykłe okno
  GTK3 – tło i ramka w samym oknie, paski tytułu głęboko w treści, czasem dwa obok siebie. Teraz: pasek 24 px z poświatą,
  boki i dół 6 px, przyciski okna z Marco, przyciski programu 18 px; dwa paski tworzą jeden ciągły pasek (separator między
  nimi nie przecina paska). Także w oknie nieaktywnym, po maksymalizacji i bez kompozytora (bez podwójnej ramki).
- **Ogólne reguły paska GTK3:** przyciski programu na dowolnej głębokości w pasku (grupy, pudełka, miejsce tytułu), bez
  menu i dymków; **pola tekstowe** w pasku (np. wyszukiwarka Menedżera oprogramowania) 20 px, przycisk przyklejony do pola
  tej samej wysokości; przyciski z obrazkiem z Glade (`set_image`) 18 px jak pozostałe – wcześniej pasek rósł do 27 px,
  a przyciski zjeżdżały w dół.

## 0.12.0 – 2026-11-14

### Wygląd (libadwaita, Linux Mint 22 i LMDE 7)
- **Okna wewnętrzne z ramką Marco.** Dialogi otwierane wewnątrz okna (np. „O programie”, Preferencje, pytania
  „Zapisać zmiany?”, edytor wydarzenia w Kalendarzu) zamiast zaokrąglonego arkusza mają ramkę jak zwykłe okno:
  pasek tytułu 24 px z poświatą, boki i dół 6 px, prostokątne rogi, cień; w nieaktywnym oknie wersja nieaktywna.
  Pytania bez paska dostają pusty pasek 24 px (jak okno komunikatu w Marco).
- **Przycisk „zamknij” w dialogu** z lewą fazą – w Marco lewą krawędź daje sąsiedni przycisk, a w dialogu „X” stoi
  sam; osobna grafika 37 × 24 px (`dc-mf-close-solo-*.png`).
- **Tylko pierwszy wiersz tytułu w pasku 24 px:** tytuł z podtytułem (Adw.WindowTitle, np. Edytor tekstu: plik +
  katalog) i przycisk „Nowe wydarzenie” w Kalendarzu (tytuł + nazwa kalendarza) wystawały poza pasek – teraz zostaje
  sam tytuł, a przyciski „Anuluj”/„Zapisz” mają 18 px jak inne przyciski w pasku.

### Poprawki
- **Ramka okna ściemnia się razem z treścią** pod otwartym dialogiem (boki i dół ramki leżą poza obszarem, który
  libadwaita przyciemnia, i zostawały jasne).

## 0.11.1 – 2026-11-14

### Poprawki
- **Czarne tło okien GTK3 z GTK-NoCSD** (błąd z 0.10.0): okna z własnym paskiem tytułu (np. gtk3-widget-factory) przy
  włączonym GTK-NoCSD miały czarne tło zamiast szarego. Ramka z 0.10.0 ustawiała oknu przezroczyste tło (tło i ramkę
  rysowała warstwa `decoration`); gdy tej warstwy nie ma, a okno nie obsługuje przezroczystości, zostawała czerń.
  Reguła usunięta – okno ma zwykłe tło, a wygląd okien z ramką z 0.10.0 jest bez zmian (sprawdzone piksel w piksel).

## 0.11.0 – 2026-11-14

### Wygląd
- **Przełącznik (GTK3, GTK4) bez napisów ON/OFF.** Pole obok kostki jest czarne, stan widać po kostce:
  wyłączony – szara szklana kostka po lewej, włączony – cyjanowa szklana kostka po prawej (jak w innych motywach).
- **Kostka ma ten sam rozmiar w obu stanach** (36 × 22 px). Włączona była mniejsza (34 × 20 px) i miała dookoła czarny
  odstęp, przez który szara ramka przełącznika urywała się przy kostce. Faktura szkła, gradient i jasna krawędź bez zmian.
- Nieaktywny przełącznik: szara wersja nowych grafik (ta sama metoda co w 0.5.0).

## 0.10.0 – 2026-11-13

### Wygląd
- **Okna GTK3 i GTK4 z własnym paskiem tytułu też mają ramkę Marco/Muffina.** Programy, które same rysują pasek
  (tzw. CSD – np. Dyski, okna dialogowe z przyciskami w pasku, gtk3-/gtk4-widget-factory), wyglądają teraz jak zwykłe
  okna Cinnamona: pasek 24 px, boki i dół 6 px, przyciski okna 1:1 jak w Marco, przyciski programu w pasku 18 px.
  Takie okno i okno z ramką Muffina są piksel w piksel takie same (także nieaktywne i zmaksymalizowane).
  - Okna dialogowe GTK3 i okna ze zwykłym tytułem: jedna linijka tytułu (GTK3 rezerwował miejsce na drugą – pasek 34 px).
  - Menu i rozwijane listy nie dostają ramki.
  - Na MATE z GTK-NoCSD bez zmian (tam okna i tak mają ramkę Marco).

### Poprawki (libadwaita)
- **Archiwa i inne okna z paskiem GtkHeaderBar** miały w 0.9.0 pasek 46 px i przyciski wychodzące poza ramkę – teraz 24 px.
- **Kalendarz i okna z podzielonym widokiem:** pasek 24 px także wtedy, gdy przyciski stoją w miejscu tytułu, w pudełkach,
  w grupach albo obok ukrytego pola wyszukiwania; grafika paska widoczna nad zawartością z własnym tłem (wcześniej czarny
  pas); przycisk ☰ w pasku bocznym 18 px jak pozostałe.
- **Okna bez przezroczystości** (np. Cinnamon w VirtualBox): pasek, przyciski i treść leżą dokładnie na ramce
  (wcześniej zjeżdżały o 4–5 px).
- Po maksymalizacji przyciski okna 2 px od krawędzi ekranu, jak w Marco.
- Strzałki w przyciskach paska 14 px; ikony i napisy w menu otwieranych z paska bez zmian.

## 0.9.0 – 2026-11-13

### Wygląd
- **Okna programów libadwaita wyglądają jak okna z ramką Marco/Muffina** (Linux Mint 22 i LMDE 7):
  chudy pasek tytułu 24 px, boki i dół ramki 6 px, ten sam pasek z cyjanową poświatą co w MATE i Cinnamon.
  Libadwaita rysuje okno sama (bez ramki menedżera okien), więc teraz rysuje je tymi samymi grafikami
  co `metacity-1` – okno libadwaity w LMDE nie różni się ramką od zwykłego okna GTK3.
  - Przyciski okna (minimalizuj, maksymalizuj, zamknij) 1:1 jak w Marco, także w oknie nieaktywnym
    (szare grafiki „nieaktywne”, bez przygaszania).
  - Przyciski programu w pasku (np. +, wstecz, karty widoków, Zapisz, menu ☰) mają 18 px i stoją na
    środku paska z odstępem 3 px od jego krawędzi; ikony w nich mają 14 px.
  - W oknie nieaktywnym tytuł jest przygaszony jak w Marco, a przyciski programu półprzezroczyste.
  - Okno zmaksymalizowane lub przyklejone do krawędzi ekranu: bez boków ramki, jak w Marco.
  - Drugie okna programu (np. okno pomocnicze, zwykłe okno GTK4 z własnym paskiem w programie
    libadwaita) dostają tę samą ramkę.
  - Okna dialogowe wyświetlane wewnątrz okna (np. Preferencje, pytanie „Zapisać zmiany?”) wyglądają
    jak w 0.8.0.

## 0.8.0 – 2026-11-12

### Nowość
- **Programy libadwaita w kolorach DarkCyan** (Linux Mint 22 i LMDE 7): nowe katalogi `libadwaita-1.5`
  i `libadwaita-1.7`, które czyta poprawiona przez Minta biblioteka libadwaita (np. Dyski, Edytor tekstu,
  Ustawienia). Okna, listy i karty jak w GTK: tło okna `#252525`, listy i karty w głębokiej czerni,
  cyjanowy tekst, akcent `#3299BB` z ciemnym tekstem. Pasek tytułu wygląda jak w zwykłych oknach
  DarkCyan (szkło, 36 px), rogi okien są ostre. Akcent i ciemny tekst na nim są zawsze takie same,
  także gdy system podaje inny kolor akcentu. Motyw jest tylko ciemny, więc programy libadwaita są
  ciemne niezależnie od ustawienia jasny/ciemny w systemie.

### Wygląd
- **Ramki okien w Cinnamon jak w MATE:** Cinnamon (Muffin) nie czyta ramek z `metacity-1`, tylko
  rysuje je stylem GTK3. Teraz ten styl używa tych samych grafik co Marco – pasek tytułu, boki, dół
  i kolorowe przyciski (niebieskie „minimalizuj” i „maksymalizuj”, czerwone „zamknij”). Ramki w LMDE
  i w MATE wyglądają tak samo.
- **Przyciski okna jak w Marco** także w oknach z własnym paskiem (GTK3, GTK4, libadwaita) – te same
  kolorowe grafiki, bez jasnej obwódki, która odstawała na grubszym pasku.

## 0.7.1 – 2026-11-12

### Poprawki
- **Podgląd w ustawieniach Cinnamon** (*Motywy → Programy*): DarkCyan ma własną miniaturkę
  (przycisk, pole wyboru i przycisk opcji w wyglądzie motywu) zamiast szarego prostokąta.
  Plik `gtk-3.0/thumbnail.png`.

## 0.7.0 – 2026-11-12

### Nowość
- **Motyw powłoki Cinnamon** (katalog `cinnamon/`, Linux Mint / LMDE): panel, menu główne,
  menu kontekstowe, kalendarz, powiadomienia, podpowiedzi, Alt+Tab. Zbudowany na bazie Mint-Y
  z kolorami DarkCyan; panel, zaznaczenie w menu i przyciski listy okien mają te same szklane
  grafiki co GTK i panel MATE. Menu główne w kolorze menu MATE (`#252525`), menu kontekstowe
  czarne. Obsługuje stare menu (Cinnamon 6.0, Mint 22) i nowe (Cinnamon 6.4+, LMDE 7).
  Wybór: *Motywy → Pulpit*.

### Poprawki
- **Menu w dymku** (GTK3, np. menu „hamburger” w Archiwach): pozycja pod kursorem ma cyjanowe tło,
  jak w GTK4. Wcześniej ciemny tekst zaznaczenia był na ciemnym dymku i znikał.
- **Ikony na pulpicie Cinnamon** (Nemo): pod kursorem lekka cyjanowa poświata zamiast czarnej.

## 0.6.2 – 2026-11-12

### Poprawki
- Wyłączone ikony (GTK3, GTK4) są przygaszane przezroczystością 45 % – także kolorowe ikony
  z motywu ikon (np. Iceglass): „Record”, wytnij/kopiuj/wklej, +/− w wyłączonym polu liczbowym.
  Wcześniej wyglądały jak aktywne. Szare ikony symboliczne wyglądają tak samo jak w 0.6.1.

## 0.6.1 – 2026-11-12

### Poprawki
- Wyłączone ikony symboliczne (GTK3, GTK4) są przygaszoną szarością, jak zwykłe szare ikony.
  Wcześniej po wyłączeniu (np. przyciski zablokowane kłódką) robiły się cyjanowe, choć normalnie
  są szare. Kolorowe ikony z motywu ikon bez zmian.

## 0.6.0 – 2026-11-10

### Wygląd
- **Ramki** (GTK3): zwykła ramka (GtkFrame) ma cienką obwódkę `#3D3D3D`, jak wokół list –
  widać, które opcje tworzą grupę. Wcześniej ramki nie miały żadnej obwódki. Ramki płaskie
  i pasek stanu bez zmian.
- **Nagłówki** (GTK4): style tekstu „Large Title”, „Title 1–4”, „Heading”, „Caption” itd.
  mają różne rozmiary i grubości (jak w domyślnym motywie GTK4); wcześniej wyglądały
  jak zwykły tekst.
- **Tytuł okna Marco** w kolorach DarkCyan, jak w Xfwm4: aktywne okno `#65D0F0`,
  nieaktywne przygaszony cyjan `#427280` (wcześniej biały / szary).

### Poprawki
- GTK4: strzałki rozwijania ▶/▼ w drzewach, listach z gałęziami i w rozwijanych sekcjach
  (Expander). Wcześniej nie było ich wcale – GTK4 bierze je tylko z motywu.

## 0.5.0 – 2026-11-10

### Wygląd
- **Nieaktywny przełącznik** (GTK3, GTK4): szary i przytłumiony (przezroczystość 60 %),
  wcześniej wyglądał dokładnie jak aktywny. Napis ON/OFF nadal widoczny (2,1:1).
  Nowe grafiki `darkelements/switch/switcher-{off,on}-disabled.png`.

## 0.4.1 – 2026-11-10

### Poprawki
- GTK3: na przełączniku (switch) nie pojawiają się już szare symbole „I” i „O”. Rysował je sam
  GTK 3.24 i „O” nachodziło na napis „OFF”. Napisy ON/OFF są w grafice przełącznika, więc symbole
  zostały ukryte. GTK4 bez zmian (tych symboli nie rysuje).

## 0.4.0 – 2026-11-08

Pierwsze wydanie z plikiem `VERSION` (jako 1.0.0, przenumerowane na 0.4.0). Obejmuje pracę z 7–8 listopada 2026.

### Wygląd
- **Zaznaczenie:** ciemny tekst `#060A0F` na cyjanowym tle `#3299BB` (kontrast 3,3:1 → 6,1:1),
  w GTK2, GTK3 i GTK4. Wcześniej tekst był przypadkowo biały, bo motyw nie definiował jego koloru.
- **Wyłączone elementy:** przygaszony cyjan zamiast prawie niewidocznego szarego (1,8:1 → 2,9:1);
  przygaszana jest też wyłączona lista rozwijana.
- **Karty na dole i z boków** (GTK3, GTK4): tło i podświetlenie aktywnej karty, jak u góry;
  karty boczne z gradientem na całej szerokości.
- **Paski informacyjne:** kolorowy tekst czytelny na ciemnym tle – informacja `#65D0F0`,
  ostrzeżenie `#F0B040`, pytanie `#A99CF0`, błąd `#FF6B6B` (w GTK4 wcześniej wszystkie białe).
- **Napisy błąd / ostrzeżenie / sukces** w oknach programów: czerwony, bursztynowy, zielony;
  usunięte przypadkowe podkreślenie.
- **Wiersz listy pod kursorem:** delikatna cyjanowa poświata (wcześniej brak podświetlenia).
- **Pasek boczny okna plików:** zaznaczony folder czytelny (pełne zaznaczenie jak w listach).
- **Ramki okien Marco i Xfwm4:** przyciski przemalowane na cyjan; tytuł nieaktywnego okna Xfwm4
  czytelny (przygaszony cyjan zamiast `#303030`).

### Poprawki
- GTK4: poziomy pasek przewijania (suwak miał 32 px i pusty środek).
- GTK4: pole liczbowe z tłem i ramką; odstępy w pasku menu; otwarta pozycja menu jak w GTK3.
- GTK3: literówka w kolorze tekstu pola liczbowego.
- Ok. 120 odwołań do kolorów, których motyw nie definiował (spadek po DarkCold), zastąpione
  jawnymi wartościami – wygląd bez zmian, ale nic już nie zależy od przypadku.
- Marco: usunięty niepasujący plik `metacity-theme-3.xml` (z motywu Arc), przez który Marco przy
  każdym starcie zgłaszał błąd wczytania motywu.
- `index.theme` w pełnym formacie – DarkCyan widoczny w *Wygląd → Motyw* (MATE).
- Porządki: zdublowane definicje kolorów, nieużywane zmienne, stary fallback `gtk-3.0` w kolorach
  DarkCyan, nowe README.

## 0.3.0 – 2026-10-21
- Składnia funkcji kolorów bez spacji przed nawiasem (`mix(`, `shade(`) – koniec ostrzeżeń
  `Theme parser error` w aplikacjach GTK4.

## 0.2.0 – 2026-10-02
- GTK3: poziomy pasek przewijania (suwak rozciągnięty, z pustym środkiem).
- Panel MATE: separatory jako cienka linia, poprawne przy panelu poziomym i pionowym
  ([darkcold#19](https://github.com/originalseed/darkcold/issues/19)).

## 0.1.0 – 2026-09-29
- Fork motywu DarkCold (wersja z GTK4 od robson-66): niebieski akcent zamieniony na cyjan
  w CSS i w 143 grafikach PNG, nowa nazwa DarkCyan.
